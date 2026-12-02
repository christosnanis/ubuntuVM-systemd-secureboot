# ubuntuVM-systemd-secureboot
A guide on how to install and setup Ubuntu Virtual Machines on Linux hosts (tested with systemd archlinux) using QEMU. The tutorial addresses generating platform keys and signing them per SecureBoot specification.

### Basic stack
**Host OS**

> **systemd archlinux** (tested with version 262 - probably requires systemd 253 or newer)

> **kvm** + **kvm_intel** (full virtualization of kernel for CPU)

> **QEMU** VM runtime (+ built-in virtual disk support)

> **SDL** backend for displaying guest

**Host Firmware**
> **SeaBIOS** (for legacy mode) or **OVMF** UEFI (for UKI UEFI SecureBoot)

**Guest**:
> latest **Ubuntu** .iso image (currently 26.04.1) later configured after its installation for booting with systemd

> Ubuntu kernel initially configured as **initramfs** + **systemd**, then after installation configured as OVMF-verified **Signed UKI** (using **ukify** or **dracut**)

**Guest Platform Security**: 
- **OVMF** verifies **systemd-boot**. SecureBoot firmware verification can also be applied each time systemd-boot launches the signed UKI. This behavior is optionable via **EFI Firmware** on Boot Menu.
- **UEFI Secure Boot** has two relevant platform states:
     1. **Setup Mode**: No Platform Key (PK) is enrolled. The firmware permits initial key enrollment.
     2. **User Mode**: A Platform Key is enrolled. Authenticated updates are required for changes to the Secure Boot databases.
- To successfully enroll the keys during the installer **Setup Mode** must be enabled and **Secure Boot** disabled (and/or **Attempt SecureBoot** disabled if selected from EFI Firmware Menu).
- Secure boot keys (in order of command):
     1. **PK**:
          - Owns the Secure Boot platform.
          - PK.key is used for generating PK.auth and KEK.auth.
     2. **KEK**:
          - Authorizes changes to the trust databases.
          - KEK.key is used to generate db.auth.
     3. **db**: Authorizes EFI executables, including systemd-boot and UKIs (used to sign UKIs).
- Host holds in **vm_images/ubuntu/vm-keys** a directory with:
     1. PK.key, KEK.key, db.key and their certificates.
     2. Temporarily holds copies of Guest's unsigned .efi files.
     3. Signs EFI binaries with sbsign using also db.key + db.crt that were created by openssl.
- Guest holds in **/boot/efi/loader/keys/Custom**:
     1. PK.auth, KEK.auth, db.auth after being copied from host who generated them.
     2. Guest UEFI may create an option on boot menu called "Enroll Secure Boot keys Custom".

### OVMF Secure Boot Keys
On Arch host, firmware files should be found in /usr/share/edk2/x64/:
- OVMF.4m.fd (firmware bundle)
- OVMF_CODE.4m.fd (firmware executable image)
- OVMF_CODE.secboot.4m.fd (SecureBoot-capable firmware executable)
- OVMF_VARS.4m.fd (EFI vars)

### Enrolling keys for SecureBoot
- Authenticated UEFI variable updates (PK.auth, KEK.auth, db.auth) are transferred into the guest EFI System Partition (ESP). 
- Then UEFI firmware enrolls them. 
- Generated .key files are not intended for the guest machine or the ESP flash.

## Follow INSTALL.md instructions for doing a pacman-based installation

### Host holds a directory used for Guest runtimes
```
~/vm_images/
    ubuntu/
        vm.raw
        vm_VARS.fd
        ubuntu.iso
        vm-keys/
            db.auth
            db.crt
            db.esl
            db.key
            KEK.auth
            KEK.crt
            KEK.esl
            KEK.key
            PK.auth
            PK.crt
            PK.esl
            PK.key
```

### VM runtime on host
```
vm.raw virtual disk image
      |
Ubuntu .iso image
      |
vm_VARS.fd
      |
Secure Boot keys
      |
systemd-boot + UKI/.efi files
```

### Structure
```
  OVMF
   |
  \ /
Custom PK
   |
  \ /
Custom KEK
   |
  \ /
Custom db
   |
   -> systemd-bootx64.efi
   |
  \ /
Signed Ubuntu UKI
   |
  \ /
Ubuntu + LVM
```

### Goals
1. Setup UEFI firmware with Secure Boot enabled and establish persistent enrolled keys for the guest from host
2. (Optional/Configurable) Choose a connectivity method for the guest and set it up from host or with a combination of settings
```bash
# verify that 'secure-boot' and 'requires-smm' are included
cat /usr/share/qemu/firmware/50-edk2-ovmf-x86_64-secure-4m.json

# create a private copy of the default variables in a new dir for the installation
mkdir -p /home/"$USER"/vm_images/ubuntu
chmod 700 /home/"$USER"/vm_images /home/"$USER"/vm_images/ubuntu

# Download latest Ubuntu .iso image (e.g. 26.04.1 LTS at 5.9 GBs)
(download from browser) https://ubuntu.com/download/desktop
mv /home/"$USER"/Downloads/ubuntu-26.04.1-desktop-amd64.iso /home/"$USER"/vm_images/ubuntu/ubuntu-26.04.1.iso

# create virtual disk for guest (RAW format)
qemu-img create -f raw /home/"$USER"/vm_images/ubuntu/vm.raw 33G
qemu-img info /home/"$USER"/vm_images/ubuntu/vm.raw

# copy OVMF EFI vars
cp /usr/share/edk2/x64/OVMF_VARS.4m.fd /home/"$USER"/vm_images/ubuntu/vm_VARS.fd
chmod 600 /home/"$USER"/vm_images/ubuntu/vm_VARS.fd

# file spec
file /home/"$USER"/vm_images/ubuntu/vm_VARS.fd
# size of VARS
stat -c '%n %s bytes' /home/"$USER"/vm_images/ubuntu/vm_VARS.fd
# img info
qemu-img info /home/"$USER"/vm_images/ubuntu/vm_VARS.fd

# for backups:
mkdir -p /home/"$USER"/vm_images/ubuntu/backups
chmod 700 /home/"$USER"/vm_images/ubuntu/backups
cp /home/"$USER"/vm_images/ubuntu/vm_VARS.fd /home/"$USER"/vm_images/ubuntu/backups/vm_VARS.original.fd
```

### Signing Operations
- cert-to-efi-sig-list: Convert certificate into EFI signature-list format
- sign-efi-sig-list:    Create authenticated update -> Sign the update for a UEFI variable
- UEFI firmware / efi-updatevar: Enroll keys
- Sign systemd-boot: sbsign -> Sign systemd-bootx64.efi with your private db.key
```bash
# create secure boot keys

### create protected dir
mkdir -p /home/"$USER"/vm_images/ubuntu/vm-keys
chmod 700 /home/"$USER"/vm_images/ubuntu/vm-keys
cd /home/"$USER"/vm_images/ubuntu/vm-keys

### Platform Key (PK)
openssl req -new -x509 -newkey rsa:3072 \
  -sha256 -days 30 -nodes \
  -subj "/CN=VM Platform Key/" \
  -keyout /home/"$USER"/vm_images/ubuntu/vm-keys/PK.key -out /home/"$USER"/vm_images/ubuntu/vm-keys/PK.crt
cert-to-efi-sig-list /home/"$USER"/vm_images/ubuntu/vm-keys/PK.crt /home/"$USER"/vm_images/ubuntu/vm-keys/PK.esl
sign-efi-sig-list -k /home/"$USER"/vm_images/ubuntu/vm-keys/PK.key -c /home/"$USER"/vm_images/ubuntu/vm-keys/PK.crt PK /home/"$USER"/vm_images/ubuntu/vm-keys/PK.esl /home/"$USER"/vm_images/ubuntu/vm-keys/PK.auth

### Key Exchange Key (KEK)
openssl req -new -x509 -newkey rsa:3072 \
  -sha256 -days 30 -nodes \
  -subj "/CN=VM Key Exchange Key/" \
  -keyout /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.key -out /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.crt
cert-to-efi-sig-list /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.crt /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.esl
sign-efi-sig-list -k /home/"$USER"/vm_images/ubuntu/vm-keys/PK.key -c /home/"$USER"/vm_images/ubuntu/vm-keys/PK.crt KEK /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.esl /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.auth

### Signature Database (db)
openssl req -new -x509 -newkey rsa:3072 \
  -sha256 -days 30 -nodes \
  -subj "/CN=VM Image Signing Key/" \
  -keyout /home/"$USER"/vm_images/ubuntu/vm-keys/db.key -out /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt
cert-to-efi-sig-list /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt /home/"$USER"/vm_images/ubuntu/vm-keys/db.esl
sign-efi-sig-list -k /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.key -c /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.crt db /home/"$USER"/vm_images/ubuntu/vm-keys/db.esl /home/"$USER"/vm_images/ubuntu/vm-keys/db.auth

### set restrictive permissions
chmod 600 /home/"$USER"/vm_images/ubuntu/vm-keys/*.key
ls -lh /home/"$USER"/vm_images/ubuntu/vm-keys/*.auth

# To cleanup after a broken install or certificate update
rm -rf /home/$USER/vm_images/ubuntu/vm-keys/*
# and re-generate as before
```

### Run VM Ubuntu installer on SDL-based display 
Can either not configure network at all, or do SLIRP-style host-based userspace networking for doing the installer
```bash
# plain command may also need
- kvmvapic.bin: KVM paravirtualized APIC ROM
- vgabios-stdvga.bin: Standard VGA BIOS ROM

# But we are doing
qemu-system-x86_64 \
 -enable-kvm -machine q35,smm=on -cpu host -smp 4 -m 4096 \
 -global driver=cfi.pflash01,property=secure,value=on \
 -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/edk2/x64/OVMF_CODE.secboot.4m.fd \
 -drive if=pflash,format=raw,unit=1,file=/home/"$USER"/vm_images/ubuntu/vm_VARS.fd \
 -drive file=/home/"$USER"/vm_images/ubuntu/vm.raw,format=raw,if=virtio \
 -cdrom /home/"$USER"/vm_images/ubuntu/ubuntu-26.04.1.iso \
 -boot menu=on,once=d \
 -display sdl \
 -vga none \
 -device secondary-vga \
 -netdev user,id=net0 \
 -device virtio-net-pci,netdev=net0
```

The specs of the example command above are:
- KVM hardware acceleration
- Host CPU passthrough
- 4 virtual CPUs
- 4 GB RAM
- RAW virtual disk

Command specifics:
- **q35** selects the virtual motherboard
- **smm=on** enables System Management Mode for protected ops
- **if=pflash** attaches as flash device a file
- The **pflash** QEMU option uses **unit=0** for firmware code and **unit=1** for firmware variables

### Inside the SDL window installer
1. Choose Try or Install Ubuntu in QEMU VM's Boot Menu
2. Choose wired connection
3. Install ubuntu
4. Interactive installation
5. Default selection
6. Don't install third-party drivers and libraries for WiFi and graphics

    **Variation 1** (disk unencrypted) **installation:**
    - Select vda device (33 GB - may end up larger)
    - In 'Device for bootloader installation' select vda device. This creates a fat32 volume called vda1 in /boot/efi (approx. 1 GB)
    - Select it and then select change to edit it as: VFAT of 1024 MB in /boot/efi (to be formatted)
    - Select the + symbol to now create the root filesystem
    - Do 32 GBs of used as ext4 with mount point of '/' (root)
    - Open a terminal in the installer before proceeding and do
        ```bash
        sudo parted /dev/vda print
        ```
        If Partition Table is unknown or non-GPT and disk flags empty, do
        ```bash
        sudo parted /dev/vda --script mklabel gpt
        sudo parted /dev/vda print
        ```
    - Enter your credentials for this VM
    - Select timezone

    **Variation 2** (LUKS-encrypted disk) **installation:**
    - Select Erase disks and install ubuntu
    - Select Encrypt with passphrase
    - Enter passphrase at next menu
    - Enter your credentials for this VM
    - Select timezone
    - Open a terminal in the installer before proceeding and do:
        ```bash
        sudo parted /dev/vda print
        ```
        If Partition Table is unknown or non-GPT and disk flags empty, do:
        ```bash
        sudo parted /dev/vda --script mklabel gpt
        sudo parted /dev/vda print
        ```
        The layout for variation 2 is different than variation 1:
        - vda1 is fat32 for /boot/efi
        - vda2 is ext4 for  /boot
        - vda3 is ext4 for  /
8. Install and shutdown or configure networking and name resolution (this tutorial uses a bridged connection)

### ! This is the point for setting up your preferred networking configuration
Look up for different configurations on qemu command params:
- netdev
- device

### Then start the VM again to proceed with setting up secureboot. This example assumes having set up bridged networking.
```bash
# clear cache files if ram is bloated
sudo su
echo 3 | tee /proc/sys/vm/drop_caches

# You need to add -netdev and -device arguments according to your network configuration for this command
nohup qemu-system-x86_64 \
    -enable-kvm -machine q35,smm=on -cpu host -smp 4 -m 4096 \
    -global driver=cfi.pflash01,property=secure,value=on \
    -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/edk2/x64/OVMF_CODE.secboot.4m.fd \
    -drive if=pflash,format=raw,unit=1,file=/home/"$USER"/vm_images/ubuntu/vm_VARS.fd \
    -drive file=/home/"$USER"/vm_images/ubuntu/vm.raw,format=raw,if=virtio \
    -boot menu=on \
    -display sdl \
    -vga none \
    -device secondary-vga \
    -netdev tap,id=net0,ifname=tap0,script=no,downscript=no \
    -device virtio-net-pci,netdev=net0 & disown
```
Update and/or install needed system packages for the rest of the installer
```bash
### needs internet connection
sudo apt update
sudo apt install systemd-boot
sudo apt-get install efitools
```
Test ssh from host to guest (needs to have enabled ssh from VM ubuntu settings)
```bash
# generate keys for ssh
sudo ssh-keygen -A

# find them
ls -la /etc/ssh/
sudo systemctl restart sshd
sudo sshd -T | grep -i hostkey

# example for bridged
ssh guestname@192.168.XXX.2

# test remote commands
ssh guestname@192.168.XXX.2 'ls -la /tmp'

# test remote ftp
sftp guestname@192.168.XXX.2
```
Verify Ubuntu booted in UEFI mode
```bash
ls -la /sys/firmware/efi
ls -la /sys/firmware/efi/efivars/
```
Verify secureboot state and systemd boot
```bash
mokutil --sb-state

# you should see:
# SecureBoot disabled
# Platform is in setup mode
# and that is correct!

# check if systemd boot is set
ls -l /boot/efi/EFI/systemd/
sudo cat /boot/efi/loader/loader.conf
```
Copy .auth files into the guest to enroll with systemd boot
```bash
# on guest
sudo mkdir -p /boot/efi/loader/keys/Custom

# on host
sudo scp /home/"$USER"/vm_images/ubuntu/vm-keys/PK.auth  guestname@192.168.XXX.2:/tmp/
sudo scp /home/"$USER"/vm_images/ubuntu/vm-keys/KEK.auth guestname@192.168.XXX.2:/tmp/
sudo scp /home/"$USER"/vm_images/ubuntu/vm-keys/db.auth  guestname@192.168.XXX.2:/tmp/

# on guest
sudo mv /tmp/PK.auth  /boot/efi/loader/keys/Custom/
sudo mv /tmp/KEK.auth /boot/efi/loader/keys/Custom/
sudo mv /tmp/db.auth  /boot/efi/loader/keys/Custom/
sudo chmod 700 /boot/efi/loader/keys/Custom
sudo chown root:root /boot/efi/loader/keys/Custom
sudo ls -la /boot/efi/loader/keys/Custom/

### enable manually enrolled keys
### systemd-boot should offer a manual enrollment entry for Custom
### It expects authenticated UEFI variable updates
sudo nano /boot/efi/loader/loader.conf
#### uncomment or add in it:
timeout 10
console-mode keep
secure-boot-enroll manual

### then verify with
bootctl --version
sudo bootctl status
sudo efibootmgr -v
########################
## Dont do this
#sudo nano /etc/default/grub
## and add/change:
#GRUB_TIMEOUT_STYLE=menu # or hidden for no boot entry menu
#GRUB_TIMEOUT=10
#sudo grub-editenv - unset menu_auto_hide
## regenerate initramfs images for all installed kernels
#sudo update-initramfs -u -k all
## regenerate GRUB bootloader configuration (/boot/grub/grub.cfg)
#sudo update-grub
########################
### check to find your enrolled keys
sudo efi-readvar

# verify firmware setup mode
sudo od -An -t u1 /sys/firmware/efi/efivars/SetupMode-*
# example: 6 0 0 0 0
# if final byte is 1 you have Setup Mode that means no PK enrolled
# if final byte is 0 you have User Mode that means PK is enrolled

# check secure boot mode
sudo od -An -t u1 /sys/firmware/efi/efivars/SecureBoot-*
# example: 6 0 0 0 0
# similary the final byte can be:
# if final byte is 1 then Secure Boot is enabled
# if final byte is 0 then Secure Boot is disabled

# find the systemd boot efi file that is going to be signed
# e.g. /boot/efi/EFI/systemd/systemd-bootx64.efi
find /boot/efi -iname '*systemd*efi'

# on host
sudo scp guestname@192.168.XXX.2:/boot/efi/EFI/systemd/systemd-bootx64.efi /home/"$USER"/vm_images/ubuntu/

### sign systemd boot efi using the private key
sudo sbsign --key /home/"$USER"/vm_images/ubuntu/vm-keys/db.key --cert /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt --output /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi

### verify sign operation
sbverify --list /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi
sbverify --cert /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi
sha256sum /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi
openssl x509 -in /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt -noout -fingerprint -sha256

### replace the unsigned one with the signed version
sudo scp /home/"$USER"/vm_images/ubuntu/systemd-bootx64.efi guestname@192.168.XXX.2:/tmp/

# on guest
sudo mv /boot/efi/EFI/systemd/systemd-bootx64.efi.bk
sudo install -o root -g root -m 644 /tmp/systemd-bootx64.efi /boot/efi/EFI/systemd/systemd-bootx64.efi
sbverify --list /boot/efi/EFI/systemd/systemd-bootx64.efi

### verify hash with host's
sha256sum /boot/efi/EFI/systemd/systemd-bootx64.efi

### finally verify the entry point used:
sudo efibootmgr -v | grep .efi
### should see Linux Boot Manager point to the systemd-bootx64.efi file
findmnt /boot/efi

### check options (you need them verbatim for dracut)
dracut --list-modules | grep -E 'uefi|kernel'
sudo grep -h '^options' /boot/efi/loader/entries/*.conf
# example: root=/dev/mapper/ubuntu--vg-ubuntu--lv ro quiet splash crashkernel=... systemd.machine_id=...

### generate uki
sudo dracut --force --uefi --kver "$(uname -r)" --kernel-cmdline "OPTIONS GO HERE" /boot/efi/EFI/Linux/linux.efi
objdump -h /boot/efi/EFI/Linux/linux.efi

### copy to host for signing
sudo scp guestname@192.168.XXX.2:/boot/efi/EFI/Linux/linux.efi /home/"$USER"/vm_images/ubuntu/

# on host
sudo sbsign --key /home/"$USER"/vm_images/ubuntu/vm-keys/db.key --cert /home/"$USER"/vm_images/ubuntu/vm-keys/db.crt --output /home/"$USER"/vm_images/ubuntu/linux.efi /home/"$USER"/vm_images/ubuntu/linux.efi
sudo sbverify --list /home/"$USER"/vm_images/ubuntu/linux.efi
sha256sum /home/"$USER"/vm_images/ubuntu/linux.efi

### return to sender and replace the old unsigned one
sudo scp /home/"$USER"/vm_images/ubuntu/linux.efi guestname@192.168.XXX.2:/tmp/

# on guest
sudo install -o root -g root -m 644 /tmp/linux.efi /boot/efi/EFI/Linux/linux.efi
sudo sbverify --list /boot/efi/EFI/Linux/linux.efi
sha256sum /boot/efi/EFI/Linux/linux.efi

### verify boot options to see UKI and .efi specifications
sudo bootctl list

### shutdown guest
shutdown now
```

### If you previously selected in EFI firmware menu in device manager -> secure boot configuration -> 'attempt secure boot', deselect it to apply SecureBoot
```bash
# verify at next boot
mokutil --sb-state
# should see:
# SecureBoot enabled
```
