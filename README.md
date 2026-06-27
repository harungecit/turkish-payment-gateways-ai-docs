# Turkish Payment Gateways — AI Agent Integration Docs

> **Purpose.** A single, vendor-neutral home for **AI-agent-oriented** integration documentation of Turkish bank Virtual POS (Sanal POS) and PSP payment gateways. Each gateway is distilled from real, working integrations into a **language-agnostic specification** so that an AI coding agent can implement it in **any** language — PHP, JavaScript/Node.js, Python, .NET/C#, Go, Java, Ruby, etc.
>
> These docs are written **for machines first**: exact hashing algorithms, verifiable golden test vectors, full field dictionaries, end-to-end flows, and "do/don't" rules — not marketing copy.

---

## Gateways

| Gateway | Status | Architectures covered | Docs |
|---|---|---|---|
| **GarantiBBVA Sanal POS** | ✅ Complete | A — Direct GVPS (XML/3D Secure) · B — Paythor PSP (hosted iframe) | [`garantibbva/`](./garantibbva/README.md) |
| _İyzico_ | ⬜ Planned | — | `iyzico/` |
| _PayTR_ | ⬜ Planned | — | `paytr/` |
| _İşbank / İmece (NestPay/EST)_ | ⬜ Planned | — | `isbank/` |
| _Akbank (NestPay/EST)_ | ⬜ Planned | — | `akbank/` |
| _Param / TURK Elektronik Para_ | ⬜ Planned | — | `param/` |

> Add a new gateway by copying [`_template/`](./_template/README.md) to `<gateway>/` and filling it in. Cross-cutting patterns shared by many gateways live in [`_shared/`](./_shared/README.md).

---

## How an AI agent should use this repo

1. **Identify the gateway** the user wants (bank/PSP name, or the credentials they hold).
2. Open that gateway's folder and read its **`README.md`** + **`AGENT-GUIDE.md`** (if present) first.
3. Implement in this order: **config/credentials → hashing (verify golden vectors) → transport → one happy-path flow → 3D/callback → hardening**.
4. Reuse the **cross-cutting** material in [`_shared/`](./_shared/README.md) (3D Secure concepts, PCI scope, hashing hygiene, idempotency).

> If the gateway isn't documented yet, don't guess the protocol from training data — locate the bank's official developer portal and a reference implementation, then document it under a new folder using the template.

---

## Repository layout

```
turkish-payment-gateways-ai-docs/
├── README.md                ← you are here (index + conventions)
├── _shared/                 ← patterns common across gateways (3D Secure, PCI, hashing, idempotency)
│   └── README.md
├── _template/               ← skeleton to add a new gateway
│   └── README.md
└── garantibbva/             ← GarantiBBVA Sanal POS (complete)
    ├── README.md            ← entry point + doc map
    ├── AGENT-GUIDE.md
    ├── 00-overview.md … 09-field-dictionary.md, 90-source-mapping.md
    ├── 03-architecture-A-direct-gvps/
    ├── 04-architecture-B-paythor-psp/
    └── 08-implementation-recipes/   (php · python · node · csharp · go)
```

---

## Conventions for every gateway folder

- **Language-agnostic first.** Specs as pseudocode + field tables; idiomatic code only under `08-implementation-recipes/`.
- **Golden test vectors.** Every hashing/signing algorithm must ship with reproducible, verifiable vectors so a port can be checked byte-for-byte.
- **Source mapping.** A `90-source-mapping.md` linking each claim to the reference code / official doc it came from. No invented protocol details.
- **Security baked in.** PCI scope, secret handling, callback verification, replay/idempotency in every gateway.
- **Credentials from config.** Admin panel / `.env` / config file behind one interface — never hardcoded.

---

## Status legend
✅ Complete · 🟨 In progress · ⬜ Planned

---

## License & provenance

Each documented integration references its upstream project's license and the bank's official developer portal. This repository documents **public protocol behavior for interoperability**; credentials, test cards, and bank endpoints belong to the respective banks/merchants. Add a root `LICENSE` (e.g. CC BY 4.0 for docs, or MIT) before publishing.
