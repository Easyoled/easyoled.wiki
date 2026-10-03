# Changelog

EasyOLED'in sürüm geçmişi ve her sürümde yapılan değişiklikler.

Bu proje [Semantic Versioning](https://semver.org/) kullanır:
`MAJOR.MINOR.PATCH`

- **MAJOR** — Uyumsuz API değişikliği
- **MINOR** — Geriye uyumlu yeni özellik
- **PATCH** — Geriye uyumlu hata düzeltmesi

---

## [v3.0.0] — 2026

**Ana odak:** Performans + genişletilebilirlik + IoT entegrasyonu.

v3.0.0, EasyOLED'in **en kararlı sürümü.** v2'nin redraw performans
sorunlarını çözer, komut sistemini genişletir ve Arduino'nun WiFi
yapamadığı işleri devralır.

### ✨ Eklenenler

#### 🎨 Render Sistemi — Mark Dirty Render

- **Kısmi yenileme (partial render)** — sadece değişen bölge yeniden çizilir
- **Dirty rect sistemi** — her nesne kendi sınırını bildirir
- **Frame coalescing** — aynı UI turunda birkaç değişiklik tek çizimde birleşir
- **Update komutları** artık tam sayfa redraw tetiklemez
- Sonuç: **%70-90 daha az CPU** — GIF + diğer nesneler artık takılmaz

#### 🌐 IoT ve Web Entegrasyonu

- **`LINKS` komutu** — Arduino adına HTTP/HTTPS GET isteği yapar
  - ESP8266'nın yapamadığı HTTPS'yi telefon üstlenir
  - `KEYWORD` filtresi ile gövdeden sadece ilgili kısım ayıklanır
  - `LENGTH` ile gönderilecek boyut sınırlanır (1-1024)
- **`WEATHER` komutu** — OpenWeatherMap entegrasyonu
  - Şehir + ülke kodu ile anlık hava durumu
  - `WEATHER_STOP` ile timer durdurma
  - `SET_WEATHER_API` ile API anahtarı ayarlama
- **`QRCODE` nesnesi** — ML Kit + CameraX ile QR okuma
  - Dokununca kamera açılır
  - Sonuç `QR_DATA:metin` olarak gönderilir
  - URL ise otomatik "Aç" butonu
- **`RADIO_LOAD` QR paylaşım** — seçilen istasyonun URL'si QR'a kodlanır

#### 📁 Dosya Sistemi

- **SAF (Storage Access Framework)** desteği — Android 10+ uyumlu
  - Kullanıcı klasörü kendisi seçer
  - Kalıcı izin (uygulama her açılışta sormaz)
- **Alt klasör yapısı:**
  - `images/` — resim, GIF, arka plan
  - `icons/` — ICON nesnesi
  - `fonts/` — TTF/OTF + `font.txt`
- **`font.txt`** ile toplu font yükleme — uygulama açılırken otomatik
- **Hibrit depolama** — Android 6-9 doğrudan, 10+ SAF
- **Cache köprüsü** — SAF dosyaları File API gibi kullanılır

#### 📻 FM Radyo Entegrasyonu

- **`radio.txt`** dosyası — paket/activity yapılandırması
- **`RADIO_OPEN`** komutu — telefonda yüklü FM radyo uygulamasını açar
- **Override desteği** — komuttan gelen paket/activity öncelikli
- **Akıllı fallback** — paket → launch intent → derived component

#### 🎛️ Yeni Nesneler

- **`NEEDLE` (İbre)** — kadran üstünde döner ibre
  - IMAGE ile birlikte gauge oluşturur
  - `UPDATE,id,açı` ile runtime döndürme
- **`SEGMENTBAR`** — VU metre / blok gösterge
  - Değer bazlı renk (yeşil → sarı → kırmızı)
  - `U` komutu ile hızlı güncelleme
- **`RGBPICKER`** — RGBW renk seçici
  - Hue halkası + saturation + W slider
  - W aktifken RGB sıfırlanır
- **`IMAGEMAP`** — dokunma haritalı resim
  - Her bölgeye label + koordinat + boyut
  - `HIT:id:label` mesajı gönderir
- **`COMBOBOX`** — açılır liste
- **`GROUP`** — nesne gruplama
  - `GROUP_ADD`, `GROUP_MOVE`, `GROUP_REMOVE`, `GROUP_BGCOLOR`
  - Gruba tıklama action desteği
- **`MultiStateIcon`** — çok durumlu ikon
  - Tek ID, birden fazla resim
  - `UPDATE,id,state` ile geçiş

#### 🔊 Ses Sistemi

- **Internal VU Metre** — Visualizer API
  - MP3/radyo çalarken ses dalgası yakalanır
  - RMS + Peak barları
  - `VU_SOURCE`, `VU_START`, `VU_STOP`, `VU_GAIN`, `VU_STATUS`
  - Attack/release asimetrik smoothing
- **ExoPlayer** — internet radyosu için Media3 kütüphanesi
  - MP3 + stream desteği
  - Mute, pause, resume
- **Encoder tık sesi** — ToneGenerator ile her adımda bip

#### 🎯 Komut Sistemi Genişletmeleri

- **Alias'lar** — kolay ezber için alternatifler
  - `NEEDLE` = `IBRE`
  - `SEGMENTBAR` = `SEGBAR` = `VUMETER`
  - `RGBPICKER` = `COLORPICKER` = `PICKER`
  - `TRIANGLE` = `TRI`
  - `POT` = `POTENTIOMETER` = `ROUNDSLIDER`
  - `ENCODER` = `ENC`
  - `VU_SOURCE` = `VULINK`
- **`U` komutu (fast-update)** — parser atlanır, çok hızlı
  - `U,id1,val1,id2,val2,...` ile çoklu güncelleme
  - VU metre ve hızlı göstergeler için ideal
- **`GET_ID_INFO`** — aktif sayfadaki en büyük ID
- **`FONTLIST`** — yüklü fontların listesi
- **`SETSTATE`** — kalıcı alan güncelleme (v2'den genişletildi)
- **`Uzun basma`** — 2sn basılı tut, `OBJ_INFO` al
- **`TIMER_START` / `TIMER_STOP`** — zamanlanmış komut zincirleri
- **`ALARM_MESSAGE`** — sensör alarmı için özel mesaj nesnesi
  - Sensör ID ile sayfa bulma
  - Kırmızı arka plan + otomatik timeout

#### 📱 Arayüz Geliştirmeleri

- **`HIDE_MENU`** — ☰ menüyü gizle (kiosk modu)
- **`SHOW_MENU`** — menüyü geri getir
- **2 parmak 3sn** — gizlenmiş menüyü geri getirme jesti
- **`PAGE,+1`** — döngüsel sayfa geçişi (Inspector hariç)
- **Sayfa 10 (Inspector)** — tüm nesnelerin listesi + scroll
- **Türkçe karakter önekleri** — `ss_`, `oo_`, `CC_`, `UU_`, `II_` vb.
- **Unicode escape** — `\uXXXX` ile emoji/sembol desteği
- **Legacy mojibake kurtarma** — `Ã¶` → `ö` otomatik

#### 💾 Sahne Yönetimi

- **`SAVE_SCENE` / `RESTORE_SCENE`** — tam sahne yedekleme
  - Nesne + parametre + arka plan
  - JSON formatı, versiyonlu (`version: 2`)
  - Streaming yazma (RAM dostu)
  - Yedek dosya (`.bak`) — bozuk kayıt koruması
- **Arka plan durumu** da sahneye dahil

### 🔧 Düzeltmeler

- **ImageView** — resim doğru fit/fill/stretch modda
- **TextObj** — çok satırlı metin dikey ortalanır
- **ThermometerObj** — bulb + çubuk dirty alanı doğru
- **GaugeObj** — tick etiketleri akıllı atlama (küçük gauge'da üst üste binmez)
- **RulerObj** — `stepSize` parametresi
- **ImageObj** — `bgColorAlpha` düzeltmesi
- **RadioListObj** — `m3uFileName` ile restore (JSON'dan değil, dosyadan okur)
- **ClockObj** — kendi timer'ı var, saniye göstergesi yanıp söner
- **Fonksiyonel hatalar:**
  - `RADIO` komutu çakışması — `RADIO_LOAD` (liste) ile `RADIO` (buton) ayrıldı
  - `RectRndObj` — `decimalPlaces` parametresi
  - `EncoderObj` — `stepsPerTurn` aktif kullanımı

### ⚠️ Değişiklikler (Breaking)

- **`FONT_LOAD`** kullanımdan kaldırıldı — fontlar artık `font.txt` ile
- **Font numaralandırma** — 1/2/3 sistem, 4-255 özel
- **`RADIO` komutu** artık sadece radyo **butonu** için
  - İnternet radyosu listesi için `RADIO_LOAD` kullanın

### 🗑️ Kaldırılanlar

- Eski sayfa redraw mekanizması (v2) — yerini mark dirty render aldı
- Otomatik font yükleme (komut bazlı) — `font.txt` zorunlu

---

## [v2.0] — 2025

**Ana odak:** Görsel zenginlik + sahne yönetimi.

v2, EasyOLED'i "çizim programı"ndan **tam bir HMI paneline** dönüştürdü.

### ✨ Eklenenler

- **`IMAGE` nesnesi** — PNG, JPG, WebP yükleme
  - Ölçek, alpha, döndürme
  - Pencere boyutuna fit
- **`MultiStateIcon`** — çok durumlu ikon
- **`GIF_LOAD`** — animasyonlu GIF desteği (droidsonroids/gif kütüphanesi)
- **Karmaşık komut birleşimleri** — gruplama, çoklu parametre
- **`SAVE_SCENE` / `RESTORE_SCENE`** — ilk sahne kayıt sistemi
  - Tüm sayfalar + arka planlar
  - JSON formatı (v1 formatı)
- **`BG_COLOR` / `BG_IMAGE`** — sayfa arka planı
- **Nesne genişletmeleri:**
  - Circle → elips + buton
  - Triangle → buton modu
  - Radio, Switch, ListBox, ComboBox
  - Progress, Gauge, Thermometer, Battery, Ruler
  - Text, ScrollText, DigitalClock, Analog Clock
  - Pixel (işaretleyici), Line, Rect
  - Message (alarm penceresi)
  - MediaPlayer (MP3 oynatıcı)

### ⚠️ Bilinen Sorunlar

- **Sayfa redraw performansı** — GIF eklendiğinde diğer nesnelerle birlikte
  uygulama kilitleniyordu
  - Sebep: Her değişiklikte tam sayfa yeniden çizim
  - v3'te mark dirty render ile çözüldü

### 🔧 Düzeltmeler

- Sahne restore sırasında timer çakışması
- ImageObj bellek sızıntısı (v3'te daha fazla iyileştirildi)
- Çoklu sayfa geçişlerinde geçici takılma

---

## [v1.0] — 2024

**Ana odak:** Temel çizim ve menü sistemi.

EasyOLED'in ilk sürümü. Basit ama çalışır bir çizim programı.

### ✨ Eklenenler

- **10 sayfalık page yapısı**
  - Sayfa geçişi (swipe veya `PAGE` komutu)
- **Menü sistemi** (☰ butonu)
  - Bluetooth cihaz seçimi
  - Sayfa seçici
- **Sayfa redraw mekanizması** — tam sayfa yenileme
- **Temel nesneler:**
  - `TEXT` — metin
  - `RECT` — dikdörtgen
  - `CIRC` — daire
  - `LINE` — çizgi
  - `BTN` — buton
  - `SLIDER` — kaydırıcı
  - `POT` — döner knob
  - `SWITCH` — aç/kapa
  - `RADIO` — radyo butonu
  - `PROGRESS` — ilerleme çubuğu
- **Bluetooth SPP bağlantısı** — HC-05/06 desteği
- **Temel komutlar:**
  - `CREATE` (TEXT, RECT, CIRC vb.)
  - `UPDATE` — değer güncelleme
  - `DEL` — nesne silme
  - `MOVE` — konum değiştirme
  - `VIS` — görünürlük
  - `CLEAR` — sayfa temizleme
  - `UNDO` — geri alma
  - `PING` — bağlantı testi
- **Dokunmatik etkileşim:**
  - Butona bas → `BTN_CLICK` gönder
  - Slider çek → `SLIDER_CHANGE` gönder
  - POT çevir → `POT_CHANGE` gönder

### ⚠️ Sınırlamalar

- Sayfa yenileme tüm ekranı kapsıyordu — performans düşük
- Dosya yükleme yoktu (IMAGE, GIF henüz yok)
- Sahne kayıt sistemi yoktu
- Türkçe karakter desteği sınırlıydı

---

## Sürüm Karşılaştırma Tablosu

| Özellik | v1 | v2 | v3 |
|---|:---:|:---:|:---:|
| 10 sayfalık yapı | ✅ | ✅ | ✅ |
| Menü sistemi | ✅ | ✅ | ✅ |
| Temel nesneler (TEXT, RECT...) | ✅ | ✅ | ✅ |
| Slider, POT, Switch | ✅ | ✅ | ✅ |
| Progress, Gauge, Thermometer | — | ✅ | ✅ |
| Image, GIF, Icon | — | ✅ | ✅ |
| Sahne kayıt (SAVE_SCENE) | — | ✅ | ✅ |
| Mark dirty render | — | — | ✅ |
| QR kod okuma | — | — | ✅ |
| Weather (hava durumu) | — | — | ✅ |
| LINKS (HTTP proxy) | — | — | ✅ |
| FM Radyo (radio.txt) | — | — | ✅ |
| Font.txt | — | — | ✅ |
| GROUP, IMAGEMAP | — | — | ✅ |
| NEEDLE, SEGMENTBAR, RGBPICKER | — | — | ✅ |
| VU metre (Visualizer) | — | — | ✅ |
| SAF depolama (Android 10+) | — | — | ✅ |
| Timer sistemi | — | ✅ | ✅ |
| Türkçe önek sistemi | — | ✅ | ✅ |
| Unicode escape (emoji) | — | — | ✅ |
| HIDE_MENU + 2 parmak jest | — | — | ✅ |
| U (fast-update) | — | — | ✅ |
| Encoder tık sesi | — | — | ✅ |
| Aliases | — | — | ✅ |

---

## Yol Haritası (v4+)

Planlanan özellikler:

- 🎬 **Arduino Kütüphanesi** — `EasyOLED.h` C++ wrapper
- 🌍 **İngilizce wiki** — tam çeviri
- 📱 **Tablet uyumlu layout** — büyük ekranlar için optimize
- 🌈 **Gradient desteği** — `RECT` ve `CIRC` için
- 📊 **WAVE_DATA geçmişi** — son N değeri tut, grafiği kaydır
- 🔊 **Custom ses efektleri** — kullanıcı ses yükleyebilsin
- 🎨 **Tema sistemi** — koyu/açık mod
- 🌡️ **Multi-sensör dashboard** — birden fazla sensör tek ekranda
- 📡 **ESP32 WiFi doğrudan bağlantı** — HC-05 gerekmez
- 🖼️ **SVG desteği** — vektörel görseller

> 💡 **Özellik isteği** için [GitHub Issues](https://github.com/Easyoled/easyoled/issues) açabilirsin.

---

## Lisans

Tüm sürümler **CC BY-NC 4.0** altındadır. Detaylar → [License](License)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Objects](Objects)
- [Controls](Controls)
- [License](License)
- [Contributing](Contributing)

---

*Son güncelleme: 2026-10-03*