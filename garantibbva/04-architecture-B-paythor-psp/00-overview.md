# Architecture B — Paythor PSP — Overview

In this model your app does **not** speak GVPS to the bank. It talks JSON to **Paythor** (`api.paythor.com`), receives a **hosted `payment_link`**, shows it in an **iframe**, and **validates by token**. Paythor settles through GarantiBBVA. Card data **never touches your server** → minimal PCI scope.

> **Two reference modules implement this identically:** the WooCommerce plugin (`garanti-payment-gateway-for-woocommerce`) and the OpenCart 4 module (`garantibbva-opencart4-module`). They share the **same portable core**; only a thin **platform adapter** differs. This proves B is a portable pattern: **core + adapter**.

---

## 1. End-to-end flow
```
1. Assemble order JSON: { payment, payer, order:{cart, shipping, invoice} }
2. POST https://api.paythor.com/payment/create   (ApiKeys auth)
        → { status:"success", data:{ payment_link, ... } }
3. Render payment_link inside <iframe sandbox> (host pay.paythor.com).
4. Hosted page collects card, runs 3D, charges via GarantiBBVA.
5. Hosted page → window.postMessage({isSuccess, processID} | {error} | {tdsForm}) to parent.
6. Parent JS → redirect to return_url + "&p_id=" + processID.
7. Server GET https://api.paythor.com/process/getbytoken/<processID>
        → { data:{ transaction, process, result } }
8. If transaction.status=="completed" && process.process_status=="completed" → mark paid.
```

---

## 2. Endpoints (Paythor)
| Purpose | Method | Path |
|---|---|---|
| Base URL | — | `https://api.paythor.com` |
| Create payment | `POST` | `/payment/create` |
| Validate process by token | `GET` | `/process/getbytoken/{token}` |
| Get payment by token | `GET` | `/payment/getbytoken/{token}` *(OpenCart core; optional)* |
| Check access token (panel login) | `POST` | `/check/accesstoken` |
| Hosted payment UI origin | — | `https://pay.paythor.com` (iframe + postMessage origin) |

> These are the literal paths used by the reference modules' `Payment` and `InternalApi`/`ApiClient`. The base URL is configurable.

---

## 3. Auth model (summary; details in `01-auth-and-hashing.md`)
Every request carries a per-request signed header:
```
hash = SHA256( publicKey + secretKey + timestamp + nonce )
Authorization: ApiKeys <publicKey>:<hash>
X-Timestamp: <timestamp>
X-Nonce: <nonce>
Content-Type: application/json
```

---

## 4. Request body model (from `Common\Models`)
```jsonc
{
  "payment": {
    "amount": 100.50,            // DECIMAL major units (NOT kuruş)
    "currency": "TRY",
    "buyer_fee": 0,
    "method": "creditcard",
    "merchant_reference": "ORDER-123",
    "return_url": "https://shop/checkout/return?order_id=123&key=...&_wpnonce=..."
  },
  "payer": {
    "first_name": "Ada", "last_name": "Lovelace",
    "email": "ada@example.com", "phone": "5000000000",
    "ip": "1.2.3.4",
    "address": { "line_1":"...", "city":"...", "state":"...", "postal_code":"07050", "country":"TR" }
  },
  "order": {
    "cart": [
      { "id":"PRD-1","name":"Item","type":"product","price":80.00,"quantity":1 },
      { "id":"SHIP-1","name":"Shipping","type":"shipping","price":10.00,"quantity":1 },
      { "id":"TAX-1","name":"Tax","type":"tax","price":10.50,"quantity":1 },
      { "id":"DSC-X","name":"Discount","type":"discount","price":0,"quantity":1 }
    ],
    "shipping": { "first_name":"...","last_name":"...","phone":"...","email":"...","address":{...} },
    "invoice":  { "id":"...","first_name":"...","last_name":"...","price":100.50,"quantity":1 }
  }
}
```
> **Amount unit differs from Architecture A:** Paythor uses **decimal major units** (`100.50`), not kuruş. Cart line `type` ∈ `product|shipping|tax|discount`. Full model in [`02-create-and-validate-payment.md`](./02-create-and-validate-payment.md).

---

## 5. Adapter contract {#adapter-contract}
When porting B to a new platform/language, reproduce the **core** (ApiClient, Payment, models, auth) verbatim and implement this small **adapter** for your environment:

| Adapter capability | WooCommerce impl | OpenCart impl | What you must provide |
|---|---|---|---|
| **Config get/set** | `get_option`/`update_option` | `setting/setting` rows | key→value store for keys + secrets |
| **Read cart items** | `WC()->cart->get_cart()` | `model_checkout_cart->getProducts()` | list of {id,name,price,qty} |
| **Read totals** (discount/shipping/tax) | `WC()->cart` getters | `getCartTotals()` | numeric totals |
| **Read customer/billing/shipping** | `WC()->customer` | session `payment_address`/`shipping_address` | payer + shipping |
| **Current order** | `wc_get_order($id)` | `model_checkout_order->getOrder()` | order object + status setter |
| **Build return_url** | `get_checkout_payment_url` + nonce | `url->link('checkout/success')` | callback URL |
| **AJAX endpoint + CSRF** | `wp_ajax_*` + `wp_verify_nonce` | api controller + `xfvv` + Referer check | internal API route |
| **Order success/fail** | `update_status` + add fee | `addOrderHistory` + `addCommissionFeeToTotal` | state transitions |
| **Amount formatting** | `wc_format_decimal` | `currency->format(...,false,false)` | decimal normalize |

The **portable core** is identical across both modules: `ApiClient` (auth + curl), `Payment::createPayment`/`validatePayment`, `InternalApi` action dispatcher, and the `Common\Models\*` value objects.

---

## 6. When to use B vs A
- **B**: you want zero/low PCI scope, a ready hosted card UI + installment engine, and you hold **PublicKey/SecretKey** from the panel.
- **A**: you want bank-direct control, hold **MerchantID/TerminalID/StoreKey**, and can manage 3D/PCI.

Continue: [`01-auth-and-hashing.md`](./01-auth-and-hashing.md) → [`02-create-and-validate-payment.md`](./02-create-and-validate-payment.md) → [`03-iframe-and-postmessage.md`](./03-iframe-and-postmessage.md).
