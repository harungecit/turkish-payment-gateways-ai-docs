# 02 — Credentials & Configuration (admin panel / .env / config file)

The user explicitly requires that credentials be read from **one of three sources**: an **admin settings panel**, a **`.env` file**, or a **config file**. Implement all three behind **one interface** so the rest of the code never cares where a value came from.

---

## 1. What credentials are needed (per architecture)

### Architecture A — Direct GVPS
| Key | Example / value | Notes |
|---|---|---|
| `GARANTI_MERCHANT_ID` | `7000679` | `<MerchantID>` |
| `GARANTI_TERMINAL_ID` | `30691297` | `<ID>`; also used (zero-padded) in HashedPassword |
| `GARANTI_USER_ID` | `PROVAUT` or MerchantID | `<UserID>` |
| `GARANTI_PROV_USER` | `PROVAUT` | `<ProvUserID>` for sales; `PROVRFN` for void/refund; `PROVOOS` for 3D/GarantiPay |
| `GARANTI_PROV_PASSWORD` | `123qweASD/` | provision password → HashedPassword |
| `GARANTI_STORE_KEY` | `12345678` | 3D StoreKey |
| `GARANTI_MODE` | `TEST` / `PROD` | environment |
| `GARANTI_CURRENCY` | `949` | default ISO numeric currency |
| `GARANTI_CALLBACK_URL` | `https://shop/callback` | 3D success/error URL |

### Architecture B — Paythor PSP
| Key | Example | Notes |
|---|---|---|
| `GARANTIBBVA_PUBLIC_KEY` | `pk_live_...` | PSP public key |
| `GARANTIBBVA_SECRET_KEY` | `sk_live_...` | PSP secret key (never expose to browser) |
| `GARANTIBBVA_ORDER_STATUS` | `processing` | order status after success |
| `GARANTIBBVA_INSTALLMENTS` | JSON | per-card installment config |
| `GARANTIBBVA_PAYMENTPAGETHEME` | `classic`/`modern` | installment table theme |
| `GARANTIBBVA_CURRENCY_CONVERT` | `yes`/`no` | currency conversion toggle |

> In the reference WooCommerce plugin these are WP `options` (`get_option`/`update_option`); in OpenCart they are `setting/setting` rows (`payment_garantibbva_*`). Both are just a key→value store.

---

## 2. The one interface (pseudocode — port to any language)

```
interface CredentialStore {
    get(key, default = null) -> string
    set(key, value) -> void        // optional; admin panel writes
    all() -> map
}
```

### Resolution order (recommended)
For each key, resolve in this priority and stop at the first hit:

```
1. Admin panel value (DB/options)      // highest: lets non-devs change it live
2. Environment variable (.env)         // 12-factor deploys / CI / containers
3. Config file (config.json / yaml)    // committed defaults / on-prem
4. Hardcoded safe default              // only for non-secrets (Mode=TEST, currency=949)
```

> Secrets (passwords, StoreKey, SecretKey) must **never** have a hardcoded default and must never be logged.

---

## 3. Source 1 — Admin settings panel

The reference modules expose a panel and **persist** values via the config store:

- **WooCommerce:** `InternalApi::actionSaveApiKeys` → `EticConfig::set('GARANTIBBVA_PUBLIC_KEY', ...)` → `update_option`.
- **OpenCart:** `actionSaveApiKeys` → `EticConfig::set('public_key', ...)` → `setting/setting`.

Pattern for your own admin panel:
1. A settings form (text inputs for each credential; mask secrets, show only last 4).
2. On save, validate then `store.set(key, value)`.
3. A **"Test connection"** button that performs a cheap authenticated call (Arch. B: `POST /check/accesstoken`; Arch. A: a `orderinq` or a 1.00 TL test sale) and reports success/failure.
4. Never echo secrets back to the page after save.

```
// On settings save (any framework)
store.set('GARANTI_MERCHANT_ID', form.merchantId)
store.set('GARANTI_PROV_PASSWORD', form.provPassword)   // encrypt at rest if possible
store.set('GARANTI_STORE_KEY', form.storeKey)
store.set('GARANTI_MODE', form.mode in ['TEST','PROD'] ? form.mode : 'TEST')
```

---

## 4. Source 2 — `.env` file

The `GarantiSanalPos-master` Config falls back to `env()` when an array key is absent:

```
GARANTI_MERCHANT_ID=""
GARANTI_TERMINAL_ID=""
GARANTI_USER_ID="PROVAUT"
GARANTI_PROV_USER="PROVAUT"
GARANTI_PROV_PASSWORD=""
GARANTI_STORE_KEY=""
GARANTI_MODE="TEST"
GARANTI_CURRENCY="949"
GARANTI_CALLBACK_URL="https://yourshop.example/garanti/callback"

# Architecture B
GARANTIBBVA_PUBLIC_KEY=""
GARANTIBBVA_SECRET_KEY=""
GARANTIBBVA_ORDER_STATUS="processing"
```

- Load with your language's dotenv loader (`dotenv`, `python-dotenv`, `godotenv`, `DotNetEnv`, etc.).
- **Never commit** a populated `.env`. Commit `.env.example` with empty values.

---

## 5. Source 3 — config file

```jsonc
// garanti.config.json
{
  "mode": "TEST",
  "architecture": "A",           // "A" = direct GVPS, "B" = paythor
  "direct": {
    "merchantId": "7000679",
    "terminalId": "30691297",
    "userId": "PROVAUT",
    "provUser": "PROVAUT",
    "provPassword": "ENV:GARANTI_PROV_PASSWORD",  // indirect → pull from env, keep secret out of file
    "storeKey": "ENV:GARANTI_STORE_KEY",
    "currency": 949,
    "callbackUrl": "https://yourshop.example/garanti/callback"
  },
  "paythor": {
    "publicKey": "ENV:GARANTIBBVA_PUBLIC_KEY",
    "secretKey": "ENV:GARANTIBBVA_SECRET_KEY"
  }
}
```

> Best practice: keep **non-secret** structure in the config file and **indirect secrets to env** (the `ENV:` convention above), so the file can be committed while secrets stay out.

---

## 6. Reference Config implementation (from `GarantiSanalPos-master`, generalized)

```
class Config:
    def __init__(self, overrides: dict):
        # array value wins, else fall back to env
        self.merchantId  = overrides.get('merchantId')  or env('GARANTI_MERCHANT_ID')
        self.terminalId  = overrides.get('terminalId')  or env('GARANTI_TERMINAL_ID')
        self.userId      = overrides.get('userId')      or env('GARANTI_USER_ID')
        self.password    = overrides.get('password')    or env('GARANTI_PROV_PASSWORD')
        self.storeKey    = overrides.get('storeKey')    or env('GARANTI_STORE_KEY')
        self.mode        = overrides.get('mode')        or env('GARANTI_MODE') or 'TEST'
        self.callbackUrl = overrides.get('callbackUrl') or env('GARANTI_CALLBACK_URL')

    def is_test(self): return self.mode == 'TEST'
    def api_url(self):  return TEST_VPSERVLET if self.is_test() else PROD_VPSERVLET
    def tds_url(self):  return TEST_GT3D if self.is_test() else PROD_GT3D
```

This single object is then handed to the payment client. Do the equivalent in your language.

---

## 7. Validation checklist before any payment

- [ ] All required keys present and non-empty (fail fast with a clear error).
- [ ] `mode` is exactly `TEST` or `PROD`.
- [ ] `currency` is a valid ISO numeric code.
- [ ] Secrets are not logged and not exposed to the browser.
- [ ] In production, `mode == PROD` and URLs point to prod hosts.
