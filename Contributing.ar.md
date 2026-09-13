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
    <b>العربية</b> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# المساهمة

اقرأ [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) كاملًا قبل المساهمة — فهو مجموعة القواعد الأساسية لكل من المساهمين البشر ووكلاء الذكاء الاصطناعي. تلخص هذه الصفحة الأجزاء الأكثر أهمية لأول PR؛ لكنها لا تحل محل الوثيقة الكاملة.

## المبدأ الأساسي

**تتقدم السلامة والصحة على سرعة إضافة الميزات.** لا تستنتج سلوكيات عتادية غير موثقة، ولا تضف عمليات كتابة للعتاد لمجرد أن سجلًا أو بروتوكولًا يظهر في مشروع خارجي (مثل ملاحظات الهندسة العكسية من أداة تابعة لمورّد آخر).

## قواعد أي مسار كتابة للعتاد

يجب أن يستوفي مسار الكتابة الجديد أو المعدّل، قبل أن يمكن دمجه، ما يلي:

1. أن يكون **دلاليًا وخاصًا بالميزة** — من دون كشف عناوين EC الخام، أو مسارات sysfs العشوائية، أو طرائق ACPI/WMI العشوائية، أو تقارير HID العشوائية.
2. أن يكون **مقيّدًا بالبرمجية الثابتة** — فلا يعمل إلا مع سلسلة برمجية ثابتة دقيقة ومتحقق منها فيزيائيًا.
3. أن يكون **opt-in** — خلف متغير البيئة المخصص له `MSI_LINUX_CENTER_ENABLE_*_WRITES`، وألا يُدمج داخل opt-in موجود.
4. أن يكون **محميًا بواسطة Polkit** — ومربوطًا بإجراء Polkit خاص به.
5. أن يمتلك **تحققًا عبر القراءة الرجعية وتراجعًا** كلما دعمت واجهة العتاد قراءة القيمة مرة أخرى (RGB، الذي لا يملك مسار قراءة رجعية، يستخدم التحقق البصري بدلًا من ذلك — ويوثَّق ذلك بوصفه استثناءً لا اختصارًا).
6. أن يكون **متحققًا منه فيزيائيًا** على الحاسوب المرجعي (أو معلّمًا بوضوح على أنه غير متحقق/تجريبي) قبل الادعاء بأنه يعمل، مع تسجيل التحقق في `docs/phase*-*-validation.md`.
7. أن تُسجَّل **الأصول** في ملف تعريف الجهاز (`msi-device-db`) — أي من أين جاء السجل/السلوك وكيف جرى تأكيده.

لن تُدمج طلبات PR التي تتجاوز أيًا من هذه النقاط، بصرف النظر عن جودة عمل الميزة في بقية الجوانب.

## محظور من دون موافقة مسبقة

- كود **Phase 5 custom fan curve** — تصميم فقط إلى أن يتحقق اختبار تراجع جدول EC في AGENTS.md §35 على البرمجية الثابتة المرجعية.
- تفعيل حالات opt-in الخاصة بـ `MSI_LINUX_CENTER_ENABLE_*_WRITES` أو تشغيل أوامر الكتابة على عتاد حقيقي من سياق مؤتمت/سياق وكيل من دون تأكيد صريح من المستخدم.
- تنفيذ MUX switching ‏(Phase 10 هي للبحث فقط).

## البناء والاختبار

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

واجهة Qt:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

تشغّل CI ‏(`.github/workflows/ci.yml`) كلًا من `cargo test` وclippy مع كل push/PR — لذا أبقهما باللون الأخضر.

## اصطلاحات رسائل commits

استخدم بادئة تشير إلى المجال الذي يمسه commit:

- `feat:` — وظيفة جديدة
- `fix:` — إصلاحات أخطاء
- `docs:` — توثيق (README، ووثائق مجاورة للويكي، وتعليقات)
- `ui:` — تغييرات UI الخاصة بـ Qt/QML
- `rgb:` — تغييرات خاصة بـ RGB/MysticLight
- `scripts:` — نصوص التثبيت/البناء/التطوير
- `packaging:` — وحدات systemd، وسياسة Polkit، وسياسة D-Bus، وبيانات deb/rpm الوصفية

## أين تضيف دعم جهاز جديد

توجد ملفات تعريف الأجهزة الجديدة داخل `data/devices/` ‏(`msi-device-db`). يحتاج كل ملف تعريف إلى معايير مطابقة DMI، وسلسلة/سلاسل برمجية ثابتة متحقق منها بدقة، ومستوى دعم لكل ميزة، وملاحظات أصل. راجع [دعم العتاد](Hardware-Support.ar#إضافة-جهاز-جديد).

## الحصول على المساعدة

افتح issue تتضمن خرج `msicenter report` (من دون أرقام تسلسلية) لأسئلة دعم العتاد، أو ابدأ discussion لأسئلة التصميم قبل كتابة أي كود يمس مسار كتابة جديدًا.
