---
title: "CryptokiStudio Lite and Pro"
description: "Compare CryptokiStudio Lite and Pro features, including PKCS #11 sessions, object management, and cryptographic operations."
---

# CryptokiStudio Lite and Pro

CryptokiStudio is available in two editions. **Lite** is the edition available without a license. **Pro** enables additional features when a valid license is applied.

Lite supports loading a PKCS #11 module, inspecting token and object information, and managing sessions. Pro adds object management and cryptographic operations. Availability also depends on the loaded module, token capabilities, and token permissions.

## Feature comparison

| Feature | Lite | Pro |
| --- | --- | --- |
| Module and information views | Load a PKCS #11 module and view slots, tokens, sessions, and object information. | Available. |
| Sessions and login | Open and close sessions, log in, and log out. | Available. |
| Module initialization | Initialize or finalize the PKCS #11 module. | Available. |
| Token and PIN management | Unavailable. | Initialize a token, initialize its PIN, or change its PIN. |
| Random data and digests | Unavailable. | Generate random data and run digest operations. |
| Cryptographic operations | Unavailable. | Sign, verify, encrypt, and decrypt. |
| Object management | Unavailable. | Create key objects, edit attributes, and delete or copy objects. |
| Import | Unavailable. | Import certificates, PFX files, and private keys. |
| Export and key viewing | Unavailable. | Export keys or certificates and view key material. |
| Key operations | Unavailable. | Wrap, unwrap, or derive keys. |
| CSR creation | Unavailable. | Create a certificate signing request (CSR). |
| HSM management and CAVP tools | Unavailable. | Available. |
| Application logs | Unavailable. | View application logs. |

## License management

Open the license information dialog to request or import a license. The project guide also provides a [free trial license request](https://jykim74.mycafe24.com/user_reg.php).

Restart CryptokiStudio after changing the license to apply it.

## Notes

- An expired, invalid, or mismatched license leaves the application in Lite mode.
- Pro enables application features. The PKCS #11 module and token must also support the requested operation.
- Available controls and input options can vary by operation. A token may reject an operation based on mechanism support, object attributes, login state, or policy.
