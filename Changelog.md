# Changelog

EasyOLED'in sürüm geçmişi ve her sürümde yapılan değişiklikler.

Bu proje [Semantic Versioning](https://semver.org/) kullanır:
`MAJOR.MINOR.PATCH`

- **MAJOR** — Uyumsuz API değişikliği
- **MINOR** — Geriye uyumlu yeni özellik
- **PATCH** — Geriye uyumlu hata düzeltmesi

---
## [v3.5.1] — 2026-10-24

**Ana odak:** Performans optimizasyonları, LINK rendering fix, USB chunk buffering.

### 🚀 Performans
- **Render Intersect:** Sadece kirli bölgeyle kesişen nesneler çizilir (SKIP optimizasyonu).
- **Render Batching:** 16ms'lik frame batching (100 UPDATE = ~15 render).
- **Text Fast-Path:** Sabit boyutlu Text'lerde font ölçümü iptal edildi.
- **U Komutu Text Desteği:** `U,textId,val` artık Text güncelliyor.

### 🔧 Düzeltmeler
- **LINK:** Pasif sayfadaki hedef güncellenince, aktif sayfadaki Text anında render edilir.
- **USB:** Uzun komutlar için chunk buffering eklendi.

### 📝 Bilinen Sınırlamalar
- Android 6.0'da 10. sayfa titremesi (platform bug'ı, program bug'ı değil).
- UNO SoftwareSerial 115200 (v3.6'da USB Baud Rate seçimi eklenecek).

---



## [v3.5.0] — 2026

**Ana odak:** **Sayfa bazlı render optimizasyonu** + kablolu bağlantı + telefon sensörleri + modüler medya kontrolü.

v3.5.0'ın **en büyük değişikliği render sisteminde**. Önceki sürümlerde
pasif sayfalardaki nesneler güncellendiğinde bile render tetikleniyordu
— bu özellikle çok sayfalı projelerde CPU'yu yoruyordu. v3.5'te her
nesne hangi sayfada olduğunu bilir; sadece **aktif sayfadaki nesneler
çizilir**. Ayrıca kablolu USB bağlantı, telefon sensörleri ve modüler
medya kontrolü eklendi.

### ✨ Eklenenler

#### 🎨 Render Sistemi — Sayfa Bazlı Optimizasyon (v3.5'in Ana Değişikliği)

**Sorun (v3.0 ve öncesi):**
- Arduino arka plandaki bir sayfayı güncellediğinde (`UPDATE` komutu), uygulama aktif sayfa fark etmeksizin render tetikliyordu
- Çok sayfalı projelerde bu boşuna CPU harcamasına neden oluyordu
- Timer'lı nesneler (DCLOCK, Clock, ScrollText, Gif) her sayfada ayrı ayrı çiziliyordu

**Çözüm (v3.5):**
- **`GraphicObject.pageIndex`** — her nesne hangi sayfada olduğunu bilir (runtime, JSON'a yazılmaz)
- **`RenderManager.markDirtyForObject(obj, rect)`** — yeni API:
  - Aktif sayfadaki nesne → normal çizim
  - Pasif sayfadaki nesne → **hiçbir şey yapmaz** (veri güncellenir, sadece çizim atlanır)
- **Timer'lı nesneler** (DCLOCK, Clock, ScrollText, Gif) kendi `onRedraw` callback'lerinde sayfa kontrolü yapar
  - Önceden: her sayfada render
  - Sonrası: sadece kendi sayfası aktifse render
- **`mute()` / `unmute()` mekanizması** — `UPDATE` case'i hedef nesnenin pasif sayfada olduğunu tespit ederse render'ı susturur; işlem bitince geri açar

**Sayfa geçiş davranışı:**
- Kullanıcı pasif sayfaya geçtiğinde `redrawActivePage()` tam çizim yapar
- Böylece veri kaybı olmaz — sadece pasif sayfada boşuna çizim yapılmaz

**Sonuç:**
- Arka plandaki sayfalar çizim yapmadığı için **CPU tasarrufu**
- Timer'lı nesneler artık sayfa dışındayken çalışmaya devam eder ama çizmez
- Çok sayfalı projelerde gözle görülür performans artışı
- Mark Dirty Render (v3.0) + sayfa bazlı optimizasyon (v3.5) birlikte çalışır

**İlgili dosyalar:**
- `OledController.kt` — `pageIndex` ataması (`addObject`, `addObjectToPage`)
- `RenderManager.kt` — `markDirtyForObject`, `markDirtyForObjectCircle`, `mute`/`unmute`
- `MainActivity.kt` — `refreshOnRedrawFor` (timer'lı nesnelere taze callback), `reactivateTimersForAllPages`

#### 🔌 USB-OTG Desteği

- **`SerialTransport` arayüzü** — Bluetooth + USB ortak soyutlama
  - `BtManager` ve `UsbSerialManager` bu arayüzü uygular
  - `MainActivity` aktif taşıyıcıyı tutar, tüm `sendData` çağrıları aynı
- **`UsbSerialManager`** — FT232RL / CH340 / CP2102 sürücüleri
  - `usb-serial-for-android` kütüphanesi
  - USB izin akışı (BroadcastReceiver + PendingIntent)
  - Seri port parametreleri: 115200 baud, 8N1
- **Menüye iki bağlantı seçeneği** — "Bluetooth" + "USB" + "Bağlantıyı Kes"
- **USB cihaz seçici** — VID/PID bilgisi ile liste

#### 📡 Telefon Sensörleri

- **`PhoneSensorManager`** — telefon donanımını okur, seri porta yollar
  - **9 sensör türü:** light, accel, gyro, mag, prox, step, pressure, battery, gps
  - Tek seferde SADECE BİR sensör aktif — yenisi gelince eskisi otomatik kapanır
  - Polling mekanizması: sensör event'te güncellenir, interval'da seri porta gönderilir
- **`SENSOR_LIST`** — mevcut sensörleri listeler
- **`SENSOR_INFO`** — sensör detayları (vendor, birim, aralık)
- **`SENSOR_START,<name>,<ms>`** — sensör başlatır (interval 50-60000 ms)
- **`SENSOR_STOP[,<name>]`** — sensör(ler)i durdurur
- **`SENSOR_DATA:<name>,<values>`** — periyodik veri formatı (sensöre göre değişir)
- **GPS desteği** — LocationManager üzerinden lat/lon/alt/acc
  - `GPS_STATUS` — açık/kapalı/streaming durumu
  - `GPS_ENABLE` — sistem konum ayarlarına yönlendirir
  - GPS_START komutu YOK — `SENSOR_START,gps,<ms>` kullanılır

#### 🎵 MediaPlayer Modüler Kontrolü

- **`MP_*` komut ailesi** — Arduino'dan tam kontrol (11 komut):
  - `MP_MODE,<id>,<0|1>` — MP3 (0) / RADYO (1) mod değişimi
  - `MP_PLAY,<id>` — Çal (4 farklı davranış: ilk açılış/STOP/PAUSE/zaten çalıyor)
  - `MP_PAUSE,<id>` — Duraklat (kaldığı saniyeden devam)
  - `MP_STOP,<id>` — Durdur (sonraki PLAY baştan başlatır)
  - `MP_TOGGLE,<id>` — Çal/duraklat geçişi
  - `MP_NEXT,<id>` / `MP_PREV,<id>` — Şarkı geçişi
  - `MP_VOL_UP,<id>` / `MP_VOL_DOWN,<id>` — Sistem ses seviyesi (STREAM_MUSIC)
  - `MP_MUTE,<id>` — Sessize al/aç (⚠️ v3.5'te sadece radyo — v3.6'da MP3 düzeltmesi)
  - `MP_STATUS,<id>` — Anlık durum bilgisi
- **`MP_STATUS:<id>:<mode>:<state>:<title>:<elapsed>:<duration>:<remaining>:<storage>`**
  - 8 alanlı format; storage = INTERNAL / SD / NETWORK / NONE
- **ID ile global arama** — aktif sayfada olmasa bile hedef MediaPlayerObj bulunur
- **UI vs Arduino ayrımı** — UI tetiklemeleri `MEDIA_*` yollar ve ACK beklemez; Arduino `MP_*` yollar ve `ACK_OK:MP_*` alır

#### 💾 MediaStore Müzik Listeleme

- **Dizin bağımsız müzik listesi** — `Music/` klasörü zorunlu değil
- **`MediaStore.Audio.Media` API** — cihazdaki tüm müzikler
- **Filtre:** `IS_MUSIC != 0 AND DURATION > 10000` + uzantı kontrolü (mp3, m4a, aac, wav, flac, ogg, opus)
- **Storage alanı tespiti** — INTERNAL / SD (yol bilgisinden)
- **`AudioTrack` veri sınıfı** — uri, title, artist, album, duration, storage

#### 🎬 Yeni Nesne Özellikleri

- **IMAGE — `shape` parametresi**
  - 0 = Kare/dikdörtgen (varsayılan, x,y=sol üst)
  - 1 = Dairesel pencere (x,y=MERKEZ, width=ÇAP, height görmezden gelinir)
  - Yuvarlak modda dokunma algılama dairededir
- **GIF_LOAD — `speed` parametresi**
  - 0.25x – 4.0x arası (default 1.0)
  - `GifDrawable.setSpeed()` + timer interval = 50ms/speed (min 15ms CPU koruması)
- **MEDIAPLAYER etiketi otomatik ölçeklenir** (v3.5)
  - Formül: `width / 10`, sınırlar min 14px / max 72px
  - Örn. width=400 → 40px, width=120 → 14px

#### 🚀 Uyumluluk & Kullanılabilirlik

- **Menüden sahne restore**
  - 0-9 slot listesi, renk kodlu (siyah = dolu, gri = boş)
  - Her satırda dosya boyutu + tarih
  - Dil uyumlu ("Sahne N" / "Scene N")
  - Seri port bağlı olmadan da çalışır
- **SAF-aware `SAVE_SCENE`**
  - `OledFileManager.openSceneOutputStream()` — Android 10+ scoped storage uyumlu
  - `"wt"` modu (truncate) — temp+rename mantığına gerek yok
  - Streaming JSON yazımı (RAM dostu)
- **WiFi kontrolü**
  - `LINKS` ve `WEATHER` komutları öncesi otomatik ağ kontrolü
  - Yoksа dialog: "WiFi açmak ister misiniz?"
  - 5 saniye timeout sonrası `LRESP:id:-1:NET_ERR`
- **Android 13+ medya izni** — `READ_MEDIA_AUDIO` desteği

#### 🔧 ACK Tamamlama

- **`ACK_REQUIRED_OPS` listesi** — Arduino'dan gelen kritik komutlar onay döner:
  - `UPDATE`, `UPD`, `U`, `WAVE_DATA`, `DEL`, `CLEAR`, `UNDO`, `MOVE`, `VIS`
- **MP_* komutları kendi ACK'ini gönderir:**
  - `ACK_OK:MP_PLAY:<id>` vb. — bu yüzden ACK_REQUIRED_OPS'tan **çıkarıldı** (v3.5.1 fix)
  - `MP_STATUS` hem `MP_STATUS:<...>` hem genel `ACK_OK` döner
- **UI tetiklemeleri ACK göndermez** — ActionButton / buton tetiklemeli komutlar `executeActionButtonAction()` yollar

#### 📱 Bağlantı & Menü İyileştirmeleri

- **Bluetooth kapalı uyarısı**
  - Menüden Bluetooth seçildiğinde kapalıysa dialog: "Açmak ister misiniz?"
  - Onay verilirse sistem izin ekranı açılır
  - Reddedilirse toast: "Bluetooth açılmadı"
- **Connection state fix**
  - Bağlantı kopsa bile `isSerialConnected` doğru güncellenir
  - `onConnectionStateChange` callback ile menü rengi güncellenir
- **Menüye "Bağlantıyı Kes" seçeneği** — hem BT hem USB temizler
- **Dil sistemi (TR/EN)** — `LocalizedStrings` (L.kt) tüm mesajlar için

### 🔧 Düzeltmeler

- **`pageIndex` fix** — `UPDATE` sonrası `clone` pageIndex korur
  - `createUpdatedObject` sonunda `clone.pageIndex = oldObj.pageIndex`
  - `updateObjectValue` içinde de emniyet için set edilir
- **Restore menü rengi** — siyah (beyaz zeminde okunur)
- **Restore menü dil uyumu** — "Sahne" / "Scene"
- **Ses butonları Huawei uyumu** — `adjustVolume` yerine `adjustStreamVolume(STREAM_MUSIC, ...)`
- **`MODIFY_AUDIO_SETTINGS` izni** — Huawei metrik uyumu
- **GIF playback speed** — timer interval hız ile orantılı (CPU koruması)

### ⚠️ Davranış Değişiklikleri

- **STOP / PAUSE / PLAY davranışı netleşti:**
  - `STOP` → aynı şarkı **BAŞTAN** başlar (sonraki PLAY)
  - `PAUSE` → kaldığı saniyeden devam
  - Uygulama kapanıp açılınca → son şarkı **baştan** başlar
  - Index RAM'de tutulur, `onPause`/`onStop`'ta diske yazılır (lazy persist)
- **MP_* komutları için çift ACK kaldırıldı** (v3.5.1)
  - Önce: `ACK_OK:MP_PLAY:201` + `ACK_OK` (2 yanıt)
  - Sonra: sadece `ACK_OK:MP_PLAY:201` (1 yanıt)
  - UI kaynaklı tetiklemeler nasılsa ACK göndermiyordu (dokunulmadı)
- **`MP_MUTE`** v3.5'te sadece **radyo sesini** toggle eder
  - MP3 modunda etkisiz (v3.6'da düzeltilecek)
- **Müzik çalma davranışı** MediaStore'a göre
  - Önceki sürümler: Music/ klasörü zorunlu
  - v3.5: herhangi bir klasör, MediaStore otomatik indeksler

### 🗑️ İptal Edilenler

- **`music.txt` config** — MediaStore kullanıldığı için dizin yapılandırmasına gerek yok
- **`DEBUG_MUSIC` komutu** — iptal (MediaStore)
- **`requestLegacyExternalStorage`** — MediaStore ile gerekmiyor

### 📝 Bilinen Sınırlamalar

- **MP_MUTE** — MP3 modunda etkisiz (v3.6)
- **Huawei invalid volume source uyarısı** — sistem bug'ı, işlevselliği etkilemez
- **İki telefon arası `scene_x.json` kopyalama** — SAF/sharedprefs URI uyumsuzluğu nedeniyle çalışmaz; sahneler yeni telefonda tekrar `SAVE_SCENE` ile kaydedilmeli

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

| Özellik | v1 | v2 | v3.0 | v3.5 |
|---|:---:|:---:|:---:|:---:|
| 10 sayfalık yapı | ✅ | ✅ | ✅ | ✅ |
| Menü sistemi | ✅ | ✅ | ✅ | ✅ |
| Temel nesneler (TEXT, RECT...) | ✅ | ✅ | ✅ | ✅ |
| Slider, POT, Switch | ✅ | ✅ | ✅ | ✅ |
| Progress, Gauge, Thermometer | — | ✅ | ✅ | ✅ |
| Image, GIF, Icon | — | ✅ | ✅ | ✅ |
| Sahne kayıt (SAVE_SCENE) | — | ✅ | ✅ | ✅ |
| Mark dirty render | — | — | ✅ | ✅ |
| QR kod okuma | — | — | ✅ | ✅ |
| Weather (hava durumu) | — | — | ✅ | ✅ |
| LINKS (HTTP proxy) | — | — | ✅ | ✅ |
| FM Radyo (radio.txt) | — | — | ✅ | ✅ |
| Font.txt | — | — | ✅ | ✅ |
| GROUP, IMAGEMAP | — | — | ✅ | ✅ |
| NEEDLE, SEGMENTBAR, RGBPICKER | — | — | ✅ | ✅ |
| VU metre (Visualizer) | — | — | ✅ | ✅ |
| SAF depolama (Android 10+) | — | — | ✅ | ✅ |
| Timer sistemi | — | ✅ | ✅ | ✅ |
| Türkçe önek sistemi | — | ✅ | ✅ | ✅ |
| Unicode escape (emoji) | — | — | ✅ | ✅ |
| HIDE_MENU + 2 parmak jest | — | — | ✅ | ✅ |
| U (fast-update) | — | — | ✅ | ✅ |
| Encoder tık sesi | — | — | ✅ | ✅ |
| Aliases | — | — | ✅ | ✅ |
| **USB-OTG desteği** | — | — | — | ✅ |
| **Telefon sensörleri (9 tür)** | — | — | — | ✅ |
| **GPS desteği** | — | — | — | ✅ |
| **MP_* modüler medya kontrolü** | — | — | — | ✅ |
| **MP_STATUS (8 alanlı durum)** | — | — | — | ✅ |
| **MediaStore müzik listesi** | — | — | — | ✅ |
| **IMAGE dairesel mod (shape)** | — | — | — | ✅ |
| **GIF hız kontrolü (speed)** | — | — | — | ✅ |
| **Sayfa bazlı render optimizasyonu** | — | — | — | ✅ |
| **Menüden sahne restore** | — | — | — | ✅ |
| **SAF-aware SAVE_SCENE** | — | — | — | ✅ |
| **WiFi kontrolü (LINKS/WEATHER)** | — | — | — | ✅ |
| **ACK desteği (kritik komutlar)** | — | — | — | ✅ |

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
- 🎵 **MP_MUTE MP3 düzeltmesi** — v3.5'ten devreden (v3.6'da)
- 🔧 **Refactor** — Medya kontrolü birleştirme (Approach A → tek yol)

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

*Son güncelleme: 2026-10-17*