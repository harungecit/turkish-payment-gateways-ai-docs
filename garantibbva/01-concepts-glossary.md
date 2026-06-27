# 01 — Concepts & Glossary

Every term, ID, and acronym an agent needs. Turkish originals are given because the bank's field semantics are Turkish.

## Identity & credentials

| Term | TR | Meaning |
|---|---|---|
| **MerchantID** | Üye İşyeri No | 9-digit merchant id issued by GarantiBBVA. Goes in `<MerchantID>`. Test: `7000679`. |
| **TerminalID** | Terminal No | Terminal id (often 8 digits; zero-padded to 9 as `"0"+id` in some places). Goes in `<ID>`. Test: `30691297`/`30691298`. |
| **UserID** | Kullanıcı / Agent ID | Terminal user id. Often equal to MerchantID or `PROVAUT`. Goes in `<UserID>`. |
| **ProvUserID** | Provizyon Kullanıcı Kodu | The provision user. **`PROVAUT`** = auth/sales user; **`PROVRFN`** = void/refund user; **`PROVOOS`** = 3D/OOS/GarantiPay user. Goes in `<ProvUserID>`. |
| **Provision Password** | Provizyon Şifresi | Secret password of the provision user. Used in `HashedPassword`. Test: `123qweASD/`. |
| **StoreKey** | 3D Secure Anahtarı / İşyeri 3D Şifresi | Secret key for **3D** hashing/verification. Test: `12345678`. |
| **PublicKey / SecretKey** | — | **Architecture B only** (Paythor). API key pair issued via the panel. |

## Protocol & transaction

| Term | Meaning |
|---|---|
| **GVPS** | Garanti Virtual POS System — the bank's VPOS platform. |
| **GVPSRequest / GVPSResponse** | The XML request/response envelope (Architecture A). |
| **VPServlet** | The server-to-server provisioning endpoint (`/VPServlet`). Receives the GVPSRequest XML. |
| **gt3dengine** | The 3D Secure engine endpoint (`/servlet/gt3dengine`). Receives the browser HTML form. |
| **Provision / Provizyon** | The authorization+capture request (the actual money move) to `VPServlet`. |
| **3D Secure** | Cardholder authentication (issuer ACS, OTP). Produces `mdStatus`, `cavv`, `eci`, `xid`, `md`. |
| **Version** | API version in `<Version>`. **`512`** = current (SHA-512 hashing). `v0.01` = legacy (SHA-1), seen in older reference code. |
| **Mode** | `TEST` or `PROD`. |
| **HashedPassword** | `UPPER(SHA1(ProvisionPassword + "0" + TerminalID))`. Intermediate value used inside every hash. (Reference code calls it `SecurityData`.) |
| **HashData** | The request signature placed in `<HashData>` (provisioning) or `secure3dhash` (3D form). |
| **secure3dhash** | The HashData field name when posting the browser form to `gt3dengine`. |

## 3D authentication result fields (callback)

| Field | Meaning |
|---|---|
| **mdStatus** | 3D auth outcome. `1` = full auth (best). `2,3,4` = half/attempted auth. `0,5,6,7,8,9` = failed/cannot authenticate. See [`05-error-codes-and-status.md`](./05-error-codes-and-status.md). |
| **cavv** | Cardholder Authentication Verification Value → goes to provision `<AuthenticationCode>`. |
| **eci** | E-Commerce Indicator → goes to provision `<SecurityLevel>`. |
| **xid** | 3D transaction id → goes to provision `<TxnID>`. |
| **md** | Masked-card / merchant data token → goes to provision `<Md>`. |
| **hash / hashparams / hashparamsval** | Response signature + the ordered param list used to compute it. Verify before trusting the callback. |

## Transaction types (`<Transaction><Type>`)

| Type | TR | Meaning |
|---|---|---|
| `sales` | Satış | Auth + capture (single shot). |
| `preauth` | Ön Otorizasyon | Authorize only (block funds ~7–9 days). |
| `postauth` | Ön Otorizasyon Kapama | Capture a previous preauth. |
| `void` | İptal | Cancel a same-day transaction (needs `OriginalRetrefNum`). |
| `refund` | İade | Refund (later days), via `PROVRFN`. |
| `orderinq` | Sipariş Sorgulama | Query a transaction by OrderID. |

See [`03-architecture-A-direct-gvps/08-transaction-types.md`](./03-architecture-A-direct-gvps/08-transaction-types.md).

## Amounts, currency, installments

| Term | Meaning |
|---|---|
| **Amount (kuruş)** | Minor-unit integer, format `LLLLKK` (last 2 digits = cents). `1.00 TL → 100`, `11.22 → 1122`, `0.01 → 1`. Architecture A. |
| **CurrencyCode** | ISO-4217 **numeric**: TRY=949, USD=840, EUR=978, GBP=826, JPY=392, RUB=643. |
| **InstallmentCnt / txninstallmentcount** | Number of installments. Empty or `0`/`1` = single payment (peşin). `2..12` = installments. |
| **CardholderPresentCode** | `0` = e-commerce, non-3D. `13` = 3D-model provisioning. |
| **MotoInd** | Mail-Order/Telephone-Order indicator. `N` = e-commerce (normal). |

## Architecture B (Paythor) terms

| Term | Meaning |
|---|---|
| **Paythor** | PSP/orchestration platform (`api.paythor.com`, hosted UI `pay.paythor.com`) that settles via GarantiBBVA. |
| **payment_link** | Hosted payment page URL returned by `/payment/create`; shown in an iframe. |
| **process_token / processID / p_id** | The token identifying a payment process; used to validate via `/process/getbytoken/<token>`. |
| **ApiKeys auth** | `Authorization: ApiKeys <publicKey>:<sha256(pub+secret+timestamp+nonce)>` + `X-Timestamp` + `X-Nonce` headers. |
| **xfvv** | The module's CSRF nonce protecting the internal AJAX endpoint. |
| **Adapter** | The thin platform-specific layer (config store, cart/order reader, AJAX route) around the portable Paythor core. |
