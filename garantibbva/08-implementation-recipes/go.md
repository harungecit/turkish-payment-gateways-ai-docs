# Recipe — Go (Architecture A + Paythor signer)

Standard library only (`crypto/sha1`, `crypto/sha512`, `crypto/sha256`, `net/http`). For ISO-8859-9 names/URLs use `golang.org/x/text/encoding/charmap` (ISO8859_9); ASCII inputs pass vectors without it.

## 1. Hashing (`garantihash.go`)
```go
package garanti

import (
	"crypto/sha1"
	"crypto/sha256"
	"crypto/sha512"
	"encoding/hex"
	"strings"
)

// For Turkish chars: encode via charmap.ISO8859_9.NewEncoder() first. ASCII == identical bytes.
func sha1u(s string) string   { h := sha1.Sum([]byte(s));   return strings.ToUpper(hex.EncodeToString(h[:])) }
func sha512u(s string) string { h := sha512.Sum512([]byte(s)); return strings.ToUpper(hex.EncodeToString(h[:])) }
func sha256l(s string) string { h := sha256.Sum256([]byte(s)); return hex.EncodeToString(h[:]) }

func HashedPassword(provPassword, terminalID string) string {
	return sha1u(provPassword + "0" + terminalID)
}

func Provisioning(orderID, terminalID, cardNumber, amount, currency, hp, version string) string {
	if version == "512" {
		return sha512u(orderID + terminalID + cardNumber + amount + currency + hp)
	}
	return sha1u(orderID + terminalID + amount + hp) // legacy v0.01
}

func ThreeDForm(terminalID, orderID, amount, currency, successURL, errorURL, txnType, installment, storeKey, hp, version string) string {
	if version == "512" {
		return sha512u(terminalID + orderID + amount + currency + successURL + errorURL + txnType + installment + storeKey + hp)
	}
	return sha1u(terminalID + orderID + amount + successURL + errorURL + txnType + installment + storeKey + hp)
}

func PaythorAuth(pub, secret, ts, nonce string) string { return sha256l(pub + secret + ts + nonce) }
```
Self-test (e.g. in `garantihash_test.go`):
```go
hp := HashedPassword("123qweASD/", "30691297")                 // BAF0BF326B0261A4288A7273F18674FF35E9826F
Provisioning("ORDER-20260627-0001","30691297","4824894728063019","100","949",hp,"512") // FDA761DA5644CCBF...
ThreeDForm("30691297","ORDER-20260627-0001","100","949","https://example.com/ok","https://example.com/fail","sales","","12345678",hp,"512") // E22B15B9B9206...
PaythorAuth("pk_test_abc123","sk_test_xyz789","1719500000.123456","4821569") // 19da7da9e4403dd0...
```

## 2. Config (3 sources)
```go
package garanti

import (
	"math"
	"os"
	"strconv"
)

type Config struct {
	MerchantID, TerminalID, UserID, ProvUser, Password, StoreKey, Mode, Currency, Version string
}

func NewConfig(overrides, file map[string]string) *Config {
	pick := func(k, env, d string) string {
		if v, ok := overrides[k]; ok && v != "" { return v }
		if v, ok := file[k]; ok && v != "" { return v }
		if v := os.Getenv(env); v != "" { return v }
		return d
	}
	return &Config{
		MerchantID: pick("merchantId", "GARANTI_MERCHANT_ID", ""),
		TerminalID: pick("terminalId", "GARANTI_TERMINAL_ID", ""),
		UserID:     pick("userId", "GARANTI_USER_ID", "PROVAUT"),
		ProvUser:   pick("provUser", "GARANTI_PROV_USER", "PROVAUT"),
		Password:   pick("password", "GARANTI_PROV_PASSWORD", ""),
		StoreKey:   pick("storeKey", "GARANTI_STORE_KEY", ""),
		Mode:       pick("mode", "GARANTI_MODE", "TEST"),
		Currency:   pick("currency", "GARANTI_CURRENCY", "949"),
		Version:    pick("version", "GARANTI_VERSION", "512"),
	}
}

func (c *Config) IsTest() bool { return c.Mode == "TEST" }
func (c *Config) VPServlet() string {
	if c.IsTest() { return "https://sanalposprovtest.garantibbva.com.tr/VPServlet" }
	return "https://sanalposprov.garanti.com.tr/VPServlet"
}
func (c *Config) Gt3d() string {
	if c.IsTest() { return "https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine" }
	return "https://sanalposprov.garanti.com.tr/servlet/gt3dengine"
}
func Kurus(major float64) string { return strconv.FormatInt(int64(math.Round(major*100)), 10) }
```

## 3. Non-3D sale
```go
package garanti

import (
	"encoding/xml"
	"io"
	"net/http"
	"strings"
	"time"
)

type Order struct{ OrderID, CardNumber, Expire, Cvv, Email, IP, Installment string; Amount float64 }

func xmlEsc(s string) string {
	var b strings.Builder
	xml.EscapeText(&b, []byte(s))
	return b.String()
}

func BuildSaleXML(c *Config, o Order) string {
	amount := Kurus(o.Amount)
	hp := HashedPassword(c.Password, c.TerminalID)
	hd := Provisioning(o.OrderID, c.TerminalID, o.CardNumber, amount, c.Currency, hp, c.Version)
	return `<?xml version="1.0" encoding="iso-8859-9"?>` +
		`<GVPSRequest><Mode>` + c.Mode + `</Mode><Version>` + c.Version + `</Version>` +
		`<Terminal><ProvUserID>` + c.ProvUser + `</ProvUserID><HashData>` + hd + `</HashData>` +
		`<UserID>` + c.UserID + `</UserID><ID>` + c.TerminalID + `</ID><MerchantID>` + c.MerchantID + `</MerchantID></Terminal>` +
		`<Customer><IPAddress>` + xmlEsc(o.IP) + `</IPAddress><EmailAddress>` + xmlEsc(o.Email) + `</EmailAddress></Customer>` +
		`<Card><Number>` + o.CardNumber + `</Number><ExpireDate>` + o.Expire + `</ExpireDate><CVV2>` + o.Cvv + `</CVV2></Card>` +
		`<Order><OrderID>` + xmlEsc(o.OrderID) + `</OrderID><GroupID/></Order>` +
		`<Transaction><Type>sales</Type><InstallmentCnt>` + o.Installment + `</InstallmentCnt>` +
		`<Amount>` + amount + `</Amount><CurrencyCode>` + c.Currency + `</CurrencyCode>` +
		`<CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction></GVPSRequest>`
}

type gvpsResp struct {
	Transaction struct {
		Response struct {
			Code, Message string
		} `xml:"Response"`
		RetrefNum, AuthCode string
	} `xml:"Transaction"`
}

func Sale(c *Config, o Order) (ok bool, code, retref, body string, err error) {
	x := BuildSaleXML(c, o)
	client := &http.Client{Timeout: 30 * time.Second}
	req, _ := http.NewRequest("POST", c.VPServlet(), strings.NewReader(x)) // encode ISO-8859-9 for TR chars
	req.Header.Set("Content-Type", "application/xml; charset=ISO-8859-9")
	resp, err := client.Do(req)
	if err != nil { return false, "", "", "", err }
	defer resp.Body.Close()
	raw, _ := io.ReadAll(resp.Body)
	var r gvpsResp
	dec := xml.NewDecoder(strings.NewReader(string(raw)))
	dec.Strict = false // bank XML; entity expansion off by default in encoding/xml
	_ = dec.Decode(&r)
	return r.Transaction.Response.Code == "00", r.Transaction.Response.Code, r.Transaction.RetrefNum, string(raw), nil
}
```

## 4. 3D form + callback verify
```go
func Build3DForm(c *Config, o Order, callbackURL, level string) string {
	amount := Kurus(o.Amount)
	hp := HashedPassword(c.Password, c.TerminalID)
	sec := ThreeDForm(c.TerminalID, o.OrderID, amount, c.Currency, callbackURL, callbackURL,
		"sales", o.Installment, c.StoreKey, hp, c.Version)
	fields := [][2]string{
		{"mode", c.Mode}, {"apiversion", c.Version}, {"secure3dsecuritylevel", level},
		{"terminalprovuserid", c.ProvUser}, {"terminaluserid", c.UserID},
		{"terminalmerchantid", c.MerchantID}, {"terminalid", c.TerminalID},
		{"orderid", o.OrderID}, {"txntype", "sales"}, {"txnamount", amount}, {"txncurrencycode", c.Currency},
		{"txninstallmentcount", o.Installment}, {"successurl", callbackURL}, {"errorurl", callbackURL},
		{"customeremailaddress", o.Email}, {"customeripaddress", o.IP}, {"lang", "tr"}, {"secure3dhash", sec},
	}
	var inputs strings.Builder
	for _, f := range fields {
		inputs.WriteString(`<input type="hidden" name="` + xmlEsc(f[0]) + `" value="` + xmlEsc(f[1]) + `">`)
	}
	return `<!doctype html><html><body onload="document.forms[0].submit()">` +
		`<form method="post" action="` + xmlEsc(c.Gt3d()) + `">` + inputs.String() +
		`<noscript><input type="submit" value="Continue"></noscript></form></body></html>`
}

func VerifyCallbackHash(post map[string]string, storeKey, version string) bool {
	hp := post["hashparams"]
	if hp == "" { return false }
	var b strings.Builder
	for _, name := range strings.Split(hp, ":") { b.WriteString(post[name]) }
	b.WriteString(storeKey)
	expected := sha1u(b.String())
	if version == "512" { expected = sha512u(b.String()) }
	return expected == post["hash"]
}
```
After verify + `mdstatus=="1"`, POST a provisioning `GVPSRequest` with empty `<Card>` + `<Secure3D>` block, `CardholderPresentCode=13`.

## 5. Paythor signer (Architecture B)
```go
package garanti

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"math/rand"
	"net/http"
	"time"
)

func PaythorCall(base, pub, secret, method, path string, body any) (map[string]any, error) {
	ts := fmt.Sprintf("%.6f", float64(time.Now().UnixNano())/1e9)
	nonce := fmt.Sprintf("%d", rand.Intn(9000000)+1000000)
	hash := PaythorAuth(pub, secret, ts, nonce)

	var rdr io.Reader
	if method == "POST" {
		buf, _ := json.Marshal(body)
		rdr = bytes.NewReader(buf)
	}
	req, _ := http.NewRequest(method, base+path, rdr)
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "ApiKeys "+pub+":"+hash)
	req.Header.Set("X-Timestamp", ts)
	req.Header.Set("X-Nonce", nonce)

	resp, err := (&http.Client{Timeout: 30 * time.Second}).Do(req)
	if err != nil { return nil, err }
	defer resp.Body.Close()
	raw, _ := io.ReadAll(resp.Body)
	var out map[string]any
	_ = json.Unmarshal(raw, &out)
	return out, nil
}
// create:   PaythorCall("https://api.paythor.com", pub, sk, "POST", "/payment/create", body)
// validate: PaythorCall("https://api.paythor.com", pub, sk, "GET", "/process/getbytoken/"+token, nil)
```
