# Architecture B — Authentication & request signing (Paythor)

Every call to `api.paythor.com` is signed with a **per-request SHA-256 hash** of `publicKey + secretKey + timestamp + nonce`, sent as an `ApiKeys` Authorization header plus `X-Timestamp` and `X-Nonce`.

## 1. The algorithm (exact, from `ApiClient`)
```
timestamp = high-resolution current time   # PHP: microtime(true) → e.g. "1719500000.123456"
nonce     = random integer in [1000000, 9999999]
hash      = SHA256( publicKey + secretKey + timestamp + nonce )    # lowercase hex
```
Headers on every request:
```
Content-Type: application/json
Authorization: ApiKeys <publicKey>:<hash>
X-Timestamp: <timestamp>
X-Nonce: <nonce>
```
> `timestamp` and `nonce` are sent in the clear so the server can recompute the same `hash` using its copy of `secretKey`. The `secretKey` itself is **never** transmitted. Recompute a **fresh** hash/timestamp/nonce for **every** request.

## 2. Golden vector (verifiable)
```
publicKey = pk_test_abc123
secretKey = sk_test_xyz789
timestamp = 1719500000.123456
nonce     = 4821569

SHA256("pk_test_abc123" + "sk_test_xyz789" + "1719500000.123456" + "4821569")
  = 19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49

Authorization: ApiKeys pk_test_abc123:19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49
```
Python check:
```python
import hashlib
h = hashlib.sha256(("pk_test_abc123"+"sk_test_xyz789"+"1719500000.123456"+"4821569").encode()).hexdigest()
assert h == "19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49"
```

## 3. Language-agnostic signer
```
function signedHeaders(publicKey, secretKey):
    ts    = now_high_resolution_seconds_as_string()
    nonce = random_int(1000000, 9999999)
    hash  = sha256_hex(publicKey + secretKey + ts + str(nonce))
    return {
      "Content-Type": "application/json",
      "Authorization": "ApiKeys " + publicKey + ":" + hash,
      "X-Timestamp": ts,
      "X-Nonce": str(nonce)
    }
```
- `ts` format: a Unix epoch seconds value with sub-second fraction as a string (mirror `microtime(true)`). If your server rejects, try plain integer epoch — but match the PHP behavior first (float seconds).
- `nonce`: 7-digit integer is what the reference uses; the server only needs it to match the hash input.

## 4. Sending a request (from `ApiClient::call`)
```
function call(method, path, params):
    headers = signedHeaders(publicKey, secretKey)
    body = (method == "POST") ? json(params) : null
    resp = http.request(method, baseUrl + path, headers, body)
    if resp.transport_error: return "Error:" + message
    parsed = jsonDecode(resp.body)
    if parsed == null: return apiResponse.getError()   # "Invalid JSON response"
    return parsed                                       # the decoded JSON object
```
- `GET` → no body. `POST` → JSON body.
- The reference returns the **decoded JSON** on success, or an error string/`getError()` on failure. Wrap this in a proper Result type in your port.

## 5. Panel login / key check
`POST /check/accesstoken` with `{ "accesstoken": "<token>" }` validates the panel session/keys. Used by the admin "connect" step (`actionCheckApiKeys`). Save keys first (`actionSaveApiKeys` → store `public_key`/`secret_key`), then verify.

## 6. Security notes
- **SecretKey is server-side only.** Never ship it to the browser or embed in client JS.
- Hashes are single-use (fresh timestamp+nonce each call) → resistant to replay if the server enforces timestamp freshness + nonce uniqueness.
- Always use HTTPS with cert verification.
