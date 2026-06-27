# _shared — Cross-cutting patterns

Concepts and rules that recur across **most** Turkish payment gateways. A gateway-specific doc should **link here** instead of repeating these, and only document what's unique to that gateway.

> Today the canonical, fully worked versions of these live in [`../garantibbva/`](../garantibbva/README.md). As more gateways are added, promote the truly generic parts up into this folder and have each gateway reference them.

---

## 1. 3D Secure (universal model)
Almost every Turkish bank VPOS supports 3D Secure (cardholder authentication at the issuer's ACS). The shape is always:
1. **Initiation:** server signs the transaction and the browser is redirected (HTML auto-submit form) to the bank's 3D page.
2. **Authentication:** issuer collects OTP/biometrics → returns `mdStatus` + auth proof (`cavv`/`eci`/`xid`/`md` in NestPay-family banks).
3. **Provisioning:** server verifies the callback (hash + status), then captures.

Decision rule: accept `mdStatus == 1` (full auth) strictly; `{1,2,3,4}` leniently per your acquiring agreement. Worked example: [`../garantibbva/03-architecture-A-direct-gvps/05-3d-callback.md`](../garantibbva/03-architecture-A-direct-gvps/05-3d-callback.md).

## 2. Hashing hygiene
- Compute hashes **byte-exact**: fixed field order, correct case, correct encoding (Turkish banks often use **ISO-8859-9**).
- Ship **golden test vectors** with every algorithm; verify a port against them before anything else.
- Verify **response/callback** hashes server-side; treat a mismatch as a fraud attempt (fail closed).

## 3. PCI-DSS scope
- If your server touches PAN/CVV → you're in scope. Prefer **bank-hosted 3D card entry** or a **hosted/iframe PSP page** to minimize scope (SAQ A).
- **Never** store CVV. Mask PAN (`482489****3019`). Never log secrets.

## 4. Money correctness
- Most bank VPOS use **minor-unit integer amounts** (kuruş, ×100); PSPs often use **decimal major units**. Confirm per gateway.
- Compute amounts in integer cents to avoid float drift.
- Currency: bank VPOS usually want **ISO-4217 numeric** (TRY=949); PSPs often want **alpha** (`TRY`).

## 5. Idempotency & replay protection
- Unique **OrderID per attempt**, never reused.
- Bind callbacks to a pending order you issued; enforce amount/currency match.
- On timeout, **query** the transaction before retrying (avoid double charges).
- Protect internal/return endpoints with CSRF tokens and verify order ownership.

## 6. Credentials & config
- Support **admin panel / `.env` / config file** behind one interface; secrets never hardcoded or sent to the browser.
- Separate TEST and PROD config; never let test endpoints/keys reach production.

## 7. Common Turkish acquiring stacks (orientation)
- **GVPS** — GarantiBBVA's own protocol (documented here).
- **NestPay / EST** — Asseco/Payten stack used by İşbank, Akbank, Ziraat, Halkbank, Finansbank/QNB, etc. (very similar 3D model; different field names).
- **PSP/orchestrators** — İyzico, PayTR, Param, Paythor, etc. (hosted/JSON APIs, low PCI scope).

When documenting a NestPay-family bank, much of the 3D flow mirrors GarantiBBVA's Architecture A — reuse the structure, change the field names/endpoints/hash formula.
