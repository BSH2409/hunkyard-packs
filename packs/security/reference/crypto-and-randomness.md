---
surface: security
tier: prompt
languages: all
---

- [csprng-secret-values] Generate tokens, session identifiers, salts, nonces and keys with the platform's cryptographically secure random generator instead of a general-purpose random function.
  prefer: token = secrets.token_urlsafe(32)
  avoid: token = "".join(random.choices(alphabet, k=32))
- [compare-secrets-in-constant-time] Compare MACs, signatures, tokens and API keys with the library's constant-time comparison instead of `==` or a string-equality method.
  prefer: hmac.compare_digest(expected_mac, received_mac)
  avoid: expected_mac == received_mac
- [authenticated-encryption] Encrypt application data with an AEAD construction such as AES-GCM or ChaCha20-Poly1305 instead of ECB, or CBC or CTR without a MAC.
  prefer: AESGCM(key).encrypt(nonce, plaintext, associated_data)
  avoid: Cipher(algorithms.AES(key), modes.CBC(iv)).encryptor()
- [fresh-nonce-per-encryption] Use a fresh nonce for each AEAD encryption under a key, across workers, restarts and retries, instead of a constant, a zero value or a value derived from the key.
  prefer: nonce = os.urandom(12); blob = nonce + aesgcm.encrypt(nonce, plaintext, None)
  avoid: NONCE = bytes(12); blob = aesgcm.encrypt(NONCE, plaintext, None)
- [vetted-crypto-constructions] Call a maintained cryptography library's construction instead of hand-writing a cipher, XOR obfuscation, MAC, padding scheme or key-stretching loop.
- [secret-token-length] Draw at least 16 bytes from the secure random generator for bearer tokens, reset tokens and session identifiers unless the value is a short-lived code protected by an attempt limit.
  prefer: secrets.token_urlsafe(32)
  avoid: secrets.token_hex(4)
- [separate-token-from-identifier] Issue a separate random token instead of treating a UUID or record ID as the secret when possession of the value grants access.
  prefer: share_token = secrets.token_urlsafe(32)
  avoid: share_link = base_path + str(document.uuid)
- [reject-unless-verified] Treat every signature or MAC verification outcome other than explicit success as a rejection, including a raised error, a missing signature and an unchecked boolean result.
  prefer: if !ed25519.Verify(publicKey, message, signature) { return ErrInvalidSignature }
  avoid: ed25519.Verify(publicKey, message, signature); process(message)
- [hmac-for-message-authentication] Authenticate a message with HMAC instead of hashing a secret concatenated with the message, unless an external protocol fixes the scheme.
  prefer: hmac.new(key, message, hashlib.sha256).digest()
  avoid: hashlib.sha256(key + message).digest()
- [stretch-password-derived-keys] Derive an encryption key from a password with Argon2id, scrypt or PBKDF2 and a random salt stored with the ciphertext instead of a plain hash.
  prefer: key = scrypt(passphrase, salt=salt, n=2**17, r=8, p=1, dklen=32)
  avoid: key = sha256(passphrase).digest()
- [collision-resistant-digests] Use SHA-256 or stronger instead of MD5 or SHA-1 for a digest that has to resist tampering, such as in a signature, unless an external protocol fixes the algorithm.
- [keys-apart-from-ciphertext] Keep encryption keys in a key management service or secret store with separate access control instead of in the database, bucket or repository that holds the ciphertext.
