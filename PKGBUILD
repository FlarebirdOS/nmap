pkgname=nmap
pkgver=7.97
pkgrel=1
pkgdesc="Utility for network discovery and security auditing"
arch=('x86_64')
url="https://nmap.org"
license=('LicenseRef-Nmap-Public-Source-License-Version-0.95')
depends=(
    'gcc-libs'
    'glibc'
    'libpcap'
    'libssh2'
    'lua'
    'openssl'
    'pcre2'
    'zlib'
)
source=(https://nmap.org/dist/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(af98f27925c670c257dd96a9ddf2724e06cb79b2fd1e0d08c9206316be1645c0)

prepare() {
    cd ${pkgname}-${pkgver}

    # ensure we build devendored deps
    rm -rf liblua libpcap libpcre macosx mwin32 libssh2 libz
    # fix build
    sed -e '/strlcat/d' -i libdnet-stripped/acconfig.h
    autoreconf -fiv -I /usr/share/gettext/m4
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --without-ndiff
        --without-zenmap
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
