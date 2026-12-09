# Maintainer: Your Name <you@example.com>
pkgname=hp-lt4132-udev
pkgver=2.2
pkgrel=1
pkgdesc="Complete fix for HP lt4132 LTE module (Huawei ME906s-158, 03f0:a31d): MBIM mode switch, boot detection, shutdown timeout"
arch=('any')
url="https://fud.no/2017/07/31/huawei-me906s-hp-lt4132-linux-ipv6.html"
license=('MIT')
depends=('modemmanager' 'systemd' 'bash')
optdepends=('networkmanager: GUI/nmcli mobile broadband connections')
install=$pkgname.install
source=('70-hp-lt4132.rules'
        '41-hp-lt4132-no-modeswitch.rules'
        'hp-lt4132-switch'
        'hp-lt4132-check'
        'hp-lt4132.service'
        'modemmanager-timeout.conf'
        'README.md')
sha256sums=('db08a6ebf96b0e8d04bba8563aaf624e8a82977a0e046710b157c7e04a13ee04'
            'c85404a97fb7e588961aa2da807c4b13152e5e860b4485c31236bdc2cb344b3d'
            'b9a4e935b0ac3e4638e4876056d24662f5bb927081d1c978afe33209f1000248'
            '3f53483f93f4c4c144998d7bb603ee9ffb54be8e26ce01898e28ba6c9138292c'
            '2a4015ce5f5e0b7989d2416cdfa121243c7991ddb9bb4565d21e75a057297738'
            '4e5e899fa44ca5b157633ac0e89953fa3dc2d6dd9983907bf695905b3af8344d'
            'c5678301f6d471973096a84b1a7c40184fdf38d42362c1eac364d1762a3d2c2d')

package() {
    install -Dm644 70-hp-lt4132.rules \
        "$pkgdir/usr/lib/udev/rules.d/70-hp-lt4132.rules"
    install -Dm644 41-hp-lt4132-no-modeswitch.rules \
        "$pkgdir/usr/lib/udev/rules.d/41-hp-lt4132-no-modeswitch.rules"
    install -Dm644 hp-lt4132.service \
        "$pkgdir/usr/lib/systemd/system/hp-lt4132.service"
    install -Dm644 modemmanager-timeout.conf \
        "$pkgdir/usr/lib/systemd/system/ModemManager.service.d/10-hp-lt4132-timeout.conf"
    install -Dm755 hp-lt4132-switch "$pkgdir/usr/bin/hp-lt4132-switch"
    install -Dm755 hp-lt4132-check  "$pkgdir/usr/bin/hp-lt4132-check"
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"

    # Static enablement: run at every boot without a manual "systemctl enable".
    install -dm755 "$pkgdir/usr/lib/systemd/system/multi-user.target.wants"
    ln -s ../hp-lt4132.service \
        "$pkgdir/usr/lib/systemd/system/multi-user.target.wants/hp-lt4132.service"
}
