---
title: "Install CertStudio on Windows"
description: "Install CertStudio on Windows with the 64-bit MSI installer and follow the setup wizard."
---

# CertStudio Windows Installation Guide

This guide explains how to install CertStudio using the Windows 64-bit installer. The screenshots below show the CertStudio 2.3.4 Setup Wizard.

> **Version note:** The version and filename shown here are examples. Installer filenames, screens, installation paths, and options may change between releases. Check the [download and update history](https://jykim74.github.io/software/2024/03/08/CertStudioUpdate.html) for the version you are installing.

## 1. Download and start the installer

[Download the CertStudio Windows 64-bit installer](https://jykim74.github.io/msi/CertStudio-enV234.msi)

Double-click the downloaded MSI file to start the Setup Wizard. Confirm the product name and version on the welcome screen, then click **Next**.

![CertStudio Setup Wizard welcome screen](https://jykim74.github.io/certstudio_man/more_images/install_win_1.png)

## 2. Choose the installation folder

Review the destination folder. Click **Next** to use the default location. To install to a different location, click **Change...**, choose a folder, and then click **Next**.

![Choose the installation folder](https://jykim74.github.io/certstudio_man/more_images/install_win_2.png)

## 3. Start installation

Review the installation settings and click **Install** to begin. Click **Back** if you need to change an earlier setting.

![Ready to install confirmation](https://jykim74.github.io/certstudio_man/more_images/install_win_3.png)

If Windows User Account Control (UAC) appears, review the installer prompt and approve it to continue. Administrator approval may be required.

## 4. Wait for installation to finish

Wait while the Setup Wizard installs CertStudio. Do not close the wizard during installation.

## 5. Finish and launch CertStudio

When the completion screen appears, click **Finish** to close the Setup Wizard.

![CertStudio installation in progress](https://jykim74.github.io/certstudio_man/more_images/install_win_4.png)

Find **CertStudio** in the Start menu and launch it. On first launch, select **File > New** to create a database or **File > Open** to open an existing one. See the [CertStudio Basic Usage Guide](get_start.md) for common workflows.

## Troubleshooting

- If the Setup Wizard does not start, confirm that the MSI download is complete and try again.
- If you see an installation permission error, check whether your Windows account has permission to install applications. Managed computers may require administrator approval.
- If CertStudio does not start after installation, note the error message, Windows version, and installer version.
- To uninstall CertStudio, open Windows **Settings > Apps > Installed apps** and select CertStudio. Database files are managed separately from the application, so back up any data you need before uninstalling.

## References

- [CertStudio Windows 64-bit installer](https://jykim74.github.io/msi/CertStudio-enV234.msi)
- [CertStudio downloads and update history](https://jykim74.github.io/software/2024/03/08/CertStudioUpdate.html)
- [CertStudio Basic Usage Guide](get_start.md)
