# Recipe — C# / .NET (Architecture A + Paythor signer)

Uses `System.Security.Cryptography`. For ISO-8859-9 register code page 28599 (`System.Text.Encoding.GetEncoding(28599)`), enabling `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)` on .NET Core.

## 1. Hashing (`GarantiHash.cs`)
```csharp
using System;
using System.Security.Cryptography;
using System.Text;

public static class GarantiHash
{
    // ISO-8859-9 (Latin-5). Requires: Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);
    static readonly Encoding Latin5 = Encoding.GetEncoding(28599);
    static string ToHexUpper(byte[] b) => Convert.ToHexString(b); // already uppercase
    public static string Sha1u(string s)   { using var h = SHA1.Create();   return ToHexUpper(h.ComputeHash(Latin5.GetBytes(s))); }
    public static string Sha512u(string s) { using var h = SHA512.Create(); return ToHexUpper(h.ComputeHash(Latin5.GetBytes(s))); }
    public static string Sha256Lower(string s){ using var h = SHA256.Create(); return Convert.ToHexString(h.ComputeHash(Encoding.UTF8.GetBytes(s))).ToLowerInvariant(); }

    public static string HashedPassword(string provPassword, string terminalId)
        => Sha1u(provPassword + "0" + terminalId);

    public static string Provisioning(string orderId, string terminalId, string cardNumber,
        string amount, string currency, string hp, string version = "512")
        => version == "512"
            ? Sha512u(orderId + terminalId + (cardNumber ?? "") + amount + currency + hp)
            : Sha1u(orderId + terminalId + amount + hp);

    public static string ThreeDForm(string terminalId, string orderId, string amount, string currency,
        string successUrl, string errorUrl, string type, string installment, string storeKey, string hp, string version = "512")
        => version == "512"
            ? Sha512u(terminalId + orderId + amount + currency + successUrl + errorUrl + type + (installment ?? "") + storeKey + hp)
            : Sha1u(terminalId + orderId + amount + successUrl + errorUrl + type + (installment ?? "") + storeKey + hp);

    public static string PaythorAuth(string pub, string secret, string ts, string nonce)
        => Sha256Lower(pub + secret + ts + nonce);
}

// Self-test:
// var hp = GarantiHash.HashedPassword("123qweASD/", "30691297");           // BAF0BF326B0261A4288A7273F18674FF35E9826F
// GarantiHash.Provisioning("ORDER-20260627-0001","30691297","4824894728063019","100","949",hp) // starts FDA761DA5644CCBF
// GarantiHash.ThreeDForm("30691297","ORDER-20260627-0001","100","949","https://example.com/ok","https://example.com/fail","sales","","12345678",hp) // E22B15B9B9206...
// GarantiHash.PaythorAuth("pk_test_abc123","sk_test_xyz789","1719500000.123456","4821569") // 19da7da9e4403dd0...
```

## 2. Config (3 sources)
```csharp
public class GarantiConfig
{
    public string MerchantId, TerminalId, UserId, ProvUser, Password, StoreKey, Mode, Currency, Version;
    public GarantiConfig(IDictionary<string,string> o = null, IDictionary<string,string> file = null)
    {
        string Pick(string k, string env, string d = null)
            => (o != null && o.TryGetValue(k, out var v1) ? v1 : null)
            ?? (file != null && file.TryGetValue(k, out var v2) ? v2 : null)
            ?? Environment.GetEnvironmentVariable(env) ?? d;
        MerchantId = Pick("merchantId","GARANTI_MERCHANT_ID");
        TerminalId = Pick("terminalId","GARANTI_TERMINAL_ID");
        UserId     = Pick("userId","GARANTI_USER_ID","PROVAUT");
        ProvUser   = Pick("provUser","GARANTI_PROV_USER","PROVAUT");
        Password   = Pick("password","GARANTI_PROV_PASSWORD");
        StoreKey   = Pick("storeKey","GARANTI_STORE_KEY");
        Mode       = Pick("mode","GARANTI_MODE","TEST");
        Currency   = Pick("currency","GARANTI_CURRENCY","949");
        Version    = Pick("version","GARANTI_VERSION","512");
    }
    public bool IsTest => Mode == "TEST";
    public string VpServlet => IsTest ? "https://sanalposprovtest.garantibbva.com.tr/VPServlet"
                                      : "https://sanalposprov.garanti.com.tr/VPServlet";
    public string Gt3d => IsTest ? "https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine"
                                 : "https://sanalposprov.garanti.com.tr/servlet/gt3dengine";
    public static string Kurus(decimal major) => ((long)Math.Round(major * 100m)).ToString();
}
```

## 3. Non-3D sale
```csharp
using System.Net.Http;
using System.Xml.Linq;

static string XmlEsc(string s) => System.Security.SecurityElement.Escape(s ?? "");

static string BuildSaleXml(GarantiConfig c, dynamic o)
{
    string amount = GarantiConfig.Kurus((decimal)o.Amount);
    string hp = GarantiHash.HashedPassword(c.Password, c.TerminalId);
    string hd = GarantiHash.Provisioning(o.OrderId, c.TerminalId, o.CardNumber, amount, c.Currency, hp, c.Version);
    return "<?xml version=\"1.0\" encoding=\"iso-8859-9\"?>" +
      $"<GVPSRequest><Mode>{c.Mode}</Mode><Version>{c.Version}</Version>" +
      $"<Terminal><ProvUserID>{c.ProvUser}</ProvUserID><HashData>{hd}</HashData>" +
      $"<UserID>{c.UserId}</UserID><ID>{c.TerminalId}</ID><MerchantID>{c.MerchantId}</MerchantID></Terminal>" +
      $"<Customer><IPAddress>{XmlEsc(o.Ip)}</IPAddress><EmailAddress>{XmlEsc(o.Email)}</EmailAddress></Customer>" +
      $"<Card><Number>{o.CardNumber}</Number><ExpireDate>{o.Expire}</ExpireDate><CVV2>{o.Cvv}</CVV2></Card>" +
      $"<Order><OrderID>{XmlEsc(o.OrderId)}</OrderID><GroupID/></Order>" +
      $"<Transaction><Type>sales</Type><InstallmentCnt>{o.Installment ?? ""}</InstallmentCnt>" +
      $"<Amount>{amount}</Amount><CurrencyCode>{c.Currency}</CurrencyCode>" +
      "<CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction></GVPSRequest>";
}

static readonly HttpClient Http = new HttpClient { Timeout = TimeSpan.FromSeconds(30) };

static async Task<(bool ok, string code, string retref, string body)> Sale(GarantiConfig c, dynamic o)
{
    var xml = BuildSaleXml(c, o);
    var enc = System.Text.Encoding.GetEncoding(28599);
    var content = new ByteArrayContent(enc.GetBytes(xml));
    content.Headers.ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("application/xml") { CharSet = "ISO-8859-9" };
    var resp = await Http.PostAsync(c.VpServlet, content);
    var body = await resp.Content.ReadAsStringAsync();
    var doc = XDocument.Parse(body);          // XmlResolver=null by default → no XXE
    var r = doc.Root.Element("Transaction")?.Element("Response");
    var code = r?.Element("Code")?.Value ?? "";
    return (code == "00", code, doc.Root.Element("Transaction")?.Element("RetrefNum")?.Value, body);
}
```

## 4. 3D form + callback verify
```csharp
static string Build3DForm(GarantiConfig c, dynamic o, string callbackUrl, string level = "3D_PAY")
{
    string amount = GarantiConfig.Kurus((decimal)o.Amount);
    string hp = GarantiHash.HashedPassword(c.Password, c.TerminalId);
    string sec = GarantiHash.ThreeDForm(c.TerminalId, o.OrderId, amount, c.Currency, callbackUrl, callbackUrl,
                                        "sales", o.Installment ?? "", c.StoreKey, hp, c.Version);
    var fields = new Dictionary<string,string> {
        {"mode",c.Mode},{"apiversion",c.Version},{"secure3dsecuritylevel",level},
        {"terminalprovuserid",c.ProvUser},{"terminaluserid",c.UserId},
        {"terminalmerchantid",c.MerchantId},{"terminalid",c.TerminalId},
        {"orderid",o.OrderId},{"txntype","sales"},{"txnamount",amount},{"txncurrencycode",c.Currency},
        {"txninstallmentcount",o.Installment ?? ""},{"successurl",callbackUrl},{"errorurl",callbackUrl},
        {"customeremailaddress",o.Email},{"customeripaddress",o.Ip},{"lang","tr"},{"secure3dhash",sec},
    };
    var inputs = string.Concat(fields.Select(kv =>
        $"<input type=\"hidden\" name=\"{XmlEsc(kv.Key)}\" value=\"{XmlEsc(kv.Value)}\">"));
    return "<!doctype html><html><body onload=\"document.forms[0].submit()\">" +
        $"<form method=\"post\" action=\"{XmlEsc(c.Gt3d)}\">{inputs}" +
        "<noscript><input type=\"submit\" value=\"Continue\"></noscript></form></body></html>";
}

static bool VerifyCallbackHash(IDictionary<string,string> post, string storeKey, string version = "512")
{
    if (!post.TryGetValue("hashparams", out var hp) || string.IsNullOrEmpty(hp)) return false;
    var digest = string.Concat(hp.Split(':').Select(n => post.TryGetValue(n, out var v) ? v : "")) + storeKey;
    var expected = version == "512" ? GarantiHash.Sha512u(digest) : GarantiHash.Sha1u(digest);
    return expected == (post.TryGetValue("hash", out var h) ? h : "");
}
```
After verify + `mdstatus=="1"`, POST a provisioning `GVPSRequest` with empty `<Card>` + `<Secure3D>` (cavv/eci/xid/md), `CardholderPresentCode=13`.

## 5. Paythor signer (Architecture B)
```csharp
static async Task<string> PaythorCall(string baseUrl, string pub, string secret, HttpMethod method, string path, object body = null)
{
    string ts = (DateTimeOffset.UtcNow.ToUnixTimeMilliseconds() / 1000.0).ToString("F6", System.Globalization.CultureInfo.InvariantCulture);
    string nonce = new Random().Next(1000000, 9999999).ToString();
    string hash = GarantiHash.PaythorAuth(pub, secret, ts, nonce);
    var req = new HttpRequestMessage(method, baseUrl + path);
    req.Headers.TryAddWithoutValidation("Authorization", $"ApiKeys {pub}:{hash}");
    req.Headers.TryAddWithoutValidation("X-Timestamp", ts);
    req.Headers.TryAddWithoutValidation("X-Nonce", nonce);
    if (method == HttpMethod.Post)
        req.Content = new StringContent(System.Text.Json.JsonSerializer.Serialize(body),
                                        System.Text.Encoding.UTF8, "application/json");
    var resp = await Http.SendAsync(req);
    return await resp.Content.ReadAsStringAsync();
}
// create:   PaythorCall("https://api.paythor.com", pub, sk, HttpMethod.Post, "/payment/create", body)
// validate: PaythorCall("https://api.paythor.com", pub, sk, HttpMethod.Get, $"/process/getbytoken/{token}")
```
