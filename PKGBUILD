# Maintainer: objz <me@objz.dev>
# Build and install with: makepkg -sic
pkgname=rmcl
pkgver=0.6.4.r3.gb777c06
pkgrel=1
pkgdesc="Minecraft launcher TUI"
arch=('x86_64' 'aarch64')
url="https://github.com/objz/rmcl"
license=('GPL-3.0-only')
depends=('libxcb')
makedepends=('git' 'rust' 'cargo' 'jdk-openjdk')
provides=('rmcl')
conflicts=('rmcl-bin' 'rmcl-git' 'mcl-launcher' 'mcl-launcher-bin' 'mcl-launcher-git')
replaces=('rmcl-bin' 'rmcl-git' 'mcl-launcher' 'mcl-launcher-bin' 'mcl-launcher-git')
options=('!debug' '!lto')  # makepkg's C LTO breaks linking ring
source=("git+https://git.jakubb.xyz/jakub/rmcl.git")
sha256sums=('SKIP')

# makepkg defaults to ./src and ./pkg, which are this repo's own directories
# (`makepkg -c` would delete them), so keep everything under .makepkg instead.
BUILDDIR="$startdir/.makepkg/build"
SRCDEST="$startdir/.makepkg/sources"
mkdir -p "$BUILDDIR" "$SRCDEST"

pkgver() {
  cd "$srcdir/rmcl"
  git describe --long --tags | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
  export CARGO_HOME="$srcdir/cargo-home"
  export CARGO_TARGET_DIR="$srcdir/target"
  cd "$srcdir/rmcl"
  cargo build --release --locked
}

check() {
  export CARGO_HOME="$srcdir/cargo-home"
  export CARGO_TARGET_DIR="$srcdir/target"
  export XDG_CONFIG_HOME="$srcdir/xdg-config"
  mkdir -p "$XDG_CONFIG_HOME"
  cd "$srcdir/rmcl"
  cargo test --release --locked
}

package() {
  cd "$srcdir/rmcl"
  install -Dm755 "$srcdir/target/release/rmcl" "$pkgdir/usr/bin/rmcl"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}
