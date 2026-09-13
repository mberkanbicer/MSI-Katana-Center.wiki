<p align="center">
  <sub>
    <a href="Hardware-Support">English</a> ·
    <a href="Hardware-Support.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="Hardware-Support.de">Deutsch</a> ·
    <a href="Hardware-Support.fr">Français</a> ·
    <a href="Hardware-Support.sv">Svenska</a> ·
    <a href="Hardware-Support.it">Italiano</a> ·
    <a href="Hardware-Support.pt">Português</a> ·
    <a href="Hardware-Support.es">Español</a> ·
    <a href="Hardware-Support.ar">العربية</a> ·
    <a href="Hardware-Support.hi">हिन्दी</a> ·
    <a href="Hardware-Support.ja">日本語</a> ·
    <a href="Hardware-Support.ko">한국어</a>
  </sub>
</p>

# Donanım Desteği

## Desteklenen cihazlar

| Cihaz | Durum |
|---|---|
| MSI Katana 17 B13VGK (MS-17L5, EC `17L5EMS1.115`) | doğrulanmış referans cihaz |
| `msi-ec` kullanan diğer MSI dizüstüleri | salt okunur telemetri; yazmalar tam ürün yazılımı eşleşmesiyle kapılanır |
| Eşleşmeyen modeller | salt okunur + tanılama raporu; `msicenter report` üzerinden topluluk desteği |

Çalışma zamanında bildirilen destek katmanları (`Device` D-Bus arayüzündeki `RuntimeCapabilities`): `unknown`, `documented`, `experimental`, `verified`. Her anlamsal özellik için provenance bilgisi `msi-device-db` içinde cihaz bazında kaydedilir ve belgelenmemiş hiçbir register'a asla yazılmaz.

## Faz durumu

| Phase | Scope | Status |
|---|---|---|
| 0 | salt okunur donanım keşfi | tamamlandı |
| 1–2 | salt okunur çekirdek, cihaz veritabanı, çalışma zamanı yetenekleri, fixture | tamamlandı |
| 3 | D-Bus daemon, systemd unit, D-Bus policy, Polkit actions | tamamlandı |
| 4 | kapılı anlamsal yazmalar (battery thresholds, fan mode, Cooler Boost, Super Battery) | tamamlandı — 2026-09-05 tarihinde fiziksel olarak doğrulandı |
| 5 | custom fan curves | yalnızca tasarım çalışması — EC-table rollback deneyi yapılana kadar yazma yok (AGENTS §35 / `docs/phase5-fan-curve-design.md`) |
| 6 | Qt/QML masaüstü UI | tamamlandı |
| 7 | RGB (MysticLight MS-1565) | `SetRgbColor` fiziksel olarak doğrulandı; efekt modları uygulandı; flash-save uygulandı, fiziksel test bekliyor |
| 8 | sahneler | tamamlandı — CLI + UI doğrulandı |
| 9 | topluluk tanılaması | tamamlandı |
| 10 | MUX | yalnızca araştırma — uygulama yok |

## Yeni bir cihaz ekleme

Cihaz desteği `msi-device-db` üzerinden veri odaklıdır (`data/devices/` içindeki JSON profilleri). Her profil şunları kaydeder:

- DMI eşleşme ölçütleri (kart adı vb.)
- doğrulanmış kabul edilen tam EC ürün yazılımı dizgesi/dizgeleri
- özellik başına destek katmanı ve provenance notları
- (RGB için) USB VID/PID ve denetleyici düzeni

Yeni cihaz profilleri [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) içindeki provenance kurallarını izlemelidir — bir register veya protokol yalnızca başka bir projede görünüyor diye eklenemez; belgelenmiş veya fiziksel olarak doğrulanmış olmalıdır. Süreç için [Katkıda Bulunma](Contributing.tr) sayfasına bakın.

## Tanılama

`msicenter report`, eşleşmeyen veya kısmen desteklenen cihazlar için yukarı akış destek talepleri açmaya uygun, seri numarası veya UUID içermeyen, sansürlenmiş bir tanılama dökümü üretir — çekirdek sürümü, yüklü modüller ve cihaz durumu. Bkz. `docs/phase9-diagnostics.md`.
