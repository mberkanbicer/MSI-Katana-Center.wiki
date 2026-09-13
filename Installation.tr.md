<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# Kurulum

## Gereksinimler

- Rust araç zinciri (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- Gerçek donanım için Linux'ta `msi-ec` ve `msi_wmi_platform` çekirdek modülleri gerekir (yokluklarında hem okuma hem yazma yolları düzgün şekilde degrade olur)

## Kurulum (önerilen)

`scripts/setup.sh install`, sürüm daemon'unu, CLI'ı ve Qt UI'ı derler; ardından systemd, Polkit, D-Bus policy, desktop file ve (varsayılan olarak) session autostart kurulumu yapar.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall`, `~/.config/msi-linux-center` dizinini silmez. Önek varsayılanı `/usr` yoludur (`PREFIX` ve `SYSCONFDIR` ortam değişkenleriyle değiştirilebilir).

### Varsayılan yazma opt-in ayarları

Dağıtılan systemd unit'i ([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)) **battery, fan-mode, cooler-boost, RGB, webcam, webcam-block ve fn-key** yazma opt-in'lerini varsayılan olarak etkinleştirir. **Super Battery** ve **RGB flash-save** kapalı kalır. Bu varsayılanlardan bağımsız olarak her yazma, daemon içinde Polkit ile korunur, tam ürün yazılımı eşleşmesi ister ve geri okuma/geri alma doğrulamasından geçer — bkz. [Güvenlik Modeli](Safety-Model.tr).

Tamamen salt okunur bir varsayılan istiyorsanız, `install` çalıştırılmadan **önce** unit dosyasını düzenleyin (ilgili `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` satırlarını yorumlayın veya `0` yapın). Kurulumdan sonra çalışan hizmetin gerçek opt-in durumu `setup.sh install` sonunda yazdırılır ve şu komutla her zaman yeniden kontrol edilebilir:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## Kaynaktan derleme (manuel)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Rust crate'leri üzerinde yineleme yaparken standart cargo iş akışı geçerlidir:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## Çalıştırma

### Dahili fixture ile (donanım gerekmez)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

Fixture, sahte bir sysroot (`MSI_LINUX_CENTER_SYSROOT`) kullanır; böylece gerçek donanıma dokunmadan geliştirme ve test yapabilirsiniz.

### Gerçek dizüstünde salt okunur

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**CLI'ı `sudo` ile çalıştırmayın.** UI ve CLI her zaman ayrıcalıksızdır; ayrıcalıklı yazmalar yalnızca Polkit yetkilendirmesinden sonra daemon tarafından gerçekleştirilir.

## Yazma komutları (kapılı)

Tam komut listesi ve kapı ayrıntıları için [D-Bus API](D-Bus-API.tr) sayfasına bakın.
