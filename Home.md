# EasyOLED Project - Ana Sayfa

**EasyOLED**, ekran entegrasyon süreçlerini kolaylaştırmak ve test aşamalarını hızlandırmak amacıyla geliştirilmiş, **ticari olmayan (Non-Commercial)** açık kaynaklı bir projedir. Bu projeyle OLED, TFT, HMI ekranlar yerine **Android 6+ eski telefonlarınızı** kullanabilirsiniz.

- 🎨 **Bluetooth (HC-05)** veya **USB-OTG (FT232RL/CH340/CP2102)** bağlantı
- 🧩 **30+ hazır nesne** — Gauge, Slider, POT, Encoder, SegmentBar, Needle, Image, GIF, Button, ListBox, ComboBox, QRCode, MediaPlayer...
- 📡 **Telefon sensörleri** — 9 tür (ışık, ivme, jiroskop, manyetik, yakınlık, adım, basınç, batarya, GPS)
- 🎵 **MediaStore müzik** + **modüler MP_* kontrolü**
- 📶 **WiFi kontrolü** + **LINKS** HTTP aracısı
- 💾 **SAVE_SCENE** — JSON ile tasarım kaydı, SAF uyumlu (Android 10+)

---

## 📌 Mevcut Sürüm: **v3.5.0**

[- **⬇️ En Son Sürümü İndir (EasyOLED-v3.5.0.apk)**](https://github.com/Easyoled/easyoled/releases/latest)
- 🎨 **Tasarım aracı:** [**EasyOLED Design (PC)**](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design)
- **Gereksinim:** Android 6.0 (Marshmallow) ve üzeri

### 🆕 v3.5'te Ne Yeni? (Özet)

- 🔌 **USB-OTG desteği** — Bluetooth'a alternatif kablolu bağlantı
- 🌡️ **Telefon sensörleri** — 9 tür, `SENSOR_START`/`STOP`
- 🎵 **Modüler müzik kontrolü** — `MP_MODE`, `MP_PLAY`, `MP_STOP`, `MP_NEXT`, `MP_VOL_UP`...
- 💾 **MediaStore müzik listeleme** — dizin bağımsız
- 🖼️ **Image yuvarlak modu** (`shape=1`)
- ⚡ **GIF hız kontrolü** (`speed`, 0.25x–4.0x)
- 🚀 **Sayfa bazlı render optimizasyonu**
- 📂 **Menüden sahne restore** (0-9 slot)
- 🛡️ **SAF-aware SAVE_SCENE** (Android 10+)
- ✅ **ACK desteği** — `UPDATE`, `DEL`, `MP_*` için onay
- 🌐 **WiFi kontrolü** — `LINKS`/`WEATHER` öncesi otomatik ağ kontrolü

📖 Detaylar: [Changelog → v3.5](Changelog#v350)

---

## 📚 Documentation

- [**EasyOLED Design**](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design) — **PC tasarım aracı** (masaüstü, Arduino'suz test)
- [Installation](Installation) — APK kurulumu, izinler, klasör yapısı
- [Quick Start](Quick-Start) — 5 dakikada ilk panel
- [Python Setup](Python_Setup) — Python araçları kurulumu
- [Objects](Objects) — 30+ nesnenin tüm parametreleri
- [Controls](Controls) — UPDATE, SETSTATE, LINK, TIMER, LINKS, **MP_***, **SENSOR_***
- [Events](Events) — Arduino'ya gönderilen tüm mesajlar
- [Special Characters](Special-Characters) — Türkçe, emoji, sembol kodlama
- [Advanced Features](Advanced-Features) — GROUP, ICON, LINK, TIMER detaylı
- [Examples](Examples) — 5 hazır senaryo
- [Troubleshooting](Troubleshooting) — Yaygın hatalar ve çözümleri
- [FAQ](FAQ) — Sık sorulan sorular
- [Changelog](Changelog) — Sürüm geçmişi
- [License](License) — CC BY-NC 4.0
- [Contributing](Contributing) — Katkı rehberi

---

## 🔗 İlgili Projeler

> 💡 **İpucu:** Bağlantıyı yeni sekmede açmak için **Ctrl + Click** (Windows/Linux) veya **Cmd + Click** (Mac) kullanabilirsiniz.

### EasyLCD Mobile

Benzer şekilde çalışan **EASYLCD_MOBILE** projesi, HD44780 uyumlu **4x20 (4 satır × 20 karakter)** LCD ekran yerine eski Android telefonlarınızı kullanmanızı sağlar. **Android 2.3.6'dan son sürümlere kadar** destekler.

| Sürüm | Android | Teknoloji | Wiki |
|---|---|---|---|
| **EasyLCD Mobile v1.0** | 2.3.6 – 5.1 | MIT App Inventor | [Wiki →](EasyLCD_Mobile) |
| **EasyLCD Mobile v2.0** ⭐ | 6.0+ | Kotlin + Android Studio | [Wiki →](EasyLCD_Mobile_v2.0) |

**v2.0 yenilikleri:** USB-OTG, ESP/WiFi URL passthrough, TTS, termal uyarı, büyük mod (2x20), JSON EPROM, Unicode + emoji.

> ✅ Komut yapısı v1.0 ve EasyLCD Modülü PCB ile **aynıdır** (`LCDWR`, `LCDDD`, `LCDBL`, `LCDSC`...).

### Donanım

| Proje | Açıklama |
|---|---|
| [**EasyLCD Modülü**](https://www.mikrobotik.com/wp2/2021/10/31/easylcd-modulu-acik-kaynak-olarak-paylasiliyor/) | HD44780 uyumlu seri LCD sürücü (donanım) — açık kaynak |
| [**EasyLCD Mobile v1.0 — mikrobotik.com**](https://www.mikrobotik.com/wp2/category/easylcd_mobile/) | Blog kategorisi — v1.0 duyurular ve örnekler |

---

> ℹ️ **Not:** Projeyle ilgili tüm yazılım güncellemelerine ve hata bildirimlerine [GitHub Releases](https://github.com/Easyoled/easyoled/releases/latest) sayfasından ulaşabilirsiniz.