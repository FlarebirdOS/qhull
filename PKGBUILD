pkgname=qhull
pkgver=2020.2
_pkgver=8.0.2
pkgrel=1
pkgdesc="A general dimension code for computing convex hulls and related structures"
arch=('x86_64')
url="http://www.qhull.org/"
license=('LicenseRef-qhull')
depends=('glibc')
makedepends=('cmake')
source=(http://www.qhull.org/download/qhull-${pkgver%.*}-src-${_pkgver}.tgz)
sha256sums=(b5c2d7eb833278881b952c8a52d20179eab87766b00b865000469a45c1838b7e)

prepare() {
    cd ${pkgname}-${pkgver}

    # Don't assume LIB_INSTALL_DIR is relative
    sed -i 's#@LIB_INSTALL_DIR@#lib64#' build/qhull.pc.in

    # Fix CMake/Pkgconfig directories
    sed -i '/Location/ s@lib/@${LIB_INSTALL_DIR}/@' CMakeLists.txt
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LIB_INSTALL_DIR=/usr/lib64
        -D CMAKE_C_FLAGS="${CFLAGS} -ffat-lto-objects"
        -D CMAKE_CXX_FLAGS="${CXXFLAGS} -ffat-lto-objects"
        -D CMAKE_SKIP_RPATH=ON
        -D BUILD_SHARED_LIBS=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build

    # deprecated, needed by octave
    cmake --build flarebird-build --target libqhull
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    cp -P flarebird-build/libqhull.so* ${pkgdir}/usr/lib64/
}
