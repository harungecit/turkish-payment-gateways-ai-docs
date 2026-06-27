# Architecture A — GVPSResponse reference & parsing

## 1. Success rule (memorize)
```
PAID  ⟺  GVPSResponse.Transaction.Response.Code == "00"   (Message == "Approved")
```
Anything else = not paid. Read `ErrorMsg` / `SysErrMsg` / `ReasonCode` for the reason.

## 2. Full response shape
```xml
<GVPSResponse>
  <Mode>TEST</Mode>
  <Terminal> <ProvUserID/> <UserID/> <ID/> <MerchantID/> </Terminal>
  <Customer> <IPAddress/> <EmailAddress/> </Customer>
  <Order> <OrderID/> <GroupID/> </Order>
  <Transaction>
    <Response>
      <Source>HOST</Source>
      <Code>00</Code>            <!-- "00" = approved -->
      <ReasonCode>00</ReasonCode>
      <Message>Approved</Message> <!-- or "Declined" -->
      <ErrorMsg/>                 <!-- human-readable error (if any) -->
      <SysErrMsg/>                <!-- system error detail (if any) -->
    </Response>
    <RetrefNum>210707283285</RetrefNum>   <!-- KEEP: needed for void/refund -->
    <AuthCode>123456</AuthCode>           <!-- KEEP -->
    <BatchNum>...</BatchNum>
    <SequenceNum>...</SequenceNum>
    <ProvDate>20260627 12:34:56</ProvDate>
    <CardNumberMasked>482489****3019</CardNumberMasked>
    <CardHolderName>...</CardHolderName>
    <CardType>...</CardType>
    <HashData>...</HashData>              <!-- response signature (SHA1) -->
    <HostMsgList><HostMsg>...</HostMsg></HostMsgList>
    <RewardInqResult><RewardList/><ChequeList/></RewardInqResult>
    <CampaignChooseLink/>
    <GarantiCardInd>Y</GarantiCardInd>
  </Transaction>
</GVPSResponse>
```

## 3. Fields to persist on success
| Field | Why |
|---|---|
| `Order.OrderID` | correlate with your order |
| `Transaction.RetrefNum` | **required** for later `void`/`refund` (`OriginalRetrefNum`) |
| `Transaction.AuthCode` | proof of authorization |
| `Transaction.BatchNum`, `SequenceNum` | reconciliation |
| `Transaction.ProvDate` | timing |
| `Transaction.CardNumberMasked`, `CardType` | display / support |

## 4. Parsing (language-agnostic)
```
doc = parseXmlSafely(responseBody)         # disable external entities (XXE)!
resp = doc.Transaction.Response
result = {
  success: resp.Code == "00",
  code: resp.Code,
  message: resp.Message,
  errorMsg: resp.ErrorMsg,
  sysErrMsg: resp.SysErrMsg,
  reasonCode: resp.ReasonCode,
  transactionId: doc.Transaction.RetrefNum,
  authCode: doc.Transaction.AuthCode,
  orderId: doc.Order.OrderID,
  raw: responseBody
}
```
> **Security:** parse with external-entity resolution **disabled** to prevent XXE. (`libxml_use_internal_errors` + no `LIBXML_NOENT`; in other languages set the secure-processing flag.)

## 5. Response hash verification (optional)
```
expected = SHA1( Code + RetrefNum + AuthCode + ProvDate + OrderID + HashedPassword )
trustworthy ⟺ expected == Transaction.HashData
```

## 6. orderinq response (query)
For `Type=orderinq`, the result is under `Transaction.OrderInqResult`:
| Field | Meaning |
|---|---|
| `Status` | transaction status |
| `ChargeType` | operation type |
| `AuthAmount` | sale amount |
| `AuthDate` | `YYYYMMDD` |
| `RetrefNum` | reference |
| `AuthCode` | approval |
| `CardNumberMasked` | masked PAN |
| `InstallmentCnt` | installments |
| `RewardInqResult` | bonus/reward info |

Use `orderinq` to reconcile when a callback was lost or to check status before a refund.
