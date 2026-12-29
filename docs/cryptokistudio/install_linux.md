---
title: "Install CryptokiStudio on Linux"
description: "Install CryptokiStudio on Linux from the ZIP package, extract the files, and start the PKCS #11 management tool from a terminal."
---

# CryptokiStudio Installation on Linux

These steps follow the Linux installation screenshot and use the CryptokiStudio 2.3.2 ZIP package.

![Linux installation terminal](https://jykim74.github.io/cryptokistudio_man/more_images/install_linux.png)

*Extract the archive and start CryptokiStudio from a terminal.*

## Download and extract

Download the [CryptokiStudio 2.3.2 Linux package](https://jykim74.github.io/zip/CryptokiStudioV232.zip) and open a terminal in the directory containing the downloaded ZIP file. Then run:

```bash
unzip -q CryptokiStudioV232.zip
cd CryptokiStudioV232
```

Check that the extracted directory contains `CryptokiStudio.sh`:

```bash
ls
```

## Start CryptokiStudio

Run the launcher from the extracted directory:

```bash
./CryptokiStudio.sh
```

The first launch may display certificate information and ask for input. The screenshot shows these values:

- **Issuer (CN):** USERTrust RSA Certification Authority
- **Subject (CN):** Sectigo Public Server Authentication Root R46

Review the prompt and certificate details before responding. Follow the exact instructions shown in your terminal; the screenshot does not show the final prompt or response.

## Troubleshooting

- If `unzip` cannot find the archive, change to the directory where the ZIP file was downloaded or use its full path.
- If `./CryptokiStudio.sh` reports “Permission denied,” make the launcher executable and try again:

  ```bash
  chmod +x CryptokiStudio.sh
  ./CryptokiStudio.sh
  ```

- If startup reports a missing library, install the required runtime package for your Linux distribution and architecture, then run the launcher again.
