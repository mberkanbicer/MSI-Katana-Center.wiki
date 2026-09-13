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
    <b>العربية</b> ·
    <a href="Installation.hi">हिन्दी</a> ·
    <a href="Installation.ja">日本語</a> ·
    <a href="Installation.ko">한국어</a>
  </sub>
</p>

# التثبيت

## المتطلبات

- سلسلة أدوات Rust ‏(≥ 1.75)
- Qt 6 ‏(Core وQML وQuick وDBus وQuickControls2 وWidgets) + CMake ‏≥ 3.21
- Linux مع وحدتي النواة `msi-ec` و`msi_wmi_platform` للعتاد الحقيقي (تتراجع مسارات القراءة والكتابة بسلاسة عند غيابهما)

## التثبيت (مُوصى به)

يقوم `scripts/setup.sh install` ببناء daemon وCLI وواجهة Qt بإصدار release، ثم يثبّت systemd وPolkit وسياسة D-Bus وملف desktop و(افتراضيًا) autostart للجلسة.

```bash
./scripts/setup.sh install
./scripts/setup.sh install --no-autostart
./scripts/setup.sh uninstall
```

لا يحذف `uninstall` المجلد `~/.config/msi-linux-center`. البادئة الافتراضية هي `/usr` (ويمكن تجاوزها عبر متغيري البيئة `PREFIX` و`SYSCONFDIR`).

### الإعدادات الافتراضية لـ opt-in الخاص بالكتابة

تفعّل وحدة systemd المرفقة ([`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)) افتراضيًا حالات opt-in للكتابة الخاصة بـ **battery وfan-mode وcooler-boost وRGB وwebcam وwebcam-block وfn-key**. بينما يظل **Super Battery** و**RGB flash-save** معطلين. تظل كل عملية كتابة محمية عبر Polkit، ومقيّدة بالمطابقة الدقيقة للبرمجية الثابتة، ومتحققًا منها عبر القراءة الرجعية/التراجع داخل daemon بغض النظر عن هذه الإعدادات الافتراضية — راجع [نموذج الأمان](Safety-Model.ar).

إذا أردت سلوكًا افتراضيًا للقراءة فقط بالكامل، فعدّل ملف الوحدة (علّق الأسطر ذات الصلة `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES=0` أو اضبطها على `0`) **قبل** تشغيل `install`. بعد التثبيت، تُطبع حالة opt-in الفعلية للخدمة العاملة في نهاية `setup.sh install`، ويمكن دائمًا التحقق منها مجددًا باستخدام:

```bash
grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
  "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
```

## البناء من المصدر (يدويًا)

```bash
cargo build --release
cd crates/msicenter-ui && cmake -S . -B build && cmake --build build -j
```

تنطبق دورة العمل القياسية لـ cargo عند التكرار على صناديق Rust:

```bash
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
```

## التشغيل

### باستخدام fixture المضمّنة (من دون الحاجة إلى عتاد)

```bash
./scripts/run-fixture.sh
./scripts/run-fixture.sh --json
```

تستخدم fixture جذر نظام وهميًا (`MSI_LINUX_CENTER_SYSROOT`)، بحيث يمكنك التطوير والاختبار من دون لمس العتاد الحقيقي.

### للقراءة فقط على الحاسوب المحمول الحقيقي

```bash
./scripts/run-local-readonly.sh
cargo run -p msicenter-cli -- status [--json]
cargo run -p msicenter-cli -- capabilities
```

**لا تشغّل CLI باستخدام sudo.** تبقى UI وCLI بدون امتيازات دائمًا؛ أما عمليات الكتابة ذات الامتيازات فلا ينفذها إلا daemon بعد تفويض Polkit.

## أوامر الكتابة (المحمية)

راجع [واجهة D-Bus البرمجية](D-Bus-API.ar) للاطلاع على قائمة الأوامر الكاملة وتفاصيل الحماية.
