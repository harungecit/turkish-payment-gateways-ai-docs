# Architecture A — 3D Secure callback + provisioning (LEG 2)

After authentication, GarantiBBVA **POSTs a form** to your `successurl`/`errorurl`. You must: (1) **verify** it, (2) decide based on **mdStatus**, (3) **provision** (capture) via `VPServlet` with the `Secure3D` block and **empty card fields**.

## 1. Callback POST fields (incoming from bank)
| Field | Meaning |
|---|---|
| `mdstatus` | 3D outcome (see §3) |
| `mderrormessage` | text of 3D result |
| `cavv` | → provision `<AuthenticationCode>` |
| `eci` | → provision `<SecurityLevel>` |
| `xid` | → provision `<TxnID>` |
| `md` | → provision `<Md>` |
| `oid` / `orderid` | your OrderID (echoed) |
| `txnamount`, `txncurrencycode`, `txntype`, `txninstallmentcount` | echoed transaction |
| `procreturncode` | provisioning return code (`00` on success when bank auto-provisions) |
| `response` | overall success/failure text |
| `hash`, `hashparams`, `hashparamsval` | response signature + ordered field list |
| `terminalid`, `clientid`, `terminalmerchantid`, `terminaluserid`, `terminalprovuserid` | echoed terminal |

## 2. Verify the callback (do this FIRST, server-side)
```
1. Confirm orderid is one you issued and is still pending.
2. Verify the response hash:
     ordered  = [ post[name] for name in post["hashparams"].split(":") ]
     digest   = concat(ordered) + StoreKey
     expected = UPPER(SHA512(digest))          # v512  (legacy: base64(raw sha1) for GarantiPay)
     reject if post["hashparams"] empty OR expected != post["hash"]
3. Only then read mdstatus.
```
> Never trust `mdstatus`/`response` without the hash check — the callback arrives via the user's browser and can be forged.

## 3. mdStatus decision
| mdStatus | Meaning | Action |
|---|---|---|
| `1` | Full authentication | **Proceed to provision.** |
| `2` | Cardholder/issuer not enrolled | Proceed (liability per your risk policy). |
| `3` | Issuer not enrolled | Proceed (risk policy). |
| `4` | Attempted authentication | Proceed (risk policy). |
| `0` | Auth failed, invalid 3D signature | **Stop. Fail.** |
| `5` | Cannot authenticate | Stop. Fail. |
| `6` | 3D error | Stop. Fail. |
| `7` | System error | Stop. Fail. |
| `8` | Unknown card | Stop. Fail. |
| `9` | … | Stop. Fail. |

> **Strict mode (recommended for max security):** accept **only `mdStatus == 1`**. **Lenient mode:** accept `1,2,3,4` (the reference code's set) — only if your acquiring agreement places liability acceptably. Decide deliberately. With `3D_PAY` the bank usually auto-provisions and you simply read `procreturncode == "00"`.

## 4. Provisioning XML (LEG 2 — for `3D_FULL`/`3D_HALF` where YOU provision)
Send a `GVPSRequest` with:
- **Card fields EMPTY** (`<Number></Number>`, `<ExpireDate></ExpireDate>`, `<CVV2></CVV2>`).
- `<CardholderPresentCode>13</CardholderPresentCode>` (3D model).
- A `<Secure3D>` block carrying the auth proof.

```xml
<?xml version="1.0" encoding="iso-8859-9"?>
<GVPSRequest>
  <Mode>TEST</Mode>
  <Version>512</Version>
  <Terminal>
    <ProvUserID>PROVAUT</ProvUserID>
    <HashData>...</HashData>     <!-- provisioning hash; card number is "" in the concat -->
    <UserID>PROVAUT</UserID>
    <ID>30691297</ID>
    <MerchantID>7000679</MerchantID>
  </Terminal>
  <Customer>
    <IPAddress>{{customeripaddress}}</IPAddress>
    <EmailAddress>{{customeremailaddress}}</EmailAddress>
  </Customer>
  <Card>
    <Number></Number>
    <ExpireDate></ExpireDate>
    <CVV2></CVV2>
  </Card>
  <Order>
    <OrderID>{{oid}}</OrderID>
    <GroupID></GroupID>
  </Order>
  <Transaction>
    <Type>{{txntype}}</Type>
    <InstallmentCnt>{{txninstallmentcount}}</InstallmentCnt>
    <Amount>{{txnamount}}</Amount>
    <CurrencyCode>{{txncurrencycode}}</CurrencyCode>
    <CardholderPresentCode>13</CardholderPresentCode>
    <MotoInd>N</MotoInd>
    <Secure3D>
      <AuthenticationCode>{{cavv}}</AuthenticationCode>
      <SecurityLevel>{{eci}}</SecurityLevel>
      <TxnID>{{xid}}</TxnID>
      <Md>{{md}}</Md>
    </Secure3D>
  </Transaction>
</GVPSRequest>
```
- Success rule: `Transaction.Response.Code == "00"` (same as non-3D).
- For the provisioning HashData in v512, the concat is `OrderID+TerminalID+""+Amount+Currency+HashedPassword` (CardNumber empty).

## 5. Reference `complete3DPayment` (generalized)
```
function complete3DPayment(config, post):
    require(post.md and post.xid and post.eci and post.cavv) else fail("invalid 3D callback")
    verifyResponseHash(post, config.storeKey) else fail("hash mismatch")
    if post.mdstatus not in ACCEPTED_MDSTATUS: return error("3D auth failed", post.mdstatus)
    xml  = build3DProvisionXml(config, post)     # empty card + Secure3D block
    resp = httpPost(config.apiUrl(), formField("data", xml))
    r    = parseXml(resp)
    return PaymentResponse(success = r.Transaction.Response.Code == "00", raw = r, ...)
```

## 6. GarantiPay / OOS variant (legacy)
For `CUSTOM_PAY`/GarantiPay (`PROVOOS`), the callback is verified with **base64(raw SHA-1(concat + StoreKey))** instead of hex SHA-512 (see [`02-hashing.md`](./02-hashing.md) §3c). Used by `garantipos-master`'s `garantipay_callback`.
