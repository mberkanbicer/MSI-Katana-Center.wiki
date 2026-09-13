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
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# FAQ और समस्या निवारण

## क्या मेरे लैपटॉप पर इसका उपयोग सुरक्षित है?

यह परतदार safety gates के साथ बनाया गया है (देखें
[सुरक्षा मॉडल](Safety-Model.hi)), लेकिन hardware writes हमेशा कुछ risk
लेकर आती हैं, और सॉफ़्टवेयर केवल MSI Katana 17 B13VGK
(EC `17L5EMS1.115`) पर ही **physically verified** है। अन्य models पर,
जब तक आपकी exact EC firmware string भी verified न हो, writes firmware-
gated रहती हैं (वे बस चलने से मना कर देती हैं)। Read-only telemetry
काफ़ी व्यापक रूप से काम करती है। [अस्वीकरण](Home.hi#अस्वीकरण) देखें।

## राइट कमांड `NotSupported` के साथ क्यों विफल होते हैं?

आवश्यक gates में से एक पूरी नहीं हुई है। क्रम से यह जाँचें:

1. क्या daemon पर संबंधित opt-in सक्षम है?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. क्या `msicenter capabilities` आपके detected device/firmware के लिए
   feature को supported बताता है? Writes केवल exact, physically
   verified firmware match पर चलती हैं।
3. क्या Polkit prompt दिखाई दिया और approve किया गया?

## क्या मुझे CLI को `sudo` के साथ चलाने की आवश्यकता है?

**नहीं — कभी नहीं।** `msicenter` और Qt UI हमेशा unprivileged होते हैं।
वे D-Bus पर `msi-daemon` (जो root के रूप में चलता है, लेकिन उसकी
capabilities drop की गई हैं) से बात करते हैं, और daemon किसी भी write
के लिए Polkit authorization स्वयं लागू करता है। CLI को `sudo` के साथ
चलाना अनावश्यक और unsupported है।

## अब राइट opt-ins डिफ़ॉल्ट रूप से सक्षम हैं — मैं इन्हें कैसे अक्षम करूँ?

`install` चलाने से पहले
[`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service)
को संपादित करें, और जिन `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES`
lines को आप disable करना चाहते हैं उन्हें `0` पर सेट करें। देखें
[Installation](Installation.hi#राइट-opt-in-डिफ़ॉल्ट्स)। किसी opt-in को
disable करने से केवल उस feature की writes रुकती हैं; read-only
telemetry अप्रभावित रहती है।

## क्या मैं इसे बिना किसी हार्डवेयर के, जैसे development या testing के लिए, उपयोग कर सकता हूँ?

हाँ — `./scripts/run-fixture.sh` पूरी तरह fake sysroot
(`MSI_LINUX_CENTER_SYSROOT`) के विरुद्ध चलता है, इसलिए किसी वास्तविक
MSI hardware की आवश्यकता नहीं होती।

## मेरा डिवाइस समर्थित सूची में नहीं है — तब क्या होगा?

जहाँ भी `msi-ec` data expose करता है, आपको read-only telemetry फिर भी
मिलती है; write methods अस्वीकार कर दी जाती हैं क्योंकि आपकी firmware
string किसी verified profile से मेल नहीं खाएगी। `msicenter report`
चलाएँ (यह serial numbers/UUIDs को redact करता है) और support बढ़ाने
में मदद के लिए issue/discussion खोलें — देखें
[योगदान](Contributing.hi#डिवाइस-समर्थन-कहाँ-जोड़ें)।

## RGB flash-save, RGB color/effects से अलग opt-in क्यों है?

`SetRgbColor` / `SetRgbPresetEffect` non-persistent हैं — वे तुरंत प्रभाव
डालते हैं लेकिन reboot/power-loss पर खो जाते हैं, और low risk हैं।
`SaveRgbState()` controller की flash memory पर write करता है, जो higher-
risk है और यदि write के बीच कुछ गलत हो जाए तो उसे पलटना कठिन होता
है, इसलिए AGENTS.md §24 के अनुसार इसकी अपनी opt-in
(`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) और Polkit action होनी
चाहिए। इसका physical verification भी अभी लंबित है। देखें
[D-Bus API](D-Bus-API.hi)।

## daemon शुरू नहीं होता / build `hidapi` पर विफल होता है

यदि आप ऐसे distro पर build कर रहे हैं जहाँ packaged
`hidapi`/`libhidapi-libusb` वे symbols export नहीं करते जिनकी crate को
अपेक्षा है (कुछ Ubuntu versions पर देखा गया), तो workspace distro
shared library के बजाय `libusb-1.0` के साथ hidapi को statically link
करता है — किसी `libhidapi-*` runtime package की आवश्यकता नहीं है।
सुनिश्चित करें कि `libusb-1.0-0-dev` (या आपके distro का equivalent)
और CMake installed हों, फिर `cargo build --release` के साथ rebuild
करें।

## मैं bugs कहाँ report करूँ या सवाल कहाँ पूछूँ?

[GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues)
पर issue खोलें। हार्डवेयर-संबंधी समस्याओं के लिए `msicenter report`
का आउटपुट शामिल करें।
