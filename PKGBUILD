# Maintainer: Rythlan
pkgname=dwget
pkgver=1.2.1
pkgrel=1
pkgdesc="small parallel resumable downloader"
arch=('x86_64')
url="https://github.com/Rythlan/dwget"
makedepends=('go')
options=('!debug')

source=("dwget-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('6412779848c617efa9fd3d71728d8088fb1ac2d9ebbe065f2b2c789b2153ecb3')

build() {
	cd "$srcdir/dwget-$pkgver"
	CGO_ENABLED=0 go build -trimpath \
		-ldflags="-s -w -X github.com/Rythlan/dwget/internal/dl.Version=$pkgver" \
		-o "$srcdir/$pkgname" ./cmd/dwget
}

check() {
	cd "$srcdir/dwget-$pkgver"
	go test ./...
}

package() {
	install -Dm755 "$srcdir/$pkgname" "$pkgdir/usr/bin/$pkgname"
}