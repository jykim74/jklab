---
title: "CertStudio Lite and Pro"
description: "Compare CertStudio Lite and Pro features, including certificate workflows, supported algorithms, LDAP publishing, and PKI services."
---

# CertStudio Lite and Pro

CertStudio is available in two editions. **Lite** is the edition available without a license. **Pro** enables additional features when a valid license is applied.

Lite supports basic certificate workflows with RSA and creation limits. Pro provides broader algorithm support and additional management and service features. Availability may also vary by product edition, build options, and runtime configuration.

## Feature comparison

| Feature | Lite | Pro |
| --- | --- | --- |
| Key algorithms | RSA only for key generation, CSR creation, and applicable key and certificate import or export operations. | RSA and other algorithms enabled by the build, including ECDSA, DSA, EdDSA, SM2, ML-DSA, and SLH-DSA where supported. |
| Key pairs, CSRs, certificates, and CRLs | Creation is subject to count limits. The application reports the applicable limit when reached. | Creation workflows are available, subject to edition and build. |
| LDAP publishing | Unavailable. | Available when configured. |
| Private-key passwords | Unavailable. | Set and change private-key passwords. |
| Certificate renewal | Unavailable. | Available where the workflow is supported. |
| PKI services | Service controls are unavailable. | TSP, OCSP, CA, and ACME service controls are available when included and configured. |
| Application log tab | Unavailable. | Available. |
| Viewing, exporting, and deleting records | General record viewing, deletion, and export are available. Applicable key and certificate operations are limited to RSA. | Available, with supported algorithm restrictions applying to relevant exports. |

## License management

Open **Help > License Information** to review the current license status and available actions. A license must be accepted by the running installation to enable Pro. An expired, invalid, or mismatched license leaves the application in Lite mode.

A free trial license may be requested through the [CertStudio license registration page](https://jykim74.mycafe24.com/user_reg.php). Use License Information to import or review a license.

## Notes

- Lite creation limits may vary by artifact type and build. The application displays the applicable limit when it is reached.
- Some algorithms and service integrations depend on the product edition, compiled features, and available cryptographic providers.
