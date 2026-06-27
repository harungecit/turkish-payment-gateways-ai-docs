# 07 — Security best practices

Payment code is attack-surface. Follow all of these; several fix real flaws in the reference code.

## 1. Secrets
- Store `ProvisionPassword`, `StoreKey`, `SecretKey` in a secret manager or encrypted-at-rest config — **never** in source, never in client JS.
- **Never log** secrets, full hash inputs, PAN, or CVV.
- Mask PAN in logs/UI: `482489****3019`. **CVV is never stored**, ever (PCI-DSS).
- Rotate keys if exposure is suspected; support key rotation in config.

## 2. TLS
- **Always verify certificates** (TLS 1.2+). The `garantipos-master` reference disables verification — **do not copy** that. Use the system trust store.

## 3. Hash & callback integrity
- Compute hashes **exactly** (order, case, encoding) — verify against golden vectors.
- **Verify every callback** server-side before granting value:
  - Architecture A 3D: recompute the response hash from `hashparams` + values + `StoreKey`; reject on mismatch or empty `hashparams`.
  - Architecture A non-3D: optionally verify the response `HashData`.
  - Architecture B: **always** call `/process/getbytoken/<token>` server-side; never trust the browser `postMessage`/redirect alone.
- Treat a hash mismatch as a **fraud attempt**: fail closed, log, alert.

## 4. Order/replay protection
- **Unique OrderID per attempt**, never reused. Generate server-side (e.g. `ORDER-{id}-{shortRandom}`).
- Bind the callback to a **pending** order you issued; reject callbacks for unknown/closed orders.
- Enforce **amount/currency match** between what you initiated and what the callback claims.
- Use a CSRF nonce on return/internal endpoints (reference uses WP nonce / OpenCart `xfvv` + Referer check). Verify order ownership (user owns the order) before finalizing.
- Idempotency: a second valid callback for an already-paid order must not double-fulfill.

## 5. Input handling & injection
- **Escape all values** interpolated into XML (`& < > " '`) — the reference concatenates raw strings; use a real XML builder or escape. Prevents malformed XML / injection.
- Parse XML with **external entities disabled** (XXE protection).
- Sanitize/validate POST/GET inputs (the reference wraps `sanitize_text_field`); validate types/lengths.
- Resolve the **real client IP** correctly behind proxies (don't blindly trust `REMOTE_ADDR` if you sit behind a load balancer; use a trusted forwarded-for policy).

## 6. PCI-DSS scope
- If your server handles PAN/CVV (non-3D, or 3D where you collect the card) you are **in scope** (SAQ A-EP / D depending on flow).
- To minimize scope: use **Architecture A 3D with `3D_PAY`** (bank hosts card entry) or **Architecture B** (hosted iframe). With those, the PAN never touches your server (SAQ A).
- Never store CVV. Store only masked PAN + tokens/reference numbers.

## 7. Money correctness
- Compute amounts in **integer minor units** to avoid float drift; convert once at the boundary.
- Reconcile cart line items to the charged total (Architecture B sends itemized cart).
- Handle bank-added **commission fees** (`process.amount > order.total`) by reconciling order totals (reference adds a fee line).

## 8. Operational
- Set sane HTTP timeouts (~30s) and handle timeouts by **querying** (`orderinq` / `getbytoken`) before retrying, to avoid double charges.
- Monitor decline rates and hash-mismatch counts.
- Keep an audit trail: orderId, RetrefNum/processID, code, mdStatus, timestamps.
- Separate TEST and PROD config; never let TEST endpoints/keys reach production.

## 9. Anti-patterns recap (from reference code — fix these in your port)
| Anti-pattern | Where | Fix |
|---|---|---|
| TLS verification disabled | `garantipos-master` | enable verification |
| mdStatus lookup logic slip | `garantipos-master` | clean `map.get(status, default)` |
| Unescaped XML string-building | both direct libs | XML builder / escape |
| Mixed return types (string vs object) | several | one Result type |
| Trusting `REMOTE_ADDR` behind proxy | several | trusted forwarded-for policy |
| Hardcoded `XXX` placeholder creds | `garantipos-master` | config layer only |
