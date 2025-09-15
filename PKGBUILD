pkgname=libidn
pkgver=1.43
pkgrel=1
pkgdesc="Implementation of the Stringprep, Punycode and IDNA specifications"
arch=('x86_64')
url="https://www.gnu.org/software/libidn/"
license=(
    'LGPL-3.0-or-later'
    'GPL-2.0-or-later'
    'GPL-3.0-or-later'
    'GFDL-1.3-or-later'
)
depends=('glibc')
source=(https://ftp.gnu.org/gnu/libidn/${pkgname}-${pkgver}.tar.gz)
sha256sums=(bdc662c12d041b2539d0e638f3a6e741130cdb33a644ef3496963a443482d164)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
