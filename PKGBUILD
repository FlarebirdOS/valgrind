pkgname=valgrind
pkgver=3.25.1
pkgrel=1
pkgdesc="Tool to help find memory-management problems in programs"
arch=('x86_64')
url="https://valgrind.org"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'perl'
)
options=('!lto')
source=(https://sourceware.org/pub/valgrind/${pkgname}-${pkgver}.tar.bz2
    valgrind-3.7.0-respect-flags.patch)
sha256sums=(61deb8d0727b45c268efdc1b3b6c9e679cd97cbf5ee4b28d1dead7c8b7a271af
    3c3ff442f87c708cf98ac5dd0b4d444b4565afbfa465f3412ea52cea5243c623)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 < ${srcdir}/valgrind-3.7.0-respect-flags.patch

    sed -i 's|/doc/valgrind||' docs/Makefile.in

    autoreconf -ifv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --datadir=/usr/share/doc/${pkgname}-${pkgver}
        --enable-lto=yes
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
