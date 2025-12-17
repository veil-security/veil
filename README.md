# VEIL

**Local privacy layer for text-based communication.**

VEIL provides client-side encryption with plausible deniability. Your messages look like normal conversation to everyone else.

## What is VEIL?

VEIL is a privacy tool that:
- Encrypts your messages locally (nothing leaves your device)
- Generates natural-looking cover messages
- Provides complete plausible deniability
- Works entirely offline

## How it works

```
You write: "Meeting at 6pm"
Others see: "yeah that sounds good"
Your contact sees: "Meeting at 6pm"
```

No one can tell the difference between a VEIL message and a normal message.

## Repositories

| Repository | Description | Access |
|------------|-------------|--------|
| [veil-docs](https://github.com/veil-security/veil-docs) | Documentation | Public |
| [veil-plugin](https://github.com/veil-security/veil-plugin) | Client interfaces | Public |

## Getting Started

1. Visit [veil-docs](https://github.com/veil-security/veil-docs) for setup instructions
2. Download from [veil-plugin](https://github.com/veil-security/veil-plugin)
3. Configure your passphrase
4. Start messaging

## Features

- **AES-256-GCM** encryption
- **Zero-width steganography** (invisible encoding)
- **Contextual covers** (French & English)
- **No network requests** (100% local)
- **Silent failures** (wrong key = normal message displayed)

## Security

- All encryption happens on your device
- No servers see your messages or keys
- No logs, no tracking, no telemetry
- Open cryptographic standards (Web Crypto API)

## Legal

VEIL is a generic privacy tool. Use responsibly and in compliance with applicable laws.

## Support

- Documentation: [veil-docs](https://github.com/veil-security/veil-docs)
- Issues: Use the Issues tab

---

*VEIL — Privacy through plausible deniability.*
