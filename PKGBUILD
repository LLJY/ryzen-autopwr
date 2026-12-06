# Maintainer: Lucas Lee Jing Yi <lucasleeeeeeeee@gmail.com>

pkgname=ryzen-pwr
pkgver=1.1.0
pkgrel=2
pkgdesc="Ryzen APU power limits and Curve Optimizer that follow the power profile"
arch=('any')
url='https://github.com/LLJY/ryzen-autopwr'
license=('GPL2')
depends=('ryzenadj' 'ryzen_smu-dkms-git' 'jq' 'glib2')
install=ryzen-pwr.install
backup=('etc/ryzen-pwr.conf')

source=(
    'ryzen-pwr'
    'ryzen-pwr.conf'
    'ryzen-pwr-watch.service'
    'ryzen-pwr-resume.service'
    'ryzen_smu.conf'
)
sha256sums=('3c87d39e7d5b009c120b39b1d696ced7733c191bd7419677a28f7aa5257f73c3'
            'ee7a4586ea17c2dcef7a5035a6cfa4c23a88aff1a1861491f1bbf782a0c8bea6'
            '56683c286c2808cf3f6c6a150906a132d434c8dbc24cab06f14857ef6c6ec9ef'
            'a6ff79fbd03c657f99e6e136bc5747bee4f1056cd4e267a41b58caa06300f4d8'
            'e389316c8ceab73c40441e8da88533fd743ba3b45d638a574f330750a3e0a6a0')

package() {
    install -Dm755 ryzen-pwr "$pkgdir/usr/bin/ryzen-pwr"
    install -Dm644 ryzen-pwr.conf "$pkgdir/etc/ryzen-pwr.conf"
    install -Dm644 ryzen-pwr-watch.service "$pkgdir/usr/lib/systemd/system/ryzen-pwr-watch.service"
    install -Dm644 ryzen-pwr-resume.service "$pkgdir/usr/lib/systemd/system/ryzen-pwr-resume.service"
    install -Dm644 ryzen_smu.conf "$pkgdir/usr/lib/modules-load.d/ryzen_smu.conf"
    install -dm755 "$pkgdir/var/log/ryzen-pwr"
}
