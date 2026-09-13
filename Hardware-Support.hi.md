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
    <a href="Hardware-Support.ar">العربية</a> ·
    <b>हिन्दी</b> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# हार्डवेयर समर्थन

## समर्थित डिवाइस

| डिवाइस | स्थिति |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | सत्यापित संदर्भ डिवाइस |
| Other MSI laptops with `msi-ec` | रीड-ओनली टेलीमेट्री; writes exact firmware match द्वारा gated |
| Unmatched models | रीड-ओनली + diagnostics report; `msicenter report` के माध्यम से community support |

Runtime पर रिपोर्ट किए जाने वाले support tiers (`Device` D-Bus
interface पर `RuntimeCapabilities`): `unknown`, `documented`,
`experimental`, `verified`। हर semantic feature की provenance
`msi-device-db` में प्रति-डिवाइस दर्ज होती है, और किसी undocumented
register पर कभी write नहीं किया जाता।

## चरण स्थिति

| चरण | दायरा | स्थिति |
|---|---|---|
| 0 | read-only hardware reconnaissance | पूर्ण |
| 1–2 | read-only core, device database, runtime capabilities, fixture | पूर्ण |
| 3 | D-Bus daemon, systemd unit, D-Bus policy, Polkit actions | पूर्ण |
| 4 | gated semantic writes (battery thresholds, fan mode, Cooler Boost, Super Battery) | पूर्ण — 2026-09-05 को भौतिक रूप से सत्यापित |
| 5 | custom fan curves | केवल design study — EC-table rollback experiment तक कोई writes नहीं (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML desktop UI | पूर्ण |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` भौतिक रूप से सत्यापित; effect modes implemented; flash-save implemented, physical test लंबित |
| 8 | scenes | पूर्ण — CLI + UI validated |
| 9 | community diagnostics | पूर्ण |
| 10 | MUX | केवल research — कोई implementation नहीं |

## नया डिवाइस जोड़ना

डिवाइस समर्थन `msi-device-db` के माध्यम से data-driven है (`data/devices/`
में JSON profiles)। हर profile में यह दर्ज होता है:

- DMI match criteria (board name आदि)
- सटीक EC firmware string(s) जिन्हें verified माना जाता है
- प्रति-feature support tier और provenance notes
- (RGB के लिए) USB VID/PID और controller layout

नई device profiles को
[`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md)
के provenance rules का पालन करना होगा — केवल इसलिए कोई register या
protocol नहीं जोड़ा जा सकता कि वह किसी अन्य project में दिखाई देता
है; उसे documented या physically verified होना चाहिए। प्रक्रिया के लिए
[योगदान](Contributing.hi) देखें।

## डायग्नोस्टिक्स

`msicenter report` एक redacted diagnostics dump तैयार करता है — kernel
version, loaded modules, और device state — जिसमें **कोई serial number
या UUID नहीं** होता, और जिसका उद्देश्य unmatched या partially-
supported devices के लिए upstream support requests खोलना है। देखें
`docs/phase9-diagnostics.md`।
