<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <a href="Safety-Model.tr">Türkçe</a> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# सुरक्षा मॉडल

MSI Katana Center embedded controller (EC), Linux `power_supply`
battery interfaces, और USB HID RGB controller के माध्यम से हार्डवेयर
को नियंत्रित करता है। हार्डवेयर को छूने से पहले हर write path छह
परतदार gates से गुजरता है।

1. **Firmware gate** — writes केवल तभी चलती हैं जब डिवाइस का EC
   firmware किसी भौतिक रूप से सत्यापित firmware string से सटीक मेल
   खाता हो (संदर्भ डिवाइस पर `17L5EMS1.115`)।
2. **Opt-in gate** — हर write family daemon की अपनी per-feature
   environment variable के पीछे है। शिप की गई systemd unit डिफ़ॉल्ट
   रूप से battery, fan-mode, cooler-boost, RGB, webcam, webcam-block,
   और fn-key को सक्षम करती है (Super Battery और RGB flash-save बंद
   रहते हैं)। इसे बदलने का तरीका [Installation](Installation.hi#राइट-opt-in-डिफ़ॉल्ट्स)
   में देखें।
3. **Polkit gate** — हर D-Bus write method अपनी Polkit action से map
   होती है; daemon लिखने से पहले authorization माँगता है।
4. **Read-back verification** — EC और battery writes लागू होने के बाद
   वापस पढ़ी जाती हैं और अनुरोधित मान से तुलना की जाती हैं; असफल या
   mismatched writes को पिछली स्थिति पर roll back किया जाता है।
5. **Physical verification** — कोई write path तभी ship होती है जब उसे
   संदर्भ लैपटॉप पर चलाकर परिणाम `docs/phase4-*-validation.md` और
   संबंधित design docs में रिकॉर्ड किया गया हो।
6. **No guessing** — undocumented registers पर कभी write नहीं किया
   जाता; हर hardware feature की provenance device profile
   (`msi-device-db`) में दर्ज होती है।

## विश्वास सीमा

- Qt/QML UI और CLI (`msicenter`) **हमेशा unprivileged** हैं। उन्हें
  कभी `sudo` के साथ न चलाएँ।
- `msi-daemon` root के रूप में चलता है (kernel threshold files root-
  owned हैं), लेकिन इसकी systemd unit वे सभी Linux capabilities छोड़
  देती है जिनकी उसे आवश्यकता नहीं है।
- Firmware gates, bounds validation, read-back, और rollback checks
  सभी daemon में रहते हैं — UI या CLI में कभी नहीं — ताकि compromised
  या buggy client trust boundary को bypass न कर सके।
- D-Bus policy `org.msilinux.Center` का ownership केवल root को देती
  है; unprivileged clients इसे call कर सकते हैं, जबकि Polkit हर write
  method को अलग-अलग सुरक्षित रखता है।

## रोलबैक पैटर्न

`msi-hardware` में हर gated write function एक ही pattern का पालन करती
है:

1. पिछला मान पढ़ें।
2. नया मान लिखें। I/O failure पर, पिछले मान पर roll back करने का
   प्रयास करें और error लौटाएँ (clean rollback और failed rollback में
   अंतर करते हुए)।
3. लागू मान को वापस पढ़ें।
4. अनुरोधित मान से तुलना करें। mismatch होने पर rollback का प्रयास
   करें और verification error लौटाएँ।

यह battery thresholds, fan mode, Cooler Boost, Super Battery, webcam,
webcam-block, और Fn/Win key writes पर लागू होता है। RGB writes इसके
बजाय visual-verification model का उपयोग करती हैं (USB HID device पर
कोई read-back उपलब्ध नहीं है), और अलग, उच्च-जोखिम RGB flash opt-in
सक्षम किए बिना **कोई flash-save नहीं** होता।

## स्थगित / निषिद्ध कार्य

- **Phase 5 custom fan curves**: code **निषिद्ध** है जब तक
  consent-gated EC table rollback experiment रिकॉर्ड न हो जाए (देखें
  `docs/phase5-fan-curve-design.md` और AGENTS.md §35)। केवल design —
  कोई implementation नहीं।
- **RGB flash-save**: implement किया गया है लेकिन अपनी अलग opt-in
  (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) और Polkit action
  (`org.msilinux.Center.set-rgb-save`) के पीछे gated है; physical
  verification अभी बाकी है।
- **MUX switching (Phase 10)**: केवल research, कोई implementation
  नहीं। देखें `docs/deferred-features-research.md`।

## अस्वीकरण

यह सॉफ़्टवेयर embedded controller (EC), battery charge interfaces,
और USB HID RGB controller के माध्यम से लैपटॉप हार्डवेयर को नियंत्रित
करता है। इन interfaces पर गलत writes अस्थिरता, thermal समस्याएँ,
बैटरी आयु में कमी, data loss, या hardware/firmware damage का कारण बन
सकती हैं।

यह प्रोजेक्ट "as is" प्रदान किया गया है, किसी भी प्रकार की warranty
के बिना, चाहे express हो या implied। इस सॉफ़्टवेयर के उपयोग से उत्पन्न
किसी भी damage, data loss, या malfunction — जिसमें आपके laptop,
बैटरी, keyboard, या किसी अन्य hardware को नुकसान शामिल है — के लिए
लेखक और contributors कोई भी liability स्वीकार नहीं करते।

ऊपर दिए गए mitigations (firmware gating, per-feature opt-ins, Polkit
authorization, read-back verification, reference device पर physical
verification) जोखिम को कम करते हैं, लेकिन उसे समाप्त नहीं करते। ये
best-effort engineering measures हैं, guarantees नहीं।

- व्यवहार केवल **MSI Katana 17 B13VGK** (EC `17L5EMS1.115`) पर
  भौतिक रूप से सत्यापित है; अन्य models gated हैं लेकिन unverified।
- इस सॉफ़्टवेयर का उपयोग ऐसे laptop पर न करें जिसे आप नुकसान पहुँचने
  का जोखिम नहीं उठा सकते, और critical hardware पर write opt-ins कभी
  सक्षम न करें।
- यदि आप सुनिश्चित नहीं हैं, तो केवल read-only telemetry features का
  उपयोग करें।

**सावधान रहें। इस सॉफ़्टवेयर के उपयोग से होने वाले किसी भी परिणाम के
लिए केवल आप स्वयं जिम्मेदार हैं।**
