---
title: "Install BERStudio on Linux"
description: "Install and launch BERStudio on Linux from the ZIP archive using the terminal."
---

# Install BERStudio on Linux

The Linux download is a ZIP archive. The screenshot below shows the terminal commands used to extract the archive and start BERStudio.

![Linux terminal showing the BERStudio ZIP archive being extracted and BERStudio.sh launched](https://jykim74.github.io/berstudio_man/more_images/install_linux.png)

## Install and launch

1. Download the Linux ZIP package, `BERStudioV296.zip`, and open a terminal in the directory where it was saved.
2. Extract the archive:

   ```sh
   unzip -q BERStudioV296.zip
   ```

3. Change to the extracted application directory:

   ```sh
   cd BERStudioV296
   ```

4. Start BERStudio:

   ```sh
   ./BERStudio.sh
   ```

The archive name and extracted directory shown above include a specific release version. They may change between releases. Replace `BERStudioV296.zip` and `BERStudioV296` in the commands with the actual archive filename and directory name for the version you downloaded. If the archive is saved elsewhere, use its actual path as well.
