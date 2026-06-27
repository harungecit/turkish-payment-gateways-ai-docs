# AGENT-GUIDE — How an AI agent should build a GarantiBBVA integration

This is the operating manual for an AI agent that has been asked to "add GarantiBBVA Sanal POS / Virtual POS to an application" in **any** language. Read it fully before writing code.

---

## 1. Decision tree (pick the architecture)

```
Does the user / existing code mention Paythor, a "panel/dashboard",
"public key + secret key", or a hosted "iframe payment page"?
│
├── YES ─────────────────────────► Architecture B (Paythor PSP)         → /04-architecture-B-paythor-psp
│
└── NO
     │
     Does the user want to talk to the bank directly with
     MerchantID / TerminalID / ProvUserID / StoreKey, XML, and 3D Secure?
     │
     ├── YES (or "directly", "VPOS", "sanal pos", "GVPS", "3D Secure") ─► Architecture A (Direct GVPS) → /03-architecture-A-direct-gvps
     │
     └── UNSURE ─────────────────► Default to Architecture A. Mention B as an option and ask which credentials they hold:
                                     • MerchantID/TerminalID/ProvUserID/StoreKey  → A
                                     • PublicKey/SecretKey (panel)                → B
```

> **Both architectures lead to GarantiBBVA settlement.** Architecture A is the canonical bank-direct Virtual POS protocol (reusable, no third party). Architecture B offloads card handling/PCI to a hosted PSP page.

---

## 2. Golden rules (violating any one of these breaks the integration)

| # | Rule | Why |
|---|---|---|
| 1 | **Amount unit.** Architecture A: integer **kuruş** (`amount × 100`, no decimals). Architecture B: **decimal** major units (e.g. `100.50`). | Bank rejects/charges wrong amount otherwise. |
| 2 | **Hash is byte-exact and UPPERCASE (Arch. A).** Exact field order, no separators, then `SHA1`, then `strtoupper`. | One wrong byte → bank rejects with hash error. |
| 3 | **OrderID unique per attempt.** Never reuse, even on retry — generate a fresh one. | Duplicate OrderID → bank error. |
| 4 | **In 3D model, send card fields EMPTY in the provisioning XML.** The bank trusts the `Secure3D` block, not the card. | Sending card data in provisioning step is rejected/insecure. |
| 5 | **Verify callbacks server-side.** Check `mdStatus` ∈ {1} for full auth (or your accepted set), verify the response hash for GarantiPay, never trust the browser. | Prevents forged "success" callbacks. |
| 6 | **Never log/store PAN, CVV, or the full StoreKey/SecretKey.** CVV must never be persisted. | PCI-DSS, legal. |
| 7 | **Credentials come from config, never hardcoded.** Support admin panel / `.env` / config file behind one interface. | Portability + security. |
| 8 | **Currency code is ISO-4217 numeric (Arch. A):** TRY=949, USD=840, EUR=978, GBP=826, JPY=392. | Bank expects numeric codes. |

---

## 3. Build order (do it in this sequence)

1. **Config layer** → `02-credentials-and-config.md`. One interface, 3 sources.
2. **Hashing** → `03-.../02-hashing.md`. Implement, then run the **golden test vectors** until they match exactly. Do not proceed until they match.
3. **Transport** → HTTP client (POST `application/x-www-form-urlencoded` with a single `data=<xml>` field for Arch. A; JSON for Arch. B).
4. **Request builder** → XML (A) or JSON models (B).
5. **One happy-path flow** → non-3D sale (A) or create-payment + redirect (B).
6. **3D Secure flow** (A) → redirect form + callback handler + provisioning.
7. **Response parsing & order state machine** → `07-response-reference.md`, `05-error-codes-and-status.md`.
8. **Auxiliary transactions** → void/refund/preauth/postauth → `08-transaction-types.md`.
9. **Hardening + tests** → `06-`, `07-`.

---

## 4. What "implement in any language" means concretely

The protocol has **no language dependency**. Each language only needs:

- A **SHA-1** and **SHA-256** function (standard library everywhere).
- An **HTTP client** that can POST form-encoded and JSON bodies and set headers.
- **XML build/parse** (Arch. A) or **JSON** (Arch. B).
- A way to **emit an HTML auto-submit form** (Arch. A 3D) or **render an iframe** (Arch. B).
- A **key/value config store** (Arch. specifics in `02-`).

The reference implementations are PHP, but `08-implementation-recipes/` gives idiomatic equivalents for **Node.js, Python, C#/.NET, and Go**. Port the algorithm, not the PHP.

---

## 5. Anti-patterns observed in the reference code (do better)

The reference implementations are production code but contain habits an agent should **not** copy:

- **Disabling TLS verification** (`CURLOPT_SSL_VERIFYPEER=0`) in `garantipos-master`. **Always verify TLS.** (`GarantiSanalPos-master` correctly uses `'verify' => true`.)
- **`mdStatus` lookup bug** in `garantipos-master` (`isset($map[$status]) ? $status : 7` then indexes the map by `$status` again) — implement the status mapping cleanly (see `05-error-codes-and-status.md`).
- **Building XML by string concatenation** without escaping — use a real XML builder / escape all interpolated values to prevent injection and malformed XML.
- **Returning mixed types** (string error vs. object) from one method — use a consistent result type.
- **Trusting `$_SERVER['REMOTE_ADDR']` blindly** behind proxies — resolve the real client IP correctly.

Each anti-pattern is flagged again at the relevant spot. Treat the reference code as a **protocol witness**, not a style guide.

---

## 6. Output expectations

When you deliver an implementation, include:

- A config/credentials module (3 sources).
- A hashing module with the golden vectors wired as a unit test.
- The payment client (request build, send, response parse).
- 3D callback endpoint (Arch. A) or result/return endpoint (Arch. B).
- An order state machine: `pending → (3D) → authorized/captured → completed | failed | voided | refunded`.
- A short README mapping your config keys to bank credentials.
- Tests using the test environment + test cards from `06-`.
