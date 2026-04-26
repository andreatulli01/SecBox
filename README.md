# SecBox 🔐

> **The vault app that doesn't lie about encryption.**

SecBox is a production-grade iOS secure file vault built with ChaCha20-Poly1305, per-file HKDF key derivation, and Apple Secure Enclave. It's what a privacy-first app looks like when the developer actually understands cryptography.

---

## Why SecBox exists

194+ vault apps exist on the App Store. Most of them:
- Say "military-grade encryption" without specifying the algorithm
- Upload your files to their servers, not zero-knowledge
- Bundle tracking SDKs (Amplitude, Firebase Analytics) while claiming to care about privacy
- Show a paywall *after* you've already imported your sensitive files

SecBox is different. Every cryptographic decision is declared upfront and the core crypto layer is open source so you can verify it yourself.

---

## Architecture

### Encryption

| Layer | Technology | Why |
|---|---|---|
| File encryption | **ChaCha20-Poly1305** | Used by Signal, WireGuard, WhatsApp. Constant-time — no timing attack surface. |
| Key derivation | **HKDF-SHA256 per-file** | Each file gets a unique key derived from the master key + fileID. Compromising one file exposes zero others. |
| Password hardening | **PBKDF2, 310,000 iterations** | OWASP 2024 standard. Brute-force resistant. |
| Key storage | **Apple Secure Enclave** | Keys never exist in app memory. Inaccessible to Apple, law enforcement, and forensic tools. |
| Transport | **mTLS + Certificate Pinning** | Mutual authentication. MITM-resistant. |
| Server | **Zero-knowledge AES-256-GCM** | Server receives encrypted blobs only. Not even I can read your files. |

### Security layers

```
┌─────────────────────────────────────────────────┐
│  AUTHENTICATION                                  │
│  Face ID  ·  Touch ID  ·  PBKDF2 password       │
│  Recovery code (BIP-39 style, SHA-256 Keychain)  │
├─────────────────────────────────────────────────┤
│  RUNTIME SECURITY                                │
│  JailbreakDetector (5 independent checks)        │
│  AntiDebug (ptrace PT_DENY_ATTACH)               │
│  MDMDetector (malicious profile detection)       │
│  RuntimeSecurityCheck (pre-decryption verify)    │
├─────────────────────────────────────────────────┤
│  PRIVACY                                         │
│  Screenshot blocker (Apple Pay mechanism)        │
│  Clipboard auto-clear (60 seconds)               │
│  Session auto-lock (5 min inactivity)            │
│  Secure delete with zero-overwrite               │
├─────────────────────────────────────────────────┤
│  DATA                                            │
│  ChaCha20-Poly1305 per-file encryption           │
│  HKDF-SHA256 unique key per file                 │
│  Encrypted metadata store (no plaintext)         │
│  64KB streaming for large files                  │
│  Secure trash with 30-day retention              │
└─────────────────────────────────────────────────┘
```

---

## Project structure

```
SecBox/
├── FileVaultApp.swift          — @main, AppRootView, MainTabView
├── Theme.swift                 — NavyBackground, GlassCard, colors
├── PulsingDotsBackground.swift — animated data-stream background
│
├── Models/
│   ├── EncryptedFile.swift     — Identifiable, Codable, per-file metadata
│   └── Folder.swift            — Folder model
│
├── Services/
│   ├── CryptoManager.swift     — ChaCha20 + HKDF + 64KB streaming  ← open source
│   ├── KeychainManager.swift   — Secure Enclave key storage         ← open source
│   ├── PasswordManager.swift   — PBKDF2 310k + CommonCrypto
│   ├── RecoveryManager.swift   — Recovery code SHA-256 Keychain
│   └── SecureMetadataStore.swift — Encrypted metadata
│
├── Security/
│   ├── AntiDebug.swift         — ptrace PT_DENY_ATTACH
│   ├── JailbreakDetector.swift — 5 independent checks
│   ├── MDMDetector.swift       — MDM profile detection
│   ├── SecurityMonitor.swift   — Background security orchestrator
│   └── SecurityExtensions.swift — Screenshot blocker, clipboard guard
│
├── ViewModels/
│   ├── FileVaultViewModel.swift — Files, folders, trash, import/decrypt
│   └── SessionManager.swift    — 5min timeout, auto-lock
│
├── Views/
│   ├── LockView.swift          — Face ID + Touch ID + password inline
│   ├── ContentView.swift       — Navbar, folder grid, file list, drag&drop
│   ├── FileRowView.swift       — File row with drag source
│   ├── FolderView.swift        — Folder contents
│   ├── TrashView.swift         — Secure trash with restore
│   ├── SearchView.swift        — File search
│   ├── ServerView.swift        — Cloud sync (premium feature)
│   └── SettingsView.swift      — Security status, recovery, account
│
└── Network/
    └── BackupClient.swift      — mTLS URLSession delegate
```

---

## Open source crypto layer

The cryptographic core is open source. You can audit exactly what happens to your files.

**`CryptoManager.swift`** — what it does:

```swift
// Each file gets a unique key derived from master key + fileID
// Compromising one file's key reveals zero information about others
static func deriveKey(for fileID: UUID, masterKey: SymmetricKey) -> SymmetricKey {
    let salt = fileID.uuidString.data(using: .utf8)!
    return HKDF<SHA256>.deriveKey(
        inputKeyMaterial: masterKey,
        salt: salt,
        info: Data("SecBox-file-v1".utf8),
        outputByteCount: 32
    )
}

// ChaCha20-Poly1305 seal — authenticated encryption
static func encryptChunk(_ data: Data, key: SymmetricKey) throws -> Data {
    let nonce = try ChaChaPoly.Nonce(data: Data.random(count: 12))
    let box = try ChaChaPoly.seal(data, using: key, nonce: nonce)
    return box.combined  // nonce(12) + ciphertext + tag(16)
}
```

**`KeychainManager.swift`** — what it does:

```swift
// Master key lives in Secure Enclave — never in app memory
static func saveMasterKey(_ key: SymmetricKey) throws {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrService as String: keychainService,
        kSecAttrAccount as String: masterKeyAccount,
        kSecValueData as String: key.withUnsafeBytes { Data($0) },
        // Accessible only when device is unlocked
        // NOT backed up to iCloud or iTunes
        kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
    ]
}
```

## Tech stack

- **Swift 6** + **SwiftUI** (MVVM)
- **Apple CryptoKit** — ChaCha20-Poly1305, HKDF, SHA-256
- **CommonCrypto** — PBKDF2 key derivation
- **LocalAuthentication** — Face ID, Touch ID
- **Security framework** — Keychain, Secure Enclave
- **StoreKit 2** — In-app purchases (premium cloud storage)
- **AuthenticationServices** — Sign in with Apple
- **FastAPI + Python** — Zero-knowledge backend server
- **mTLS** — Mutual TLS for client-server authentication

---

## Backend (server)

```
filevault-server/
├── main.py       — FastAPI app, mTLS endpoints
├── storage.py    — Zero-knowledge encrypted blob storage
├── models.py     — Pydantic models
├── setup.sh      — Generates CA/server/client certificates
└── requirements.txt
```

The server never sees plaintext. Files are encrypted client-side before upload. The server stores and retrieves opaque encrypted blobs — it has no decryption capability.

---

## Security decisions — the non-obvious ones

**Why ChaCha20 instead of AES?**
AES requires hardware acceleration to be safe against timing attacks. ChaCha20 is constant-time in software, which matters on older devices without AES-NI. It's also the algorithm Signal and WireGuard chose for the same reason.

**Why per-file HKDF keys?**
If you encrypt every file with the same master key, a single file compromise (e.g. via a padding oracle attack) gives an attacker information about the key used for all files. HKDF with fileID as salt means each file's key is cryptographically independent.

**Why 310,000 PBKDF2 iterations?**
OWASP 2024 recommendation for PBKDF2-HMAC-SHA256. Makes offline brute-force attacks economically infeasible for any password above ~10 characters.

**Why `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`?**
`ThisDeviceOnly` means the key is not included in iCloud Keychain sync or iTunes backup. If someone steals your iPhone and restores it to another device, the master key is gone. The encrypted files on a backup are permanently inaccessible without the original device.

**Why mTLS and not just TLS?**
Standard TLS only authenticates the server. mTLS requires both sides to present certificates. Even if an attacker intercepts traffic, they can't send valid requests to the server without the client certificate that lives in your app.

---

## Status

| Component | Status |
|---|---|
| iOS app core | ✅ Complete |
| ChaCha20 + HKDF encryption | ✅ Complete |
| Face ID + Touch ID + Password auth | ✅ Complete |
| Recovery code | ✅ Complete |
| Jailbreak + anti-debug security layer | ✅ Complete |
| Folder system + drag & drop | ✅ Complete |
| Secure trash (30-day retention) | ✅ Complete |
| Navy glassmorphism UI | ✅ Complete |
| App icon + mascot | ✅ Complete |
| FastAPI backend | ✅ Complete (dev) |
| VPS deployment | ⏳ In progress |
| StoreKit 2 premium plans | ⏳ In progress |
| Sign in with Apple | ⏳ In progress |
| Android app | 📋 Planned |
| App Store release | 📋 Planned |

---

## About

Built by **Andrea Tulli** — 2nd year Bachelor of IT (Cybersecurity & Networking), University of Technology Sydney.

SecBox started as a personal project to understand how production-grade mobile security actually works — not the theory, but the code. Every architectural decision was driven by reading RFCs, OWASP guidelines, and Apple's Platform Security documentation.

The crypto layer is open source because security through obscurity is not security.

---

## License

The open source crypto layer (`CryptoManager.swift`, `KeychainManager.swift`, `SecureMetadataStore.swift`) is licensed under MIT.

The rest of the SecBox codebase is proprietary. You may read it for educational purposes. You may not use it, copy it, modify it, or distribute it without explicit written permission.

© 2026 Andrea Tulli. All rights reserved.

---

*SecBox — Built different. Encrypted different.*
