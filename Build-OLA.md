### Build and install OLA

You can find the official instruction on how to build ola [here](https://www.openlighting.org/ola/getting-started/downloads/)

#### Modified PKGBUILD for Archlinux

```
pkgname=ola-git
pkgver=0.10.3
pkgrel=1
pkgdesc="The Open Lighting Architecture (OLA) provides a plugin framework for distributing DMX512 control signals on Mac and Linux"
arch=('i686' 'x86_64')
url="https://www.openlighting.org/ola/"
license=('LGPL2.1' 'GPL2')
provides=('ola')
makedepends=('git')
depends=('libmicrohttpd' 'cppunit' 'protobuf' 'python-protobuf' 'python')
optdepends=('liblo' 'avahi' 'libusb' 'libusb-compat' 'libftdi-compat' 'openslp' 'flex' 'bison')
conflicts=('ola')
source=("git+https://github.com/OpenLightingProject/ola.git#tag=0.10.3")
sha256sums=('SKIP')

_gitname="ola"

pkgver() {
	cd "${srcdir}/${_gitname}"
	git describe --long --tags | sed 's/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
	cd "${srcdir}/${_gitname}"
	autoreconf -i
	PYTHON=python ./configure --prefix=/usr --enable-python-libs --disable-unittests --disable-fatal-warnings
	make
}

package() {
	make -C "${srcdir}/${_gitname}" DESTDIR="${pkgdir}" install
}
```