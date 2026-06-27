# 06 — Testing, test environment & test cards

## 1. Test environment (Architecture A)
| | URL |
|---|---|
| VPServlet (TEST) | `https://sanalposprovtest.garantibbva.com.tr/VPServlet` |
| gt3dengine (TEST) | `https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine` |
| Set | `<Mode>TEST</Mode>`, `apiversion/Version` per your terminal (`512` recommended) |

### Public TEST credentials (widely documented by the bank)
```
MerchantID        = 7000679
TerminalID        = 30691297   (3D examples also use 30691298)
UserID            = PROVAUT
ProvUserID        = PROVAUT      (PROVRFN for void/refund, PROVOOS for 3D/GarantiPay)
ProvisionPassword = 123qweASD/
StoreKey          = 12345678
```
> These are the bank's published sandbox values used throughout this doc's golden vectors. Your real merchant onboarding gives you private TEST + PROD credentials — keep them in config, never in code.

## 2. Test cards
GarantiBBVA's sandbox accepts standard scheme test cards. The bank provides a current list during onboarding / on the dev portal. Commonly working example shapes:

| Scheme | Example PAN | Expiry | CVV | 3D password |
|---|---|---|---|---|
| Visa (Garanti test) | `4824 8947 2806 3019` | `08/30` (`0830`) | `000` | OTP shown on sim page |
| Mastercard (test) | `5549 6088 0000 0000`* | future | `000` | OTP on sim page |

\* Always use the **exact** card list from the bank's portal; PANs rotate. In the TEST 3D simulator, the OTP/secure-code is displayed on the simulated ACS page.

> **Do not** use real card numbers in TEST. **Do not** use these test cards in PROD.

## 3. Debug mode (reference behavior)
Both direct-GVPS reference libs support a **debug mode** that posts the 3D form to the bank's **postback inspector** instead of the live engine:
- `https://garantibbvapos.com.tr/destek/postback.aspx`
- Capture the rendered form and email it to **`eticaretdestek@garantibbva.com.tr`** for integration support.
- Keep debug mode **off** in production.

## 4. Test environment (Architecture B / Paythor)
- Use TEST `publicKey`/`secretKey` issued by the panel.
- `POST /check/accesstoken` to confirm keys connect.
- The hosted page provides its own test card UX; validate the full round-trip including `GET /process/getbytoken/<token>`.

## 5. Test checklist (run all before go-live)
**Hashing**
- [ ] HashedPassword matches golden vector.
- [ ] Non-3D HashData (v512) matches golden vector.
- [ ] 3D `secure3dhash` (v512, with and without installment) matches golden vectors.
- [ ] (If legacy) v0.01 SHA-1 vectors match.
- [ ] (Arch B) ApiKeys SHA-256 vector matches.

**Flows (Architecture A)**
- [ ] Non-3D sale → `Code=="00"`.
- [ ] 3D sale full flow: form → callback → mdStatus==1 → provision `Code=="00"`.
- [ ] 3D with installment (e.g. 3).
- [ ] Decline path (wrong amount/limit) returns non-`00` and you handle it.
- [ ] Void same-day (`OriginalRetrefNum`).
- [ ] Refund (full + partial).
- [ ] orderinq returns correct status.
- [ ] Callback hash verification rejects a tampered callback.
- [ ] Duplicate OrderID is rejected and surfaced.

**Flows (Architecture B)**
- [ ] `/payment/create` returns `payment_link`.
- [ ] iframe renders; `postMessage` origin check works.
- [ ] success → redirect with `p_id` → `/process/getbytoken` → all `completed` → order paid.
- [ ] error path sets order `failed`.
- [ ] commission-fee reconciliation when `process.amount > order.total`.

**Cross-cutting**
- [ ] TLS verification enabled.
- [ ] Secrets not logged; PAN masked; CVV never stored.
- [ ] Amounts correct (kuruş for A, decimal for B).
- [ ] Idempotent on retry (no double charge).
