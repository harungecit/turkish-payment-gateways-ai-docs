# Recipe — Node.js / JavaScript (Architecture A + Paythor signer)

Uses built-in `crypto`. For ISO-8859-9 names/URLs use `iconv-lite` (ASCII inputs are identical, so the core vectors pass without it).

## 1. Hashing (`garantiHash.js`)
```js
const crypto = require("crypto");
// For Turkish chars in names/URLs: const iconv = require("iconv-lite"); enc = s => iconv.encode(s,"ISO-8859-9")
const enc = s => Buffer.from(s, "latin1");          // ISO-8859-1 ~ 8859-9 for ASCII; swap to iconv for TR chars
const sha1u   = s => crypto.createHash("sha1").update(enc(s)).digest("hex").toUpperCase();
const sha512u = s => crypto.createHash("sha512").update(enc(s)).digest("hex").toUpperCase();

const hashedPassword = (provPassword, terminalId) => sha1u(provPassword + "0" + terminalId);

const provisioning = (orderId, terminalId, cardNumber, amount, currency, hp, version = "512") =>
  version === "512"
    ? sha512u(orderId + terminalId + (cardNumber || "") + amount + currency + hp)
    : sha1u(orderId + terminalId + amount + hp);

const threeDForm = (terminalId, orderId, amount, currency, successUrl, errorUrl, type, installment, storeKey, hp, version = "512") =>
  version === "512"
    ? sha512u(terminalId + orderId + amount + currency + successUrl + errorUrl + type + (installment || "") + storeKey + hp)
    : sha1u(terminalId + orderId + amount + successUrl + errorUrl + type + (installment || "") + storeKey + hp);

const paythorAuth = (pub, secret, ts, nonce) =>
  crypto.createHash("sha256").update(pub + secret + ts + nonce).digest("hex");

module.exports = { sha1u, sha512u, hashedPassword, provisioning, threeDForm, paythorAuth };

// self-test
if (require.main === module) {
  const hp = hashedPassword("123qweASD/", "30691297");
  console.assert(hp === "BAF0BF326B0261A4288A7273F18674FF35E9826F");
  console.assert(provisioning("ORDER-20260627-0001","30691297","4824894728063019","100","949",hp).startsWith("FDA761DA5644CCBF"));
  console.assert(threeDForm("30691297","ORDER-20260627-0001","100","949","https://example.com/ok","https://example.com/fail","sales","","12345678",hp).startsWith("E22B15B9B9206"));
  console.assert(paythorAuth("pk_test_abc123","sk_test_xyz789","1719500000.123456","4821569") === "19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49");
  console.log("ALL VECTORS OK");
}
```

## 2. Config (3 sources)
```js
function loadConfig(overrides = {}, file = {}) {
  const pick = (k, env, d) => overrides[k] ?? file[k] ?? process.env[env] ?? d;
  const c = {
    merchantId: pick("merchantId","GARANTI_MERCHANT_ID"),
    terminalId: pick("terminalId","GARANTI_TERMINAL_ID"),
    userId:     pick("userId","GARANTI_USER_ID","PROVAUT"),
    provUser:   pick("provUser","GARANTI_PROV_USER","PROVAUT"),
    password:   pick("password","GARANTI_PROV_PASSWORD"),
    storeKey:   pick("storeKey","GARANTI_STORE_KEY"),
    mode:       pick("mode","GARANTI_MODE","TEST"),
    currency:   pick("currency","GARANTI_CURRENCY","949"),
    version:    pick("version","GARANTI_VERSION","512"),
  };
  c.isTest = () => c.mode === "TEST";
  c.vpservlet = () => c.isTest() ? "https://sanalposprovtest.garantibbva.com.tr/VPServlet"
                                 : "https://sanalposprov.garanti.com.tr/VPServlet";
  c.gt3d = () => c.isTest() ? "https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine"
                            : "https://sanalposprov.garanti.com.tr/servlet/gt3dengine";
  return c;
}
const kurus = m => String(Math.round(Number(m) * 100));
const xmlEsc = s => String(s).replace(/[<>&'"]/g, c => ({"<":"&lt;",">":"&gt;","&":"&amp;","'":"&apos;",'"':"&quot;"}[c]));
```

## 3. Non-3D sale (uses global fetch / Node 18+)
```js
const { hashedPassword, provisioning } = require("./garantiHash");

function buildSaleXml(c, o) {
  const amount = kurus(o.amount);
  const hp = hashedPassword(c.password, c.terminalId);
  const hd = provisioning(o.orderId, c.terminalId, o.cardNumber, amount, c.currency, hp, c.version);
  return `<?xml version="1.0" encoding="iso-8859-9"?>` +
    `<GVPSRequest><Mode>${c.mode}</Mode><Version>${c.version}</Version>` +
    `<Terminal><ProvUserID>${c.provUser}</ProvUserID><HashData>${hd}</HashData>` +
    `<UserID>${c.userId}</UserID><ID>${c.terminalId}</ID><MerchantID>${c.merchantId}</MerchantID></Terminal>` +
    `<Customer><IPAddress>${xmlEsc(o.ip)}</IPAddress><EmailAddress>${xmlEsc(o.email)}</EmailAddress></Customer>` +
    `<Card><Number>${o.cardNumber}</Number><ExpireDate>${o.expire}</ExpireDate><CVV2>${o.cvv}</CVV2></Card>` +
    `<Order><OrderID>${xmlEsc(o.orderId)}</OrderID><GroupID/></Order>` +
    `<Transaction><Type>sales</Type><InstallmentCnt>${o.installment||""}</InstallmentCnt>` +
    `<Amount>${amount}</Amount><CurrencyCode>${c.currency}</CurrencyCode>` +
    `<CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction></GVPSRequest>`;
}

async function sale(c, o) {
  const xml = buildSaleXml(c, o);
  const res = await fetch(c.vpservlet(), {
    method: "POST",
    headers: { "Content-Type": "application/xml; charset=ISO-8859-9" },
    body: xml,            // legacy compat: body: "data=" + encodeURIComponent(xml) with form content-type
  });
  return parseResponse(await res.text());
}

// minimal XML field extractor (or use fast-xml-parser with entity processing disabled)
function pick(xml, tag) { const m = xml.match(new RegExp(`<${tag}>([\\s\\S]*?)</${tag}>`)); return m ? m[1] : ""; }
function parseResponse(body) {
  const txn = (body.match(/<Transaction>[\s\S]*<\/Transaction>/) || [""])[0];
  const code = pick(txn, "Code");
  return { success: code === "00", code, message: pick(txn, "Message"),
           retref: pick(txn, "RetrefNum"), authcode: pick(txn, "AuthCode"), raw: body };
}
```

## 4. 3D form + callback verify (Express)
```js
const { threeDForm, hashedPassword, sha512u, sha1u } = require("./garantiHash");

function build3DForm(c, o, callbackUrl, level = "3D_PAY") {
  const amount = kurus(o.amount);
  const hp = hashedPassword(c.password, c.terminalId);
  const sec = threeDForm(c.terminalId, o.orderId, amount, c.currency, callbackUrl, callbackUrl,
                         "sales", o.installment || "", c.storeKey, hp, c.version);
  const fields = {
    mode: c.mode, apiversion: c.version, secure3dsecuritylevel: level,
    terminalprovuserid: c.provUser, terminaluserid: c.userId,
    terminalmerchantid: c.merchantId, terminalid: c.terminalId,
    orderid: o.orderId, txntype: "sales", txnamount: amount, txncurrencycode: c.currency,
    txninstallmentcount: o.installment || "", successurl: callbackUrl, errorurl: callbackUrl,
    customeremailaddress: o.email, customeripaddress: o.ip, lang: "tr", secure3dhash: sec,
  };
  const inputs = Object.entries(fields)
    .map(([k, v]) => `<input type="hidden" name="${xmlEsc(k)}" value="${xmlEsc(v)}">`).join("");
  return `<!doctype html><html><body onload="document.forms[0].submit()">` +
    `<form method="post" action="${xmlEsc(c.gt3d())}">${inputs}` +
    `<noscript><input type="submit" value="Continue"></noscript></form></body></html>`;
}

function verifyCallbackHash(post, storeKey, version = "512") {
  if (!post.hashparams) return false;
  const digest = post.hashparams.split(":").map(n => post[n] ?? "").join("") + storeKey;
  const expected = version === "512" ? sha512u(digest) : sha1u(digest);
  return expected === (post.hash || "");
}
```
After verify + `mdstatus==="1"`, build provisioning XML with empty `<Card>` + `<Secure3D>` and POST it (same shape as Python §6).

## 5. Paythor signer (Architecture B)
```js
const { paythorAuth } = require("./garantiHash");
async function paythorCall(base, pub, secret, method, path, params) {
  const ts = (Date.now() / 1000).toFixed(6);
  const nonce = String(Math.floor(Math.random() * 9000000) + 1000000);
  const hash = paythorAuth(pub, secret, ts, nonce);
  const res = await fetch(base + path, {
    method,
    headers: { "Content-Type": "application/json",
      "Authorization": `ApiKeys ${pub}:${hash}`, "X-Timestamp": ts, "X-Nonce": nonce },
    body: method === "POST" ? JSON.stringify(params) : undefined,
  });
  return res.json();
}
// create:   paythorCall("https://api.paythor.com", pub, sk, "POST", "/payment/create", body)
// validate: paythorCall("https://api.paythor.com", pub, sk, "GET", `/process/getbytoken/${token}`)
```
