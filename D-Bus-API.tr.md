<p align="center">
  <sub>
    <a href="D-Bus-API">English</a> ·
    <a href="D-Bus-API.zh">简体中文</a> ·
    <b>Türkçe</b> ·
    <a href="D-Bus-API.de">Deutsch</a> ·
    <a href="D-Bus-API.fr">Français</a> ·
    <a href="D-Bus-API.sv">Svenska</a> ·
    <a href="D-Bus-API.it">Italiano</a> ·
    <a href="D-Bus-API.pt">Português</a> ·
    <a href="D-Bus-API.es">Español</a> ·
    <a href="D-Bus-API.ar">العربية</a> ·
    <a href="D-Bus-API.hi">हिन्दी</a> ·
    <a href="D-Bus-API.ja">日本語</a> ·
    <a href="D-Bus-API.ko">한국어</a>
  </sub>
</p>

# D-Bus API

- Bus adı: `org.msilinux.Center`
- Kök nesne: `/org/msilinux/Center`
- Arayüz öneki: `org.msilinux.Center1`
- Geriye dönük uyumsuz değişiklikler yeni numaralı bir arayüz gerektirir; uyumlu özellikler ve metotlar `Center1` içine eklenebilir.

Tam başvuru: [`docs/dbus-contract.md`](https://github.com/mberkanbicer/MSI-Katana-Center/blob/main/docs/dbus-contract.md).

## Salt okunur arayüzler

`org.msilinux.Center1.Device`:

- `Identity` — seri numarası veya UUID içermeyen JSON kodlu DMI kimliği
- `MatchedProfile` — profil kimliği veya boş dize
- `SupportTier` — `unknown` / `documented` / `experimental` / `verified`
- `RuntimeCapabilities` — her anlamsal özellik için JSON model bildirimi, arka uç tespiti, okunabilirlik ve destek katmanı
- `DiagnosticReport` — eşleşmeyen modeller için güvenli JSON Phase 9 destek dökümü

`org.msilinux.Center1.Sensors`:

- `EcState` — bilinmeyen üretici değerlerini aynen koruyan JSON anlamsal `msi-ec` değerleri
- `FanRpm` — JSON hwmon kanal adları ve RPM değerleri
- `Battery` — JSON durum, kapasite ve kullanılabilir şarj eşikleri

`Refresh()`, salt okunur durumu yeniler. `StateChanged()` sinyali yenilenmiş özellik verilerini bildirir.

## Kapılı yazma metotları

Her yazma metodu şunları gerektirir: tam ürün yazılımı eşleşmesi, eşleşen özellik bazlı opt-in ortam değişkeni ve Polkit yetkilendirmesi. RGB dışındaki tüm yazmalar uygulanan değeri geri okur ve yazma ya da doğrulama hatasında geri alır (bkz. [Güvenlik Modeli](Safety-Model.tr#geri-alma-düzeni)).

| Metot | Opt-in ortam değişkeni | Polkit action | Doğrulandı |
|---|---|---|---|
| `SetBatteryThresholds(start, end)` | `MSI_LINUX_CENTER_ENABLE_BATTERY_WRITES=1` | `org.msilinux.Center.set-battery-thresholds` | 2026-09-05 |
| `SetFanMode(mode)` | `MSI_LINUX_CENTER_ENABLE_FAN_MODE_WRITES=1` | `org.msilinux.Center.set-fan-mode` | 2026-09-05 |
| `SetCoolerBoost(enabled)` | `MSI_LINUX_CENTER_ENABLE_COOLER_BOOST_WRITES=1` | `org.msilinux.Center.set-cooler-boost` | 2026-09-05 |
| `SetSuperBattery(enabled)` | `MSI_LINUX_CENTER_ENABLE_SUPER_BATTERY_WRITES=1` | `org.msilinux.Center.set-super-battery` | 2026-09-05 |
| `SetWebcam(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_WRITES=1` | `org.msilinux.Center.set-webcam` | 2026-09-07 |
| `SetWebcamBlock(enabled)` | `MSI_LINUX_CENTER_ENABLE_WEBCAM_BLOCK_WRITES=1` | `org.msilinux.Center.set-webcam-block` | 2026-09-07 |
| `SetFnKey(position)` | `MSI_LINUX_CENTER_ENABLE_FN_KEY_WRITES=1` | `org.msilinux.Center.set-fn-key` | 2026-09-07 |
| `SetRgbColor(zones, r, g, b)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | 2026-09-06 |
| `SetRgbPresetEffect(zones, mode, speed_cs, color_hex, wave_direction)` | `MSI_LINUX_CENTER_ENABLE_RGB_WRITES=1` | `org.msilinux.Center.set-rgb-color` | RGB renk doğrulamasıyla aynı |
| `SaveRgbState()` | `MSI_LINUX_CENTER_ENABLE_RGB_FLASH_WRITES=1` | `org.msilinux.Center.set-rgb-save` | beklemede |

Notlar:

- `SetFanMode`, `mode` değerini sürücünün `available_fan_modes` kümesiyle sınırlar.
- RGB renk/efekt çağrıları **kalıcı değildir**; yalnızca `SaveRgbState()` flash belleğe yazar, bu yüzden kendi opt-in'i ve Polkit action'ı vardır (AGENTS §24, flash yazmalarını ayrı ve daha yüksek riskli tutar).
- RGB efekt modu değerleri: 1 = steady, 2 = breathing, 3 = cycle, 4 = wave; `wave_direction` 0 = right-to-left, 1 = left-to-right. İstemci tek bir `RRGGBB` rengi gönderir; daemon, `msi-hardware::rgb::rotate_hue` ile eşlik eden keyframe'leri türetir (cycle: +180°, wave: +120°/+240°).
- Bir opt-in devre dışıysa daemon sessizce başarısız olmaz; bunun yerine `NotSupported` D-Bus hatası döndürür.
- Ham EC adresleri, keyfi sysfs yolları, keyfi ACPI/WMI metotları ve keyfi HID raporları asla sunulmaz — yalnızca anlamsal, özelliğe özel metotlar sunulur.

## CLI eşdeğerleri

```bash
msicenter battery-thresholds START END      # e.g. 80 90
msicenter fan-mode auto|silent|advanced
msicenter cooler-boost on|off
msicenter super-battery on|off
msicenter webcam on|off
msicenter webcam-block on|off
msicenter fn-key left|right
msicenter rgb-color ZONE_MASK RRGGBB        # non-persistent
msicenter rgb-effect ZONE_MASK MODE SPEED_S COLORS
msicenter rgb-save                          # persistent flash save (separate opt-in)
msicenter panic-reset                       # Cooler Boost off, Super Battery off, fan auto
msicenter scene list|examples|apply NAME
```

`msicenter` hiçbir zaman `sudo` gerektirmez (ve asla onunla çalıştırılmamalıdır) — D-Bus üzerinden ayrıcalıklı daemon ile konuşur ve Polkit'i daemon'un kendisi uygular.

## Dağıtım notları

Daemon root olarak çalışır; çünkü çekirdek eşik dosyaları root sahipliğindedir, ancak systemd unit'i ihtiyaç duymadığı tüm Linux capabilities değerlerini düşürür. Yalnızca seçili dizüstü pilinin anlamsal eşik dosyalarını sunar — keyfi yolları veya ham yazma ilkellerini sunmaz. D-Bus policy, `org.msilinux.Center` sahipliğini yalnızca root'a verir; ayrıcalıksız istemciler çağrı yapabilirken Polkit yazma metotlarını korur.
