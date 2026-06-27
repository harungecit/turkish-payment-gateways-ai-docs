# Architecture A — GVPSRequest XML field reference

Complete element reference for the `GVPSRequest` envelope. `M` = mandatory, `O` = optional, `C` = conditional.

## Root / envelope
| Element | Req | Value | Notes |
|---|---|---|---|
| `Mode` | M | `TEST` / `PROD` | environment |
| `Version` | M | `512` (current) / `v0.01` (legacy) | drives hash algorithm |

## `<Terminal>`
| Element | Req | Value | Notes |
|---|---|---|---|
| `ProvUserID` | M | `PROVAUT` / `PROVRFN` / `PROVOOS` | sales / void+refund / 3D-OOS |
| `HashData` | M | UPPER hex hash | see [`02-hashing.md`](./02-hashing.md) |
| `UserID` | M | terminal user id | often `PROVAUT` or MerchantID |
| `ID` | M | TerminalID (9 digits) | e.g. `30691297` |
| `MerchantID` | M | MerchantID (9 digits) | e.g. `7000679` |

## `<Customer>`
| Element | Req | Value | Notes |
|---|---|---|---|
| `IPAddress` | M | client IP | max ~20 chars; IPv4 |
| `EmailAddress` | M | buyer email | max 64 chars |

## `<Card>` (omit/empty for void/refund/orderinq and 3D-provisioning)
| Element | Req | Value | Notes |
|---|---|---|---|
| `Number` | C | PAN, 15–19 digits | **empty** in 3D provisioning & non-sale ops |
| `ExpireDate` | C | `MMYY` | e.g. `0830` = Aug 2030 |
| `CVV2` | C | 3–4 digits | never log/store |

## `<Order>`
| Element | Req | Value | Notes |
|---|---|---|---|
| `OrderID` | M | unique, ≤36 chars | never reuse |
| `GroupID` | O | ≤36 chars | for grouping |
| `Description` | O | text | |
| `AddressList` → `Address` | O | billing/shipping (Type `B`/`S`) | see "extra fields" APIs |

## `<Recurring>` (recurring/subscription — see [`08-transaction-types.md`](./08-transaction-types.md))
| Element | Req | Value |
|---|---|---|
| `Type` | M | `R` |
| `TotalPaymentNum` | M | total number of payments |
| `FrequencyType` | M | `D` (day) / `W` (week) / `M` (month) |
| `FrequencyInterval` | M | interval count (e.g. `1` = every month) |
| `StartDate` | M | `YYYYMMDD` |

## `<Transaction>`
| Element | Req | Value | Notes |
|---|---|---|---|
| `Type` | M | `sales`/`preauth`/`postauth`/`void`/`refund`/`orderinq` | |
| `InstallmentCnt` | O | `''`/`0`/`1` = single; `2..12` = installments | |
| `Amount` | M | kuruş integer | `1.00 TL → 100` |
| `CurrencyCode` | M | `949`/`840`/`978`/`826`/`392` | ISO numeric |
| `CardholderPresentCode` | M | `0` (e-com non-3D) / `13` (3D model) | |
| `MotoInd` | M | `N` (e-commerce) | |
| `OriginalRetrefNum` | C | original `RetrefNum` | **required for `void`** |
| `Secure3D` | C | block below | **required for 3D provisioning** |
| `ListPageNum` | C | `0` | for `orderinq` |

### `<Secure3D>` (3D provisioning only)
| Element | Value | From callback field |
|---|---|---|
| `AuthenticationCode` | CAVV | `cavv` |
| `SecurityLevel` | ECI | `eci` |
| `TxnID` | 3D txn id | `xid` |
| `Md` | merchant data | `md` |

## Worked full example (3D provisioning)
See [`05-3d-callback.md`](./05-3d-callback.md) §4. For a non-3D sale, see [`03-non-3d-payment.md`](./03-non-3d-payment.md) §2.

## Encoding & escaping rules
- XML declared and bytes encoded as **ISO-8859-9**.
- **Escape** `& < > " '` in any interpolated value (names, descriptions, emails). Reference code concatenates strings without escaping — use a real XML builder or escape manually.
- Amounts/currency/IDs are ASCII; names/addresses may carry Turkish chars → ISO-8859-9 matters there.
