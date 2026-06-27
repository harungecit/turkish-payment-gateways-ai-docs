# Architecture A — Endpoints

## 1. Canonical endpoints

| Purpose | TEST | PROD |
|---|---|---|
| **VPServlet** (provisioning, server→bank XML) | `https://sanalposprovtest.garantibbva.com.tr/VPServlet` | `https://sanalposprov.garanti.com.tr/VPServlet` |
| **gt3dengine** (3D Secure browser form) | `https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine` | `https://sanalposprov.garanti.com.tr/servlet/gt3dengine` |

> **PROD host caveat.** The official portal documents the PROD host as **`sanalposprov.garanti.com.tr`**. The `GarantiSanalPos-master` reference code uses **`sanalposprov.garantibbva.com.tr`**. Both bank domains have been valid across the rebrand from "Garanti" to "GarantiBBVA". **Confirm the exact PROD host on your merchant onboarding sheet**; treat it as configuration, not a constant.

## 2. Legacy debug endpoint (reference code)

`garantipos-master` and `GarantiSanalPos-master` reference a bank **debug/postback** page used to inspect the posted form during integration:

- `https://garantibbvapos.com.tr/destek/postback.aspx` (modern reference)
- `https://eticaret.garanti.com.tr/destek/postback.aspx` (older reference)

When "debug mode" is on, the 3D form is posted there instead of the live engine, and the captured form is emailed to bank e-commerce support (`eticaretdestek@garantibbva.com.tr` / `ETicaretDestek@garantibbva.com.tr`) for assistance. **Do not** point production traffic at debug URLs.

## 3. Make endpoints configuration, not constants

```
ENDPOINTS = {
  "TEST": {
    "vpservlet":  "https://sanalposprovtest.garantibbva.com.tr/VPServlet",
    "gt3dengine": "https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine"
  },
  "PROD": {
    "vpservlet":  "https://sanalposprov.garanti.com.tr/VPServlet",
    "gt3dengine": "https://sanalposprov.garanti.com.tr/servlet/gt3dengine"
  }
}
url = ENDPOINTS[config.mode][which]
```

## 4. TLS

- **Always verify TLS certificates.** The `garantipos-master` reference disables verification (`CURLOPT_SSL_VERIFYPEER=0`) — **do not copy this.** `GarantiSanalPos-master` correctly verifies. Use your platform's default cert store; pin only if your security policy requires it.
- Use TLS 1.2+.
