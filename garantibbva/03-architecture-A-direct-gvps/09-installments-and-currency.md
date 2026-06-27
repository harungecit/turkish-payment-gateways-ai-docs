# Architecture A — Installments & Currency

## 1. Currency codes (ISO-4217 numeric)
GarantiBBVA expects the **numeric** ISO code in `<CurrencyCode>` / `txncurrencycode`.

| Currency | Code | Minor unit |
|---|---|---|
| Turkish Lira (TRY) | `949` | kuruş (×100) |
| US Dollar (USD) | `840` | cent (×100) |
| Euro (EUR) | `978` | cent (×100) |
| British Pound (GBP) | `826` | penny (×100) |
| Japanese Yen (JPY) | `392` | (×100 per protocol convention) |
| Russian Ruble (RUB) | `643` | kopeck (×100) |

> Source: `GarantiSanalPos-master/Enum/Currency.php` + `garantipos-master` + official 3D docs. Default `949`.

### Amount formatting
- Always **kuruş integer**: `amount × 100`, no decimal point, no thousands separator.
- `1.00 → 100`, `11.22 → 1122`, `0.01 → 1`, `1500.50 → 150050`.
- Code: `amountKurus = str(round(amountMajor * 100))` (round half-up; avoid float drift — compute in integer cents).

```
# avoid float errors
amount_kurus = int(Decimal(str(amount_major)) * 100)
```

## 2. Installments (taksit)
- Field: `<InstallmentCnt>` (XML) / `txninstallmentcount` (3D form).
- `''` / `0` / `1` → single payment (peşin).
- `2..12` → number of installments. (Max depends on card family & merchant agreement; commonly up to 12.)
- The **InstallmentCnt is part of the 3D `secure3dhash`** concatenation (see [`02-hashing.md`](./02-hashing.md) §2b) but **not** part of the non-3D provisioning HashData.

### Per-card-family installment plans (display)
The reference modules (Architecture B) store an installment matrix keyed by card family and month, used to render a **price table** on product pages. Card families seen:
```
world, axess, bonus, cardfinans, maximum, paraf, saglamcard, advantage, combo, miles-smiles
```
Each entry: `{ months, gateway, gateway_fee_percent }`. A row with `gateway == 'off'` is hidden.

**Installment price formula (from reference templates):**
```
if months == 1 and gateway_fee_percent == 0:
    total   = price
    monthly = price
else:
    total   = (price * 100) / (100 - gateway_fee_percent)   # gross-up by commission
    monthly = total / months
```
This is **display math** for showing customers the per-month cost including the merchant/bank commission. The actual charged amount is what you send in `<Amount>`.

## 3. Multi-currency & DCC (advanced)
The catalog exposes **Çoklu Para Birimi** (multi-currency) and **DCC** (Dynamic Currency Conversion) variants. For DCC you present the cardholder a converted amount in their card's currency; merchant settles in TRY. These are `Type`+extra-field variations; see the catalog pages `/sanalpos-satis-coklu-para-birimi-*` and `/sanalpos-satis-dcc-*` when needed.

## 4. Currency conversion toggle (Architecture B)
The PSP modules expose `GARANTIBBVA_CURRENCY_CONVERT` (`yes`/`no`) to convert the store currency before sending. In Architecture A you simply send the correct numeric `CurrencyCode` and kuruş amount.
