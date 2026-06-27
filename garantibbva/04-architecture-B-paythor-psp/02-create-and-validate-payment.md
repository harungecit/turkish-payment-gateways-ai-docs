# Architecture B — Create & validate payment (Paythor)

## 1. Create payment → get hosted link
`POST /payment/create` with the order JSON (auth headers per [`01-auth-and-hashing.md`](./01-auth-and-hashing.md)).

### Request body (built from `Common\Models`)
```json
{
  "payment": {
    "amount": 100.50,
    "currency": "TRY",
    "buyer_fee": 0,
    "method": "creditcard",
    "merchant_reference": "ORDER-123",
    "return_url": "https://shop/checkout/return?order_id=123&key=KEY&_wpnonce=NONCE"
  },
  "payer": {
    "first_name": "Ada", "last_name": "Lovelace",
    "email": "ada@example.com", "phone": "5000000000", "ip": "1.2.3.4",
    "address": { "line_1": "Street 1", "city": "Antalya", "state": "07", "postal_code": "07050", "country": "TR" }
  },
  "order": {
    "cart": [
      { "id": "PRD-42", "name": "T-Shirt", "type": "product",  "price": 80.00, "quantity": 1 },
      { "id": "SHIP-1", "name": "Shipping","type": "shipping", "price": 10.00, "quantity": 1 },
      { "id": "TAX-1",  "name": "KDV",     "type": "tax",      "price": 10.50, "quantity": 1 }
    ],
    "shipping": {
      "first_name": "Ada", "last_name": "Lovelace", "phone": "5000000000", "email": "ada@example.com",
      "address": { "line_1": "Street 1", "city": "Antalya", "state": "07", "postal_code": "07050", "country": "TR" }
    },
    "invoice": { "id": "cart-hash-or-order-id", "first_name": "Ada", "last_name": "Lovelace", "price": 100.50, "quantity": 1 }
  }
}
```

### Field rules (from the model classes)
| Field | Type | Rule |
|---|---|---|
| `payment.amount` | decimal | **major units** (e.g. `100.50`), must be ≥ 1 |
| `payment.currency` | string | ISO alpha (`TRY`, `USD`, …) — note: alpha here, unlike Architecture A's numeric |
| `payment.method` | string | `creditcard` |
| `payment.merchant_reference` | string | your order id (idempotency anchor) |
| `payment.return_url` | url | where the browser returns after payment (include order id + a CSRF nonce) |
| `payer.ip` | string | client IP |
| `order.cart[].type` | enum | `product` / `shipping` / `tax` / `discount` |
| `order.cart[].price` | decimal | per-unit, major units, must be > 0 to be added |

> **Cart must reconcile to the amount.** The reference builds cart lines for products, then **shipping**, **tax**, and **discount** lines so the line sum matches `payment.amount`. Send only positive-price lines.

### Response
```json
{ "status": "success", "message": "...", "data": { "payment_link": "https://pay.paythor.com/...", "...": "..." } }
```
- On success, take `data.payment_link` and render it in an iframe → [`03-iframe-and-postmessage.md`](./03-iframe-and-postmessage.md).
- On error, `status != "success"` → show `message`, do not proceed.

### Builder (generalized from `actionCreatePaymentLink`)
```
function createPaymentLink(adapter):
    cart = new Cart()
    for item in adapter.cartItems():     cart.add(CartItem(item.id, item.name, "product",  item.price, item.qty))
    if adapter.discount() > 0:           cart.add(CartItem("DSC-"+code, "Discount", "discount", adapter.discount(), 1))
    if adapter.shipping() > 0:           cart.add(CartItem("SHIP-1",   "Shipping", "shipping", adapter.shipping(), 1))
    for tax in adapter.taxes():          cart.add(CartItem("TAX-"+tax.code, tax.title, "tax", tax.amount, 1))

    payment = PaymentModel(amount=adapter.total(), currency=adapter.currency(),
                           method="creditcard", merchant_reference=adapter.orderId(),
                           return_url=adapter.returnUrl())
    payer   = Payer(adapter.billing(), ip=adapter.clientIp())
    order   = Order(cart=cart.items, shipping=adapter.shipping_info(), invoice=adapter.invoice())
    req     = PaymentRequest(payment, payer, order)
    return Payment.createPayment(req.toJson())     # POST /payment/create
```

## 2. Validate payment by token (server-side, after return)
When the browser returns with `?p_id=<processID>`, the server confirms with Paythor:
`GET /process/getbytoken/<processID>`.

### Response shape
```json
{ "status": "success", "data": {
    "transaction": { "status": "completed", "...": "..." },
    "process":     { "process_status": "completed", "amount": 100.50, "gateway": "garantibbva", "payment_token": "...", "result_message": "..." },
    "result":      { "status": "completed", "message": "..." }
} }
```

### Success rule (from `actionConfirmOrder`)
```
PAID ⟺ res.status == "success"
     AND transaction.status     == "completed"
     AND process.process_status == "completed"
     AND result.status          == "completed"   # WooCommerce checks all three; OpenCart checks transaction+process
```
On success:
- Mark the order paid (status = configured `order_status`, e.g. `processing`).
- If `process.amount > order.total` (commission added by gateway), add a **commission fee** line to reconcile totals (reference does exactly this).
- Record `process.payment_token` / `gateway` on the order.

On failure → set order `failed`, show `result.message` / `process.result_message`, redirect to checkout/failure.

## 3. Optional: get payment by token
The OpenCart core also exposes `GET /payment/getbytoken/<token>` (`Payment::getByToken`) for fetching the full payment object. Use for reconciliation/debugging.

## 4. Idempotency & safety
- Use your `merchant_reference` (order id) consistently so retries don't double-charge.
- **Always** validate server-side via `/process/getbytoken` before fulfilling — never trust the browser `postMessage`/redirect alone.
- Validate the return CSRF nonce and that the order belongs to the current user before confirming (reference verifies a WP nonce + ownership).
