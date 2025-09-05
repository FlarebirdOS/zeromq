pkgname=zeromq
pkgver=4.3.5
pkgrel=1
pkgdesc="Fast messaging system built on sockets. C and C++ bindings. aka 0MQ, ZMQ."
arch=('x86_64')
url="http://www.zeromq.org"
license=('MPL2')
depends=(
  'glibc'
  'gnutls'
  'gcc-libs'
  'util-linux'
  'libsodium'
  'libpgm'
)
makedepends=(
  'cmake'
  'python-asciidoc'
  'xmlto'
)
source=(https://github.com/zeromq/libzmq/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    fix-doc-install.patch)
sha256sums=(6653ef5910f17954861fe72332e68b03ca6e4d9c7160eb3a8de5a5a913bfab43
    a60ca67a54bb9638af2c2de8a2fa55f0cb9c56656e0f083ba70ee7a4f861b5fb)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/fix-doc-install.patch

    sed -i "s/openpgm-5.2/openpgm-5.3/g" CMakeLists.txt
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_CURRENT_BINARY_DIR=/usr
        -D BUILD_SHARED=ON
        -D BUILD_STATIC=OFF
        -D ENABLE_CPACK=OFF
        -D ZMQ_BUILD_TESTS=ON
        -D WITH_OPENPGM=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
        -D WITH_LIBBSD=ON
        -D WITH_LIBSODIUM=ON
        -D ENABLE_CURVE=ON
        -D WITH_DOC=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build

    # https://github.com/zeromq/libzmq/issues/4160
    # manpages aren't created when using cmake, so this script does the job
    cd doc
    for FILE in ./*.txt; do
        asciidoc \
        -d manpage \
        -b docbook \
        -f asciidoc.conf \
        -azmq_version=${pkgver} \
        ${FILE}

        xmlto man "${FILE%.txt}.xml"
    done
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    install -vDm644 -t ${pkgdir}/usr/share/man/man3 doc/*.3
    install -vDm644 -t ${pkgdir}/usr/share/man/man7 doc/*.7
}
