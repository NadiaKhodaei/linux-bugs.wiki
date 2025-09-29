## Overview
This document provides a comprehensive troubleshooting guide (manual flash) for the Jetson AGX Orin, focusing on recovering from boot issues, performing clean flashing, preparing NVMe SSDs, migrating the root filesystem, and configuring hybrid boot setups using `extlinux.conf`.

---

## 1. Flashing Jetson AGX Orin to Internal eMMC (`mmcblk0p1`)

### Why Flash to eMMC First?
- eMMC is the most stable and reliable boot medium on Jetson AGX Orin.
- It allows you to recover even if NVMe is missing, corrupted, or failed.

### Flash Process
1. Put Jetson in **Recovery Mode**:
   - Hold **Force Recovery** button.
   - Tap **Reset** button once.
   - Release **Force Recovery** button.

2. On the host PC, confirm detection:
   ```bash
   lsusb
   ```
   Output should include:
   ```bash
   0955:7020 NVIDIA Corp.
   ```

3. Flash to internal storage:
   ```bash
   cd ~/nvidia/nvidia_sdk/JetPack_6.1_Linux_JETSON_AGX_ORIN/Linux_for_Tegra/
   sudo ./flash.sh jetson-agx-orin-devkit mmcblk0p1
   ```

4. After reboot, confirm in the Jetson:
   ```bash
   mount | grep ' / '
   ```
   Expected: `/dev/mmcblk0p1 on / type ext4`

---

## 2. Preparing NVMe SSD (if not detected or unformatted)

### Common Issues
- `df -h` doesn't show NVMe because it's unpartitioned or unformatted.
- Use `lsblk` or `dmesg | grep -i nvme` to confirm physical detection.

### Partition and Format NVMe
```bash
sudo parted /dev/nvme0n1 --script mklabel gpt
sudo parted /dev/nvme0n1 --script mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/nvme0n1p1
```

### Mount NVMe SSD
```bash
sudo mkdir -p /mnt/nvme
sudo mount /dev/nvme0n1p1 /mnt/nvme
```

---

## 3. Copying Root Filesystem to NVMe

### Clone Root from eMMC to NVMe
```bash
sudo rsync -aAXv / /mnt/nvme --exclude={"/mnt/nvme","/proc","/sys","/tmp","/dev","/run","/media","/lost+found"}
```

### Get PARTUUID of NVMe Partition
```bash
lsblk -o NAME,UUID,PARTUUID
sudo blkid /dev/nvme0n1p1

```
Example:
```
nvme0n1p1  PARTUUID=0158072c-ecab-4f66-b0db-b2c3d1775973
```

---

## 4. Switching Boot Root to NVMe via extlinux.conf

### Edit extlinux.conf
```bash
sudo nano /boot/extlinux/extlinux.conf
```

### Modify `APPEND` line from:
```bash
APPEND ${{cbootargs}} root=PARTUUID=15693abc-... rw rootwait rootfstype=ext4 ...
```
To:
```bash
APPEND ${{cbootargs}} root=PARTUUID=0158072c-ecab-4f66-b0db-b2c3d1775973 rw rootwait rootfstype=ext4 ...
```

### Reboot
```bash
sudo reboot
```

### Verify Boot Root is NVMe
```bash
mount | grep ' / '
```
Expected output:
```
/dev/nvme0n1p1 on / type ext4 ...
```

---

## 5. Wiping or Cleaning eMMC (Optional)

Only do this **after confirming Jetson boots from NVMe**.

### Wipe eMMC from NVMe Boot:
```bash
sudo wipefs -a /dev/mmcblk0
```
or
```bash
sudo parted /dev/mmcblk0 mklabel gpt
```

---

## 6. Troubleshooting "Device is busy" Errors

### Unmount Partition
```bash
sudo umount /dev/nvme0n1p1
sudo umount -l /dev/nvme0n1p1  # Lazy unmount
```

### Kill Processes Using It
```bash
sudo lsof /dev/nvme0n1p1
sudo fuser -km /dev/nvme0n1p1
```

---

## 7. Fixing Broken /etc/fstab Entries

If you see errors like "you may need to update /etc/fstab":

### Edit fstab
```bash
sudo nano /etc/fstab
```

- Remove or update any outdated UUID or device path referencing the old partition.
- Use `sudo blkid` to get current UUIDs.

Test changes before reboot:
```bash
sudo mount -a
```

---

## Notes
- Always use `PARTUUID` in `/boot/extlinux/extlinux.conf`
- Leave `/boot` on eMMC unless fully migrating U-Boot and kernel
- Reboot after each critical step and verify with `mount | grep ' / '`

---
