<p align="center">
  <sub>
    <a href="Installation">English</a> ·
    <a href="Installation.zh">简体中文</a> ·
    <a href="Installation.tr">Türkçe</a> ·
    <a href="Installation.de">Deutsch</a> ·
    <a href="Installation.fr">Français</a> ·
    <a href="Installation.sv">Svenska</a> ·
    <a href="Installation.it">Italiano</a> ·
    <a href="Installation.pt">Português</a> ·
    <a href="Installation.es">Español</a> ·
    <a href="Installation.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# इंस्टॉलेशन

## आवश्यकताएँ

- Rust toolchain (≥ 1.75)
- Qt 6 (Core, QML, Quick, DBus, QuickControls2, Widgets) + CMake ≥ 3.21
- वास्तविक हार्डवेयर के लिए `msi-ec` और `msi_wmi_platform` kernel
  modules वाला Linux (अनुपस्थित होने पर read और write paths दोनों
  graceful तरीके से degrade होते हैं)

## इंस्टॉल करें (अनुशंसित)

`scripts/setup.sh install` release daemon, CLI, और Qt UI को build
करता है, फिर systemd, Polkit, D-Bus policy, desktop file, और
(डिफ़ॉल्ट रूप से) session autostart इंस्टॉल करता है।

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

`uninstall` `~/.config/msi-linux-center` को delete नहीं करता। Prefix
डिफ़ॉल्ट `/usr` है (`PREFIX` और `SYSCONFDIR` environment variables
से override करें)।

### राइट opt-in डिफ़ॉल्ट्स

शिप की गई systemd unit
([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service))
डिफ़ॉल्ट रूप से **battery, fan-mode, cooler-boost, RGB, webcam,
webcam-block, और fn-key** write opt-ins को सक्षम करती है।
**Super Battery** और **RGB flash-save** बंद रहते हैं। इन डिफ़ॉल्ट्स की
परवाह किए बिना हर write daemon में Polkit-gated, exact-firmware-
matched, और read-back/rollback-verified रहता है — देखें
[सुरक्षा मॉडल](Safety-Model.hi)।

यदि आप पूरी तरह read-only डिफ़ॉल्ट चाहते हैं, तो `install` चलाने से
**पहले** unit file को संपादित करें (संबंधित
`Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` lines को comment out
करें या `0` पर सेट करें)। इंस्टॉल के बाद, चल रही service की वास्तविक
opt-in स्थिति `setup.sh install` के अंत में print होती है, और इसे
हमेशा फिर से इस प्रकार जाँचा जा सकता है:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_'   "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## सोर्स से बिल्ड करें (मैनुअल)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

Rust crates पर iteration के लिए standard cargo workflow लागू होता है:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## चलाएँ

### शामिल fixture के साथ (हार्डवेयर की आवश्यकता नहीं)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

यह fixture fake sysroot (`MSI_LINUX_CENTER_SYSROOT`) का उपयोग करता है,
ताकि आप वास्तविक हार्डवेयर को छुए बिना development और testing कर
सकें।

### वास्तविक लैपटॉप पर केवल-पढ़ने योग्य

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**CLI को `sudo` के साथ न चलाएँ।** UI और CLI हमेशा unprivileged होते
हैं; privileged writes केवल Polkit authorization के बाद daemon द्वारा
किए जाते हैं।

## राइट कमांड (गेटेड)

पूरी command list और gating विवरण के लिए [D-Bus API](D-Bus-API.hi)
देखें।
