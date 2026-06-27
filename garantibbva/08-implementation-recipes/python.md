# Recipe — Python (Architecture A + Paythor signer)

**Verified:** the hashing block below passes every golden vector (run the `__main__` self-test).

## 1. Hashing (`garanti_hash.py`)
```python
import hashlib

def _i(s): return s.encode("iso-8859-9")          # Latin-5 / Turkish
def sha1u(s):   return hashlib.sha1(_i(s)).hexdigest().upper()
def sha512u(s): return hashlib.sha512(_i(s)).hexdigest().upper()

def hashed_password(prov_password, terminal_id):
    return sha1u(prov_password + "0" + terminal_id)

def provisioning_hash(order_id, terminal_id, card_number, amount, currency, hp, version="512"):
    if version == "512":
        return sha512u(order_id + terminal_id + (card_number or "") + amount + currency + hp)
    return sha1u(order_id + terminal_id + amount + hp)              # legacy v0.01

def threed_form_hash(terminal_id, order_id, amount, currency, success_url, error_url,
                     txn_type, installment, store_key, hp, version="512"):
    inst = installment or ""
    if version == "512":
        return sha512u(terminal_id+order_id+amount+currency+success_url+error_url+txn_type+inst+store_key+hp)
    return sha1u(terminal_id+order_id+amount+success_url+error_url+txn_type+inst+store_key+hp)

def paythor_auth_hash(public_key, secret_key, timestamp, nonce):   # Architecture B
    return hashlib.sha256((public_key+secret_key+timestamp+str(nonce)).encode()).hexdigest()

if __name__ == "__main__":
    hp = hashed_password("123qweASD/", "30691297")
    assert hp == "BAF0BF326B0261A4288A7273F18674FF35E9826F"
    assert provisioning_hash("ORDER-20260627-0001","30691297","4824894728063019","100","949",hp)\
        .startswith("FDA761DA5644CCBF")
    assert threed_form_hash("30691297","ORDER-20260627-0001","100","949",
        "https://example.com/ok","https://example.com/fail","sales","","12345678",hp)\
        .startswith("E22B15B9B9206")
    assert paythor_auth_hash("pk_test_abc123","sk_test_xyz789","1719500000.123456",4821569)\
        == "19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49"
    print("ALL VECTORS OK")
```

## 2. Config (3 sources)
```python
import os, json
class Config:
    def __init__(self, overrides=None, file_path=None):
        o = overrides or {}
        f = json.load(open(file_path)) if file_path else {}
        def pick(k, env, default=None):
            return o.get(k) or f.get(k) or os.getenv(env) or default
        self.merchant_id = pick("merchantId","GARANTI_MERCHANT_ID")
        self.terminal_id = pick("terminalId","GARANTI_TERMINAL_ID")
        self.user_id     = pick("userId","GARANTI_USER_ID","PROVAUT")
        self.prov_user   = pick("provUser","GARANTI_PROV_USER","PROVAUT")
        self.password    = pick("password","GARANTI_PROV_PASSWORD")
        self.store_key   = pick("storeKey","GARANTI_STORE_KEY")
        self.mode        = pick("mode","GARANTI_MODE","TEST")
        self.currency    = pick("currency","GARANTI_CURRENCY","949")
        self.version     = pick("version","GARANTI_VERSION","512")
    def is_test(self): return self.mode == "TEST"
    def vpservlet(self):
        return ("https://sanalposprovtest.garantibbva.com.tr/VPServlet" if self.is_test()
                else "https://sanalposprov.garanti.com.tr/VPServlet")
    def gt3d(self):
        return ("https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine" if self.is_test()
                else "https://sanalposprov.garanti.com.tr/servlet/gt3dengine")
```

## 3. Amount helper
```python
from decimal import Decimal
def to_kurus(amount_major):                 # 1.00 -> "100"
    return str(int(Decimal(str(amount_major)) * 100))
```

## 4. Non-3D sale
```python
import requests
from xml.sax.saxutils import escape

def build_sale_xml(cfg, order_id, card_no, expire_mmyy, cvv, amount_major, email, ip, installment=""):
    amount = to_kurus(amount_major)
    hp = hashed_password(cfg.password, cfg.terminal_id)
    hd = provisioning_hash(order_id, cfg.terminal_id, card_no, amount, cfg.currency, hp, cfg.version)
    return f"""<?xml version="1.0" encoding="iso-8859-9"?>
<GVPSRequest>
  <Mode>{cfg.mode}</Mode><Version>{cfg.version}</Version>
  <Terminal><ProvUserID>{cfg.prov_user}</ProvUserID><HashData>{hd}</HashData>
    <UserID>{cfg.user_id}</UserID><ID>{cfg.terminal_id}</ID><MerchantID>{cfg.merchant_id}</MerchantID></Terminal>
  <Customer><IPAddress>{escape(ip)}</IPAddress><EmailAddress>{escape(email)}</EmailAddress></Customer>
  <Card><Number>{card_no}</Number><ExpireDate>{expire_mmyy}</ExpireDate><CVV2>{cvv}</CVV2></Card>
  <Order><OrderID>{escape(order_id)}</OrderID><GroupID/></Order>
  <Transaction><Type>sales</Type><InstallmentCnt>{installment}</InstallmentCnt>
    <Amount>{amount}</Amount><CurrencyCode>{cfg.currency}</CurrencyCode>
    <CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction>
</GVPSRequest>"""

def sale(cfg, **kw):
    xml = build_sale_xml(cfg, **kw)
    # current portal: application/xml ; legacy/compat: data=<xml> form-encoded
    r = requests.post(cfg.vpservlet(),
                      data=xml.encode("iso-8859-9"),
                      headers={"Content-Type": "application/xml; charset=ISO-8859-9"},
                      timeout=30, verify=True)
    return parse_response(r.content)

import xml.etree.ElementTree as ET
def parse_response(body):
    root = ET.fromstring(body)                       # disable entity expansion in stdlib by default
    resp = root.find("./Transaction/Response")
    code = resp.findtext("Code") if resp is not None else None
    return {
        "success": code == "00",
        "code": code,
        "message": resp.findtext("Message") if resp is not None else None,
        "retref": root.findtext("./Transaction/RetrefNum"),
        "authcode": root.findtext("./Transaction/AuthCode"),
        "raw": body,
    }
```

## 5. 3D Secure — build the auto-submit form
```python
from html import escape as h
def build_3d_form(cfg, order_id, amount_major, email, ip, callback_url, installment="", level="3D_PAY"):
    amount = to_kurus(amount_major)
    hp = hashed_password(cfg.password, cfg.terminal_id)
    sec = threed_form_hash(cfg.terminal_id, order_id, amount, cfg.currency,
                           callback_url, callback_url, "sales", installment, cfg.store_key, hp, cfg.version)
    fields = {
        "mode": cfg.mode, "apiversion": cfg.version, "secure3dsecuritylevel": level,
        "terminalprovuserid": cfg.prov_user, "terminaluserid": cfg.user_id,
        "terminalmerchantid": cfg.merchant_id, "terminalid": cfg.terminal_id,
        "orderid": order_id, "txntype": "sales", "txnamount": amount,
        "txncurrencycode": cfg.currency, "txninstallmentcount": installment,
        "successurl": callback_url, "errorurl": callback_url,
        "customeremailaddress": email, "customeripaddress": ip, "lang": "tr",
        "secure3dhash": sec,
        # add cardnumber/cardexpiredatemonth/.../cardcvv2 ONLY for 3D_FULL/3D_HALF
    }
    inputs = "".join(f'<input type="hidden" name="{h(k)}" value="{h(str(v))}">' for k, v in fields.items())
    return (f'<!doctype html><html><body onload="document.forms[0].submit()">'
            f'<form method="post" action="{h(cfg.gt3d())}">{inputs}'
            f'<noscript><input type="submit" value="Continue"></noscript></form></body></html>')
```

## 6. 3D callback → provision (Flask example)
```python
from flask import request

ACCEPTED_MDSTATUS = {"1"}     # strict; reference uses {"1","2","3","4"}

def verify_callback_hash(post, store_key, version="512"):
    hp_list = (post.get("hashparams") or "").split(":")
    if not hp_list or not post.get("hashparams"):
        return False
    digest = "".join(post.get(name, "") for name in hp_list) + store_key
    expected = (sha512u if version == "512" else sha1u)(digest)
    return expected == (post.get("hash") or "")

@app.post("/garanti/callback")
def callback():
    p = request.form
    if not verify_callback_hash(p, cfg.store_key, cfg.version):
        return "hash mismatch", 400
    if p.get("mdstatus") not in ACCEPTED_MDSTATUS:
        return f"3D failed: {p.get('mdstatus')}", 402
    # provision with empty card + Secure3D block
    amount = p.get("txnamount"); order_id = p.get("oid") or p.get("orderid")
    hp = hashed_password(cfg.password, cfg.terminal_id)
    hd = provisioning_hash(order_id, cfg.terminal_id, "", amount, cfg.currency, hp, cfg.version)
    xml = f"""<?xml version="1.0" encoding="iso-8859-9"?>
<GVPSRequest><Mode>{cfg.mode}</Mode><Version>{cfg.version}</Version>
 <Terminal><ProvUserID>{cfg.prov_user}</ProvUserID><HashData>{hd}</HashData>
  <UserID>{cfg.user_id}</UserID><ID>{cfg.terminal_id}</ID><MerchantID>{cfg.merchant_id}</MerchantID></Terminal>
 <Customer><IPAddress>{p.get('customeripaddress','')}</IPAddress><EmailAddress>{p.get('customeremailaddress','')}</EmailAddress></Customer>
 <Card><Number></Number><ExpireDate></ExpireDate><CVV2></CVV2></Card>
 <Order><OrderID>{order_id}</OrderID><GroupID></GroupID></Order>
 <Transaction><Type>{p.get('txntype','sales')}</Type><InstallmentCnt>{p.get('txninstallmentcount','')}</InstallmentCnt>
  <Amount>{amount}</Amount><CurrencyCode>{p.get('txncurrencycode', cfg.currency)}</CurrencyCode>
  <CardholderPresentCode>13</CardholderPresentCode><MotoInd>N</MotoInd>
  <Secure3D><AuthenticationCode>{p.get('cavv','')}</AuthenticationCode><SecurityLevel>{p.get('eci','')}</SecurityLevel>
   <TxnID>{p.get('xid','')}</TxnID><Md>{p.get('md','')}</Md></Secure3D></Transaction></GVPSRequest>"""
    r = requests.post(cfg.vpservlet(), data=xml.encode("iso-8859-9"),
                      headers={"Content-Type":"application/xml; charset=ISO-8859-9"}, timeout=30, verify=True)
    res = parse_response(r.content)
    return ("OK" if res["success"] else f"declined {res['code']}")
```

## 7. Paythor (Architecture B) signed request
```python
import time, random, requests
def paythor_call(base, public_key, secret_key, method, path, params=None):
    ts = f"{time.time():.6f}"; nonce = random.randint(1000000, 9999999)
    h = paythor_auth_hash(public_key, secret_key, ts, nonce)
    headers = {"Content-Type":"application/json",
               "Authorization": f"ApiKeys {public_key}:{h}",
               "X-Timestamp": ts, "X-Nonce": str(nonce)}
    r = requests.request(method, base+path, headers=headers,
                         json=params if method=="POST" else None, timeout=30, verify=True)
    return r.json()

# create:  paythor_call(base, pk, sk, "POST", "/payment/create", body)
# validate: paythor_call(base, pk, sk, "GET", f"/process/getbytoken/{token}")
```
