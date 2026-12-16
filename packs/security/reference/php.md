---
surface: security
tier: edit
languages: php
---

- [php-json-over-unserialize] Exchange data with clients, cookies, caches and queues through `json_encode` and `json_decode` instead of `serialize` and `unserialize`, including `unserialize` with `allowed_classes`.
  prefer: $cart = json_decode($cookieValue, true, 16, JSON_THROW_ON_ERROR);
  avoid: $cart = unserialize($cookieValue, ['allowed_classes' => false]);
- [php-exit-after-redirect] Call `exit` immediately after sending a `Location` header so the rest of the script does not run for a request the redirect turns away.
  prefer: if (!$user) { header('Location: /login'); exit; }
  avoid: if (!$user) { header('Location: /login'); }
- [php-strict-access-comparisons] Use `===` and pass `true` as the third argument of `in_array` and `array_search` when checking roles, identifiers, states or allowlists.
  prefer: in_array($role, ['admin', 'editor'], true)
  avoid: in_array($role, ['admin', 'editor'])
- [php-hash-equals] Compare tokens, signatures and digests with `hash_equals($known, $supplied)` instead of `==`, `===` or `strcmp`.
  prefer: hash_equals($expectedSignature, $givenSignature)
  avoid: $expectedSignature == $givenSignature
- [php-random-bytes-tokens] Generate tokens, reset codes, nonces and unguessable file names with `random_bytes` or `random_int` instead of `rand`, `mt_rand`, `uniqid` or `str_shuffle`.
  prefer: $token = bin2hex(random_bytes(32));
  avoid: $token = md5(uniqid((string) mt_rand(), true));
- [php-include-from-fixed-map] Select the file for `include` or `require` from a fixed array of paths keyed by the request value instead of building the path from the value.
  prefer: require self::PAGES[$page] ?? self::PAGES['home'];
  avoid: require __DIR__ . "/pages/{$_GET['page']}.php";
- [php-command-argument-arrays] Run external programs through `proc_open` or Symfony Process with a command array instead of `exec`, `shell_exec`, `system`, `passthru` or backticks with interpolated values.
  prefer: $process = proc_open(['convert', $source, $target], $descriptors, $pipes);
  avoid: exec("convert $source $target");
- [php-libxml-entities-off] Parse untrusted XML with the default libxml options plus `LIBXML_NONET` instead of passing `LIBXML_NOENT`, `LIBXML_DTDLOAD` or `LIBXML_DTDATTR`.
  prefer: $document->loadXML($xml, LIBXML_NONET);
  avoid: $document->loadXML($xml, LIBXML_NOENT | LIBXML_DTDLOAD);
- [php-read-request-keys-explicitly] Read named keys from request arrays explicitly instead of calling `extract` on them.
  prefer: $email = $_POST['email'] ?? '';
  avoid: extract($_POST);
- [php-strict-session-ids] Set `session.use_strict_mode` to `1` in php.ini or the `session_start` options so PHP rejects session IDs it did not issue.
  prefer: session_start(['use_strict_mode' => true]);
  avoid: session_start();
