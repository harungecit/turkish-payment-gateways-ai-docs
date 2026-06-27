# Architecture A — 3D Secure payment (LEG 1: initiation)

3D Secure = the cardholder authenticates at their bank (OTP) before you charge. Two legs:
- **LEG 1 (this file):** redirect the browser to `gt3dengine` with a signed HTML form.
- **LEG 2:** the bank posts back to your `successurl`/`errorurl`; you verify and then provision → [`05-3d-callback.md`](./05-3d-callback.md).

## 1. Security levels (`secure3dsecuritylevel`)
| Value | Meaning | Card entered on |
|---|---|---|
| `3D_PAY` | 3D Pay — bank hosts card entry + auth, provision is automatic | **bank** (lowest PCI scope) |
| `3D_FULL` | Full 3D — you collect card, bank authenticates, you provision in LEG 2 | your page |
| `3D_HALF` | Half/attempted 3D | your page |
| `CUSTOM_PAY` | GarantiPay / custom (OOS) — uses `PROVOOS` | bank |

> **Recommendation:** use **`3D_PAY`** (or `3D_FULL`) so the bank's hosted page collects the card → minimal PCI scope.

## 2. The HTML auto-submit form (browser → gt3dengine)
Your server renders an HTML page that auto-submits a form to the **gt3dengine** URL. Fields (Version 512):

| Field | Value | Notes |
|---|---|---|
| `mode` | `TEST`/`PROD` | |
| `apiversion` | `512` | |
| `secure3dsecuritylevel` | `3D_PAY` | see table above |
| `terminalprovuserid` | `PROVAUT` (`PROVOOS` for GarantiPay) | |
| `terminaluserid` | `PROVAUT` / UserID | |
| `terminalmerchantid` | `7000679` | MerchantID |
| `terminalid` | `30691297` | TerminalID |
| `orderid` | unique | ≤36 chars |
| `txntype` | `sales` | or preauth |
| `txnamount` | `100` | kuruş |
| `txncurrencycode` | `949` | |
| `txninstallmentcount` | `` or `3` | empty = single |
| `successurl` | `https://shop/callback` | bank POSTs result here |
| `errorurl` | `https://shop/callback` | |
| `customeremailaddress` | buyer email | |
| `customeripaddress` | client IP | |
| `companyname` | merchant name | optional |
| `lang` | `tr`/`en` | |
| `txntimestamp` | unix/ISO time | |
| `secure3dhash` | **UPPER(SHA512(...))** | see [`02-hashing.md`](./02-hashing.md) §2b |
| `cardnumber` | PAN | **omit for `3D_PAY`** (bank collects) |
| `cardexpiredatemonth` | `MM` | omit for `3D_PAY` |
| `cardexpiredateyear` | `YY` | omit for `3D_PAY` |
| `cardcvv2` | CVV | omit for `3D_PAY` |
| `cardholdername` | name | |

## 3. Rendering the form (language-agnostic)
```html
<!DOCTYPE html><html><body onload="document.getElementById('gbf').submit()">
  <form id="gbf" method="post" action="{{GT3D_URL}}">
    {{#each fields}}<input type="hidden" name="{{name}}" value="{{escape value}}">{{/each}}
    <noscript><input type="submit" value="Continue to 3D Secure"></noscript>
  </form>
  <p>Redirecting to your bank's 3D Secure page…</p>
</html>
```
> **Always HTML-escape** field values to avoid breaking the form / XSS. The reference code does not always escape — do better.

## 4. Server-side builder (generalized from `initiate3DPayment`)
```
function initiate3DSecure(config, request, callbackUrl):
    hp   = hashedPassword(config.provPassword, config.terminalId)
    h    = threeDFormHash("512", config.terminalId, request.orderId, request.amountKurus,
                          request.currency, callbackUrl, callbackUrl, request.type,
                          request.installment, config.storeKey, hp)
    fields = {
      mode: config.mode, apiversion: "512", secure3dsecuritylevel: "3D_PAY",
      terminalprovuserid: config.provUser, terminaluserid: config.userId,
      terminalmerchantid: config.merchantId, terminalid: config.terminalId,
      orderid: request.orderId, txntype: request.type, txnamount: request.amountKurus,
      txncurrencycode: request.currency, txninstallmentcount: request.installment ?? "",
      successurl: callbackUrl, errorurl: callbackUrl,
      customeremailaddress: request.email, customeripaddress: request.ip,
      lang: "tr", secure3dhash: h
      # add card fields ONLY for 3D_FULL/3D_HALF, not 3D_PAY
    }
    return renderAutoSubmitForm(config.tds_url(), fields)
```

Return that HTML to the browser (or write it to the response). The browser does the rest. Continue at [`05-3d-callback.md`](./05-3d-callback.md).
