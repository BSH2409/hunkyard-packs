---
surface: security
tier: edit
languages: php
---

- [hash-with-password-hash] Store passwords with `password_hash` and check them with `password_verify`.
  prefer: password_hash($password, PASSWORD_DEFAULT)
  avoid: md5($password)
- [allowlist-mass-assignment] List mass-assignable model attributes explicitly instead of leaving every attribute assignable.
  prefer: protected $fillable = ['name', 'email'];
  avoid: protected $guarded = [];
- [prepare-dynamic-sql] Pass dynamic SQL values as bound parameters through prepared statements or the query builder.
  prefer: $statement = $pdo->prepare('SELECT id FROM users WHERE email = ?'); $statement->execute([$email]);
  avoid: $pdo->query("SELECT id FROM users WHERE email = '$email'")
