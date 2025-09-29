pkgname=python-appdirs
pkgver=1.4.4
pkgrel=1
pkgdesc='A small Python module for determining appropriate platform-specific dirs, e.g. a "user data dir".'
arch=('x86_64')
url="https://github.com/ActiveState/appdirs"
license=('x86_64')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/ActiveState/appdirs/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(6db10570b4f0176a05924c20745ff73385497e57829634fb3e756e15636ff408)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
