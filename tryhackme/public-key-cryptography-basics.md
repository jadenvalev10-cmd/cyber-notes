# Public Key Cryptography Basics

TryHackMe, Cyber Security 101 > Cryptography | 2026-11-27

## Situation

I took the second of three intro cryptography rooms, which covers how asymmetric encryption is used in the real world.

## Task

Understand RSA, Diffie-Hellman, SSH keys, digital signatures, certificates and PGP/GPG, including the basic math and the commands.

## Action

### Task 1: Introduction

- Four security goals: authentication (right person), authenticity (claimed source), integrity (unchanged) and confidentiality (nobody unauthorized can read it).
- Symmetric encryption mainly protects confidentiality. Asymmetric does much of the work for the other three.

### Task 2: Common Use of Asymmetric Encryption

- Asymmetric encryption is slow, so it's used to exchange a symmetric key, and the faster symmetric cipher handles the rest.
- Analogy: a secret code (symmetric key) sent in a box locked with my friend's lock (public key), opened with their key (private key).

### Task 3: RSA

- Security comes from factoring: multiplying two huge primes is easy, working backwards is extremely hard.
- Room example: p = 157, q = 199, n = p × q = 31243, ϕ(n) = (p−1)(q−1) = 30888, e = 163, d = 379 so that (e × d) mod ϕ(n) = 1.
- Public key (n, e), private key (n, d). Encrypt: y = x^e mod n. Decrypt: x = y^d mod n.

### Task 4: Diffie-Hellman Key Exchange

- Two people create a shared secret over an insecure channel without ever sending it.
- Room example: p = 29, g = 3, private a = 13 and b = 15. A = g^a mod p = 19, B = g^b mod p = 26. Both sides compute 10.
- For big powers: `python3 -c "print(pow(3, 13, 29))"`
- Signatures can prove identity, which stops a man-in-the-middle.

### Task 5: SSH

- On first connection SSH shows the server's key fingerprint, and warns me later if it changes.
- `ssh-keygen -t ed25519` generates a pair. The .pub file is public.
- Key types: DSA, ECDSA, ECDSA-SK, Ed25519, Ed25519-SK, RSA.
- The private key is never shared. Its passphrase only decrypts the key locally.
- `ssh-copy-id` copies only the public key. Private key permissions must be 600 or stricter. Connect with `ssh -i keyfile user@host`.
- `~/.ssh/authorized_keys` lists the public keys allowed to log in. In authorized testing, adding my key there upgrades a fragile reverse shell to SSH.

### Task 6: Digital Signatures and Certificates

- A signature proves who created or modified a file and that it hasn't changed. I sign a hash with my private key and others verify with my public key.
- A pasted image of a signature proves nothing.
- HTTPS servers prove identity with certificates that chain up to a trusted root Certificate Authority. Let's Encrypt provides free TLS certificates.

### Task 7: PGP and GPG

- GnuPG (GPG) is the open-source implementation of OpenPGP.
- `gpg --full-gen-key` creates a pair, `gpg --import backup.key` imports a key, `gpg --decrypt message.gpg` decrypts.
- Back up private keys securely. A passphrase-protected one can be attacked with gpg2john and John the Ripper.

## Result

I can explain why asymmetric and symmetric encryption work together, walk through small RSA and Diffie-Hellman examples, set up SSH keys, describe how signatures and certificates build trust, and decrypt a file with GPG.

## Key terms

- **Public / private key:** safe to share / kept secret
- **RSA:** based on factoring large numbers
- **Diffie-Hellman:** key exchange that creates a shared secret
- **Fingerprint:** short identifier of a public key
- **Certificate Authority:** trusted issuer of certificates
