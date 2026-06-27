# 09 — Master field dictionary

Every field across both architectures, with type, requiredness, and an example. Use this as the single lookup table.

## Architecture A — GVPS (XML)

### Terminal / auth
| Field (XML) | 3D form name | Type | Req | Example | Notes |
|---|---|---|---|---|---|
| `Mode` | `mode` | enum | M | `TEST` | `TEST`/`PROD` |
| `Version` | `apiversion` | str | M | `512` | `512` (SHA512) or `v0.01` (SHA1) |
| `ProvUserID` | `terminalprovuserid` | str | M | `PROVAUT` | `PROVRFN` void/refund, `PROVOOS` 3D |
| `HashData` | `secure3dhash` | hex/UPPER | M | `FDA761…` | see hashing |
| `UserID` | `terminaluserid` | str | M | `PROVAUT` | terminal user |
| `ID` | `terminalid` | str(9) | M | `30691297` | TerminalID |
| `MerchantID` | `terminalmerchantid` | str(9) | M | `7000679` | MerchantID |
| — | `secure3dsecuritylevel` | enum | M(3D) | `3D_PAY` | `3D_PAY/3D_FULL/3D_HALF/CUSTOM_PAY` |
| — | `companyname` | str | O | `My Shop` | 3D form |
| — | `lang` | enum | O | `tr` | `tr`/`en` |
| — | `txntimestamp` | str | O | `1719500000` | 3D form |

### Customer
| `IPAddress` | `customeripaddress` | str≤20 | M | `1.2.3.4` | client IP |
| `EmailAddress` | `customeremailaddress` | str≤64 | M | `a@b.com` | |

### Card (empty in 3D-provision / void / refund / query)
| `Number` | `cardnumber` | digits 15-19 | C | `4824894728063019` | PAN |
| `ExpireDate` | `cardexpiredatemonth`+`cardexpiredateyear` | `MMYY` | C | `0830` | month+year |
| `CVV2` | `cardcvv2` | digits 3-4 | C | `000` | never store |
| — | `cardholdername` | str | O | `Ada L` | name |

### Order
| `OrderID` | `orderid` | str≤36 | M | `ORDER-1` | unique |
| `GroupID` | — | str≤36 | O | | grouping |
| `Description` | — | str | O | | |

### Transaction
| `Type` | `txntype` | enum | M | `sales` | sales/preauth/postauth/void/refund/orderinq |
| `Amount` | `txnamount` | int (kuruş) | M | `100` | `1.00 TL→100` |
| `CurrencyCode` | `txncurrencycode` | int | M | `949` | ISO numeric |
| `InstallmentCnt` | `txninstallmentcount` | int/'' | O | `3` | ''/0/1=single |
| `CardholderPresentCode` | — | int | M | `0` | `0` non-3D, `13` 3D |
| `MotoInd` | — | enum | M | `N` | e-commerce |
| `OriginalRetrefNum` | — | str | C | `210707283285` | required for `void` |
| `ListPageNum` | — | int | C | `0` | for `orderinq` |

### Secure3D (3D provisioning)
| `AuthenticationCode` | ← `cavv` | str | C | | CAVV |
| `SecurityLevel` | ← `eci` | str | C | | ECI |
| `TxnID` | ← `xid` | str | C | | 3D txn id |
| `Md` | ← `md` | str | C | | merchant data |

### Recurring
| `Type` | str | C | `R` | recurring marker |
| `TotalPaymentNum` | int | C | `12` | total charges |
| `FrequencyType` | enum | C | `M` | `D`/`W`/`M` |
| `FrequencyInterval` | int | C | `1` | |
| `StartDate` | `YYYYMMDD` | C | `20260701` | |

### GVPSResponse (key fields)
| `Transaction.Response.Code` | `00`=approved |
| `Transaction.Response.Message` | `Approved`/`Declined` |
| `Transaction.Response.ErrorMsg` / `SysErrMsg` / `ReasonCode` | error detail |
| `Transaction.RetrefNum` | reference (for void/refund) |
| `Transaction.AuthCode` | authorization code |
| `Transaction.BatchNum` / `SequenceNum` / `ProvDate` | reconciliation |
| `Transaction.CardNumberMasked` / `CardType` | display |
| `Order.OrderID` | echoed |

### 3D callback (incoming POST)
| `mdstatus`, `mderrormessage`, `cavv`, `eci`, `xid`, `md`, `oid`/`orderid`, `txnamount`, `txncurrencycode`, `txntype`, `txninstallmentcount`, `procreturncode`, `response`, `hash`, `hashparams`, `hashparamsval`, `terminalid`, `clientid`, `terminalmerchantid` |

---

## Architecture B — Paythor (JSON)

### Auth headers
| `Authorization` | `ApiKeys <publicKey>:<sha256(pub+secret+ts+nonce)>` |
| `X-Timestamp` | high-res epoch seconds |
| `X-Nonce` | 7-digit int |
| `Content-Type` | `application/json` |

### payment
| `amount` | decimal | M | `100.50` | **major units** |
| `currency` | str | M | `TRY` | ISO **alpha** |
| `buyer_fee` | decimal | O | `0` | |
| `method` | str | M | `creditcard` | |
| `merchant_reference` | str | M | `ORDER-123` | order id |
| `return_url` | url | M | `https://…?p_id=…` | browser return |

### payer / shipping
| `first_name`,`last_name`,`email`,`phone`,`ip` | str | M | | |
| `address.line_1`,`city`,`state`,`postal_code`,`country` | str | M | | `country` ISO alpha-2 |

### order.cart[]
| `id` | str | M | `PRD-42` | line id |
| `name` | str | M | `T-Shirt` | |
| `type` | enum | M | `product` | `product/shipping/tax/discount` |
| `price` | decimal | M | `80.00` | per-unit, >0 |
| `quantity` | int | M | `1` | |

### order.invoice
| `id`,`first_name`,`last_name`,`price`,`quantity` | | M | | |

### validate response (`/process/getbytoken`)
| `status` | `success` |
| `data.transaction.status` | `completed` |
| `data.process.process_status` | `completed` |
| `data.process.amount` / `gateway` / `payment_token` / `result_message` | details |
| `data.result.status` / `message` | result |
