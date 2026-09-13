<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <a href="Home.tr">Türkçe</a> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <b>العربية</b> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

إدارة عتاد مفتوحة المصدر ومصممة أصلًا لنظام Linux لأجهزة MSI المحمولة. جرى تطويرها اعتمادًا على **MSI Katana 17 B13VGK** (اللوحة MS-17L5، وEC `17L5EMS1.115`) بوصفه الجهاز المرجعي. نواة Rust، وdaemon لـ D-Bus، وعميل سطح مكتب Qt/QML.

كل عملية كتابة على العتاد مقيّدة بالبرمجية الثابتة، ومصرّح بها عبر Polkit، ومفعّلة لكل ميزة على حدة عبر opt-in، ويتم التحقق منها بقراءة رجعية، ولا تُفعَّل إلا بعد التحقق الفيزيائي على الحاسوب المرجعي. راجع [نموذج الأمان](Safety-Model.ar) و[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) للاطلاع على القواعد كاملة.

## محتويات الويكي

- **[التثبيت](Installation.ar)** — خطوات البناء/التثبيت، والمتطلبات، والتشغيل باستخدام fixture
- **[نموذج الأمان](Safety-Model.ar)** — طبقات الحماية الست للكتابة وحالات opt-in الافتراضية الحالية
- **[دعم العتاد](Hardware-Support.ar)** — الأجهزة المدعومة وحالة المراحل
- **[واجهة D-Bus البرمجية](D-Bus-API.ar)** — الواجهات والطرائق وأوامر الكتابة في CLI
- **[المساهمة](Contributing.ar)** — قواعد إضافة مسارات كتابة العتاد واصطلاحات الرسائل
- **[الأسئلة الشائعة واستكشاف الأخطاء وإصلاحها](FAQ-and-Troubleshooting.ar)** — الأسئلة والمشكلات الشائعة

## ما هو

تطبيق Center لسطح المكتب وواجهة CLI يقرآن حالة shift/fan من EC ودرجات الحرارة وRPM وحالة البطارية — وعند التفعيل عبر opt-in يطبّقان مجموعة صغيرة من عمليات الكتابة المتحقق منها: حدود الشحن، ووضع المروحة، وCooler Boost، وSuper Battery، والويب كام/مفاتيح Fn، وRGB MysticLight.

## الميزات

- **قياس عن بُعد للقراءة فقط** — أوضاع shift/fan في EC، ودرجات حرارة CPU/GPU، ودرجة الحرارة/الحمل لكل نواة، ودرجة الحرارة/الحمل لكل GPU، ومستويات المراوح وRPM الفعلية، وحالة البطارية وحدود الشحن، والإبلاغ عن القدرات وقت التشغيل
- **عمليات كتابة محمية ومتحقق منها** — حدود شحن البطارية، ووضع المروحة، وCooler Boost، وSuper Battery، وwebcam/webcam-block، وتبديل مفاتيح Fn/Win
- **RGB لوحة المفاتيح** — لون ثابت وتأثيرات MysticLight MS-1565 ‏(breathing وcycle وwave)، وغير مستمرة افتراضيًا؛ والحفظ إلى flash خلف opt-in مستقل
- **المشاهد** — حزم مسماة من عمليات الكتابة المحمية، مع apply/import/export في CLI وUI، وأمثلة أولية (Quiet / Cool / Battery saver / Gaming lights)، وأتمتة اختيارية عند الإقلاع/وعند التبديل بين AC والبطارية/وعند مستوى البطارية/وفق جدول زمني (كلها opt-in وتملكها UI)
- **علبة النظام** — تلميح مباشر بدرجات الحرارة/RPM، وإجراءات سريعة، واختصارات لوحة مفاتيح (Ctrl+Shift+C/B/L/P)
- **واجهة سطح المكتب** — سبع صفحات (Overview وCooling وPower وBattery وKeyboard RGB وScenes وDiagnostics)
- **تشخيصات المجتمع** — الأمر `msicenter report` من دون أرقام تسلسلية لطلبات الدعم upstream
- **Fixture بجذر نظام وهمي** — تطوير واختبار من دون عتاد عبر `MSI_LINUX_CENTER_SYSROOT`

## بنية المستودع

مساحة عمل Rust ‏(MSRV 1.75): `msi-core` و`msi-device-db` و`msi-hardware` و`msi-dbus` و`msi-daemon` و`msicenter-cli`، بالإضافة إلى عميل سطح مكتب Qt 6 / QML في `crates/msicenter-ui` ‏(CMake، وليس عضوًا في مساحة عمل Cargo). تعتمد IPC على D-Bus ‏`org.msilinux.Center`؛ أما عمليات الكتابة ذات الامتيازات فلا توجد إلا داخل daemon.

## الترخيص

ترخيص مزدوج تحت MIT أو Apache-2.0، حسب اختيارك.

## إخلاء المسؤولية

يتحكم هذا البرنامج في عتاد الحاسوب المحمول عبر embedded controller ‏(EC)، وواجهات شحن البطارية، ووحدة تحكم RGB من نوع USB HID. قد تؤدي عمليات الكتابة غير الصحيحة على هذه الواجهات إلى عدم الاستقرار، أو مشكلات حرارية، أو تقليل عمر البطارية، أو فقدان البيانات، أو إتلاف العتاد/البرمجية الثابتة. يُقدَّم البرنامج "كما هو" من دون أي ضمان من أي نوع. راجع [قسم إخلاء المسؤولية](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk) في README للاطلاع على النص الكامل. **أنت وحدك المسؤول عن أي تبعات قد تنتج عن استخدام هذا البرنامج.**
