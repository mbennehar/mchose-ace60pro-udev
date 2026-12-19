pkgname=mchose-ace60pro-udev
pkgver=1.0.0
pkgrel=1
pkgdesc="udev rule for the MCHOSE Ace 60 Pro keyboard (WebHID configurator)"
arch=('any')
url="https://github.com/mbennehar/mchose-ace60pro-udev"
license=('WTFPL')
depends=('systemd-libs')
install="${pkgname}.install"
source=("70-mchose-ace60pro.rules")
sha256sums=('SKIP')

package() {
    install -Dm644 "70-mchose-ace60pro.rules" "${pkgdir}/usr/lib/udev/rules.d/70-mchose-ace60pro.rules"
}
