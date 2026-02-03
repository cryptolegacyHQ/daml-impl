# Crypto Legacy

> **Full control in life, seamless inheritance after**

Digital asset inheritance planning platform, built on [Canton](https://www.canton.network/) / Daml.

---

## Vision & Mission

**Vision**: To become the world's leading digital asset inheritance solution provider.

**Mission**: Through a privacy-first technical architecture, ensure every piece of digital wealth can be safely and reliably passed on to designated recipients.

---

## Core Features

| Feature | Description |
|---------|-------------|
| 🔐 **Asset Privacy** | Asset information visible only to user and designated heirs, **platform cannot access** |
| ✅ **Liveness Proof** | Users check in on-chain periodically, platform monitors activity status |
| 🤝 **Dual-Signature** | Check-in contracts co-signed by user and platform, ensuring trusted process |
| 👥 **Heir Management** | Flexibly add/remove heirs, permissions take effect immediately |

---

## Canton Privacy Features in Action

Canton's **Sub-transaction Privacy** is the technical foundation of this project:

```
┌─────────────────────────────────────────────────────────┐
│  AssetRecord Contract                                    │
│  ────────────────────                                    │
│  Signatory: User          ← Only user can create/archive│
│  Observer:  [Heir1, Heir2] ← Only heirs can view        │
│  Platform:  ❌ Invisible   ← Platform has no access     │
└─────────────────────────────────────────────────────────┘
```

- **Signatory / Observer Model**: Through Daml's permission model, asset data is naturally isolated
- **Contract-Level Privacy**: No additional encryption needed, ledger architecture guarantees invisibility
- **Auditability**: Platform can verify check-in behavior, but cannot access asset contents

---

## Project Structure

```
daml/
├── multi-package.yaml
├── cryptolegacy-source/     # Contract source code
│   └── daml/CryptoLegacy/
│       ├── Liveness.daml   # Check-in contract (User+Platform dual-sign)
│       └── Asset.daml      # Asset contract (heirs visible, platform invisible)
└── cryptolegacy-tests/      # Test cases
    └── daml/CryptoLegacy/
        └── Tests.daml      # 9 test scenarios
```

---

## Quick Start

```bash
# Build
cd cryptolegacy-source && daml build

# Test
cd cryptolegacy-tests && daml build && daml test
```

---

## License

Apache-2.0