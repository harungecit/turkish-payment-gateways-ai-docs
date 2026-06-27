# 08 — Implementation recipes (port to any language)

These are **reference ports of the same protocol** in five languages. They implement **Architecture A (Direct GVPS)** core — hashing, 3D form, provisioning — plus the **Architecture B** request signer. The PHP and Python versions are verified against the golden vectors in [`../03-architecture-A-direct-gvps/02-hashing.md`](../03-architecture-A-direct-gvps/02-hashing.md).

| Language | File | Status |
|---|---|---|
| PHP | [`php.md`](./php.md) | full (hash + non-3D + 3D + provision + Paythor signer) |
| Python | [`python.md`](./python.md) | full, **runnable, vector-verified** |
| Node.js / JS | [`javascript-node.md`](./javascript-node.md) | full |
| C# / .NET | [`dotnet-csharp.md`](./dotnet-csharp.md) | full |
| Go | [`go.md`](./go.md) | full |

## How to use a recipe
1. Copy the **hashing** function first and run its self-test against the golden vector.
2. Add the **config** struct (3 sources — see [`../02-credentials-and-config.md`](../02-credentials-and-config.md)).
3. Add **build request → send → parse** for your chosen flow.
4. Wire your web framework for the **3D callback** (Arch A) or **return + token validate** (Arch B).

## Encoding reminder
All Architecture-A hashing is over **ISO-8859-9** bytes. Each recipe shows the language-correct way to encode (Latin-5 / ISO-8859-9). For ASCII-only inputs the result equals UTF-8, but always encode explicitly so Turkish characters in names/URLs hash correctly.

## What's intentionally minimal
These recipes show the **protocol**, not a full framework. They omit: ORM/order persistence, your web routes, retries/circuit-breakers, and logging redaction — add those per [`../07-security-best-practices.md`](../07-security-best-practices.md).
