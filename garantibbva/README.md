# GarantiBBVA Sanal POS — AI Agent Integration Documentation

> **Purpose.** This documentation set is written **for AI coding agents**. It distills three real, production-grade PHP/WooCommerce GarantiBBVA integrations into a **language-agnostic specification** so that an agent can implement a complete GarantiBBVA Virtual POS (Sanal POS) integration in **any** language — PHP, JavaScript/Node.js, Python, .NET/C#, Go, Java, Ruby, etc.
>
> **Source of truth.** Every algorithm, field name, endpoint, and flow in this documentation was reverse-engineered from working source code (see [`90-source-mapping.md`](./90-source-mapping.md)). Where two reference implementations differ, the difference is called out explicitly. Nothing here is invented.

---

## 0. How an agent should use this documentation

1. **Read [`AGENT-GUIDE.md`](./AGENT-GUIDE.md) first.** It tells you how to pick an architecture, how to think about credentials, and the non-negotiable rules (hashing, kuruş amounts, idempotent order IDs).
2. **Pick an architecture** (see below). Most "add GarantiBBVA Sanal POS to my app" requests mean **Architecture A (Direct GVPS)**.
3. **Implement the credential layer** from [`02-credentials-and-config.md`](./02-credentials-and-config.md) — admin panel **or** `.env` **or** config file, behind one interface.
4. **Implement hashing exactly** as in [`03-architecture-A-direct-gvps/02-hashing.md`](./03-architecture-A-direct-gvps/02-hashing.md). This is the #1 source of integration failure. Test it against the worked examples before anything else.
5. **Build the flow** (non-3D, or 3D Secure) from the architecture folder.
6. **Verify** against [`06-testing-and-test-cards.md`](./06-testing-and-test-cards.md).
7. **Harden** with [`07-security-best-practices.md`](./07-security-best-practices.md).

---

## 1. The two architectures (read this before coding)

The reference implementations fall into **two fundamentally different integration models**. Choose deliberately.

### Architecture A — Direct GVPS (bank-direct Virtual POS)
The application talks **directly to GarantiBBVA's Virtual POS servlet** (`VPServlet`) and 3D engine (`gt3dengine`) using the **GVPS XML protocol** and **SHA-1 hashing** with the merchant's `StoreKey` / provision password.

- **Credentials needed:** MerchantID, TerminalID, ProvUserID (`PROVAUT`), Provision Password, StoreKey (3D secure key).
- **You control:** card data capture, 3D redirect, provisioning, response parsing.
- **Best when:** you want a self-contained integration with no third-party PSP, full control, PCI responsibility handled by you (or by using 3D Secure hosted card entry).
- **Reference code:** `garantipos-master/`, `GarantiSanalPos-master/`.
- **Docs:** [`03-architecture-A-direct-gvps/`](./03-architecture-A-direct-gvps/)

### Architecture B — PSP-orchestrated (Paythor hosted payment)
The application talks to a **payment orchestration platform (Paythor, `api.paythor.com`)** which in turn settles through GarantiBBVA. The app creates a payment, receives a **hosted `payment_link`**, shows it in an **iframe**, and validates the result by **process token**.

- **Credentials needed:** Public Key + Secret Key (PSP API credentials issued via the GarantiBBVA/Paythor panel).
- **You control:** order assembly + result handling; **card data never touches your server** (handled by the hosted page).
- **Best when:** you want minimal PCI scope, a ready-made hosted card UI, installment UI, and don't want to manage 3D directly.
- **Reference code:** `garanti-payment-gateway-for-woocommerce/`.
- **Docs:** [`04-architecture-B-paythor-psp/`](./04-architecture-B-paythor-psp/)

> **Decision rule for agents:** If the user says "GarantiBBVA Sanal POS / Virtual POS / VPOS / sanalpos directly", implement **Architecture A**. If they reference Paythor, a "panel", "public/secret key", or a "hosted/iframe payment page", implement **Architecture B**. When unsure, default to **A** and mention B as an alternative.

---

## 2. Documentation map

| File | What it covers |
|---|---|
| [`AGENT-GUIDE.md`](./AGENT-GUIDE.md) | Meta-instructions, golden rules, decision tree, checklist |
| [`00-overview.md`](./00-overview.md) | Domain concepts, payment lifecycle, both architectures end-to-end |
| [`01-concepts-glossary.md`](./01-concepts-glossary.md) | Every term, ID, and acronym defined |
| [`02-credentials-and-config.md`](./02-credentials-and-config.md) | Credential model + 3 input sources (admin / `.env` / config) behind one interface |
| [`03-architecture-A-direct-gvps/00-overview.md`](./03-architecture-A-direct-gvps/00-overview.md) | Direct GVPS overview |
| [`03-architecture-A-direct-gvps/01-endpoints.md`](./03-architecture-A-direct-gvps/01-endpoints.md) | Test/prod URLs for VPServlet & gt3dengine |
| [`03-architecture-A-direct-gvps/02-hashing.md`](./03-architecture-A-direct-gvps/02-hashing.md) | **SecurityData & HashData algorithms (critical)** with worked examples |
| [`03-architecture-A-direct-gvps/03-non-3d-payment.md`](./03-architecture-A-direct-gvps/03-non-3d-payment.md) | Direct (non-3D) sale flow + XML |
| [`03-architecture-A-direct-gvps/04-3d-secure-payment.md`](./03-architecture-A-direct-gvps/04-3d-secure-payment.md) | 3D Secure initiation (redirect form) |
| [`03-architecture-A-direct-gvps/05-3d-callback.md`](./03-architecture-A-direct-gvps/05-3d-callback.md) | 3D callback handling + provisioning |
| [`03-architecture-A-direct-gvps/06-request-xml-reference.md`](./03-architecture-A-direct-gvps/06-request-xml-reference.md) | Full GVPSRequest XML field reference |
| [`03-architecture-A-direct-gvps/07-response-reference.md`](./03-architecture-A-direct-gvps/07-response-reference.md) | GVPSResponse parsing & success rules |
| [`03-architecture-A-direct-gvps/08-transaction-types.md`](./03-architecture-A-direct-gvps/08-transaction-types.md) | sales/void/refund/preauth/postauth + recurring |
| [`03-architecture-A-direct-gvps/09-installments-and-currency.md`](./03-architecture-A-direct-gvps/09-installments-and-currency.md) | Installments + ISO currency codes |
| [`04-architecture-B-paythor-psp/00-overview.md`](./04-architecture-B-paythor-psp/00-overview.md) | PSP model overview |
| [`04-architecture-B-paythor-psp/01-auth-and-hashing.md`](./04-architecture-B-paythor-psp/01-auth-and-hashing.md) | ApiKeys + SHA-256 nonce auth |
| [`04-architecture-B-paythor-psp/02-create-and-validate-payment.md`](./04-architecture-B-paythor-psp/02-create-and-validate-payment.md) | `/payment/create`, `/process/getbytoken`, models |
| [`04-architecture-B-paythor-psp/03-iframe-and-postmessage.md`](./04-architecture-B-paythor-psp/03-iframe-and-postmessage.md) | Hosted iframe + `postMessage` result protocol |
| [`05-error-codes-and-status.md`](./05-error-codes-and-status.md) | mdStatus, response codes, error handling |
| [`06-testing-and-test-cards.md`](./06-testing-and-test-cards.md) | Test environment, test cards, debug mode |
| [`07-security-best-practices.md`](./07-security-best-practices.md) | PCI, secret handling, hash verification, replay protection |
| [`08-implementation-recipes/`](./08-implementation-recipes/) | Ready-to-port reference code: PHP, Node.js, Python, C#, Go |
| [`09-field-dictionary.md`](./09-field-dictionary.md) | Master table of every field across both architectures |
| [`90-source-mapping.md`](./90-source-mapping.md) | Which source file proves which claim |

---

## 3. Five golden rules (never violate)

1. **Amounts are integers in minor units (kuruş).** `1.00 TL` → `100`. Multiply by 100 and strip decimals. (Architecture B sends decimal `amount`; A sends kuruş integer — see each architecture.)
2. **Hashing must be byte-exact.** Wrong concatenation order, wrong case (must be **UPPER**), or a missing field = bank rejects the transaction. Always test against the worked example first.
3. **OrderID must be unique per attempt and never reused.** Reusing an OrderID returns a duplicate error from the bank.
4. **Never send raw card data to the bank during the provisioning step of a 3D flow** — in 3D model the card Number/Expire/CVV go **empty** in the provision XML; the bank uses the `Secure3D` block instead.
5. **Validate every callback server-side.** Verify `mdStatus`/hash before granting the order. Treat the browser as hostile.

---

## 4. License / provenance note

The three analyzed projects carry their own licenses (GPL-2.0-or-later for the WooCommerce plugin, MIT for `GarantiSanalPos-master`). This documentation describes their public protocol behavior for interoperability. Credentials, test cards, and bank endpoints belong to GarantiBBVA / the merchant.
