pkgname=libvpx
pkgver=1.15.2
pkgrel=1
pkgdesc="VP8 and VP9 codec"
arch=('x86_64')
url="https://www.webmproject.org"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('nasm')
source=(https://github.com/webmproject/libvpx/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(26fcd3db88045dee380e581862a6ef106f49b74b6396ee95c2993a260b4636aa)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i 's/cp -p/cp/' build/make/Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --disable-static
        --disable-install-docs
        --disable-install-srcs
        --disable-unit-tests
        --enable-pic
        --enable-postproc
        --enable-runtime-cpu-detect
        --enable-shared
        --enable-vp8
        --enable-vp9
        --enable-vp9-highbitdepth
        --enable-vp9-temporal-denoising
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
