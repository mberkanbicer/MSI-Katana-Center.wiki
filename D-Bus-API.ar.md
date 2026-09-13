<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <a href="D-Bus-API.tr">Türkçe</a> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <b>العربية</b> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# واجهة D-Bus البرمجية

- اسم الحافلة: `org.msilinux.Center`
- الكائن الجذري: `/org/msilinux/Center`
- بادئة الواجهة: `org.msilinux.Center1`
- تتطلب التغييرات غير المتوافقة واجهة مرقمة جديدة؛ ويمكن إضافة الخصائص والطرائق المتوافقة إلى `Center1`.

المرجع الكامل:
[`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## واجهات القراءة فقط

`org.msilinux.Center1.Device`:

- `Identity` — هوية DMI مُشفّرة بصيغة JSON، من دون أرقام تسلسلية أو UUIDs
- `MatchedProfile` — معرّف الملف التعريفي أو سلسلة فارغة
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — تصريح نموذج بصيغة JSON، واكتشاف backend، وقابلية القراءة، ومستوى الدعم لكل ميزة دلالية
- `DiagnosticReport` — تفريغ دعم JSON للمرحلة Phase 9، وآمن للطرازات غير المطابقة

`org.msilinux.Center1.Sensors`:

- `EcState` — قيم دلالية JSON لـ `msi-ec`، مع الحفاظ على قيم المورّد غير المعروفة حرفيًا
- `FanRpm` — أسماء قنوات hwmon وقيم RPM بصيغة JSON
- `Battery` — الحالة والسعة وحدود الشحن المتاحة بصيغة JSON

تقوم `Refresh()` بتحديث حالة القراءة فقط. وتعلن الإشارة `StateChanged()` عن بيانات الخصائص المحدّثة.

## طرائق الكتابة المحمية

تتطلب كل طريقة كتابة ما يلي: مطابقة دقيقة للبرمجية الثابتة، ومتغير البيئة opt-in الخاص بالميزة المطابقة، وتفويض Polkit. وتقرأ جميعها — باستثناء RGB — القيمة المطبقة مرة أخرى وتتراجع عند فشل الكتابة أو التحقق (راجع [نموذج الأمان](Safety-Model.ar#نمط-التراجع)).

| الطريقة | متغير بيئة opt-in | إجراء Polkit | التحقق |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | يشارك تحقق لون RGB نفسه |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | معلّق |

ملاحظات:

- تقصر `SetFanMode` القيمة `mode` على `available_fan_modes` الخاصة بالمشغّل.
- استدعاءات لون/تأثير RGB **غير مستمرة**؛ إذ تكتب `SaveRgbState()` فقط إلى flash، ولهذا تمتلك حالة opt-in وإجراء Polkit خاصين بها (يحافظ AGENTS §24 على فصل كتابات flash واعتبارها أعلى خطورة).
- قيم أوضاع تأثير RGB هي: 1 = steady، و2 = breathing، و3 = cycle، و4 = wave؛ أما `wave_direction` فالقيمة 0 = right-to-left، والقيمة 1 = left-to-right. يرسل العميل لونًا واحدًا `RRGGBB`؛ ويشتق daemon keyframes مرافقة (cycle: +180°، wave: +120°/+240°) عبر `msi-hardware::rgb::rotate_hue`.
- عند تعطيل opt-in، يرفض daemon العملية بخطأ D-Bus من نوع `NotSupported` بدلًا من الفشل بصمت.
- لا تُعرَض عناوين EC الخام، أو مسارات sysfs العشوائية، أو طرائق ACPI/WMI العشوائية، أو تقارير HID العشوائية أبدًا — بل تُعرَض فقط طرائق دلالية خاصة بكل ميزة.

## ما يقابلها في CLI

```bash
msicenter battery-thresholds START END      # e.g. 80 90
msicenter fan-mode auto|silent|advanced
msicenter cooler-boost on|off
msicenter super-battery on|off
msicenter webcam on|off
msicenter webcam-block on|off
msicenter fn-key left|right
msicenter rgb-color ZONE_MASK RRGGBB        # non-persistent
msicenter rgb-effect ZONE_MASK MODE SPEED_S COLORS
msicenter rgb-save                          # persistent flash save (separate opt-in)
msicenter panic-reset                       # Cooler Boost off, Super Battery off, fan auto
msicenter scene list|examples|apply NAME
```

لا يحتاج `msicenter` إلى `sudo` إطلاقًا (ويجب ألا يُشغَّل به) — إذ يتواصل مع daemon ذي الامتيازات عبر D-Bus، والذي يفرض Polkit بنفسه.

## ملاحظات النشر

يعمل daemon بصفة root لأن ملفات حدود النواة مملوكة لـ root، لكن وحدة systemd الخاصة به تُسقط كل قدرات Linux التي لا يحتاج إليها. وهو لا يعرّض إلا ملفات حدود البطارية الدلالية الخاصة ببطارية الحاسوب المحددة — من دون أي مسارات عشوائية أو بدائيات كتابة خام. تمنح سياسة D-Bus ملكية `org.msilinux.Center` إلى root فقط؛ ويمكن للعملاء غير المتمتعين بالامتيازات استدعاؤه، بينما يحمي Polkit طرائق الكتابة.
