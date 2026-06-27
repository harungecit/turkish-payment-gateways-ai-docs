# Architecture A — Non-3D ("regular") payment

A single server→bank call: authorize + capture in one shot. **Your server handles the PAN/CVV → you are in PCI-DSS scope.** Prefer 3D unless you have a reason not to.

## 1. Flow
```
1. Build GVPSRequest XML (Type=sales, real Card data, Amount kuruş, CardholderPresentCode=0, MotoInd=N).
2. Compute HashData (provisioning hash, includes CardNumber).
3. POST to VPServlet.
4. Parse GVPSResponse → success iff Transaction.Response.Code == "00" (Message "Approved").
5. Persist RetrefNum + AuthCode + OrderID for later void/refund.
```

## 2. Request (Version 512)
```xml
<?xml version="1.0" encoding="iso-8859-9"?>
<GVPSRequest>
  <Mode>TEST</Mode>
  <Version>512</Version>
  <Terminal>
    <ProvUserID>PROVAUT</ProvUserID>
    <HashData>FDA761DA...BFA</HashData>      <!-- SHA512(OrderID+TerminalID+CardNumber+Amount+Currency+HashedPassword) -->
    <UserID>PROVAUT</UserID>
    <ID>30691297</ID>
    <MerchantID>7000679</MerchantID>
  </Terminal>
  <Customer>
    <IPAddress>1.2.3.4</IPAddress>
    <EmailAddress>buyer@example.com</EmailAddress>
  </Customer>
  <Card>
    <Number>4824894728063019</Number>
    <ExpireDate>0830</ExpireDate>            <!-- MMYY -->
    <CVV2>000</CVV2>
  </Card>
  <Order>
    <OrderID>ORDER-20260627-0001</OrderID>
    <GroupID/>
  </Order>
  <Transaction>
    <Type>sales</Type>
    <Amount>100</Amount>
    <CurrencyCode>949</CurrencyCode>
    <CardholderPresentCode>0</CardholderPresentCode>
    <MotoInd>N</MotoInd>
  </Transaction>
</GVPSRequest>
```

## 3. Send
- **Current (v512):** POST the XML as the request body with `Content-Type: application/xml`, charset ISO-8859-9.
- **Legacy/compat:** POST `data=<urlencoded-xml>` with `Content-Type: application/x-www-form-urlencoded` (this is what `GarantiSanalPos-master` and `garantipos-master` do).
- TLS verification **on**. Timeout ~30s.

```
# language-agnostic
body = "<?xml ... </GVPSRequest>"
resp = http.post(vpservlet_url,
                 headers={"Content-Type": "application/xml; charset=ISO-8859-9"},
                 data=body.encode("iso-8859-9"))
xml  = parse(resp.body)
ok   = (xml.Transaction.Response.Code == "00")
```

## 4. Response — success rule
```
success  ⟺  GVPSResponse.Transaction.Response.Code == "00"   (Message == "Approved")
```
Capture and store: `RetrefNum`, `AuthCode`, `BatchNum`, `SequenceNum`, `ProvDate`, `OrderID`, `CardNumberMasked`. Full field list: [`07-response-reference.md`](./07-response-reference.md).

## 5. Installment (taksitli) non-3D
Same as above but set `<InstallmentCnt>` inside `<Transaction>` to `2..12`:
```xml
  <Transaction>
    <Type>sales</Type>
    <InstallmentCnt>3</InstallmentCnt>
    <Amount>30000</Amount>
    <CurrencyCode>949</CurrencyCode>
    ...
  </Transaction>
```
(The non-3D provisioning HashData formula is unchanged — it does not include the installment count.)

## 6. Reference `makePayment` (from `GarantiSanalPos-master`, generalized)
```
function makePayment(config, request):
    assert request.valid()
    xml  = buildSaleXml(config, request)          # with real card, Type=sales
    resp = httpPost(config.apiUrl(), formField("data", xml))   # legacy transport
    r    = parseXml(resp)
    return PaymentResponse(
        success = (r.Transaction.Response.Code == "00"),
        transactionId = r.Transaction.RetrefNum,
        authCode = r.Transaction.AuthCode,
        responseCode = r.Transaction.Response.Code,
        message = r.Transaction.Response.Message,
        raw = r)
```
