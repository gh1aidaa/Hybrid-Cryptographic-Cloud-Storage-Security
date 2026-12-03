# SecureVault — Secure Cloud File Storage Protocol
SecureVault is a browser-based academic prototype using the Web Crypto API for client-side encryption, key wrapping, and simulated cloud storage.

⸻

## Overview

The demo models a client encrypting files and wrapping file keys for recipients. Cloud storage and user sessions are simulated in the browser.

## Cryptographic Design

| Component | Algorithm | Purpose |
|-----------|-----------|---------|
| File Encryption | AES-256-GCM | Confidentiality and Integrity |
| Key Wrapping | RSA-OAEP (3072-bit) | Secure key distribution |
| Master Key Derivation | PBKDF2-SHA256 (100,000 iterations) | Password-based key derivation |
| File Key Derivation | HKDF-SHA256 | Per-file key generation |
| Integrity Verification | AES-GCM Authentication Tag | Tamper detection |


⸻

## System Architecture

```text
Trusted Client
│
├── Web Crypto API
│   ├── AES-256-GCM
│   ├── RSA-OAEP
│   ├── PBKDF2
│   └── HKDF
│
├── Local Key Management
│
└── HTTPS/TLS
        │
        ▼
Untrusted Cloud
│
├── Encrypted Files
├── Wrapped Keys
└── Metadata & Access Control
```


1. User authentication derives a master key using PBKDF2.
2. An RSA-3072 key pair is generated for each user.
3. A unique file encryption key is derived using HKDF.
4. The file is encrypted locally using AES-256-GCM.
5. The file key is wrapped with the user’s RSA public key.
6. The cloud stores only ciphertext, IV, salts, and wrapped keys.
7. During download, the wrapped key is unwrapped using the user’s private key.
8. For file sharing, the file key is wrapped with each recipient’s public key.
9. Access revocation removes the recipient’s wrapped key and optionally performs key rotation.

⸻

## Security Features

* Client-side encryption
* AES-GCM authenticated encryption
* Secure multi-user file sharing
* Cryptographic access revocation
* Optional key rotation
* Role-based access control (RBAC)

⸻

## Prototype Scope and Limitations

The key-rotation demo retains an in-memory plaintext copy. The password-derivation salt is based on the username. AES-GCM uses a fresh IV for encryption. A replay-prevention mechanism and reproducible performance benchmarks are outside the demonstrated scope.

## Research Paper

Enhancing Cloud Storage Security Through Hybrid Cryptographic Techniques

Authors:

* Ghaidaa Algarni
* Ghada Alhajaji
* Joud Alharbi
* Abrar Allugmani

Department of Cybersecurity
Umm Al-Qura University
2026

⸻

## My Contribution

I owned the full security design of the protocol.

* System architecture design
* Threat modeling
* Trust assumptions and security goals
* Cryptographic protocol design
* Key management strategy
* Security analysis
* Protocol documentation
* Limitations and future work

⸻

## References

* Google Drive Client-Side Encryption
* AWS Key Management Service (KMS)
* Dropbox Security 

