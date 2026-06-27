# 90 — Source mapping (which file proves which claim)

This documentation was derived from four reference projects plus the official portal. Use this map to audit any claim against its source.

## Reference projects analyzed
| Project | Architecture | Role | Notes |
|---|---|---|---|
| `garantipos-master/` | A (Direct GVPS) | legacy SHA-1 / v0.01 reference | 2017; creditcard + GarantiPay; **anti-patterns**: TLS off, mdStatus slip |
| `GarantiSanalPos-master/` | A (Direct GVPS) | modern OOP SHA-1 reference | Config/Client/Models/Enums; recurring; correct TLS |
| `garanti-payment-gateway-for-woocommerce/` (v2.1.0) | B (Paythor PSP) | WordPress/WooCommerce adapter | Eticsoft core + WP adapter |
| `garantibbva-opencart4-module-0.1.2/` | B (Paythor PSP) | OpenCart 4 adapter | **same core**, OpenCart adapter |
| Official: <https://dev.garantibbva.com.tr/api-katalog> | A | authoritative current spec (v512/SHA-512) | 45 documented APIs |

## Architecture A claims → source
| Claim | Source |
|---|---|
| VPServlet / gt3dengine endpoints | `GarantiSanalPos-master/src/Config.php`; official 3D pages |
| Encoding ISO-8859-9, `Version 512`, `application/xml` | official `/sanalpos-satis-pesin-3dsiz`, `/sanalpos-satis-pesin-3dli` |
| HashedPassword = UPPER(SHA1(pwd+"0"+terminal)) | `GarantiSanalPos-master` `generateSecurityHash`; `garantipos-master`; official |
| Non-3D HashData = SHA512(OrderID+TerminalID+CardNumber+Amount+Currency+HashedPassword) | official `/sanalpos-satis-pesin-3dsiz` |
| 3D secure3dhash = SHA512(Terminal+Order+Amount+Currency+Success+Error+Type+Installment+StoreKey+HashedPassword) | official `/sanalpos-satis-pesin-3dli` |
| Legacy v0.01 SHA-1 3D hash (no currency) | `garantipos-master` `redirect_for_payment`; `GarantiSanalPos-master` `generateSecurityHash` |
| Legacy provision hash SHA1(Order+Terminal+Amount+HashedPassword) | `garantipos-master` `creditcardpay_callback` |
| 3D provisioning: empty card + `<Secure3D>`, CardholderPresentCode 13 | `garantipos-master`; `GarantiSanalPos-master/prepare3DPaymentXml`; official |
| mdStatus meanings | `garantipos-master` `$strMDStatuses` |
| GVPSResponse fields & `Code=="00"` | official `/sanalpos-satis-pesin-3dsiz`; `GarantiSanalPos-master/parseXmlResponse` |
| Currency codes 949/840/978/826/392/643 | `GarantiSanalPos-master/Enum/Currency.php` |
| Transaction types sales/preauth/postauth/void/refund/orderinq | `GarantiSanalPos-master/Enum/TransactionType.php`; official catalog + refund/void/query pages |
| void needs OriginalRetrefNum, same-day | official `/sanalpos-iptal-iptal-3dsiz` |
| refund via PROVRFN | official `/sanalpos-iade-iade-3dsiz` |
| orderinq fields | official `/sanalpos-sorgulama-siparis-sorgulama` |
| Recurring `<Recurring>` block | `GarantiSanalPos-master` (recurring); official recurring pages |
| Response hash SHA1(Code+RetrefNum+AuthCode+ProvDate+OrderID+HashedPassword) | official `/sanalpos-satis-pesin-3dsiz` |
| GarantiPay base64(raw SHA1) callback | `garantipos-master/garantipay_callback` |

## Architecture B claims → source
| Claim | Source |
|---|---|
| Base URL api.paythor.com | `…/Eticsoft/Sanalpospro/ApiClient.php` (both modules) |
| ApiKeys auth = SHA256(pub+secret+microtime+rand), X-Timestamp/X-Nonce | `ApiClient::setHash`/`setHeaders` (both) |
| `POST /payment/create`, `GET /process/getbytoken/{t}` | `…/Sanalpospro/Payment.php` (both) |
| `GET /payment/getbytoken/{t}` | OpenCart `Payment::getByToken` |
| `POST /check/accesstoken` | `InternalApi::actionCheckApiKeys` (both) |
| Request models payment/payer/order/cart/invoice/shipping/address | `…/Common/Models/*` (both) |
| amount = decimal major units, currency alpha | `PaymentModel`, `actionCreatePaymentLink` |
| cart line types product/shipping/tax/discount | `actionCreatePaymentLink` (both) |
| success rule (transaction+process+result completed) | `InternalApi::actionConfirmOrder` (WooCommerce all three; OpenCart transaction+process) |
| commission fee reconciliation | `receipt_page` (WC) / `addCommissionFeeToTotal` (OC) |
| iframe sandbox + postMessage origin pay.paythor.com | `templates/checkout/payment-iframe.php` + `assets/js/checkout.js` |
| postMessage payloads (tdsForm/isSuccess/error) | `assets/js/checkout.js` |
| CSRF: WP nonce `xfvv` / OpenCart `xfvv`+Referer | `garantibbva.php` `gbbva_internal_api_request`; `catalog/controller/api/garantibbvaiapi.php` |
| Adapter contract (config/cart/order/ajax) | `EticConfig`/`EticTools` (WC vs OC differences) |
| Installment matrix + price formula + card families | `templates/installment_theme/modern.php`; OpenCart installments twig + controller |

## Golden vectors
Computed with Python `hashlib` over ISO-8859-9 using the public TEST credentials; see [`03-architecture-A-direct-gvps/02-hashing.md`](./03-architecture-A-direct-gvps/02-hashing.md) §5 and [`04-architecture-B-paythor-psp/01-auth-and-hashing.md`](./04-architecture-B-paythor-psp/01-auth-and-hashing.md) §2. They are reproducible — rerun the embedded scripts to confirm.

## Official catalog (long tail not fully expanded here)
45 APIs at <https://dev.garantibbva.com.tr/api-katalog>: sales (peşin/taksitli/önotorizasyon/puanlı/çoklu para/DCC/ortak kart/vadeli, each 3D & non-3D), recurring (fixed/variable × 3D/non-3D), void/refund (full/partial), preauth-close, queries (order/order-detail/date-range/bonus), extra-field transmission (address/custom/product), and open-source modules (OpenCart/WordPress/PrestaShop). Each is a `Type`+extra-element variation of the documented envelope.
