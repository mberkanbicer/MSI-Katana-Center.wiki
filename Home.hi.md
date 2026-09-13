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
    <a href="Home.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

MSI लैपटॉप के लिए Linux-नेटिव, ओपन-सोर्स हार्डवेयर प्रबंधन। इसे
संदर्भ डिवाइस के रूप में **MSI Katana 17 B13VGK** (बोर्ड MS-17L5, EC
`17L5EMS1.115`) पर विकसित किया गया है। Rust कोर, D-Bus डेमन, Qt/QML
डेस्कटॉप क्लाइंट।

हर हार्डवेयर राइट फर्मवेयर-गेटेड, Polkit-अधिकृत, प्रति-फीचर opt-in
के पीछे, रीड-बैक द्वारा सत्यापित, और केवल संदर्भ लैपटॉप पर भौतिक
सत्यापन के बाद ही सक्षम किया जाता है। पूरे नियमों के लिए
[सुरक्षा मॉडल](Safety-Model.hi) और
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
देखें।

## विकी सामग्री

- **[इंस्टॉलेशन](Installation.hi)** — बिल्ड/इंस्टॉल चरण, आवश्यकताएँ, fixture के साथ चलाना
- **[सुरक्षा मॉडल](Safety-Model.hi)** — छह राइट गेट और वर्तमान opt-in डिफ़ॉल्ट्स
- **[हार्डवेयर समर्थन](Hardware-Support.hi)** — समर्थित डिवाइस और चरण स्थिति
- **[D-Bus API](D-Bus-API.hi)** — इंटरफेस, मेथड्स, और CLI राइट कमांड
- **[योगदान](Contributing.hi)** — हार्डवेयर राइट जोड़ने के नियम, कमिट परंपराएँ
- **[FAQ और समस्या निवारण](FAQ-and-Troubleshooting.hi)** — सामान्य प्रश्न और समस्याएँ

## यह क्या है

एक डेस्कटॉप Center और CLI जो EC shift/fan स्थिति, तापमान, RPM,
और बैटरी स्थिति पढ़ते हैं — और opt-in होने पर सत्यापित राइट्स का
एक छोटा सेट लागू करते हैं: charge thresholds, fan mode, Cooler
Boost, Super Battery, webcam/Fn keys, और MysticLight RGB।

## विशेषताएँ

- **रीड-ओनली टेलीमेट्री** — EC shift/fan modes, CPU/GPU तापमान,
  प्रति-कोर तापमान/लोड, प्रति-GPU तापमान/लोड, fan levels और वास्तविक
  RPM, बैटरी स्थिति और charge thresholds, runtime capability
  reporting
- **गेटेड, सत्यापित राइट्स** — battery charge thresholds, fan mode,
  Cooler Boost, Super Battery, webcam/webcam-block, Fn/Win key swap
- **कीबोर्ड RGB** — MysticLight MS-1565 स्थिर रंग और effects
  (breathing, cycle, wave), डिफ़ॉल्ट रूप से non-persistent; flash-save
  अलग opt-in के पीछे
- **Scenes** — gated writes के नामित bundles, CLI और UI
  apply/import/export के साथ, starter examples (Quiet / Cool /
  Battery saver / Gaming lights), वैकल्पिक startup/AC-battery/
  battery-level/schedule automation (सब opt-in, सब UI-owned)
- **System tray** — live temps/RPM tooltip, quick actions, keyboard
  shortcuts (Ctrl+Shift+C/B/L/P)
- **Desktop UI** — सात पेज (Overview, Cooling, Power, Battery,
  Keyboard RGB, Scenes, Diagnostics)
- **Community diagnostics** — upstream support requests के लिए बिना
  serial numbers वाला `msicenter report`
- **Fake-sysroot fixture** — `MSI_LINUX_CENTER_SYSROOT` के माध्यम से
  हार्डवेयर-रहित development और testing

## रिपॉज़िटरी संरचना

Rust workspace (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`,
`msi-dbus`, `msi-daemon`, `msicenter-cli`, साथ ही Qt 6 / QML desktop
client `crates/msicenter-ui` में (CMake, Cargo workspace member नहीं)।
IPC D-Bus `org.msilinux.Center` है; privileged writes केवल daemon में
रहते हैं।

## लाइसेंस

आपकी पसंद के अनुसार MIT या Apache-2.0 के अंतर्गत dual-licensed।

## अस्वीकरण

यह सॉफ़्टवेयर embedded controller (EC), battery charge interfaces,
और USB HID RGB controller के माध्यम से लैपटॉप हार्डवेयर को नियंत्रित
करता है। इन interfaces पर गलत writes अस्थिरता, thermal समस्याएँ,
बैटरी आयु में कमी, data loss, या hardware/firmware damage का कारण बन
सकती हैं। यह "as is" प्रदान किया गया है, किसी भी प्रकार की warranty
के बिना। पूरा पाठ README के
[Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk)
में देखें। **इस सॉफ़्टवेयर के उपयोग से होने वाले किसी भी परिणाम के लिए
केवल आप स्वयं जिम्मेदार हैं।**
