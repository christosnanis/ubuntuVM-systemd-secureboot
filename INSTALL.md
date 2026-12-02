#### Install on top of kvm_intel + kvm virt stack
```bash
sudo pacman -S sbsigntools

# first ensure that Intel VT-x is enabled from host BIOS
sudo pacman -S --needed sdl2_image
sudo pacman -S --needed qemu-common
sudo pacman -S --needed qemu-ui-sdl
sudo pacman -S --needed qemu-audio-sdl
sudo pacman -S --needed libaio
sudo pacman -S --needed qemu-img

# sudo pacman -S --needed qemu-system-x86-firmware
sudo pacman -S --needed edk2-ovmf # UEFI support
sudo pacman -S --needed vde2      # Virtual Distributed Ethernet switches (VDE networking) -> pulls in wolfssl
sudo pacman -S --needed libslirp  # user-space NAT networking
sudo pacman -S --needed libxdp    # XDP/eBPF networking support (VM networking)
sudo pacman -S --needed libbpf
# sudo pacman -Q libbpf
# pkg-config --modversion libbpf
# pkg-config --cflags --libs libbpf
# pkg-config --variable=pcfiledir libbpf
```

### Continue with installing QEMU system utility on host
```bash
mkdir qemu_download
cd qemu_download

wget https://download.qemu.org/qemu-11.1.2.tar.xz
tar -xvf qemu-11.1.2.tar.xz
cd qemu-11.1.2

# you can configure the meson build before running it:
# meson configure build -D bpf=enabled
# meson configure build -D bpf=disabled
./configure \
    --prefix=/usr \
    --target-list=x86_64-softmmu \
    --without-default-features \
    --enable-kvm \
    --enable-sdl \
    --enable-sdl-image \
    --audio-drv-list=sdl \
    --enable-linux-aio \
    --enable-tools \
    --enable-vde \
    --enable-slirp \
    --enable-bpf \
    --enable-af-xdp \
    --enable-pixman \
    --enable-fdt=disabled \
    --disable-capstone \
    --disable-rdma \
    --disable-libdaxctl \
    --disable-virtfs \
    --disable-install-blobs \
    --enable-trace-backends=nop \
    --disable-docs

ninja -C build
sudo ninja -C build install

# then find executable
/usr/bin/qemu-system-x86_64

# and check config
qemu-system-x86_64 --version
qemu-system-x86_64 -machine help
qemu-system-x86_64 -machine q35,help

# validate SDL support
/usr/bin/qemu-system-x86_64 -display help

# validate support for different network configurations
/usr/bin/qemu-system-x86_64 -netdev help
```
