# Architecture B — Hosted iframe & postMessage result protocol

The hosted payment page (`pay.paythor.com`) runs inside an **iframe** on your checkout. It communicates the result to your page via `window.postMessage`. Your parent JS reacts and triggers the server-side validation.

## 1. Rendering the iframe
```html
<div id="payment-iframe-container">
  <div class="iframe-header"><button onclick="this.closest('#payment-iframe-container').remove()">×</button></div>
  <div class="loading">Loading payment page…</div>
  <iframe
    src="{{payment_link}}"
    sandbox="allow-scripts allow-top-navigation allow-same-origin allow-forms"
    allow="payment"
    frameborder="0"
    onload="document.querySelector('.loading').style.display='none'"></iframe>
</div>
```
- `sandbox` must include `allow-scripts allow-same-origin allow-forms allow-top-navigation` (the last lets a bank 3D page take over the top window when needed).
- `allow="payment"` enables the Payment Request API inside the frame.

## 2. postMessage protocol (parent listener)
The hosted page posts messages with **origin `https://pay.paythor.com`**. **Always check `event.origin`** before acting.

```js
window.addEventListener("message", function (event) {
  if (event.origin !== "https://pay.paythor.com") return;   // SECURITY: verify origin

  const d = event.data;

  // (a) The frame needs the parent to submit a bank 3D form at top level
  if (d.type === "opensource" && d.tdsForm && d.form_selector_id === "three_d_form") {
    const wrapper = document.createElement("div");
    wrapper.innerHTML = d.tdsForm;          // a full <form id="three_d_form">…</form>
    document.body.appendChild(wrapper);
    document.getElementById("three_d_form").submit();
    return;
  }

  // (b) Success → server-side validate using processID
  if (d.isSuccess) {
    window.location.href = RETURN_URL + "&p_id=" + encodeURIComponent(d.processID);
    return;
  }

  // (c) Error → show message
  if (d.error) {
    showError(d.error);
  }
}, false);
```

### Message payloads observed
| `event.data` | Meaning | Parent action |
|---|---|---|
| `{ type:"opensource", tdsForm:"<form…>", form_selector_id:"three_d_form" }` | bank 3D form to run at top level | inject + submit the form |
| `{ isSuccess:true, processID:"<token>" }` | payment succeeded | redirect to `return_url&p_id=<token>` |
| `{ error:"<message>" }` | payment failed | display error in the frame container |

## 3. Why redirect with `p_id`
The `processID` becomes the `p_id` query param on your `return_url`. Your server's return handler reads `p_id` and calls `GET /process/getbytoken/<p_id>` to **authoritatively** confirm the payment (see [`02-create-and-validate-payment.md`](./02-create-and-validate-payment.md) §2). The postMessage is just a UX trigger — the **truth** is the server-side token validation.

## 4. Wiring (reference: WooCommerce `process_payment` + `checkout.js`)
1. `process_payment()` calls the internal API `CreatePaymentLink`, gets `payment_link`, returns `{ result:"success", iframe_html, redirect_url }`.
2. The checkout JS appends `iframe_html` on `checkout_place_order_success`.
3. The `message` listener above handles 3D + success/error.
4. On success → browser navigates to `redirect_url + "&p_id=" + processID`.
5. The server **receipt/return** handler validates by token and finalizes the order.

## 5. CSRF / endpoint protection (internal AJAX)
The module's internal API (create link / confirm) is protected:
- **WooCommerce:** WP nonce `xfvv` (`check_ajax_referer('gbbva_internal_api_request','iapi_xfvv')`).
- **OpenCart:** a config-stored `xfvv` nonce **and** a same-host `HTTP_REFERER` check (rejects cross-origin calls with `403`).

Reproduce equivalent CSRF protection on your own internal endpoints.
