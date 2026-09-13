<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <a href="Hardware-Support.tr">Türkçe</a> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <b>العربية</b> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# دعم العتاد

## الأجهزة المدعومة

| الجهاز | الحالة |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | جهاز مرجعي متحقق منه |
| أجهزة MSI المحمولة الأخرى المزودة بـ `msi-ec` | قياس عن بُعد للقراءة فقط؛ والكتابات مقيّدة بالمطابقة الدقيقة للبرمجية الثابتة |
| الطرازات غير المطابقة | قراءة فقط + تقرير تشخيصي؛ ودعم مجتمعي عبر `msicenter report` |

مستويات الدعم المُبلَّغ عنها وقت التشغيل (`RuntimeCapabilities` على واجهة D-Bus ‏`Device`) هي: `unknown` و`documented` و`experimental` و`verified`. وتُسجَّل أصول كل ميزة دلالية لكل جهاز في `msi-device-db`، ولا يُكتب أي سجل غير موثق إطلاقًا.

## حالة المراحل

| المرحلة | النطاق | الحالة |
|---|---|---|
| 0 | استطلاع عتاد للقراءة فقط | مكتمل |
| 1–2 | نواة للقراءة فقط، وقاعدة بيانات الأجهزة، وقدرات وقت التشغيل، وfixture | مكتمل |
| 3 | daemon لـ D-Bus، ووحدة systemd، وسياسة D-Bus، وإجراءات Polkit | مكتمل |
| 4 | كتابات دلالية محمية (حدود البطارية، ووضع المروحة، وCooler Boost، وSuper Battery) | مكتمل — تم التحقق منه فيزيائيًا في 2026-09-05 |
| 5 | منحنيات مروحة مخصصة | دراسة تصميم فقط — لا توجد كتابات حتى اختبار تراجع جدول EC ‏(AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | واجهة سطح مكتب Qt/QML | مكتمل |
| 7 | RGB ‏(MysticLight MS-1565) | تم التحقق من `SetRgbColor` فيزيائيًا؛ ونُفذت أوضاع التأثير؛ ونُفذ flash-save لكن الاختبار الفيزيائي ما يزال معلقًا |
| 8 | المشاهد | مكتمل — تم التحقق من CLI + UI |
| 9 | تشخيصات المجتمع | مكتمل |
| 10 | MUX | بحث فقط — من دون تنفيذ |

## إضافة جهاز جديد

يعتمد دعم الأجهزة على البيانات عبر `msi-device-db` ‏(ملفات تعريف JSON داخل `data/devices/`). يسجل كل ملف تعريف:

- معايير مطابقة DMI ‏(اسم اللوحة وما إلى ذلك)
- سلاسل البرمجية الثابتة EC الدقيقة التي تُعد متحققًا منها
- مستوى الدعم لكل ميزة وملاحظات الأصل
- (بالنسبة إلى RGB) قيمة USB VID/PID وتخطيط وحدة التحكم

يجب أن تتبع ملفات تعريف الأجهزة الجديدة قواعد الأصل الواردة في [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) — فلا يجوز إضافة أي سجل أو بروتوكول لمجرد ظهوره في مشروع آخر؛ بل يجب أن يكون موثقًا أو متحققًا منه فيزيائيًا. راجع [المساهمة](Contributing.ar) لمعرفة العملية.

## التشخيصات

ينتج `msicenter report` تفريغًا تشخيصيًا منقحًا — يتضمن إصدار النواة، والوحدات المحمّلة، وحالة الجهاز — **من دون أرقام تسلسلية أو UUIDs**، وهو مخصص لفتح طلبات دعم upstream للأجهزة غير المطابقة أو المدعومة جزئيًا. راجع `docs/phase9-diagnostics.md`.
