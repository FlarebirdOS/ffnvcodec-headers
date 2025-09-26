pkgname=ffnvcodec-headers
pkgver=13.0.19.0
pkgrel=1
pkgdesc="FFmpeg version of headers required to interface with Nvidias codec APIs"
arch=('x86_64')
url="https://git.videolan.org/?p=ffmpeg/nv-codec-headers.git"
license=('MIT')
makedepends=('git')
source=(git+https://git.videolan.org/git/ffmpeg/nv-codec-headers.git#tag=e844e5b26f46bb77479f063029595293aa8f812d)
sha256sums=(1b6190ddb4b36356ab3d4c2d53ed613aec077748a28c3ef7fff53047662b245b)

pkgver() {
    cd nv-codec-headers

    git describe --tags | sed 's/^n//'
}

build() {
    cd nv-codec-headers

    make PREFIX=/usr LIBDIR=lib64 INCLUDEDIR=/usr/include

}

package() {
    cd nv-codec-headers

    make DESTDIR=${pkgdir} PREFIX=/usr INCLUDEDIR=/usr/include LIBDIR=lib64 install
}
