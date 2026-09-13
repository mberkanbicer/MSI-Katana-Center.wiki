<p align="center">
  <sub>
    <a href="Contributing">English</a> ·
    <a href="Contributing.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="Contributing.de">Deutsch</a> ·
    <a href="Contributing.fr">Français</a> ·
    <a href="Contributing.sv">Svenska</a> ·
    <a href="Contributing.it">Italiano</a> ·
    <a href="Contributing.pt">Português</a> ·
    <a href="Contributing.es">Español</a> ·
    <a href="Contributing.ar">العربية</a> ·
    <a href="Contributing.hi">हिन्दी</a> ·
    <a href="Contributing.ja">日本語</a> ·
    <a href="Contributing.ko">한국어</a>
  </sub>
</p>

# Katkıda Bulunma

Katkıda bulunmadan önce [`MSI-Linux-Center-AGENTS.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/MSI-Linux-Center-AGENTS.md) belgesini baştan sona okuyun — hem insan hem de AI katkıcıları için birincil kural kümesidir. Bu sayfa, ilk PR için en önemli kısımları özetler; tam belgenin yerini tutmaz.

## Temel ilke

**Güvenlik ve doğruluk, özellik geliştirme hızından önce gelir.** Belgelenmemiş donanım davranışını çıkarsamayın ve bir register ya da protokol dış bir projede görünüyor diye donanım yazması eklemeyin (örneğin başka bir üreticinin aracından çıkan tersine mühendislik notları).

## Herhangi bir donanım yazma yolu için kurallar

Yeni veya değiştirilmiş bir yazma yolu, birleştirilmeden önce şunları sağlamalıdır:

1. **Anlamsal ve özelliğe özel** olmalı — ham EC adresleri, keyfi sysfs yolları, keyfi ACPI/WMI metotları veya keyfi HID raporları asla sunulmamalıdır.
2. **Ürün yazılımı kapılı** olmalı — yalnızca fiziksel olarak doğrulanmış tam bir ürün yazılımı dizgesi üzerinde çalışmalıdır.
3. **Opt-in** olmalı — kendi özel `MSI_LINUX_CENTER_ENABLE_*_WRITES` ortam değişkeninin arkasında olmalı; mevcut bir opt-in içine eklenmemelidir.
4. **Polkit kapılı** olmalı — kendi Polkit action'ına eşlenmelidir.
5. Donanım arayüzü geri okumayı desteklediği her yerde **geri okuma doğrulaması ve geri alma** içermelidir (RGB'nin geri okuma yolu yoktur; bu yüzden görsel doğrulama kullanır — bu bir kısayol değil, belgelenmiş bir istisnadır).
6. Çalıştığı iddia edilmeden önce referans dizüstünde **fiziksel olarak doğrulanmış** olmalı (veya açıkça doğrulanmamış/deneysel olarak işaretlenmeli) ve doğrulama `docs/phase*-*-validation.md` içinde kaydedilmelidir.
7. **Provenance** bilgisi cihaz profiline (`msi-device-db`) kaydedilmiş olmalıdır — register/davranışın nereden geldiği ve nasıl doğrulandığı belirtilmelidir.

Bunlardan herhangi birini atlayan PR'ler, özellik başka açılardan ne kadar iyi çalışırsa çalışsın, birleştirilmeyecektir.

## Önceden açık onay olmadan yasak olanlar

- Phase 5 custom fan curve **code** — AGENTS.md §35 içindeki EC-table rollback deneyi referans ürün yazılımında sağlanana kadar yalnızca tasarım.
- Kullanıcının açık onayı olmadan otomatik/ajan bağlamında `MSI_LINUX_CENTER_ENABLE_*_WRITES` opt-in'lerini etkinleştirmek veya gerçek donanım üzerinde yazma komutları çalıştırmak.
- MUX switching uygulaması (Phase 10 yalnızca araştırmadır).

## Derleme ve test

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
./scripts/run-fixture.sh          # hardware-free dev/test via fake sysroot
./scripts/run-local-readonly.sh   # read-only on real hardware
```

Qt UI:

```bash
cmake -S crates/msicenter-ui -B crates/msicenter-ui/build
cmake --build crates/msicenter-ui/build -j
```

CI (`.github/workflows/ci.yml`), her push/PR için `cargo test` ve clippy çalıştırır — her ikisini de yeşil tutun.

## Commit kuralları

Commit öneklerini dokundukları alana göre kullanın:

- `feat:` — yeni işlevsellik
- `fix:` — hata düzeltmeleri
- `docs:` — dokümantasyon (README, wiki'ye bitişik belgeler, yorumlar)
- `ui:` — Qt/QML UI değişiklikleri
- `rgb:` — RGB/MysticLight'a özgü değişiklikler
- `scripts:` — kurulum/derleme/geliştirme betikleri
- `packaging:` — systemd unit'leri, Polkit policy, D-Bus policy, deb/rpm meta verileri

## Cihaz desteği nereye eklenir

Yeni cihaz profilleri `data/devices/` içinde yer alır (`msi-device-db`). Her profil DMI eşleşme ölçütleri, tam doğrulanmış ürün yazılımı dizgesi/dizgeleri, özellik bazlı destek katmanı ve provenance notları gerektirir. Bkz. [Donanım Desteği](Hardware-Support.tr#yeni-bir-cihaz-ekleme).

## Yardım alma

Donanım desteği soruları için `msicenter report` çıktısıyla birlikte bir issue açın (seri numarası içermez) ya da yeni bir yazma yoluna dokunan herhangi bir kod yazmadan önce tasarım soruları için bir tartışma başlatın.
