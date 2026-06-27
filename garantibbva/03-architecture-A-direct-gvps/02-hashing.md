# Architecture A — Hashing (CRITICAL) — SecurityData & HashData

> **This is the #1 cause of integration failure.** Implement it exactly, then verify against the **golden vectors** at the bottom **before writing any payment code**. If your hash doesn't match the vector byte-for-byte, nothing else will work.

There are **two protocol versions** in the wild. Detect which your terminal uses from the `<Version>` value you were told to send:

- **Version `512` → SHA-512** (current; documented on dev.garantibbva.com.tr). **Use this unless told otherwise.**
- **Version `v0.01` → SHA-1** (legacy; what the PHP reference projects implement).

The **intermediate `HashedPassword` is computed with SHA-1 in both versions.** Only the *final* hash algorithm differs.

All hashing is done over **ISO-8859-9**-encoded bytes. All final hashes are **UPPERCASE hex**.

---

## 1. Step 0 — HashedPassword (a.k.a. SecurityData) — both versions

```
HashedPassword = UPPERCASE( SHA1( ProvisionPassword + "0" + TerminalID ) )
```

- `"0" + TerminalID` is the terminal id zero-padded to 9 digits (an 8-digit terminal `30691297` becomes `030691297`). The reference code literally prepends `"0"`.
- Encoding: ISO-8859-9.

> Reference proof: `GarantiSanalPos-master` → `sha1(password . 0 . terminalId)`; `garantipos-master` → `sha1(provUserPassword . ("0".terminalID))`. Official portal → `SHA1(ProvisionPassword + "0" + TerminalID)`. All identical.

---

## 2. Version 512 (current, SHA-512)

### 2a. Provisioning HashData (non-3D sale, void, refund, preauth, postauth, orderinq)
```
HashData = UPPERCASE( SHA512(
    OrderID + TerminalID + CardNumber + Amount + CurrencyCode + HashedPassword
) )
```
- `CardNumber` is the PAN for a non-3D **sale**; it is **empty string** for **void / refund / orderinq / 3D-provisioning** (no card in those).
- `Amount` is kuruş (e.g. `100`). `CurrencyCode` is numeric (e.g. `949`).

### 2b. 3D form hash (`secure3dhash`, posted to gt3dengine)
```
secure3dhash = UPPERCASE( SHA512(
    TerminalID + OrderID + Amount + CurrencyCode +
    SuccessURL + ErrorURL + TransactionType +
    InstallmentCount + StoreKey + HashedPassword
) )
```
- `InstallmentCount` is the digits string or empty for single payment.
- `StoreKey` (3D key) is included **here** (it is *not* in the provisioning HashData).

### 2c. 3D callback response verification (incoming)
The bank posts `hash` + `hashparams` (colon-delimited ordered field names) + `hashparamsval`. To verify:
```
ordered = [ postData[name] for name in hashparams.split(":") ]
digest  = concat(ordered) + StoreKey
expected = UPPERCASE( SHA512( digest ) )      // ISO-8859-9
valid = (expected == postData["hash"])
```
Reject the callback if `hashparams` is empty or `expected != hash`.

### 2d. Non-3D response hash verification (optional but recommended)
```
expected = SHA1( ResponseCode + RetrefNum + AuthCode + ProvDate + OrderID + HashedPassword )
```
Compare to `<Transaction><HashData>` in the response.

---

## 3. Version v0.01 (legacy, SHA-1) — as implemented in the PHP reference projects

Use only if your terminal is provisioned for `v0.01`.

### 3a. 3D form hash (`secure3dhash`)
```
secure3dhash = UPPERCASE( SHA1(
    TerminalID + OrderID + Amount +
    SuccessURL + ErrorURL + TransactionType +
    InstallmentCount + StoreKey + HashedPassword
) )
```
> Note vs v512: **SHA-1 not SHA-512**, and **no `CurrencyCode`** in the concatenation. (`GarantiSanalPos-master` includes `InstallmentCount` only when non-empty; when empty it is simply omitted from the string — same as concatenating an empty string.)

### 3b. 3D provisioning HashData (after callback)
`garantipos-master` uses a **shorter** form for the post-3D provisioning:
```
HashData = UPPERCASE( SHA1( OrderID + TerminalID + Amount + HashedPassword ) )
```

### 3c. GarantiPay callback verification (legacy)
```
ordered = [ postData[lower(name)] for name in hashparams.split(":") ]
digest  = concat(ordered) + StoreKey
expected = base64( raw_sha1( digest ) )       // note: base64 of RAW (binary) sha1
valid = (expected == postData["hash"])
```
> This is a *different* encoding (base64 of binary SHA-1) used by the GarantiPay/OOS flow in `garantipos-master`. Don't confuse it with the hex hashes above.

---

## 4. Reference pseudocode (version-aware)

```
function hashedPassword(provPassword, terminalId):
    return upperHex(sha1_iso88599(provPassword + "0" + terminalId))

function provisioningHash(version, orderId, terminalId, cardNumber, amount, currency, hp):
    s = orderId + terminalId + (cardNumber or "") + amount + currency + hp
    return version == "512" ? upperHex(sha512_iso88599(s))
                            : upperHex(sha1_iso88599(orderId + terminalId + amount + hp))  // legacy 3b

function threeDFormHash(version, terminalId, orderId, amount, currency, successUrl, errorUrl, type, installment, storeKey, hp):
    if version == "512":
        s = terminalId+orderId+amount+currency+successUrl+errorUrl+type+(installment or "")+storeKey+hp
        return upperHex(sha512_iso88599(s))
    else:  // v0.01
        s = terminalId+orderId+amount+successUrl+errorUrl+type+(installment or "")+storeKey+hp
        return upperHex(sha1_iso88599(s))
```

> **Encoding tip per language:** ISO-8859-9 ≈ Latin-5. For ASCII-only inputs (digits, ASCII URLs, hex passwords) the bytes are identical to UTF-8/ASCII, so the encoding only matters when a field contains Turkish characters (ç, ğ, ı, ş, ö, ü, İ). Card numbers, amounts, currency codes, hex hashes are ASCII — but **always** encode as ISO-8859-9 to be safe with names/URLs.

---

## 5. GOLDEN TEST VECTORS (verify your implementation against these)

All vectors use the **public GarantiBBVA TEST credentials**:

```
MerchantID        = 7000679
TerminalID        = 30691297   (→ "0"+id = "030691297")
ProvisionPassword = 123qweASD/
StoreKey          = 12345678
```

### 5a. HashedPassword (both versions)
```
input  = "123qweASD/" + "0" + "30691297"   →  "123qweASD/030691297"
SHA1 → UPPER:
HashedPassword = BAF0BF326B0261A4288A7273F18674FF35E9826F
```

### 5b. Version 512 — Non-3D sale HashData
```
OrderID    = ORDER-20260627-0001
CardNumber = 4824894728063019
Amount     = 100
Currency   = 949
concat = OrderID + TerminalID + CardNumber + Amount + Currency + HashedPassword
       = "ORDER-20260627-000130691297482489472806301910094 9..." (see exact below)
exact  = "ORDER-20260627-0001" + "30691297" + "4824894728063019" + "100" + "949" + "BAF0BF326B0261A4288A7273F18674FF35E9826F"
SHA512 → UPPER:
HashData = FDA761DA5644CCBF9195F54C732B1D7CB7BC80DB28EEE8A2847680F670019358B9DECE238358E4EE0ACF8BC1304064195B100B6D6CA68A9EB9BA238BCBB82BFA
```

### 5c. Version 512 — 3D `secure3dhash`
```
OrderID    = ORDER-20260627-0001
Amount     = 100 ; Currency = 949 ; Type = sales
SuccessURL = https://example.com/ok
ErrorURL   = https://example.com/fail
StoreKey   = 12345678
concat = TerminalID+OrderID+Amount+Currency+SuccessURL+ErrorURL+Type+Installment+StoreKey+HashedPassword

Installment = "" (single payment):
secure3dhash = E22B15B9B920649BC372B1EA1294B387CAFD88FF9C07FBAC6E423654FE98543ADC3FA5C3CB673BCD3434CE4B4018E751D1775401671605F95DE4ACA19DF3F87A

Installment = "3":
secure3dhash = D6BFD19330593C98E08D5342AB58F44373776AC15902E347A268B1829CE30BAF135F751607F4D63778DC90E57BAE82712DD03D435BC54EA8F34A8643845373FC
```

### 5d. Version v0.01 (legacy SHA-1) — for terminals on the old version
Uses a slightly different test terminal in the legacy reference (`30691298`). HashedPassword for that terminal:
```
input = "123qweASD/" + "0" + "30691298"
HashedPassword(legacy) = 1639636D00AB5EF0B3CE073BB222BFAAC2C2C38D

3D secure3dhash (SHA-1, no currency in concat):
concat = "30691298"+"ORDER-20260627-0001"+"100"+"https://example.com/callback"+"https://example.com/callback"+"sales"+""+"12345678"+"1639636D00AB5EF0B3CE073BB222BFAAC2C2C38D"
secure3dhash = A8B2FA698879C256CD1F0B0556480B2D701A3B94

with Installment="3":
secure3dhash = E0FF97A2CED0297763966126AA1945535E21B4D2

legacy provisioning HashData = UPPER(SHA1(OrderID+TerminalID+Amount+HashedPassword))
  = 23320C15D4A48AED35E933FC0043177F0EDF009C
```

### 5e. How to self-check (Python, runnable)
```python
import hashlib
def sha1u(s):   return hashlib.sha1(s.encode('iso-8859-9')).hexdigest().upper()
def sha512u(s): return hashlib.sha512(s.encode('iso-8859-9')).hexdigest().upper()

hp = sha1u("123qweASD/" + "0" + "30691297")
assert hp == "BAF0BF326B0261A4288A7273F18674FF35E9826F"

non3d = sha512u("ORDER-20260627-0001"+"30691297"+"4824894728063019"+"100"+"949"+hp)
assert non3d.startswith("FDA761DA5644CCBF")

tds = sha512u("30691297"+"ORDER-20260627-0001"+"100"+"949"+
              "https://example.com/ok"+"https://example.com/fail"+"sales"+""+"12345678"+hp)
assert tds.startswith("E22B15B9B9206")
print("OK")
```

> If these asserts pass in your port, your hashing is correct. **Do not proceed until they pass.**
