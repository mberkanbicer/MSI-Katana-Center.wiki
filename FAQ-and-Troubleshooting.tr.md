<p align="center">
  <sub>
    <a href="FAQ-and-Troubleshooting">English</a> ·
    <a href="FAQ-and-Troubleshooting.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="FAQ-and-Troubleshooting.de">Deutsch</a> ·
    <a href="FAQ-and-Troubleshooting.fr">Français</a> ·
    <a href="FAQ-and-Troubleshooting.sv">Svenska</a> ·
    <a href="FAQ-and-Troubleshooting.it">Italiano</a> ·
    <a href="FAQ-and-Troubleshooting.pt">Português</a> ·
    <a href="FAQ-and-Troubleshooting.es">Español</a> ·
    <a href="FAQ-and-Troubleshooting.ar">العربية</a> ·
    <a href="FAQ-and-Troubleshooting.hi">हिन्दी</a> ·
    <a href="FAQ-and-Troubleshooting.ja">日本語</a> ·
    <a href="FAQ-and-Troubleshooting.ko">한국어</a>
  </sub>
</p>

# SSS ve Sorun Giderme

## Bunu dizüstümde kullanmak güvenli mi?

Katmanlı güvenlik kapılarıyla tasarlanmıştır (bkz. [Güvenlik Modeli](Safety-Model.tr)), ancak donanım yazmaları her zaman bir miktar risk taşır ve yazılım yalnızca MSI Katana 17 B13VGK (EC `17L5EMS1.115`) üzerinde **fiziksel olarak doğrulanmıştır**. Diğer modellerde yazmalar ürün yazılımı kapısıyla korunur (yani çalışmayı doğrudan reddederler); sizin tam EC ürün yazılımı dizgeniz de doğrulanmış değilse çalışmazlar. Salt okunur telemetri çok daha geniş kapsamda çalışır. Bkz. [Sorumluluk Reddi](Home.tr#sorumluluk-reddi).

## Yazma komutları neden `NotSupported` ile başarısız oluyor?

Gerekli kapılardan biri sağlanmamıştır. Sırasıyla şunları kontrol edin:

1. Eşleşen opt-in daemon üzerinde etkin mi?
   ```bash
   grep '^Environment=MSI_LINUX_CENTER_ENABLE_'      "$(systemctl show -p FragmentPath --value msi-linux-center.service)"
   ```
2. `msicenter capabilities`, özelliği algılanan cihazınız/ürün yazılımınız için destekleniyor olarak bildiriyor mu? Yazmalar yalnızca tam ve fiziksel olarak doğrulanmış bir ürün yazılımı eşleşmesinde çalışır.
3. Polkit istemi görünüp onaylandı mı?

## CLI'ı `sudo` ile çalıştırmam gerekiyor mu?

**Hayır — asla.** `msicenter` ve Qt UI her zaman ayrıcalıksızdır. D-Bus üzerinden `msi-daemon` ile konuşurlar (`msi-daemon` root olarak çalışır, ancak capabilities düşürülmüştür) ve herhangi bir yazma için Polkit yetkilendirmesini daemon'un kendisi uygular. CLI'ı `sudo` ile çalıştırmak gereksizdir ve desteklenmez.

## Yazma opt-in'leri artık varsayılan olarak etkin — nasıl kapatırım?

`install` çalıştırmadan önce [`data/systemd/system/msi-linux-center.service`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/data/systemd/system/msi-linux-center.service) dosyasını düzenleyin ve devre dışı bırakmak istediğiniz `Environment=MSI_LINUX_CENTER_ENABLE_*_WRITES` satırlarını `0` yapın. Bkz. [Kurulum](Installation.tr#varsayılan-yazma-opt-in-ayarları). Bir opt-in'i kapatmak yalnızca o özelliğin yazmalarını durdurur; salt okunur telemetri etkilenmez.

## Bunu herhangi bir donanım olmadan, örneğin geliştirme veya test için kullanabilir miyim?

Evet — `./scripts/run-fixture.sh`, tamamen sahte bir sysroot (`MSI_LINUX_CENTER_SYSROOT`) üzerinde çalışır; dolayısıyla gerçek MSI donanımı gerekmez.

## Cihazım desteklenen listede yok — ne olur?

`msi-ec` veri sağladığı her yerde yine de salt okunur telemetri alırsınız; yazma metotları reddedilir çünkü ürün yazılımı dizgeniz doğrulanmış hiçbir profille eşleşmez. Desteği genişletmeye yardımcı olmak için `msicenter report` çalıştırın (seri numaralarını/UUID'leri sansürler) ve bir issue/tartışma açın — bkz. [Katkıda Bulunma](Contributing.tr#cihaz-desteği-nereye-eklenir).

## RGB flash-save neden RGB renk/efektlerinden ayrı bir opt-in?

`SetRgbColor` / `SetRgbPresetEffect` kalıcı değildir — hemen etkili olurlar ama yeniden başlatma/güç kaybında kaybolurlar ve düşük risklidirler. `SaveRgbState()` denetleyicinin flash belleğine yazar; bu da yazma sırasında bir şeyler ters giderse daha yüksek risk taşır ve geri çevrilmesi daha zordur. Bu nedenle AGENTS.md §24, bunun kendi opt-in'ine (`MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1`) ve Polkit action'ına sahip olmasını gerektirir. Ayrıca fiziksel doğrulaması da hâlâ beklemektedir. Bkz. [D-Bus API](D-Bus-API.tr).

## Daemon başlamıyor / derleme `hidapi` üzerinde başarısız oluyor

Derleme yaptığınız dağıtımın paketlediği `hidapi`/`libhidapi-libusb`, crate'in beklediği sembolleri dışa aktarmıyorsa (bazı Ubuntu sürümlerinde görülmüştür), workspace hidapi'yi dağıtımın paylaşımlı kütüphanesi yerine `libusb-1.0` ile statik olarak bağlar — bu nedenle `libhidapi-*` çalışma zamanı paketine ihtiyaç yoktur. `libusb-1.0-0-dev` (veya dağıtımınızdaki eşdeğeri) ve CMake kurulu olduğundan emin olun, ardından `cargo build --release` ile yeniden derleyin.

## Hataları nereye bildirmeli veya nerede soru sormalıyım?

[GitHub repository](https://github.com/mberkanbicer/MSI-Katana-Center/issues) üzerinde bir issue açın. Donanımla ilgili sorunlarda `msicenter report` çıktısını ekleyin.
