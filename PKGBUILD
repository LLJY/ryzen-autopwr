# Maintainer: Lucas Lee Jing Yi <lucasleeeeeeeee@gmail.com>

pkgname=ryzen-autopwr
pkgver=1.0.0
pkgrel=1
pkgdesc="Automatic power profile switching for Ryzen APUs based on AC state"
arch=('any')
url='https://github.com/LLJY/ryzen-autopwr'
license=('GPL2')
depends=('ryzenadj' 'ryzen_smu-dkms-git' 'jq')
install=ryzen-pwr.install
backup=('etc/ryzen-pwr.conf')

source=(
    'ryzen-pwr'
    'ryzen-pwr.conf'
    '99-ryzen-pwr.rules'
    'ryzen-pwr-ac.service'
    'ryzen-pwr-battery.service'
    'ryzen-pwr-resume.service'
    'ryzen_smu.conf'
)
sha256sums=('6e772aa276a351b595aa75be7aa1ba18f4acc41896b358ba90fabcd66bd645ce'
            '4b5706b63a0ed766d54b20c8d38c293b32fdc96f1daec59d0823633a90058902'
            '74cf95be1650742dcced4a476559788987059ba11f33e5b9ba0b6b1c6a97e648'
            '3ae152045f58d0c75eedd650181b986a364731af9382a5ac8ed3cad59e43de48'
            'e6274e6ac9884e60e4574de20209b7f31863db56e3fdcc951409414af037da52'
            'a6ff79fbd03c657f99e6e136bc5747bee4f1056cd4e267a41b58caa06300f4d8'
            'e389316c8ceab73c40441e8da88533fd743ba3b45d638a574f330750a3e0a6a0')

package() {
    install -Dm755 ryzen-pwr "$pkgdir/usr/bin/ryzen-pwr"
    install -Dm644 ryzen-pwr.conf "$pkgdir/etc/ryzen-pwr.conf"
    install -Dm644 99-ryzen-pwr.rules "$pkgdir/usr/lib/udev/rules.d/99-ryzen-pwr.rules"
    install -Dm644 ryzen-pwr-ac.service "$pkgdir/usr/lib/systemd/system/ryzen-pwr-ac.service"
    install -Dm644 ryzen-pwr-battery.service "$pkgdir/usr/lib/systemd/system/ryzen-pwr-battery.service"
    install -Dm644 ryzen-pwr-resume.service "$pkgdir/usr/lib/systemd/system/ryzen-pwr-resume.service"
    install -Dm644 ryzen_smu.conf "$pkgdir/usr/lib/modules-load.d/ryzen_smu.conf"
    install -dm755 "$pkgdir/var/log/ryzen-pwr"
}
