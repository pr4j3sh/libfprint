# Maintainer: pr4j3sh
# Based on AUR libfprint-goodix-538d-git (builds lbssousa/libfprint 538d/SIGFM fork)

pkgname=libfprint-goodix-538d
_pkgdirname=libfprint
pkgver=1.94.100.goodix538d.1
pkgrel=1
pkgdesc="libfprint with Goodix 538d (27c6:538d, goodixtls53xd) support — SIGFM matcher"
arch=(x86_64)
url="https://github.com/pr4j3sh/libfprint"
license=(LGPL-2.1-or-later)
depends=('libgusb>=0.3.0' nss pixman systemd-libs)
makedepends=(git gobject-introspection gtk-doc meson cmake pkg-config libgudev glib2-devel)
provides=(libfprint libfprint-2.so=2-64 libfprint-goodix-521d)
conflicts=(libfprint)
groups=(fprint)
options=(!emptydirs)
# Builds from this repo's tag. CI sets _tag via env or uses the default.
_tag="v${pkgver//.goodix538d/-goodix538d}"
source=("${pkgname}::git+${url}.git#tag=${_tag}")
sha256sums=('SKIP')

prepare() {
  cd "$srcdir/$pkgname"
  # Upstream glibc/gcc warning workaround (from AUR package)
  sed -i "/common_cflags = cc.get_supported_arguments(\[/a \    '-Wno-incompatible-pointer-types'," meson.build
}

build() {
  local meson_options=(
    -D drivers=all
    -D installed-tests=false
    -D introspection=false
    -D doc=false
  )

  arch-meson "$srcdir/$pkgname" build "${meson_options[@]}"
  meson compile -C build
}

package() {
  DESTDIR="$pkgdir" meson install -C build
}
