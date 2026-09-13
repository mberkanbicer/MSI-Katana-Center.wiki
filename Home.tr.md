<p align="center">
  <sub>
    <a href="Home">English</a> ·
    <a href="Home.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="Home.de">Deutsch</a> ·
    <a href="Home.fr">Français</a> ·
    <a href="Home.sv">Svenska</a> ·
    <a href="Home.it">Italiano</a> ·
    <a href="Home.pt">Português</a> ·
    <a href="Home.es">Español</a> ·
    <a href="Home.ar">العربية</a> ·
    <a href="Home.hi">हिन्दी</a> ·
    <a href="Home.ja">日本語</a> ·
    <a href="Home.ko">한국어</a>
  </sub>
</p>

# MSI Katana Center

MSI dizüstü bilgisayarları için Linux-native, açık kaynaklı donanım yönetimi. Referans cihaz olarak **MSI Katana 17 B13VGK** (kart MS-17L5, EC `17L5EMS1.115`) üzerinde geliştirildi. Rust çekirdeği, D-Bus daemon'u ve Qt/QML masaüstü istemcisi içerir.

Her donanım yazması ürün yazılımı kapısıyla sınırlandırılır, Polkit ile yetkilendirilir, özellik bazında ayrı ayrı opt-in gerektirir, geri okuma ile doğrulanır ve yalnızca referans dizüstünde fiziksel doğrulama tamamlandıktan sonra etkinleştirilir. Tüm kurallar için [Güvenlik Modeli](Safety-Model.tr) ve [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) belgelerine bakın.

## Wiki içeriği

- **[Kurulum](Installation.tr)** — derleme/kurulum adımları, gereksinimler, fixture ile çalıştırma
- **[Güvenlik Modeli](Safety-Model.tr)** — altı yazma kapısı ve mevcut varsayılan opt-in ayarları
- **[Donanım Desteği](Hardware-Support.tr)** — desteklenen cihazlar ve faz durumu
- **[D-Bus API](D-Bus-API.tr)** — arayüzler, metotlar ve CLI yazma komutları
- **[Katkıda Bulunma](Contributing.tr)** — donanım yazmaları ekleme kuralları, commit kuralları
- **[SSS ve Sorun Giderme](FAQ-and-Troubleshooting.tr)** — yaygın sorular ve sorunlar

## Nedir

Bu, EC shift/fan durumunu, sıcaklıkları, RPM değerlerini ve pil durumunu okuyan; opt-in etkinleştirildiğinde ise küçük bir doğrulanmış yazma kümesini uygulayan bir masaüstü Center ve CLI'dır: şarj eşikleri, fan modu, Cooler Boost, Super Battery, webcam/Fn tuşları ve MysticLight RGB.

## Özellikler

- **Salt okunur telemetri** — EC shift/fan modları, CPU/GPU sıcaklıkları, çekirdek başına sıcaklık/yük, GPU başına sıcaklık/yük, fan seviyeleri ve gerçek RPM, pil durumu ve şarj eşikleri, çalışma zamanı yetenek raporlaması
- **Kapılı ve doğrulanmış yazmalar** — pil şarj eşikleri, fan modu, Cooler Boost, Super Battery, webcam/webcam-block, Fn/Win tuşu değişimi
- **Klavye RGB** — MysticLight MS-1565 sabit renk ve efektleri (breathing, cycle, wave), varsayılan olarak kalıcı değildir; flash-save ayrı bir opt-in arkasındadır
- **Sahneler** — kapılı yazmaların adlandırılmış paketleri; CLI ve UI ile apply/import/export, başlangıç örnekleri (Quiet / Cool / Battery saver / Gaming lights), isteğe bağlı başlangıç/AC-batarya/batarya seviyesi/zamanlama otomasyonu (tamamı opt-in, tamamı UI sahipliğinde)
- **Sistem tepsisi** — canlı sıcaklık/RPM araç ipucu, hızlı işlemler, klavye kısayolları (Ctrl+Shift+C/B/L/P)
- **Masaüstü UI** — yedi sayfa (Overview, Cooling, Power, Battery, Keyboard RGB, Scenes, Diagnostics)
- **Topluluk tanılaması** — yukarı akış destek talepleri için seri numarası içermeyen `msicenter report`
- **Sahte sysroot fixture** — `MSI_LINUX_CENTER_SYSROOT` ile donanımsız geliştirme ve test

## Depo düzeni

Rust workspace (MSRV 1.75): `msi-core`, `msi-device-db`, `msi-hardware`, `msi-dbus`, `msi-daemon`, `msicenter-cli`; ayrıca `crates/msicenter-ui` içinde bir Qt 6 / QML masaüstü istemcisi bulunur (CMake kullanır, Cargo workspace üyesi değildir). IPC, D-Bus `org.msilinux.Center` üzerinden yapılır; ayrıcalıklı yazmalar yalnızca daemon içinde bulunur.

## Lisans

Tercihinize bağlı olarak MIT veya Apache-2.0 ile çift lisanslanmıştır.

## Sorumluluk Reddi

Bu yazılım, gömülü denetleyici (EC), pil şarj arayüzleri ve bir USB HID RGB denetleyicisi aracılığıyla dizüstü donanımını kontrol eder. Bu arayüzlere yapılan hatalı yazmalar kararsızlığa, termal sorunlara, pil ömrünün azalmasına, veri kaybına veya donanım/ürün yazılımı hasarına yol açabilir. Yazılım herhangi bir garanti olmaksızın "olduğu gibi" sunulur. Tam metin için README içindeki [Disclaimer section](https://github.com/mberkanbicer/MSI-Katana-Center#disclaimer--use-at-your-own-risk) bölümüne bakın. **Bu yazılımı kullanmanın tüm sonuçlarından yalnızca siz sorumlusunuz.**
