pkgname=aurorae
pkgver=6.5.0
pkgrel=1
pkgdesc="A themeable window decoration for KWin"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'bash'
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kcolorscheme'
    'kconfig'
    'kcoreaddons'
    'kdecoration'
    'ki18n'
    'kirigami'
    'knewstuff'
    'kpackage'
    'ksvg'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qttools'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(8e51e6f2df4d3c07253b4e94b55a3e158dc1ef638044a68daca681ee82b0fb5b)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
