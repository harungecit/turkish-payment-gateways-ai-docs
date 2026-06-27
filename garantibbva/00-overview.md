# 00 — Overview: GarantiBBVA Sanal POS domain & lifecycle

## 1. What is GarantiBBVA Sanal POS?

**Sanal POS** ("Virtual POS", VPOS) is GarantiBBVA's card-acquiring service that lets an e-commerce site charge credit/debit cards. GarantiBBVA's virtual POS platform is historically known as **GVPS** (Garanti Virtual POS System) and is technically operated on the **GVPS XML protocol** over HTTPS. The bank also supports/encourages **3D Secure** (cardholder authentication) and works with **PSP/orchestration partners** (e.g. Paythor) that wrap the bank behind a hosted payment page.

This documentation covers **two integration models** seen across four real reference implementations:

| Model | Talks to | Protocol | Card data handled by | Reference projects |
|---|---|---|---|---|
| **A — Direct GVPS** | `*.garantibbva.com.tr` VPOS servlet | GVPS **XML** + SHA-1 hash | **Your app** (or bank 3D page) | `garantipos-master`, `GarantiSanalPos-master` |
| **B — Paythor PSP** | `api.paythor.com` + `pay.paythor.com` | **JSON** REST + SHA-256 auth | **Hosted page** (iframe) | `garanti-payment-gateway-for-woocommerce`, `garantibbva-opencart4-module` |

> Both ultimately settle through GarantiBBVA. **A** is the bank's native protocol; **B** is a PSP layer that uses the bank underneath and gives you a ready hosted UI + installment engine.

---

## 2. Core actors & terms (quick)

- **Merchant** — the shop. Identified by **MerchantID** (üye işyeri no) and **TerminalID** (terminal no).
- **Provision user** — server-to-server API user. Username is usually **`PROVAUT`** (and **`PROVOOS`** for GarantiPay), with a **provision password**.
- **StoreKey (3D Secure key)** — secret used to compute/verify 3D hashes.
- **Cardholder** — the buyer.
- **3D Secure / ACS** — the bank/issuer page that authenticates the cardholder (OTP/biometrics). Returns `mdStatus`, `cavv`, `eci`, `xid`, `md`.
- **Provision (Provizyon)** — the actual authorization+capture request (the money move) sent to `VPServlet`.
- **PSP (Paythor)** — orchestration platform in Architecture B. Auth via **PublicKey/SecretKey**.

Full glossary: [`01-concepts-glossary.md`](./01-concepts-glossary.md).

---

## 3. Architecture A lifecycle (Direct GVPS)

### 3a. Non-3D ("regular") payment — single server→bank call
```
App                          GarantiBBVA VPServlet
 │  build GVPSRequest XML        │
 │  (Card + Order + Transaction) │
 │  hash = UPPER(SHA1(...))      │
 │ ───── POST data=<xml> ──────► │
 │                               │  authorize + capture
 │ ◄──── GVPSResponse XML ────── │
 │  Response.Code == "00" ?      │
 │  → success / failure          │
```

### 3b. 3D Secure payment — two legs (browser auth, then server provision)
```
LEG 1 — Authentication (browser)
App ──HTML auto-submit form──► gt3dengine (bank 3D page) ──► Issuer ACS (OTP)
       fields incl. secure3dhash                                   │
                                                                    ▼
Browser ◄──────────── POST callback (successurl/errorurl) ──── bank
        mdStatus, cavv, eci, xid, md, oid, ...

LEG 2 — Provision (server)
App: verify mdStatus ∈ accepted set
App ── POST data=<GVPSRequest with empty Card + Secure3D block> ──► VPServlet
App ◄── GVPSResponse (Code=="00" → paid) ──────────────────────────
```

Details: [`03-architecture-A-direct-gvps/`](./03-architecture-A-direct-gvps/).

---

## 4. Architecture B lifecycle (Paythor PSP)

```
1. App assembles order (payment + payer + order/cart) as JSON.
2. App → POST https://api.paythor.com/payment/create   (Authorization: ApiKeys pub:hash)
        ← { payment_link, ... }
3. App shows payment_link in an <iframe sandbox> (host: pay.paythor.com).
4. Hosted page captures the card, runs 3D, charges via GarantiBBVA.
5. Hosted page → window.postMessage({ isSuccess, processID } | { error }) to parent.
6. Parent JS → redirects to return_url?...&p_id=<processID>.
7. App → GET https://api.paythor.com/process/getbytoken/<processID>
        ← { data: { transaction, process, result } }  → mark order paid/failed.
```

Details: [`04-architecture-B-paythor-psp/`](./04-architecture-B-paythor-psp/).

### 4a. Key insight: B = portable core + platform adapter
Both Architecture-B reference modules (WooCommerce **and** OpenCart 4) share an **identical portable core** (`ApiClient`, `Payment`, `Common\Models\*`, same endpoints, same SHA-256 auth). Only a thin **platform adapter** differs (how settings are stored, how the cart/order is read, how the AJAX endpoint is wired). When you implement B in a new language/framework, you reproduce the **core** verbatim and write a small **adapter** for your platform. See [`04-architecture-B-paythor-psp/00-overview.md`](./04-architecture-B-paythor-psp/00-overview.md#adapter-contract).

---

## 5. Order state machine (applies to both)

```
            ┌─────────────┐
            │   pending   │  (order created, awaiting payment)
            └─────┬───────┘
                  │ start payment
      ┌───────────┴────────────┐
      │ 3D auth (A) / hosted(B)│
      └───────────┬────────────┘
        success   │   failure / mdStatus≠accepted / postMessage error
      ┌───────────┴───────────┐
      ▼                       ▼
┌───────────┐           ┌──────────┐
│ provision │  Code=="00"│  failed  │
│ / validate│──────────► │          │
└─────┬─────┘   else     └──────────┘
      │ "00"/completed
      ▼
┌───────────┐   void (same day)   ┌──────────┐
│ completed │────────────────────►│  voided  │
│(paid)     │   refund (later)    ├──────────┤
└───────────┘────────────────────►│ refunded │
                                   └──────────┘
preauth → (postauth captures) → completed ; preauth can be voided before capture.
```

---

## 6. Where to go next

- New to the protocol → [`01-concepts-glossary.md`](./01-concepts-glossary.md)
- Setting up keys → [`02-credentials-and-config.md`](./02-credentials-and-config.md)
- Implementing A → [`03-architecture-A-direct-gvps/00-overview.md`](./03-architecture-A-direct-gvps/00-overview.md)
- Implementing B → [`04-architecture-B-paythor-psp/00-overview.md`](./04-architecture-B-paythor-psp/00-overview.md)
