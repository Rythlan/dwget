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
sha256sums=('16f0f08bd900aeeed7ba19aa06b3473e3ac6965840d3b4a0a3c2eefbe4efa78b')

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