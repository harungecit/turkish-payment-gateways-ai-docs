# Architecture A — Direct GVPS — Overview

This is the **canonical, bank-direct GarantiBBVA Virtual POS protocol**. Your application speaks the **GVPS XML** protocol directly to GarantiBBVA servers. No third party. This is what most "integrate GarantiBBVA Sanal POS" requests mean.

> **Authoritative source:** the official catalog at <https://dev.garantibbva.com.tr/api-katalog> (45 documented APIs). The reference projects `garantipos-master` and `GarantiSanalPos-master` implement an **older version (`v0.01`, SHA-1)** of this same protocol. The **current** version is **`512` with SHA-512 hashing**. This documentation gives you **both**, clearly labeled, so you can match whatever your merchant terminal is provisioned for.

---

## 1. Two flows

| Flow | When | Card data entered on | 3D auth | Files |
|---|---|---|---|---|
| **Non-3D ("regular"/peşin 3DSiz)** | You collect card data and charge directly | **your** server | none | [`03-non-3d-payment.md`](./03-non-3d-payment.md) |
| **3D Secure (peşin 3Dli)** | Cardholder authenticates at the bank/issuer | **bank** 3D page (recommended) | yes | [`04-3d-secure-payment.md`](./04-3d-secure-payment.md), [`05-3d-callback.md`](./05-3d-callback.md) |

> **PCI note:** If your server touches the PAN/CVV (non-3D, or 3D where you collect the card), you are in PCI-DSS scope. Prefer the **3D model where the bank hosts card entry** (security level `3D_PAY`/`3D_FULL`) to minimize scope. If you don't want any PCI scope at all, use **Architecture B**.

---

## 2. The request envelope (always the same shape)

Every Architecture-A call — sale, preauth, void, refund, query — is a `GVPSRequest` XML posted to `VPServlet`:

```xml
<?xml version="1.0" encoding="iso-8859-9"?>
<GVPSRequest>
  <Mode>TEST</Mode>
  <Version>512</Version>
  <Terminal>
    <ProvUserID>PROVAUT</ProvUserID>     <!-- PROVRFN for void/refund, PROVOOS for 3D -->
    <HashData>...UPPERCASE SHA512...</HashData>
    <UserID>PROVAUT</UserID>
    <ID>30691297</ID>                    <!-- TerminalID -->
    <MerchantID>7000679</MerchantID>
  </Terminal>
  <Customer>
    <IPAddress>1.2.3.4</IPAddress>
    <EmailAddress>buyer@example.com</EmailAddress>
  </Customer>
  <Card>
    <Number>...</Number>                 <!-- EMPTY in 3D provisioning & in void/refund/query -->
    <ExpireDate>MMYY</ExpireDate>
    <CVV2>...</CVV2>
  </Card>
  <Order>
    <OrderID>unique-id</OrderID>
    <GroupID/>
  </Order>
  <Transaction>
    <Type>sales</Type>                   <!-- sales|preauth|postauth|void|refund|orderinq -->
    <Amount>100</Amount>                 <!-- kuruş -->
    <CurrencyCode>949</CurrencyCode>
    <CardholderPresentCode>0</CardholderPresentCode>  <!-- 13 in 3D model -->
    <MotoInd>N</MotoInd>
    <!-- For 3D provisioning, add <Secure3D> here -->
  </Transaction>
</GVPSRequest>
```

Field-by-field reference: [`06-request-xml-reference.md`](./06-request-xml-reference.md).

---

## 3. The non-negotiables

1. **Encoding `ISO-8859-9`** (Turkish Latin-5). Hash bytes must be computed over ISO-8859-9-encoded strings, and the XML declares this encoding.
2. **Amounts in kuruş** integer (`amount × 100`).
3. **`HashData` is UPPERCASE** and byte-exact (see [`02-hashing.md`](./02-hashing.md)).
4. **OrderID unique** per attempt, ≤ 36 chars.
5. **Currency numeric** ISO-4217.

---

## 4. Transport details

| Property | Current portal (v512) | Reference code (legacy v0.01) |
|---|---|---|
| Method | `POST` | `POST` |
| URL | `…/VPServlet` | `…/VPServlet` |
| Body | XML document, `Content-Type: application/xml` | form field `data=<url-encoded xml>`, `application/x-www-form-urlencoded` |
| Encoding | `ISO-8859-9` | `ISO-8859-9` (xml decl), `UTF-8` in some legacy snippets |

> **Compatibility tip:** Historically GarantiBBVA's VPServlet has accepted the XML posted as a form field named `data`. The current portal documents a raw `application/xml` body. If one returns a transport/parse error, try the other. The 3D engine (`gt3dengine`) **always** takes an `application/x-www-form-urlencoded` HTML form post from the browser.

---

## 5. Endpoints

See [`01-endpoints.md`](./01-endpoints.md). Quick reference:

| | TEST | PROD |
|---|---|---|
| VPServlet | `https://sanalposprovtest.garantibbva.com.tr/VPServlet` | `https://sanalposprov.garanti.com.tr/VPServlet` |
| gt3dengine | `https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine` | `https://sanalposprov.garanti.com.tr/servlet/gt3dengine` |

---

## 6. Full transaction surface (from the official catalog)

Beyond simple sale, the same envelope supports: **installment sale**, **preauth/postauth**, **void/refund (full & partial)**, **order/date-range/bonus query**, **recurring (fixed & variable amount)**, **bonus/point (puanlı) sales**, **multi-currency & DCC**, **co-branded (ortak kart) & deferred (vadeli) sales**, and **extra-field transmission** (address, custom fields, product info). All are variations of `<Transaction><Type>` plus extra elements — see [`08-transaction-types.md`](./08-transaction-types.md) and the catalog for the long tail.
