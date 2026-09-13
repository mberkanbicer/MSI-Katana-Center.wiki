<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <a href="FAQ-and-Troubleshooting.tr">Türkçe</a> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <b>العربية</b> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# الأسئلة الشائعة واستكشاف الأخطاء وإصلاحها

## هل استخدام هذا آمن على حاسوبي المحمول؟

بُني هذا المشروع مع طبقات حماية متعددة (راجع [نموذج الأمان](Safety-Model.ar))، لكن عمليات الكتابة على العتاد تنطوي دائمًا على قدر من المخاطرة، كما أن البرنامج **متحقق منه فيزيائيًا** فقط على MSI Katana 17 B13VGK ‏(EC `17L5EMS1.115`). وعلى الطرازات الأخرى، تُقيَّد عمليات الكتابة بالبرمجية الثابتة (فهي ترفض التنفيذ ببساطة) ما لم تُتحقق أيضًا سلسلة EC الدقيقة الخاصة بك. تعمل ميزات القياس عن بُعد للقراءة فقط على نطاق أوسع بكثير. راجع [إخلاء المسؤولية](Home.ar#إخلاء-المسؤولية).

## لماذا تفشل أوامر الكتابة مع `NotSupported`؟

أحد الحواجز المطلوبة غير مستوفى. تحقق بالترتيب:

1. هل حالة opt-in المطابقة مفعّلة على daemon؟
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_' \
     "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. هل يُبلغ `msicenter capabilities` عن الميزة على أنها مدعومة للجهاز/البرمجية الثابتة المكتشفة لديك؟
   لا تعمل عمليات الكتابة إلا مع مطابقة دقيقة ومتحقق منها فيزيائيًا للبرمجية الثابتة.
3. هل ظهر طلب Polkit وتمت الموافقة عليه؟

## هل أحتاج إلى تشغيل CLI باستخدام `sudo`؟

**لا — أبدًا.** يبقى `msicenter` وواجهة Qt غير متمتعين بالامتيازات دائمًا. وهما يتواصلان مع `msi-daemon` (الذي يعمل فعلًا بصفة root بعد إسقاط القدرات) عبر D-Bus، بينما يفرض daemon نفسه تفويض Polkit على أي عملية كتابة. تشغيل CLI باستخدام `sudo` غير ضروري وغير مدعوم.

## أصبحت حالات opt-in الخاصة بالكتابة مفعّلة افتراضيًا الآن — كيف أعطّلها؟

عدّل [`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service) قبل تشغيل `install`، وذلك بضبط أسطر `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` التي تريد تعطيلها إلى `0`. راجع [التثبيت](Installation.ar#الإعدادات-الافتراضية-لـ-opt-in-الخاص-بالكتابة). يؤدي تعطيل opt-in إلى إيقاف عمليات كتابة تلك الميزة فقط؛ ولا تتأثر ميزات القياس عن بُعد للقراءة فقط.

## هل يمكنني استخدام هذا من دون أي عتاد، مثلًا للتطوير أو الاختبار؟

نعم — يعمل `./scripts/run-fixture.sh` بالكامل على جذر نظام وهمي (`MSI_LINUX_CENTER_SYSROOT`)، لذلك لا حاجة إلى أي عتاد MSI حقيقي.

## جهازي غير موجود في قائمة الأجهزة المدعومة — ماذا يحدث؟

ستحصل مع ذلك على قياس عن بُعد للقراءة فقط أينما كان `msi-ec` يعرّض البيانات؛ أما طرائق الكتابة فسيجري رفضها لأن سلسلة البرمجية الثابتة الخاصة بك لن تطابق أي ملف تعريف متحقق منه. شغّل `msicenter report` (يحجب الأرقام التسلسلية/UUIDs) وافتح issue/discussion للمساعدة في توسيع الدعم — راجع [المساهمة](Contributing.ar#أين-تضيف-دعم-جهاز-جديد).

## لماذا يُعد RGB flash-save حالة opt-in مستقلة عن لون/تأثيرات RGB؟

إن `SetRgbColor` / `SetRgbPresetEffect` غير مستمرين — إذ يدخلان حيز التنفيذ فورًا، لكنهما يضيعان عند إعادة التشغيل/فقدان الطاقة، كما أن مخاطرهما منخفضة. أما `SaveRgbState()` فيكتب إلى ذاكرة flash الخاصة بوحدة التحكم، وهذا أعلى خطورة وأصعب في التراجع إذا حدث خطأ أثناء الكتابة، لذلك يتطلب AGENTS.md §24 أن يمتلك opt-in خاصًا به (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) وإجراء Polkit خاصًا به. كما أن التحقق الفيزيائي منه ما يزال معلقًا. راجع [واجهة D-Bus البرمجية](D-Bus-API.ar).

## daemon لا يبدأ / يفشل البناء عند `hidapi`

إذا كنت تبني على توزيعة لا تصدّر فيها الحزمة `hidapi`/`libhidapi-libusb` الرموز التي يتوقعها crate (وقد شوهد ذلك في بعض إصدارات Ubuntu)، فإن مساحة العمل تربط `hidapi` ربطًا ثابتًا مع `libusb-1.0` بدلًا من المكتبة المشتركة الخاصة بالتوزيعة — ولا حاجة إلى أي حزمة تشغيل `libhidapi-*`. تأكد من تثبيت `libusb-1.0-0-dev` (أو ما يعادله في توزيعتك) وCMake، ثم أعد البناء باستخدام `cargo build --release`.

## أين أبلغ عن الأخطاء أو أطرح الأسئلة؟

افتح issue في [مستودع GitHub](https://github.com/mberkanbicer/MSI-Katana-Center/issues). وأرفق خرج `msicenter report` للمشكلات المتعلقة بالعتاد.
