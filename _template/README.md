# _template — How to add a new gateway

Copy this folder to `../<gateway-slug>/` (lowercase, kebab-case, e.g. `iyzico`, `paytr`, `isbank`) and fill in the files below. Mirror the structure of [`../garantibbva/`](../garantibbva/README.md), which is the reference example.

## Required files
```
<gateway>/
├── README.md                 ← entry point: what it is, architectures, doc map, golden rules
├── AGENT-GUIDE.md            ← decision tree + non-negotiable rules + build order
├── 00-overview.md            ← domain, actors, lifecycle, sequence diagrams
├── 01-concepts-glossary.md   ← every term/ID/acronym (give Turkish originals)
├── 02-credentials-and-config.md ← credentials + 3 sources (admin/.env/config) behind one interface
├── 0X-<flows>.md             ← per-flow: endpoints, hashing, request/response, callbacks
├── 0Y-error-codes-and-status.md
├── 0Z-testing-and-test-cards.md
├── security-best-practices.md
├── field-dictionary.md       ← master table of every field (type/req/example)
├── 90-source-mapping.md       ← every claim → its source file / official doc
└── 08-implementation-recipes/ ← php · python · javascript-node · dotnet-csharp · go
```

## Quality bar (do not skip)
- [ ] **Two source kinds:** at least one working reference implementation **and** the bank's official developer portal. Cite both in `90-source-mapping.md`.
- [ ] **Golden test vectors** for every hash/signature, reproducible (include a runnable snippet).
- [ ] **No invented fields/endpoints.** If you can't prove it, mark it clearly as "verify with bank".
- [ ] **Both happy path and failure path** documented (declines, 3D fail, timeouts, duplicates).
- [ ] **Security section**: PCI scope, secret handling, callback verification, idempotency.
- [ ] **Amount unit & currency format** stated explicitly (minor-unit int vs decimal; numeric vs alpha currency).
- [ ] **Link to `../_shared/`** for the generic 3D/PCI/hashing material instead of repeating it.

## Naming
- Folder slug: lowercase, kebab-case, ASCII only (no ç/ş/ı/ğ).
- Numbered files for reading order (`00-`, `01-`, …); `90-` for source mapping.
- Add the gateway to the table in the **root `README.md`** with its status.
