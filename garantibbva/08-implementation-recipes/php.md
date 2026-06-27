# Recipe — PHP (Architecture A + Paythor signer)

PHP is the language of all four reference projects, so this mirrors them while fixing the anti-patterns (TLS on, escaping, version-aware hashing).

## 1. Hashing (`GarantiHash.php`)
```php
<?php
final class GarantiHash {
    // ISO-8859-9 note: for ASCII inputs identical to UTF-8. Convert names/URLs if they contain TR chars:
    private static function i(string $s): string {
        return mb_convert_encoding($s, 'ISO-8859-9', 'UTF-8');
    }
    public static function sha1u(string $s): string  { return strtoupper(sha1(self::i($s))); }
    public static function sha512u(string $s): string{ return strtoupper(hash('sha512', self::i($s))); }

    public static function hashedPassword(string $provPassword, string $terminalId): string {
        return self::sha1u($provPassword . '0' . $terminalId);
    }
    public static function provisioning(string $orderId, string $terminalId, string $cardNumber,
                                        string $amount, string $currency, string $hp, string $version='512'): string {
        return $version === '512'
            ? self::sha512u($orderId.$terminalId.$cardNumber.$amount.$currency.$hp)
            : self::sha1u($orderId.$terminalId.$amount.$hp);                 // legacy v0.01
    }
    public static function threeDForm(string $terminalId, string $orderId, string $amount, string $currency,
                                      string $successUrl, string $errorUrl, string $type, string $installment,
                                      string $storeKey, string $hp, string $version='512'): string {
        return $version === '512'
            ? self::sha512u($terminalId.$orderId.$amount.$currency.$successUrl.$errorUrl.$type.$installment.$storeKey.$hp)
            : self::sha1u($terminalId.$orderId.$amount.$successUrl.$errorUrl.$type.$installment.$storeKey.$hp);
    }
    public static function paythorAuth(string $pub, string $secret, string $ts, string $nonce): string {
        return hash('sha256', $pub.$secret.$ts.$nonce);
    }
}

// Self-test (matches golden vectors)
$hp = GarantiHash::hashedPassword('123qweASD/', '30691297');
assert($hp === 'BAF0BF326B0261A4288A7273F18674FF35E9826F');
assert(str_starts_with(GarantiHash::provisioning('ORDER-20260627-0001','30691297','4824894728063019','100','949',$hp), 'FDA761DA5644CCBF'));
assert(str_starts_with(GarantiHash::threeDForm('30691297','ORDER-20260627-0001','100','949','https://example.com/ok','https://example.com/fail','sales','','12345678',$hp), 'E22B15B9B9206'));
assert(GarantiHash::paythorAuth('pk_test_abc123','sk_test_xyz789','1719500000.123456','4821569') === '19da7da9e4403dd0cd080d83dd09d3c8fd288b4615cc38ee7870950ba197fc49');
```

## 2. Config (3 sources)
```php
final class GarantiConfig {
    public string $merchantId, $terminalId, $userId, $provUser, $password, $storeKey, $mode, $currency, $version;
    public function __construct(array $o = [], array $file = []) {
        $pick = fn($k,$env,$d=null) => $o[$k] ?? $file[$k] ?? (getenv($env) ?: null) ?? $d;
        $this->merchantId = $pick('merchantId','GARANTI_MERCHANT_ID');
        $this->terminalId = $pick('terminalId','GARANTI_TERMINAL_ID');
        $this->userId     = $pick('userId','GARANTI_USER_ID','PROVAUT');
        $this->provUser   = $pick('provUser','GARANTI_PROV_USER','PROVAUT');
        $this->password   = $pick('password','GARANTI_PROV_PASSWORD');
        $this->storeKey   = $pick('storeKey','GARANTI_STORE_KEY');
        $this->mode       = $pick('mode','GARANTI_MODE','TEST');
        $this->currency   = $pick('currency','GARANTI_CURRENCY','949');
        $this->version    = $pick('version','GARANTI_VERSION','512');
    }
    public function isTest(): bool { return $this->mode === 'TEST'; }
    public function vpservlet(): string { return $this->isTest()
        ? 'https://sanalposprovtest.garantibbva.com.tr/VPServlet'
        : 'https://sanalposprov.garanti.com.tr/VPServlet'; }
    public function gt3d(): string { return $this->isTest()
        ? 'https://sanalposprovtest.garantibbva.com.tr/servlet/gt3dengine'
        : 'https://sanalposprov.garanti.com.tr/servlet/gt3dengine'; }
}
function kurus($major): string { return (string) intval(round($major * 100)); }
```

## 3. Non-3D sale
```php
function buildSaleXml(GarantiConfig $c, array $o): string {
    $e = fn($s) => htmlspecialchars($s, ENT_XML1, 'UTF-8');
    $amount = kurus($o['amount']);
    $hp = GarantiHash::hashedPassword($c->password, $c->terminalId);
    $hd = GarantiHash::provisioning($o['orderId'], $c->terminalId, $o['cardNumber'], $amount, $c->currency, $hp, $c->version);
    return '<?xml version="1.0" encoding="iso-8859-9"?>'
      . "<GVPSRequest><Mode>{$c->mode}</Mode><Version>{$c->version}</Version>"
      . "<Terminal><ProvUserID>{$c->provUser}</ProvUserID><HashData>$hd</HashData>"
      . "<UserID>{$c->userId}</UserID><ID>{$c->terminalId}</ID><MerchantID>{$c->merchantId}</MerchantID></Terminal>"
      . "<Customer><IPAddress>{$e($o['ip'])}</IPAddress><EmailAddress>{$e($o['email'])}</EmailAddress></Customer>"
      . "<Card><Number>{$o['cardNumber']}</Number><ExpireDate>{$o['expire']}</ExpireDate><CVV2>{$o['cvv']}</CVV2></Card>"
      . "<Order><OrderID>{$e($o['orderId'])}</OrderID><GroupID/></Order>"
      . "<Transaction><Type>sales</Type><InstallmentCnt>".($o['installment']??'')."</InstallmentCnt>"
      . "<Amount>$amount</Amount><CurrencyCode>{$c->currency}</CurrencyCode>"
      . "<CardholderPresentCode>0</CardholderPresentCode><MotoInd>N</MotoInd></Transaction></GVPSRequest>";
}

function postXml(GarantiConfig $c, string $xml): string {
    $ch = curl_init($c->vpservlet());
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true, CURLOPT_POST => true,
        CURLOPT_POSTFIELDS => mb_convert_encoding($xml, 'ISO-8859-9', 'UTF-8'),
        CURLOPT_HTTPHEADER => ['Content-Type: application/xml; charset=ISO-8859-9'],
        CURLOPT_SSL_VERIFYPEER => true, CURLOPT_SSL_VERIFYHOST => 2, CURLOPT_TIMEOUT => 30,
    ]); // legacy compat: CURLOPT_POSTFIELDS => 'data='.urlencode($xml) with form content-type
    $res = curl_exec($ch); curl_close($ch); return $res;
}

function parseResponse(string $body): array {
    $prev = libxml_use_internal_errors(true);
    $xml = simplexml_load_string($body, 'SimpleXMLElement', LIBXML_NONET); // no network/XXE
    libxml_use_internal_errors($prev);
    $code = (string)($xml->Transaction->Response->Code ?? '');
    return ['success'=>$code==='00','code'=>$code,
            'message'=>(string)($xml->Transaction->Response->Message ?? ''),
            'retref'=>(string)($xml->Transaction->RetrefNum ?? ''),
            'authcode'=>(string)($xml->Transaction->AuthCode ?? ''), 'raw'=>$body];
}
```

## 4. 3D form + callback
```php
function build3DForm(GarantiConfig $c, array $o, string $callbackUrl, string $level='3D_PAY'): string {
    $amount = kurus($o['amount']);
    $hp = GarantiHash::hashedPassword($c->password, $c->terminalId);
    $sec = GarantiHash::threeDForm($c->terminalId, $o['orderId'], $amount, $c->currency,
            $callbackUrl, $callbackUrl, 'sales', $o['installment']??'', $c->storeKey, $hp, $c->version);
    $fields = [
      'mode'=>$c->mode,'apiversion'=>$c->version,'secure3dsecuritylevel'=>$level,
      'terminalprovuserid'=>$c->provUser,'terminaluserid'=>$c->userId,
      'terminalmerchantid'=>$c->merchantId,'terminalid'=>$c->terminalId,
      'orderid'=>$o['orderId'],'txntype'=>'sales','txnamount'=>$amount,
      'txncurrencycode'=>$c->currency,'txninstallmentcount'=>$o['installment']??'',
      'successurl'=>$callbackUrl,'errorurl'=>$callbackUrl,
      'customeremailaddress'=>$o['email'],'customeripaddress'=>$o['ip'],'lang'=>'tr','secure3dhash'=>$sec,
    ];
    $inputs = '';
    foreach ($fields as $k=>$v)
        $inputs .= '<input type="hidden" name="'.htmlspecialchars($k).'" value="'.htmlspecialchars($v).'">';
    return '<!doctype html><html><body onload="document.forms[0].submit()">'
         . '<form method="post" action="'.htmlspecialchars($c->gt3d()).'">'.$inputs
         . '<noscript><input type="submit" value="Continue"></noscript></form></body></html>';
}

function verifyCallbackHash(array $post, string $storeKey, string $version='512'): bool {
    $params = $post['hashparams'] ?? '';
    if ($params === '') return false;
    $digest = '';
    foreach (explode(':', $params) as $name) $digest .= $post[$name] ?? '';
    $digest .= $storeKey;
    $expected = $version==='512' ? GarantiHash::sha512u($digest) : GarantiHash::sha1u($digest);
    return hash_equals($expected, $post['hash'] ?? '');
}
```
Provisioning after callback: build a `GVPSRequest` with empty `<Card>` and a `<Secure3D>` block from `cavv/eci/xid/md`, `CardholderPresentCode=13`, then `postXml`. (Same shape as the Python recipe §6.)

## 5. Paythor signer (Architecture B)
```php
function paythorCall(string $base, string $pub, string $secret, string $method, string $path, array $params = []) {
    $ts = sprintf('%.6f', microtime(true));
    $nonce = (string) random_int(1000000, 9999999);
    $hash = GarantiHash::paythorAuth($pub, $secret, $ts, $nonce);
    $ch = curl_init($base.$path);
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER=>true, CURLOPT_CUSTOMREQUEST=>$method,
        CURLOPT_HTTPHEADER=>['Content-Type: application/json',
            "Authorization: ApiKeys $pub:$hash", "X-Timestamp: $ts", "X-Nonce: $nonce"],
        CURLOPT_SSL_VERIFYPEER=>true, CURLOPT_TIMEOUT=>30,
    ]);
    if ($method === 'POST') curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($params));
    $res = curl_exec($ch); curl_close($ch);
    return json_decode($res, true);
}
// create:   paythorCall('https://api.paythor.com', $pub,$sk,'POST','/payment/create',$body)
// validate: paythorCall('https://api.paythor.com', $pub,$sk,'GET','/process/getbytoken/'.$token)
```
