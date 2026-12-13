# Halcyon installation guide
> **Warning:** Linux 6.1 is experimental.

### 1. Boot into bootloader mode

Turn off the phone. Hold **Volume Down + Power** until the bootloader menu appears, then connect it to your computer. Check that `fastboot devices` detects the phone:

```bash
fastboot devices
```

If no device ID appears, stop and troubleshoot the connection or drivers first.

### 2. Flash the images from this build

From the folder where you downloaded the files, open Command Prompt/Terminal and run these commands one at a time:

```bash
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash boot boot.img
fastboot reboot bootloader
```

Once the bootloader menu appears again, use the volume buttons to select **Recovery Mode**, then press Power to confirm. Halcyon Recovery should start.

### 3. Prepare the partitions

In Lineage Recovery:

1. Select **Apply update** → **Apply from ADB**.
2. On your computer, install the included package that copies the partitions:

   ```bash
   adb -d sideload copy-partitions-xxxxxxx-signed.zip
   ```

3. When it finishes, return to the recovery main menu and select **Factory reset** → **Format data / factory reset**. Confirm the wipe.

### 4. Install the ROM

1. Select **Apply update** → **Apply from ADB** again.
2. On your computer, run:

   ```bash
   adb -d sideload halcyon-24.0-xxxxx-UNOFFICIAL-corfur-signed.zip
   ```

3. Wait for Recovery to indicate that the installation is complete. Then select **Reboot system now**.
4. The first boot may take several minutes; do not interrupt it.
