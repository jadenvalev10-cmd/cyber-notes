# Cryptography Basics

TryHackMe, Cyber Security 101 > Cryptography | Easy | Room 1 of 3

## Situation

I needed the foundations of cryptography before moving on to the public key and hashing rooms. This room covers the key terms, why cryptography matters, how encryption types differ, and the basic maths behind it.

## Task

Learn the core terms (plaintext, ciphertext, cipher, key), the Caesar cipher, the standard symmetric and asymmetric ciphers, and the XOR and modulo operations.

## Action

### Task 2: Importance of Cryptography

- Cryptography is secure communication when adversaries are present. It protects confidentiality, integrity and authenticity.
- Everyday uses: logins sent to a site, SSH tunnels, a browser checking a bank's certificate, and hashes to confirm a download wasn't altered.
- PCI DSS is the standard for card data and requires encryption at rest and in transit.
- Medical records fall under laws such as HIPAA and HITECH (USA), GDPR (EU) and DPA (UK).

### Task 3: Plaintext to Ciphertext

- Plaintext plus a key goes through encryption to become ciphertext. Decryption with the key reverses it.
- The cipher is usually public. The key is what stays secret.

### Task 4: Historical Ciphers

- The Caesar cipher shifts each letter by a fixed number. With key 3, TRYHACKME becomes WUBKDFNPH.
- There are only 25 usable keys, so it can be brute-forced.
- Others mentioned: Vigenère, Enigma, one-time pad.

### Task 5: Types of Encryption

- **Symmetric:** one key encrypts and decrypts, so it must be shared securely. Emailing a password alongside the protected file defeats the point.
  - DES: 1977, 56-bit key, broken in under 24 hours by 1999.
  - 3DES: DES three times, 168-bit key but about 112 bits of effective security. Deprecated in 2019.
  - AES: 2001, with 128, 192 or 256-bit keys.
- **Asymmetric:** a public/private key pair. Encrypt with the public key, decrypt with the private key.
  - Examples: RSA, Diffie-Hellman, ECC.
  - Diffie-Hellman is really a key exchange: two parties agree on a shared secret over an open channel.
  - RSA uses 2048, 3072 or 4096-bit keys. A 256-bit ECC key is roughly equal to 3072-bit RSA.
  - Slower than symmetric, and relies on maths that is easy one way and practically impossible to reverse.

### Task 6: Basic Math

- XOR returns 1 if the bits differ and 0 if they match: 1010 XOR 1100 = 0110.
- A XOR A = 0, A XOR 0 = A, and it is commutative and associative.
- As a basic cipher: C = P XOR K, and C XOR K gives P back. The key has to be as long as the plaintext.
- Modulo (`%`) is the remainder after division (15 % 12 = 3). It isn't reversible.
- Used Python because it handles very large integers.

## Result

I can explain the difference between symmetric and asymmetric encryption and why key distribution is the weak point of symmetric. I can also encrypt and decrypt by hand with Caesar and XOR, and do modulo.

## Key terms

Plaintext, ciphertext, cipher, key, brute force, symmetric, asymmetric, public key, private key, AES, RSA, Diffie-Hellman, ECC, XOR, modulo, PCI DSS, data at rest, data in transit
