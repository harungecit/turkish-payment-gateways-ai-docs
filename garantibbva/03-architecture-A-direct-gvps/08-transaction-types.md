# Architecture A — Transaction types (sale, preauth, void, refund, query, recurring, …)

All operations share the `GVPSRequest` envelope. Only `<Transaction><Type>` + a few fields + the `ProvUserID` change. Hashing is the same family (see [`02-hashing.md`](./02-hashing.md)).

## Quick matrix
| Operation | TR | `Type` | `ProvUserID` | Card | Extra fields | Notes |
|---|---|---|---|---|---|---|
| Sale | Satış (Peşin) | `sales` | `PROVAUT` | real (non-3D) / empty (3D) | — | auth+capture |
| Installment sale | Taksitli Satış | `sales` | `PROVAUT` | as above | `InstallmentCnt=2..12` | |
| Pre-auth | Ön Otorizasyon | `preauth` | `PROVAUT` | as above | — | blocks funds ~7–9 days |
| Capture pre-auth | Ön Otor. Kapama | `postauth` | `PROVAUT` | empty | `OriginalRetrefNum` | captures a prior preauth |
| Void/Cancel | İptal | `void` | `PROVRFN` | empty | `OriginalRetrefNum` | **same-day only**, no partials on sale |
| Refund | İade | `refund` | `PROVRFN` | empty | — | later days; full or partial (by Amount) |
| Order query | Sipariş Sorgulama | `orderinq` | `PROVAUT` | empty | `ListPageNum=0` | status lookup |
| Recurring | Tekrarlı Satış | `sales` + `<Recurring>` | `PROVAUT` | as sale | `<Recurring>` block | fixed or variable amount |
| Bonus/point | Puanlı Satış | `sales` | `PROVAUT` | as sale | reward flags | spend loyalty points |
| GarantiPay/OOS | — | `gpdatarequest`/`sales` | `PROVOOS` | — | `secure3dsecuritylevel=CUSTOM_PAY` | wallet flow |

## 1. Pre-authorization (`preauth`) + capture (`postauth`)
```xml
<!-- Step 1: block funds -->
<Transaction><Type>preauth</Type><Amount>10000</Amount><CurrencyCode>949</CurrencyCode>
  <CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction>
<!-- Step 2: capture (postauth) referencing the preauth -->
<Transaction><Type>postauth</Type><Amount>10000</Amount><CurrencyCode>949</CurrencyCode>
  <OriginalRetrefNum>{{retrefnum_from_preauth}}</OriginalRetrefNum>
  <CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction>
```
A preauth can be **voided** before capture. Capture amount may be ≤ the preauth amount (within bank tolerance).

## 2. Void (`void`) — same-day cancel
```xml
<Transaction>
  <Type>void</Type>
  <Amount>10000</Amount>
  <CurrencyCode>949</CurrencyCode>
  <OriginalRetrefNum>210707283285</OriginalRetrefNum>   <!-- REQUIRED -->
  <CardholderPresentCode/>
  <MotoInd>N</MotoInd>
</Transaction>
```
- `ProvUserID = PROVRFN`.
- **Constraints:** only same calendar day; a void cannot itself be voided; leaves no card-statement trace. After the day closes, use **refund**.

## 3. Refund (`refund`) — later days, full or partial
```xml
<Transaction>
  <Type>refund</Type>
  <Amount>10000</Amount>          <!-- partial: send a smaller Amount -->
  <CurrencyCode>949</CurrencyCode>
  <CardholderPresentCode>0</CardholderPresentCode>
  <MotoInd>N</MotoInd>
</Transaction>
```
- `ProvUserID = PROVRFN`.
- HashData uses the provisioning formula with **empty CardNumber**.
- Partial refunds: bonuses are refunded first, then the used amount.

## 4. Recurring / subscription (`<Recurring>`)
Add a `<Recurring>` block to a sale (and the corresponding `recurringtype/totalpaymentnum/frequencytype/frequencyinterval/startdate` fields in the 3D form):
```xml
<Recurring>
  <Type>R</Type>
  <TotalPaymentNum>12</TotalPaymentNum>   <!-- 12 charges -->
  <FrequencyType>M</FrequencyType>        <!-- D=day W=week M=month -->
  <FrequencyInterval>1</FrequencyInterval><!-- every 1 month -->
  <StartDate>20260701</StartDate>         <!-- YYYYMMDD -->
</Recurring>
```
Reference: `GarantiSanalPos-master` `Config(['recurring'=>true])` + `PaymentRequest->setRecurring*()`. The catalog distinguishes **fixed-amount** and **variable-amount** recurring, each in 3D and non-3D variants.

## 5. Query (`orderinq`)
```xml
<Transaction>
  <Type>orderinq</Type>
  <ListPageNum>0</ListPageNum>
  <Amount>10000</Amount>
  <CurrencyCode>949</CurrencyCode>
  <CardholderPresentCode/>
  <MotoInd>N</MotoInd>
</Transaction>
```
Returns `OrderInqResult` (see [`07-response-reference.md`](./07-response-reference.md) §6). The catalog also has **date-range** query and **bonus** query.

## 6. The long tail (from the official catalog)
The same envelope also supports: **multi-currency & DCC** (dynamic currency conversion), **co-branded (ortak kart)**, **deferred (vadeli)**, **partial void/refund**, **preauth close with margin tolerance**, and **extra-field transmission** (address `Type B/S`, custom fields, product info). For exact element sets of these, consult the matching page under <https://dev.garantibbva.com.tr/api-katalog> — they are all `Type`+extra-element variations of what's documented here.
