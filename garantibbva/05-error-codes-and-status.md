# 05 — Error codes, mdStatus & status handling

## 1. Architecture A — GVPS response code
The single success signal is:
```
Transaction.Response.Code == "00"   (Message == "Approved")
```
- Any other `Code` = declined/error. Read `ErrorMsg`, `SysErrMsg`, `ReasonCode` for detail and show a user-safe message.
- `Response.Source` indicates origin (`HOST` = bank host, `GVPS` = gateway, `Q` = queue/validation).
- Bank decline reason codes (ReasonCode) follow standard card-network semantics (e.g. insufficient funds, do-not-honor, expired card). Treat any non-`00` as failure; map common ones to friendly text but **never** expose raw bank/system messages to the buyer.

## 2. Architecture A — mdStatus (3D authentication result)
From `garantipos-master` + bank docs:

| mdStatus | Meaning | Liability / action |
|---|---|---|
| `0` | Authentication failed; 3-D Secure signature invalid | **Fail.** |
| `1` | **Full authentication** | Best. Proceed. Liability shift to issuer. |
| `2` | Cardholder or bank not enrolled | Proceed only per risk policy. |
| `3` | Card's bank not enrolled | Proceed only per risk policy. |
| `4` | Attempted authentication (cardholder chose to enroll later) | Proceed only per risk policy. |
| `5` | Authentication could not be performed | **Fail.** |
| `6` | 3-D Secure error | **Fail.** |
| `7` | System error | **Fail.** |
| `8` | Unknown card number | **Fail.** |
| `9` | (reserved / not authenticated) | **Fail.** |

- **Strict policy (max security):** accept only `mdStatus == 1`.
- **Lenient policy (reference default):** accept `{1,2,3,4}`. Only use if your acquiring agreement makes the liability acceptable.
- After a passing mdStatus, the **provision response `Code == "00"`** is still required for the money to move.

> **Reference bug to avoid:** `garantipos-master` does `isset($map[$status]) ? $status : 7` and then re-indexes `$map[$status]` — a logic slip. Implement a clean lookup: `meaning = MAP.get(mdStatus, MAP[7])`.

## 3. Architecture B — Paythor status fields
A payment is paid only when **all** of these are `completed`:
```
res.status                 == "success"
data.transaction.status    == "completed"
data.process.process_status == "completed"
data.result.status         == "completed"   # (WooCommerce checks all; OpenCart checks transaction + process)
```
Failure → use `data.result.message` or `data.process.result_message` for the reason; set order `failed`.

ApiClient-level errors:
| Condition | Reference behavior |
|---|---|
| Transport/cURL error | returns `"Error:" + message` |
| Non-JSON body | `ApiResponse.validate()` false → `getError()` = "Invalid JSON response" |
| HTTP status | captured in `ApiResponse.statusCode` (default 404 if absent) |

## 4. Recommended error taxonomy for your implementation
Map everything into a small, stable set so callers can branch cleanly:
```
enum PaymentOutcome { APPROVED, DECLINED, AUTH_FAILED_3D, VALIDATION_ERROR, TRANSPORT_ERROR, HASH_MISMATCH, DUPLICATE_ORDER }
```
- `APPROVED` → `Code=="00"` / all-completed.
- `DECLINED` → non-`00` host decline / process not completed.
- `AUTH_FAILED_3D` → mdStatus not in accepted set.
- `HASH_MISMATCH` → response/callback hash verification failed (treat as fraud attempt).
- `DUPLICATE_ORDER` → bank reports order id already used.
- `TRANSPORT_ERROR` → network/TLS/timeout → safe to retry with a **new** order id only if you're sure the first didn't authorize (else query first via `orderinq`).

## 5. Logging
- Log: orderId, masked PAN (`482489****3019`), response code, RetrefNum, mdStatus, timing.
- **Never** log: full PAN, CVV, StoreKey, SecretKey, provision password, full hash inputs.
