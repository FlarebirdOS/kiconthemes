pkgname=kiconthemes
pkgver=6.19.0
pkgrel=1
pkgdesc="Support for icon themes"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'breeze-icons'
    'gcc-libs'
    'glibc'
    'karchive'
    'kcolorscheme'
    'kconfig'
    'ki18n'
    'kwidgetsaddons'
    'qt6-qtbase'
    'qt6-qtsvg'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(b0b67371ba61874976a84fefe592e786fc7ffb9c54543914abc20a32241be2e9)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
