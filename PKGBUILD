# Maintainer: Phillip Schichtel <phillip@schich.tel>

pkgbase=kata-containers
pkgname=(
  kata-runtime
  kata-ctl
  kata-containers-image
  kata-kernel
  kata-kernel-dragonball
)
pkgver=4.5.0
pkgrel=1
# Both pinned by upstream, see versions.yaml (assets.kernel, externals.libseccomp)
_kernelver=6.18.62
_seccompver=2.6.1
_kerneldir=linux-$_kernelver-kata-$pkgver
# build-kernel.sh options for the kernel with upstream's Dragonball patches
_dragonball_args=(-b dragonball-experimental -t dragonball)
pkgdesc="Lightweight virtual machines for containers"
arch=(x86_64)
url="https://katacontainers.io"
license=(Apache-2.0)
makedepends=(
  # runtime and agent
  rust
  rust-musl
  # bundled zlib-ng of Dragonball
  cmake
  # static libseccomp for the agent
  gperf
  kernel-headers-musl
  musl
  # kernel
  bc
  cpio
  # guest image
  busybox
  erofs-utils
  parted
  qemu-img
  # runtime dependencies of kata-runtime and kata-ctl
  kmod
  openssl
  virtiofsd
)
# LTO objects from C dependencies cannot be linked into the static musl agent
options=(!lto)
source=(
  "$pkgbase-$pkgver.tar.gz::https://github.com/kata-containers/kata-containers/archive/refs/tags/$pkgver.tar.gz"
  "https://github.com/kata-containers/kata-containers/releases/download/$pkgver/$pkgbase-$pkgver-vendor.tar.gz"
  "https://cdn.kernel.org/pub/linux/kernel/v${_kernelver%%.*}.x/linux-$_kernelver.tar.xz"
  "https://cdn.kernel.org/pub/linux/kernel/v${_kernelver%%.*}.x/linux-$_kernelver.tar.sign"
  "https://github.com/seccomp/libseccomp/releases/download/v$_seccompver/libseccomp-$_seccompver.tar.gz"{,.asc}
)
# The vendor tarball is unpacked into the source tree, the kernel by upstream's
# build-kernel.sh.
noextract=(
  "$pkgbase-$pkgver-vendor.tar.gz"
  "linux-$_kernelver.tar.xz"
)
b2sums=('8276c34354d098cbdc9c4b99726cf36c5e8aa6262e5a57e3b2109b73cc3d7774b1b09d12b6d939acfedf6808bd95c4d22cc80d2fa7973e69dfa0852248d825f3'
        '0874be2ca11a724d88bd3cebcf4b800f2e209a53c382f770c8a9449fcded9d4e04aa93c2bb0034b3363f7bbbe1f6316a4eb3ae30c2291f9ed2ad3362497d7f0b'
        'e5b0eef407345ad6b114f9cdcc8df965b35b4250a6a22ed6c5ca3cb4a932363961fbf6848ae35affe8447a84a970c603c82ae816cb1b5ba1e2fa19459ddad0b5'
        'SKIP'
        '05d9d1b584afa399f1f3cb8d27b659aabbbe66b639743ee48b186d44ee506a6399c84acb08ec216e0f26d15b94f6e37464dd4568327ac879e30a8a12615bc1f5'
        'SKIP')
validpgpkeys=(
  647F28654894E3BD457199BE38DBBDC86092693E # Greg Kroah-Hartman
  47A68FCE37C7D7024FD65E11356CE62C2B524099 # Tom Hromatka (libseccomp)
)

_cgroup2="cgroup_no_v1=all systemd.unified_cgroup_hierarchy=1"
_make_args=(
  PREFIX=/usr
  BINDIR=/usr/bin
  LIBEXECDIR=/usr/lib
  LIBC=gnu
  # The default features of runtime-rs and dragonball. Left out: openvmm (not
  # packaged for Arch).
  RUNTIME_RS_BACKENDS=qemu,cloud-hypervisor,firecracker,remote,dragonball
  # Upstream relies on systemd in the guest to use cgroup v2 for these two. The
  # agent as init needs to be told, and the kernel lacks most of cgroup v1.
  KERNELPARAMS_DB="console=ttyS1 agent.log_vport=1025 $_cgroup2"
  KERNELPARAMS_FC="console=ttyS0 agent.log_vport=1025 $_cgroup2"
)

_env() {
  # Do not pick up the commit of the AUR repository surrounding $srcdir
  export GIT_CEILING_DIRECTORIES="$srcdir"

  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR="$srcdir/target"
}

_build_kernel_sh() {
  local dir="$1"; shift
  "$srcdir/$pkgbase-$pkgver/tools/packaging/kernel/build-kernel.sh" \
    -a "$CARCH" -v "$_kernelver" -k "$srcdir/$dir" "$@"
}

_setup_kernel() {
  # Keep an already configured kernel tree, so that repeated builds are incremental
  cd "$srcdir"
  [[ ! -f "$1/.config" ]] || return 0
  # build-kernel.sh downloads nothing if it finds the tarball and its checksum
  sha256sum "linux-$_kernelver.tar.xz" > "linux-$_kernelver.tar.xz.sha256"
  _build_kernel_sh "$@" -f setup < /dev/null
}

prepare() {
  cd "$pkgbase-$pkgver"
  tar -xf "$srcdir/$pkgbase-$pkgver-vendor.tar.gz" ./.cargo ./vendor

  _setup_kernel "$_kerneldir"
  _setup_kernel "$_kerneldir-dragonball" "${_dragonball_args[@]}"
}

_build_agent() {
  # The agent is linked statically against musl, like upstream does
  local seccomp="$srcdir/libseccomp-$_seccompver-musl"
  if [[ ! -f "$seccomp/lib/libseccomp.a" ]]; then
    cd "$srcdir/libseccomp-$_seccompver"
    CC=musl-gcc CFLAGS="-O2" CPPFLAGS="" LDFLAGS="" ./configure \
      --prefix="$seccomp" --enable-static --disable-shared
    make
    make install
  fi

  # The protocols crate generates its sources in place, once for the agent and once
  # for the runtime. Reset the timestamps, to not rebuild on the next run.
  cd "$srcdir/$pkgbase-$pkgver/src/libs/protocols"
  touch -r Cargo.toml src/*.rs

  cd "$srcdir/$pkgbase-$pkgver/src/agent"
  make src/version.rs
  LIBSECCOMP_LINK_TYPE=static LIBSECCOMP_LIB_PATH="$seccomp/lib" \
    cargo build --frozen --release --target "$CARCH-unknown-linux-musl" \
    -p kata-agent --features seccomp,init-data
}

_build_runtime() {
  # Not built through make, which turns warnings of newer compilers into errors
  cd "$srcdir/$pkgbase-$pkgver/src/runtime-rs"
  make "${_make_args[@]}" static-checks-build
  make -C ../tools/kata-ctl LIBC=gnu static-checks-build
  # Upstream uses fat LTO and a single codegen unit, for which 4 GB of memory are
  # not enough. kata-ctl shares most of its dependencies with the runtime, building
  # both at once compiles them only once.
  CARGO_PROFILE_RELEASE_LTO=thin \
    cargo build --frozen --release --target "$CARCH-unknown-linux-gnu" \
    -p runtime-rs -p kata-ctl --features runtime-rs/dragonball
}

_build_image() {
  # Upstream's images are Ubuntu root filesystems put together by privileged
  # containers. Use the agent as init instead (AGENT_INIT=yes), which needs
  # nothing else in the guest. busybox is the shell for the debug console.
  local rootfs="$srcdir/rootfs"
  rm -rf "$rootfs"
  install -d "$rootfs"/{dev,etc,proc,run,sys,usr/bin,var}
  install -dm1777 "$rootfs/tmp"
  ln -s usr/bin "$rootfs/bin"
  ln -s usr/bin "$rootfs/sbin"
  ln -s bin "$rootfs/usr/sbin"
  ln -s ../run "$rootfs/var/run"
  ln -s ../tmp "$rootfs/var/tmp"
  echo localhost > "$rootfs/etc/hostname"
  touch "$rootfs/etc/resolv.conf" # bind mount target, has to exist

  install -m755 "$CARGO_TARGET_DIR/$CARCH-unknown-linux-musl/release/kata-agent" \
    "$rootfs/usr/bin/kata-agent"
  strip "$rootfs/usr/bin/kata-agent"
  ln -s kata-agent "$rootfs/usr/bin/init"
  ln -s usr/bin/kata-agent "$rootfs/init"

  install -m755 /usr/bin/busybox "$rootfs/usr/bin/busybox"
  local applet
  for applet in $(busybox --list); do
    [[ -e "$rootfs/usr/bin/$applet" ]] || ln -s busybox "$rootfs/usr/bin/$applet"
  done

  cd "$srcdir"
  fakeroot -- env USER=root GROUP=root AGENT_INIT=yes \
    "$pkgbase-$pkgver/tools/osbuilder/image-builder/image_builder.sh" \
    -f erofs -o "$srcdir/kata-containers.img" "$rootfs"
  (cd "$rootfs" && find . -print0 | LC_ALL=C sort -z |
    fakeroot -- cpio --null --reproducible -H newc -o | gzip -9n) > kata-containers-initrd.img
}

build() {
  _env

  (_build_agent)
  (_build_image)
  (_build_runtime)

  # Constant build information (the date is the one of the kernel release), to
  # not relink an unchanged kernel and to not defeat ccache
  export KBUILD_BUILD_HOST=archlinux KBUILD_BUILD_USER="$pkgbase" KBUILD_BUILD_VERSION=1
  KBUILD_BUILD_TIMESTAMP="$(date -Rur "$_kerneldir/Makefile")"
  export KBUILD_BUILD_TIMESTAMP
  make -C "$_kerneldir" ARCH="$CARCH" vmlinux bzImage
  make -C "$_kerneldir-dragonball" ARCH="$CARCH" vmlinux bzImage
}

check() {
  "target/$CARCH-unknown-linux-gnu/release/containerd-shim-kata-v2" --version
  "target/$CARCH-unknown-linux-gnu/release/kata-ctl" version
  rootfs/usr/bin/kata-agent --version
  # MBR + DAX header (2 MiB), then the partition at 1 MiB
  fsck.erofs --offset=$((3 * 1024 * 1024)) kata-containers.img
}

package_kata-runtime() {
  pkgdesc+=" (runtime)"
  depends=(
    glibc
    libgcc
    openssl
    "kata-containers-image=$pkgver"
    "kata-kernel=$pkgver"
    virtiofsd
  )
  optdepends=(
    'qemu-system-x86: default hypervisor'
    'cloud-hypervisor: alternative hypervisor'
    'firecracker: alternative hypervisor'
    'kata-kernel-dragonball: guest kernel for the built-in Dragonball hypervisor'
    'containerd: run containers with Kata'
    'kata-ctl: debugging, monitoring and volume management'
  )

  _env
  cd "$pkgbase-$pkgver/src/runtime-rs"
  make "${_make_args[@]}" DESTDIR="$pkgdir" install-configs
  # Drop configurations for guests that are not packaged: NVIDIA and confidential
  # guests, Azure Linux
  rm -f "$pkgdir"/usr/share/defaults/kata-containers/runtime-rs/configuration-*{nvidia,coco-dev,-se-,-snp-,-tdx-,azure}*.toml

  install -Dm755 -t "$pkgdir/usr/bin" \
    "$CARGO_TARGET_DIR/$CARCH-unknown-linux-gnu/release/containerd-shim-kata-v2"
}

package_kata-ctl() {
  pkgdesc+=" (command line tool)"
  depends=(
    glibc
    kmod
    libgcc
    openssl
  )
  optdepends=('kata-runtime: manage running sandboxes')

  install -Dm755 -t "$pkgdir/usr/bin" \
    "target/$CARCH-unknown-linux-gnu/release/kata-ctl"
}

package_kata-containers-image() {
  pkgdesc+=" (guest image and initrd)"
  license=(Apache-2.0 GPL-2.0-only) # kata-agent, busybox
  conflicts=(kata-containers-image-bin)

  install -Dm644 -t "$pkgdir/usr/share/kata-containers" \
    kata-containers.img kata-containers-initrd.img
}

package_kata-kernel() {
  pkgdesc+=" (guest kernel)"
  license=(GPL-2.0-only)
  provides=(linux-kata)
  conflicts=(linux-kata)
  options=(!strip !debug)

  DESTDIR="$pkgdir" PREFIX=/usr _build_kernel_sh "$_kerneldir" install
}

package_kata-kernel-dragonball() {
  pkgdesc+=" (Dragonball guest kernel)"
  license=(GPL-2.0-only)
  options=(!strip !debug)

  DESTDIR="$pkgdir" PREFIX=/usr _build_kernel_sh "$_kerneldir-dragonball" \
    "${_dragonball_args[@]}" install
}
