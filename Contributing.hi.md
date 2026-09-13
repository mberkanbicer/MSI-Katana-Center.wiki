<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <a href="Contributing.tr">Türkçe</a> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# योगदान

योगदान करने से पहले
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
को पूरा पढ़ें — यह मानव और AI contributors दोनों के लिए प्राथमिक
rule set है। यह पृष्ठ पहली PR के लिए सबसे महत्वपूर्ण हिस्सों का सार
देता है; यह पूर्ण दस्तावेज़ का स्थानापन्न नहीं है।

## मूल सिद्धांत

**सुरक्षा और शुद्धता, फीचर गति से अधिक महत्वपूर्ण हैं।** undocumented
hardware behavior का अनुमान न लगाएँ, और केवल इसलिए hardware writes
न जोड़ें कि कोई register या protocol किसी बाहरी project में दिखाई
देता है (उदाहरण के लिए किसी अन्य vendor tool की reverse-engineering
notes)।

## किसी भी हार्डवेयर राइट पाथ के लिए नियम

नई या बदली गई write path को merge होने से पहले यह करना होगा:

1. **Semantic और feature-specific** हो — raw EC addresses, arbitrary
   sysfs paths, arbitrary ACPI/WMI methods, या arbitrary HID reports
   कभी expose न करे।
2. **Firmware-gated** हो — केवल exact, physically verified firmware
   string पर चले।
3. **Opt-in** हो — अपनी dedicated
   `MSI_LINUX_CENTER_ENABLE_*_WRITES` environment variable के पीछे,
   कभी किसी मौजूदा opt-in में bundled नहीं।
4. **Polkit-gated** हो — अपनी अलग Polkit action से mapped हो।
5. जहाँ hardware interface value को वापस पढ़ने का समर्थन करती है,
   वहाँ **read-back verification और rollback** हो (RGB, जिसमें कोई
   read-back path नहीं है, visual verification का उपयोग करता है —
   यह documented exception है, shortcut नहीं)।
6. संदर्भ लैपटॉप पर **physically verified** हो (या स्पष्ट रूप से
   unverified/experimental के रूप में चिह्नित हो) और काम करने का दावा
   करने से पहले सत्यापन `docs/phase*-*-validation.md` में दर्ज हो।
7. Device profile (`msi-device-db`) में **provenance** दर्ज हो —
   register/behavior कहाँ से आया और उसे कैसे पुष्टि की गई।

जो PR इन में से किसी भी बिंदु को छोड़ते हैं, वे merge नहीं किए जाएँगे,
भले ही फीचर अन्यथा कितना भी अच्छा काम करे।

## पूर्व सहमति के बिना निषिद्ध

- Phase 5 custom fan curve **code** — AGENTS.md §35 में वर्णित EC-table
  rollback experiment संदर्भ firmware पर पूरा होने तक केवल design-only।
- `MSI_LINUX_CENTER_ENABLE_*_WRITES` opt-ins को सक्षम करना या किसी
  automated/agent context से वास्तविक हार्डवेयर पर write commands
  चलाना, बिना उपयोगकर्ता की स्पष्ट पुष्टि के।
- MUX switching implementation (Phase 10 केवल research-only है)।

## बिल्ड और परीक्षण

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

Qt UI:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

CI (`.github/workflows/ci.yml`) हर push/PR पर `cargo test` और clippy
चलाता है — दोनों को green रखें।

## कमिट परंपराएँ

Commits को उस area के prefix से शुरू करें जिसे वे छूते हैं:

- `feat:` — नई functionality
- `fix:` — bug fixes
- `docs:` — documentation (README, wiki-adjacent docs, comments)
- `ui:` — Qt/QML UI changes
- `rgb:` — RGB/MysticLight-specific changes
- `scripts:` — install/build/dev scripts
- `packaging:` — systemd units, Polkit policy, D-Bus policy, deb/rpm
  metadata

## डिवाइस समर्थन कहाँ जोड़ें

नई device profiles `data/devices/` (`msi-device-db`) में रहती हैं। हर
profile को DMI match criteria, exact verified firmware string(s),
per-feature support tier, और provenance notes की आवश्यकता होती है।
देखें [हार्डवेयर समर्थन](Hardware-Support.hi#नया-डिवाइस-जोड़ना)।

## मदद कैसे प्राप्त करें

हार्डवेयर-समर्थन प्रश्नों के लिए `msicenter report` का आउटपुट (जिसमें
serial numbers शामिल नहीं होते) के साथ issue खोलें, या किसी नए write
path से संबंधित code लिखने से पहले design questions के लिए discussion
शुरू करें।
