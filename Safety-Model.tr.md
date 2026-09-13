<p align="center">
  <sub>
    <a href="Safety-Model">English</a> ·
    <a href="Safety-Model.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="Safety-Model.de">Deutsch</a> ·
    <a href="Safety-Model.fr">Français</a> ·
    <a href="Safety-Model.sv">Svenska</a> ·
    <a href="Safety-Model.it">Italiano</a> ·
    <a href="Safety-Model.pt">Português</a> ·
    <a href="Safety-Model.es">Español</a> ·
    <a href="Safety-Model.ar">العربية</a> ·
    <a href="Safety-Model.hi">हिन्दी</a> ·
    <a href="Safety-Model.ja">日本語</a> ·
    <a href="Safety-Model.ko">한국어</a>
  </sub>
</p>

# Güvenlik Modeli

MSI Katana Center, donanımı gömülü denetleyici (EC), Linux `power_supply` pil arayüzleri ve bir USB HID RGB denetleyicisi üzerinden kontrol eder. Her yazma yolu, donanıma dokunmadan önce altı katmanlı kapıdan geçer.

1. **Ürün yazılımı kapısı** — yazmalar yalnızca cihazın EC ürün yazılımı fiziksel olarak doğrulanmış bir ürün yazılımı dizgesiyle tam olarak eşleştiğinde çalışır (referans cihazda `17L5EMS1.115`).
2. **Opt-in kapısı** — her yazma ailesi kendi özellik bazlı daemon ortam değişkeninin arkasındadır. Dağıtılan systemd unit'i varsayılan olarak battery, fan-mode, cooler-boost, RGB, webcam, webcam-block ve fn-key'i etkinleştirir (Super Battery ve RGB flash-save kapalı kalır). Bunun nasıl değiştirileceği için [Kurulum](Installation.tr#varsayılan-yazma-opt-in-ayarları) sayfasına bakın.
3. **Polkit kapısı** — her D-Bus yazma metodu kendi Polkit action'ına eşlenir; daemon yazmadan önce yetki ister.
4. **Geri okuma doğrulaması** — EC ve pil yazmaları uygulandıktan sonra geri okunur ve istenen değerle karşılaştırılır; başarısız veya uyuşmayan yazmalar önceki duruma geri alınır.
5. **Fiziksel doğrulama** — bir yazma yolu, yalnızca referans dizüstünde denenip sonucu `docs/phase4-*-validation.md` ve ilgili tasarım belgelerine kaydedildikten sonra yayımlanır.
6. **Tahmin yok** — belgelenmemiş register'lara asla yazılmaz; her donanım özelliğinin provenance bilgisi cihaz profilinde (`msi-device-db`) kaydedilir.

## Güven sınırı

- Qt/QML UI ve CLI (`msicenter`) **her zaman ayrıcalıksızdır**. Bunları asla `sudo` ile çalıştırmayın.
- `msi-daemon` root olarak çalışır (çekirdek eşik dosyaları root sahipliğindedir), ancak systemd unit'i ihtiyaç duymadığı tüm Linux capabilities değerlerini düşürür.
- Ürün yazılımı kapıları, sınır doğrulaması, geri okuma ve geri alma kontrollerinin tamamı daemon içinde yer alır — asla UI veya CLI içinde değil — böylece güven sınırı, ele geçirilmiş veya hatalı bir istemci tarafından aşılamaz.
- D-Bus policy, `org.msilinux.Center` sahipliğini yalnızca root'a verir; ayrıcalıksız istemciler çağrı yapabilir, ancak Polkit her yazma metodunu ayrı ayrı korur.

## Geri alma düzeni

`msi-hardware` içindeki her kapılı yazma işlevi aynı düzeni izler:

1. Önceki değeri oku.
2. Yeni değeri yaz. I/O hatasında önceki değere geri dönmeyi dene ve hata döndür (başarılı geri alma ile başarısız geri almayı ayırt ederek).
3. Uygulanan değeri geri oku.
4. İstenen değerle karşılaştır. Uyuşmazlık durumunda geri almayı dene ve doğrulama hatası döndür.

Bu düzen battery thresholds, fan mode, Cooler Boost, Super Battery, webcam, webcam-block ve Fn/Win key yazmaları için geçerlidir. RGB yazmaları bunun yerine görsel doğrulama modelini kullanır (USB HID cihazında geri okuma yoktur) ve ayrı, daha yüksek riskli RGB flash opt-in etkinleştirilmedikçe **flash-save yoktur**.

## Ertelenen / yasaklanan işler

- **Phase 5 custom fan curves**: onay kapılı EC table rollback deneyi kaydedilene kadar kod **yasaktır** (bkz. `docs/phase5-fan-curve-design.md` ve AGENTS.md §35). Yalnızca tasarım — uygulama yok.
- **RGB flash-save**: uygulanmıştır, ancak kendi opt-in'i (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) ve Polkit action'ı (`org.msilinux.Center.set-rgb-save`) arkasındadır; fiziksel doğrulama hâlâ beklemededir.
- **MUX switching (Phase 10)**: yalnızca araştırma, uygulama yok. Bkz. `docs/deferred-features-research.md`.

## Sorumluluk Reddi

Bu yazılım, gömülü denetleyici (EC), pil şarj arayüzleri ve bir USB HID RGB denetleyicisi aracılığıyla dizüstü donanımını kontrol eder. Bu arayüzlere yapılan hatalı yazmalar kararsızlığa, termal sorunlara, pil ömrünün azalmasına, veri kaybına veya donanım/ürün yazılımı hasarına yol açabilir.

Bu proje, açık veya zımni hiçbir garanti olmaksızın "olduğu gibi" sunulur. Yazarlar ve katkıda bulunanlar, bu yazılımın kullanımından doğan hiçbir hasar, veri kaybı veya arızadan — buna dizüstünüz, piliniz, klavyeniz veya başka herhangi bir donanım üzerindeki hasar da dahil — hiçbir şekilde sorumluluk kabul etmez.

Yukarıdaki azaltıcı önlemler (ürün yazılımı kapısı, özellik bazlı opt-in'ler, Polkit yetkilendirmesi, geri okuma doğrulaması, referans cihazdaki fiziksel doğrulama) riski azaltır, ancak ortadan kaldırmaz. Bunlar garanti değil, iyi niyetli mühendislik önlemleridir.

- Davranış yalnızca **MSI Katana 17 B13VGK** (EC `17L5EMS1.115`) üzerinde fiziksel olarak doğrulanmıştır; diğer modeller kapılıdır ancak doğrulanmamıştır.
- Bu yazılımı zarar görmesini göze alamayacağınız bir dizüstünde kullanmayın ve kritik donanımda yazma opt-in'lerini asla etkinleştirmeyin.
- Emin değilseniz yalnızca salt okunur telemetri özelliklerini kullanın.

**Dikkatli olun. Bu yazılımı kullanmanın tüm sonuçlarından yalnızca siz sorumlusunuz.**
