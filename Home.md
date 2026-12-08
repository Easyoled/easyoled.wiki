# EasyOLED Project - Ana Sayfa

**EasyOLED**, ekran entegrasyon süreçlerini kolaylaştırmak ve test aşamalarını hızlandırmak amacıyla geliştirilmiş, **ticari olmayan (Non-Commercial)** açık kaynaklı bir projedir. Bu projeyle OLED, TFT, HMI ekranlar yerine **Android 6+ eski telefonlarınızı** kullanabilirsiniz.

- 🎨 **Bluetooth (HC-05)** veya **USB-OTG (FT232RL/CH340/CP2102)** bağlantı
- 🧩 **40+ hazır nesne** — Gauge, Slider, POT, Encoder, SegmentBar, Needle, Liquid, Image, GIF, Button, ListBox, **ListBoxR**, ComboBox, QRCode, Matrix, MediaPlayer...
- 📡 **Telefon sensörleri** — 9 tür (ışık, ivme, jiroskop, manyetik, yakınlık, adım, basınç, batarya, GPS)
- 🎵 **MediaStore müzik** + **modüler MP_* kontrolü**
- 📶 **WiFi kontrolü** + **LINKS** HTTP aracısı
- 🔊 **BEEP** — buzzer yerine telefon hoparlörü
- 📡 **PROVIDER köprüsü** — harici uygulamalardan ContentProvider verisi
- 💾 **SAVE_SCENE** — JSON ile tasarım kaydı, SAF uyumlu (Android 10+)
- 🗣️ **TTS** — Türkçe/İngilizce sayı okuma + dil desteği
- 🔐 **Parmak izi** doğrulama (BiometricPrompt)
- 📡 **Bluetooth Gateway** — Birden çok BLE/Classic cihaz yönetimi

---

## 📌 Mevcut Sürüm: **v3.6.1**

[**⬇️ En Son Sürümü İndir (EASYOLED_3_6_1.apk)**](https://github.com/Easyoled/easyoled/releases/latest)

- **Gereksinim:** Android 6.0 (Marshmallow) ve üzeri
- **Yükseltme:** v3.6.0 üzerine doğrudan kurulabilir — kaydedilmiş sahneler ve tercihler korunur

### 🆕 v3.6.1'de Ne Yeni? (Özet)

**✨ Yeni Özellikler**

- 🔊 **BEEP komutu** — Buzzer yerine telefon hoparlörü (`BEEP`, `BEEP,3`, `BEEP,3,1500`, `BEEP,3,1500,80`, `BEEP_STOP`)
- 📡 **PROVIDER köprüsü** — Harici uygulamalardan ContentProvider verisi okur, Arduino'ya iletir (`PROVIDER_START`, `PROVIDER_STOP`, `PROVIDER_STATUS`)
- 🎨 **IMAGEMAP** `debugHits` parametresi — Tasarımda hit alanlarını renkli çerçeveyle gösterir
- 🎯 **IMAGEMAP** `hitCount` sınırı **10 → 20**

**🐛 Kritik Düzeltmeler**

- ✅ **TEXT `inputType`** — int/float modunda artık `decimalPlaces` uyumlu
- ✅ **ALARM_MESSAGE** — dismiss sonrası arka plan orijinal renge dönüyor
- ✅ **IMAGE `isCircular`** — SETSTATE sonrası yuvarlak resim korunuyor
- ✅ **ImageMapObj SETSTATE** — `hits` listesi ve `debugHits` korunuyor

📖 Detaylar: [Changelog → v3.6.1](Changelog#v361)

---

## 📱 Yan Uygulamalar

EasyOLED ile birlikte çalışan yardımcı uygulamalar.

- **[cameracolor1 v1.0.0](https://github.com/Easyoled/easyoled/releases/tag/sideapp-cameracolor1-v1.0.0)** — Kamera görüntüsünden renk okur, ContentProvider üzerinden EasyOLED'e aktarır. **Minimum EasyOLED v3.6.1** gerekir.

---

## 📚 Documentation

- [**EasyOLED Design**](https://github.com/Easyoled/easyoled/wiki/EasyOLED%E2%80%90Design) — **PC tasarım aracı** (masaüstü, Arduino'suz test)
- [Installation](Installation) — APK kurulumu, izinler, klasör yapısı
- [Quick Start](Quick-Start) — 5 dakikada ilk panel
- [Python Setup](Python_Setup) — Python araçları kurulumu (simülatör)
- [Objects](Objects) — 40+ nesnenin tüm parametreleri
- [Controls](Controls) — UPDATE, SETSTATE, LINK, TIMER, LINKS, MP_*, SENSOR_*, FP_*, BL_*, **BEEP**, **PROVIDER**
- [Events](Events) — Arduino'ya gönderilen tüm mesajlar
- [Special Characters](Special-Characters) — Türkçe, emoji, sembol kodlama, `\n` çok satırlı
- [Advanced Features](Advanced-Features) — GROUP, ICON, LINK, TIMER detaylı
- [Examples](Examples) — 5 hazır senaryo
- [Troubleshooting](Troubleshooting) — Yaygın hatalar ve çözümleri
- [FAQ](FAQ) — Sık sorulan sorular
- [Changelog](Changelog) — Sürüm geçmişi
- [License](License) — CC BY-NC 4.0
- [Contributing](Contributing) — Katkı rehberi

---

## 🗂️ Hızlı Başlangıç

**1. APK'yı indir ve kur**

[EASYOLED_3_6_1.apk](https://github.com/Easyoled/easyoled/releases/latest)

**2. İzin ver**
- Bluetooth (veya USB)
- Konum (sensörler için)
- Mikrofon (VU metre için)
- Kamera (QR okuyucu için)

**3. Klasör yapısını hazırla**

Uygulama ilk açılışta `oledresim/` klasörünü seçmeni ister. Alt klasörler:


```
oledresim/
├── images/       → resimler, GIF'ler, bg
├── icons/        → ICON nesnesi
├── fonts/        → font.txt + font dosyaları
├── radyo.m3u     → internet radyosu
├── radio.txt     → FM radyo paket/activity
└── scene_*.json  → kaydedilmiş sahneler
```


**4. Design programından panel hazırla**

[**EasyOLED Design**](https://github.com/Easyoled/easyoled/wiki/EasyOLED%E2%80%90Design) ile tasarla → JSON olarak kaydet → telefonundaki `oledresim/` klasörüne kopyala.

**5. Arduino/ESP32'yi bağla**

Bluetooth SPP (HC-05) veya USB-OTG (FT232RL / CH340 / CP2102) ile bağlan → `commands.json` referansıyla komutlar gönder.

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

## 🆕 Sürüm Geçmişi (Kısa)

| Sürüm | Öne Çıkanlar |
|-------|--------------|
| **v3.6.1** ⭐ | BEEP komutu, PROVIDER köprüsü, IMAGEMAP debugHits + hitCount 20, TEXT/ALARM/IMAGE/ImageMap fix'leri, cameracolor1 yan uygulama |
| **v3.6.0** | LISTBOXR, NEEDLE, LIQUID, MATRIX, Parmak izi, Bluetooth Gateway, TTS sayı okuma, timer pollution fix |
| **v3.5.1** | USB-OTG, telefon sensörleri, MP_* kontrolü, MediaStore, image dairesel mod, GIF hız, SAF-aware |
| **v3.5.0** | İlk kapsamlı sürüm — LINKS HTTP, Weather, VU metre |
| **v3.0.x** | Nesne genişlemeleri, sahne yönetimi |

Detaylı geçmiş → [Changelog](Changelog)

---

## 🤝 Katkı

- **Hata bildirimi:** [GitHub Issues](https://github.com/Easyoled/easyoled/issues)
- **Soru / öneri:** [GitHub Discussions](https://github.com/Easyoled/easyoled/discussions)
- **Wiki düzenleme:** Fork → değiştir → PR gönder

---

> ℹ️ **Not:** Projeyle ilgili tüm yazılım güncellemelerine ve hata bildirimlerine [GitHub Releases](https://github.com/Easyoled/easyoled/releases/latest) sayfasından ulaşabilirsiniz.

*Son güncelleme: 2026 — EasyOLED v3.6.1*