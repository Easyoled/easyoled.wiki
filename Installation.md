# Installation

EasyOLED, Android 6.0 (API 23) ve üzeri tüm cihazlarda çalışır. Bu sayfa
kurulumun her adımını, izin açıklamalarını ve ilk çalıştırma akışını
kapsar.

**Mevcut sürüm:** **v3.6.1**

---

## 📋 Sistem Gereksinimleri

| Gereksinim | Değer |
|---|---|
| Android sürümü | 6.0 (Marshmallow) ve üzeri |
| Depolama | ~50 MB (uygulama + sahneler) |
| Bluetooth | SPP (Serial Port Profile) destekli |
| USB-OTG | FT232RL / CH340 / CP2102 (opsiyonel, kablolu alternatif) |
| İnternet | Hava durumu, LINKS, internet radyosu için |
| Kamera | QR kod okuma için (opsiyonel) |
| Mikrofon | Internal VU metre için (opsiyonel) |
| Konum servisi | GPS sensörü için (opsiyonel) |
| Fiziksel aktivite | Adım sensörü için (opsiyonel, Android 10+) |

**Not:** Android 6-9'da depolama erişimi doğrudan verilir. Android
10+'ta klasör seçici (SAF) üzerinden yapılır — her ikisi de sorunsuz
çalışır.

---

## 📥 APK İndirme ve Kurulum

### 1. APK'yı indir

En son sürümü [GitHub Releases](https://github.com/Easyoled/easyoled/releases)
sayfasından indir. Sayfada en üstte yer alan sürüm her zaman günceldir.

- **`EASYOLED_3_6_1.apk`** → telefona doğrudan kurulur
- Dosya boyutu: ~22 MB
- **Uygulama adı (launcher'da):** **EasyOLED 3.6.1**

> 💡 **Yükseltme:** v3.5.x veya v3.6.0 kuruluysa **doğrudan üzerine yükle**. Android
> "Güncelle" der. Kaydedilmiş sahneler, tercihler, radyo/müzik ayarları
> korunur.

### 2. Bilinmeyen kaynak iznini aç

**Android 8+ için:**

1. **Ayarlar** → **Uygulamalar** → **Özel uygulama erişimi** → **Bilinmeyen uygulamaları yükle**
2. Tarayıcını (Chrome, Firefox vb.) seç
3. **İzin ver**'i seç

**Android 6-7 için:**

1. **Ayarlar** → **Güvenlik** → **Bilinmeyen kaynaklar** → **Aç**

### 3. APK'yı yükle

1. **Dosyalar** uygulamasından indirdiğin APK'ya git
2. Dokun → **Yükle** → **Aç**

> ⚠️ **Play Store uyarısı**: EasyOLED yayınlanmış bir Play Store uygulaması
> değildir. Kurulum sırasında "bilinmeyen kaynak" uyarısı normaldir.

> ⚠️ **Eski sürüm kuruluysa**: Farklı bir imzayla imzalanmış eski EasyOLED
> varsa (örn. Android Studio'dan Run ile yüklenmişse), yeni APK yüklenmez.
> Önce **Ayarlar → Uygulamalar → EasyOLED → Kaldır** yap. Bu işlem
> `oledresim/` klasörünü **silmez** — dosyaların güvende kalır.

---

## 🔐 İzin Açıklamaları

EasyOLED ilk açılışta çeşitli izinler ister. Her bir iznin **ne için**
kullanıldığı aşağıda açıklanmıştır.

> ✅ **v3.6.1'de yeni runtime izin eklenmedi.** v3.6.0'daki tüm izinler
> aynen geçerli. `BEEP`, `PROVIDER_*`, `IMAGEMAP debugHits` gibi yeni
> özellikler **mevcut izinleri** kullanır.

### 📁 Depolama Erişimi

| Android | İzin | Ne için |
|---|---|---|
| 6.0 – 9.0 | `READ_EXTERNAL_STORAGE` + `WRITE_EXTERNAL_STORAGE` | `oledresim/` klasörünü oku/yaz |
| 10.0 – 12.0 | `READ_EXTERNAL_STORAGE` (maxSDK 32) + **SAF** | MediaStore taraması + kullanıcı seçer |
| 13.0+ | `READ_MEDIA_AUDIO` + **SAF** | Müzikleri MediaStore'dan listele |

**SAF nedir?** Android 10'dan itibaren uygulamalar doğrudan dış depolamaya
erişemez. EasyOLED ilk açılışta senden bir **klasör seçmeni** ister.
Bu klasör uygulamanın tüm dosyalarını (resim, font, sahne) tutacağı yerdir.

> 💡 **MediaStore Nedir?** Android, cihazdaki tüm medya dosyalarını (müzik,
> video, resim) otomatik olarak indeksler. EasyOLED v3.5+ müzik listesi
> için **klasör taraması yapmaz**; MediaStore API'sini kullanır. Bu sayede
> müzikler hangi klasörde olursa olsun (SD kart, dahili hafıza, Downloads,
> Music) otomatik listelenir.

### 📶 Bluetooth

| Android | İzin |
|---|---|
| 6.0 – 11.0 | `BLUETOOTH`, `BLUETOOTH_ADMIN` (otomatik) |
| 12.0+ | `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (sen onaylarsın) |

Bluetooth izni Arduino ile HC-05 / HC-06 üzerinden veri alışverişi için
zorunludur. **Konum izni istemez** (Android 12+).

> 💡 **v3.6 — Bluetooth Gateway:** `BL_READ_ALL`, `BL_SEND`, `BL_TIMER` gibi
> yeni Gateway komutları da aynı Bluetooth iznini kullanır. Ek izin yok.

### 🔌 USB-OTG

USB-OTG ile kablolu bağlantı kullanacaksan (FT232RL / CH340 / CP2102),
ilk bağlantıda Android cihazı tanıman için **USB izni** dialogu açar.
**"İzin ver"** dedikten sonra bir daha sormaz.

> 📌 **Harici 5V besleme gerekiyorsa** (telefon OTG akımı FT232RL + Arduino için yetmiyorsa) → aşağıdaki [USB-OTG + Harici 5V Besleme](#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102) bölümüne bakın.

> 💡 **Bluetooth kapalıysa ne olur?** Menüden **Bluetooth Bağlantısı**'na
> bastığında Bluetooth kapalıysa, uygulama sana **"Bluetooth'u açmak ister
> misiniz?"** diye sorar → **Aç** dediğinde sistem izin ekranı gelir →
> onayladığında cihaz listesi açılır.

### 📷 Kamera (opsiyonel)

Sadece **QR kod okuma** özelliğini kullanacaksan gerekir. Kullanmazsan
izin vermesen de uygulama sorunsuz çalışır.

### 🎤 Mikrofon (opsiyonel)

Sadece **Internal VU metre** (müzik çalarken barların hareket etmesi)
için gerekir. Android güvenlik kuralı gereği ses çıkışını yakalamak için
`RECORD_AUDIO` izni şarttır. Kayıt yapılmaz — sadece dalga formu okunur.

### 🔊 Ses Kontrolü

`MODIFY_AUDIO_SETTINGS` izni, **donanım ses tuşlarının** (yan tuşlar)
uygulama içinde müzik ses seviyesini kontrol edebilmesi için verilir.
Özellikle **Huawei / Honor** cihazlarda ses seviyesi kontrolü için
gereklidir. **Runtime izin gerektirmez** — Manifest'te tanımlıdır,
sistem otomatik verir.

### 📍 Konum Servisi (opsiyonel)

Telefon sensörleri arasında **GPS** kullanacaksan gerekir. İzinler:

- `ACCESS_FINE_LOCATION` (hassas konum — GPS)
- `ACCESS_COARSE_LOCATION` (yaklaşık konum — ağ tabanlı)

**Kullanım:** `SENSOR_START,gps,1000` komutuyla GPS verisi okunur.

> ⚠️ **Konum kapalıysa:** `SENSOR_START,gps` komutu `ERR:GPS_LOCATION_OFF`
> hatası verir. Menüden **Ayarlar → Konum** açabilir veya `GPS_ENABLE`
> komutu ile sistem ayarlarına yönlendirilebilirsin.

### 🏃 Fiziksel Aktivite (opsiyonel, Android 10+)

Telefon sensörleri arasında **adım sayacı** kullanacaksan gerekir.
`ACTIVITY_RECOGNITION` izni olmadan adım verisi alınamaz.

**Kullanım:** `SENSOR_START,step,1000` komutuyla adım verisi okunur.

### 🔐 Biyometrik (v3.6, otomatik)

`USE_BIOMETRIC` izni **runtime izin penceresinde çıkmaz** — Manifest'te
`normal` seviyede tanımlıdır, sistem otomatik verir. `FP_VERIFY` komutu
kullanıldığında aktif olur. Kullanmazsan hiçbir etkisi yoktur.

---

## 📱 İzin Akışı — İlk Açılışta Ne Göreceksin?

Uygulama ilk açıldığında **6 izin penceresi** art arda çıkar. Ardından
**1 klasör seçici** açılır. Toplam 7 adım.

> 💡 **Not:** İzin **sırası** Android sürümüne ve üreticiye göre
> değişebilir. Aşağıdaki sıra tipik Android 10-13 (Huawei / Samsung /
> Pixel) davranışıdır.

### Adım 1 — Depolama / Dosyalar
> "EasyOLED cihazınızdaki fotoğraf, medya ve dosyalara erişmesine izin verilsin mi?"

**İzin Ver** → devam.

### Adım 2 — Yakındaki Cihazlar (Bluetooth)
> "EasyOLED yakındaki cihazları bulup bağlanmasına izin verilsin mi?"

**İzin Ver** → devam. *(Android 12+; Android 6-11'de bu pencere çıkmaz.)*

### Adım 3 — Kamera
> "EasyOLED fotoğraf çekmesine ve video kaydetmesine izin verilsin mi?"

**İzin Ver** (QR kullanacaksan) veya **Reddet** (kullanmayacaksan).

### Adım 4 — Mikrofon
> "EasyOLED ses kaydetmesine izin verilsin mi?"

**İzin Ver** (VU metre kullanacaksan) veya **Reddet**.

> 💡 Kayıt yapılmaz — sadece VU barlar için dalga formu okunur.

### Adım 5 — Konum
> "EasyOLED bu cihazın konumuna erişmesine izin verilsin mi?"

**İzin Ver** (GPS kullanacaksan) veya **Reddet**.

### Adım 6 — Fiziksel Aktivite (Android 10+)
> "EasyOLED fiziksel aktivitenize erişmesine izin verilsin mi?"

**İzin Ver** (adım sayacı kullanacaksan) veya **Reddet**.

### Adım 7 — Klasör Seçici (SAF)
> *(Android'in dosya seçici ekranı açılır — aşağıda detaylı)*

---

## 🗂️ İlk Açılış — Klasör Seçimi

Uygulama ilk açıldığında senden bir **klasör seçmeni** ister
(Android 10+ için). Ancak **klasör seçicisi açılmadan önce** yapman
gereken bir şey var:

### ⚠️ ÖNEMLİ — Önce Klasörü Oluştur

**Programı açmadan önce** dosya yöneticisinden `oledresim` klasörünü
oluştur:

1. Telefonun **Dosyalar** (veya **Dosya Yöneticisi**) uygulamasını aç
2. **Dahili depolama** / **Ana dizin**'e git
3. Boş bir alana bas → **Yeni klasör** → `oledresim` yaz → **Oluştur**

> 💡 **Neden önce oluşturmalıyım?** Klasör seçicisi açıldığında
> Android seni **son kullandığın dizine** götürür. Eğer `oledresim`
> klasörü yoksa, yanlış bir yeri seçebilirsin. Önceden oluşturursan
> seçici açıldığında direkt onu seçebilirsin.

### Adım Adım Klasör Seçimi

**Adım 1 — 6 izin penceresini onayla**

Yukarıdaki izin akışını tamamla (Adım 1-6).

> ⚠️ **Reddetme!** İlk iki izni (Depolama + Bluetooth) reddedersen klasör
> seçici açılmaz veya bağlantı kurulamaz. Diğerleri (Kamera, Mikrofon,
> Konum, Fiziksel Aktivite) opsiyoneldir.

**Adım 2 — Klasör seçici açılır**

İzinler verildikten sonra Android'in **dosya seçici** ekranı açılır.

**Adım 3 — Kritik nokta: `oledresim` klasörünün İÇİNE gir**

Burada iki farklı davranış var:

| Android Sürümü | Ekranda Görünen | Ne Yapmalısın |
|---|---|---|
| **Android 6-9** | Beyaz alt bar, üzerinde **"SEÇ"** yazar | ① `oledresim` klasörünü **aç (içine gir)** ② Alt bardaki **"SEÇ"** butonuna bas |
| **Android 10+** (Huawei, Samsung, vb.) | Mavi alt bar, üzerinde **o anki klasörün adı** yazar (örn. "Dahili depolama" veya "oledresim") | ① `oledresim` klasörünü **aç (içine gir)** ② Alt bardaki **mavi butona** bas (üzerinde **"oledresim"** yazıyor olmalı) |

**Adım 4 — Doğru mu seçtim?**

Doğru seçtiysen:
- **Android 6-9:** Alt barda **"oledresim seçildi"** gibi bir mesaj görünür
- **Android 10+:** Mavi butonda **"oledresim"** yazıyor → doğru

**Adım 5 — İzin ver ve bitti**

Seçici kapanır → EasyOLED ana ekranı açılır → klasörün içi otomatik
oluşturulur:

```text
oledresim/
├── images/
├── icons/
└── fonts/
```

> ✅ Bu klasörlerin otomatik oluştuğunu görüyorsan işlem başarılı.

### ⚠️ Sık Yapılan Hata

**❌ YANLIŞ:** Klasör seçicide `oledresim`'in **üstüne tıkla**, ama
**içine girme**, sonra alt bardaki butona bas.

**Neden yanlış?** Alt bardaki buton **"o an içinde bulunduğun klasörü"**
seçer. Eğer `oledresim`'in içine girmediysen, **bir üst dizini** (Dahili
depolama) seçmiş olursun → EasyOLED tüm depolamaya erişmeye çalışır →
Android 10+ bunu **reddeder** → program çalışmaz.

**✅ DOĞRU:** `oledresim` klasörüne **çift dokun / tek dokun** → **İÇİNE
GİR** (boş görünür ama oradasın) → Sonra alt bar butonuna bas.

### Klasör Zaten Seçiliyse

Uygulama ikinci kez açıldığında klasör seçici **çıkmaz** — önceki izin
hatırlanır. Klasörü değiştirmek istersen:

1. **Ayarlar → Uygulamalar → EasyOLED → Depolama → Verileri Temizle**
2. Uygulamayı yeniden aç → klasör seçici tekrar çıkar

---

## 📂 Klasör Yapısı

Seçtiğin klasörün içinde uygulama şu alt klasörleri **otomatik**
oluşturur:

```text
oledresim/
├── images/                → Resimler, GIF'ler, arka plan resimleri
├── icons/                 → Çok durumlu ikonlar (ICON nesnesi)
├── fonts/                 → TTF/OTF fontlar + font.txt + matrix_font.txt
├── radio.txt              → FM radyo uygulaması yapılandırması
├── radyo.m3u              → İnternet radyosu istasyon listesi
├── bt_devices.txt         → Bluetooth Gateway cihaz listesi (v3.6 YENİ)
└── scene_N.json           → SAVE_SCENE ile kaydedilen sahneler (N = 0..9)
```

> 💡 **v3.5 — Müzik klasörü zorunlu değil!** Önceki sürümlerde müzikler
> belirli bir klasörde (örn. `Music/`) olmak zorundaydı. Artık **MediaStore
> API** kullanıldığı için müzikler hangi klasörde olursa olsun otomatik
> listelenir. Filtre: dosya uzantısı (mp3, m4a, aac, wav, flac, ogg, opus) +
> 10 saniyeden uzun + `IS_MUSIC != 0` işareti.

#### Neden Bu Yapı?

| Klasör / Dosya | Nerede | Neden burada? |
|---|---|---|
| **`images/`** | Alt klasör | Tüm görsel nesneler buradan okur. Tek yerde toplu olması yedekleme ve temizliği kolaylaştırır. |
| **`icons/`** | Alt klasör | Sadece ICON nesnesi için. ICON birden fazla resim tutar — karışıklık olmasın diye ayrı klasör. |
| **`fonts/`** | Alt klasör | Font dosyaları büyük olur. `font.txt` haritası + `matrix_font.txt` (v3.6) burada. |
| **`radio.txt`** | **Kök** | Tek bir uygulama tanımı tutar. Alt klasör gereksiz. |
| **`radyo.m3u`** | **Kök** | `RADIO_LOAD` komutu sadece dosya adını alır (alt klasör yolu verilmez). |
| **`bt_devices.txt`** | **Kök** | `BL_*` komutları dosya adını vermeden okur. Sabit konum: kök. |
| **`scene_N.json`** | **Kök** | `SAVE_SCENE,N` komutu sadece numara alır. Dosya adı otomatik üretilir. |

---

### 📁 images/ — Görsel Dosyalar

EasyOLED'de görsel kullanan **tüm nesneler** bu klasörden okur. Desteklenen formatlar:

| Uzantı | Kullanan Nesneler |
|---|---|
| `.png`, `.jpg`, `.jpeg`, `.webp` | IMAGE, IMAGEMAP, BG_IMAGE, TEXT (bgImageFile), CLOCK (bgImageFile), BTN (imageFile), ACTION_BTN (imageFile), SWITCH (imgOn / imgOff — v3.6) |
| `.gif` | GIF_LOAD (animasyonlu) |

**Örnek dosya adları:**
```text
images/
├── araba.png         → IMAGEMAP için dokunma haritası
├── kadran.png        → IMAGE (NEEDLE ile birlikte gauge)
├── arka_plan.jpg     → BG_IMAGE
├── logo.png          → BTN resmi
├── switch_on.png     → SWITCH imgOn (v3.6)
├── switch_off.png    → SWITCH imgOff (v3.6)
└── animasyon.gif     → GIF_LOAD
```

> 💡 Resim adları **büyük/küçük harf duyarlı değil** — `Araba.PNG` ile `araba.png` aynı kabul edilir.

---

### 📁 icons/ — Çok Durumlu İkonlar

Sadece **ICON** nesnesi bu klasörü kullanır. ICON, birden fazla resmi tek bir nesnede tutar ve `UPDATE,id,state` komutuyla aralarında geçiş yapar.

**Örnek kullanım:**
```text
ICON,10,50,50,80,fan_slow.png,fan_medium.png,fan_fast.png
```

Bu durumda `icons/` klasöründe üç dosya olmalı:
```text
icons/
├── fan_slow.png
├── fan_medium.png
└── fan_fast.png
```

**Neden ayrı klasör?** ICON birden fazla dosyaya referans verir. `images/` ile karıştırılırsa hangi dosyanın ICON'a ait olduğu belirsizleşir.

> ⚠️ **Önemli:** ICON resimleri `images/` altına konursa **bulunamaz**. Mutlaka `icons/` altında olmalıdır.

---

### 📁 fonts/ — Font Dosyaları, font.txt ve matrix_font.txt

Bu klasörde **üç tür dosya** bulunur:

1. **`font.txt`** — Font haritası (TEXT, BTN, GAUGE, RULER, DCLOCK için)
2. **`.ttf` / `.otf`** — Gerçek font dosyaları
3. **`matrix_font.txt`** — MATRIX_TEXT için özel font haritası **(v3.6 YENİ)**

**`font.txt` içeriği:**
```text
1,sans.ttf
2,serif.ttf
3,digital.ttf
4,seven_segment.ttf
```

**Numara aralıkları:**

| Numara | Anlamı |
|---|---|
| 1 | SystemSans (rezerve — değiştirme) |
| 2 | SystemSerif (rezerve) |
| 3 | SystemMono (rezerve) |
| 4 – 255 | Senin yüklediğin özel fontlar |
| 7 | Default (bazı nesnelerin varsayılanı) |

**`matrix_font.txt` (v3.6):** LED Dot-Matrix (MATRIX_TEXT) için bitmap
font. Format:
```text
.CHAR 65
.WIDTH 5
.***.
.*..*
.***.
.*..*
.*..*
```

Detaylı syntax için → [Objects → MATRIX_TEXT](Objects#matrix_text)

**Neden fonts/ altında?** Font dosyaları 100 KB – 2 MB arası olabilir. `images/` ile karıştırılırsa yedeklemesi ve taşıması zorlaşır. `matrix_font.txt` de aynı mantıkla burada.

> 💡 **Font numarasını nasıl kullanırım?** Komutlarda `fontType` parametresine bu numarayı yaz: `TEXT,1,Merhaba,50,100,32,#FFFFFF,LEFT,4` → 4 numaralı font kullanılır.

---

### 📄 radio.txt — FM Radyo Uygulaması (Kök)

Telefonda yüklü bir FM radyo uygulamasını EasyOLED'den açmak için kullanılır.

**Formatlar:**
```text
# Paket + Activity (tam belirtim)
com.asus.fmradio,com.asus.fmradio.FMRadioUIv3

# Sadece paket (activity otomatik bulunur)
com.asus.fmradio

# Ya da tek satır (paket.activity)
com.asus.fmradio.FMRadioUIv3
```

**Neden kökte?** Tek bir config dosyası — alt klasör açmak gereksiz. `RADIO_OPEN` komutu **otomatik olarak** kökten okur.

> ❌ **Dosya yoksa:** `RADIO_OPEN` komutu `ERR:NO_RADIO_APP` döner ve Toast mesajı gösterir.

> 💡 **Huawei notu:** Bazı Huawei modellerinde FM radyo **sistem uygulamasıdır**, doğrudan paket adı alınmayabilir. `RADIO_OPEN` komutu (paket, activity) parametreleriyle elle de çalıştırılabilir: `RADIO_OPEN,com.huawei.android.FMRadio,com.huawei.android.FMRadio.FMRadioActivity`

---

### 🎵 radyo.m3u — İnternet Radyosu (Kök)

İnternet radyosu istasyonlarını içerir. `RADIO_LOAD` komutuyla yüklenir.

**Standart M3U formatı:**
```text
#EXTM3U
#EXTINF:-1,Radyo 1
http://stream.example.com/radio1
#EXTINF:-1,Radyo 2
http://stream.example.com/radio2
#EXTINF:-1,Rock FM
http://stream.example.com/rock
```

**Kullanım komutu:**
```text
RADIO_LOAD,1,50,50,200,200,radyo.m3u,-1,0
```

**Neden kökte?** `RADIO_LOAD` komutu sadece **dosya adını** alır — `RADIO_LOAD,1,...,radyo.m3u,...`. Alt klasör yolu vermez. Bu yüzden dosya kökte olmalıdır.

> 💡 Dosya **UTF-8** kodlamada olmalıdır (Türkçe karakterler için).

---

### 📡 bt_devices.txt — Bluetooth Gateway (Kök, v3.6 YENİ)

`BL_*` komutları (Bluetooth Gateway) ile birden çok BLE/Classic cihazı
yönetmek için kullanılır. **v3.6 ile yeni gelmiştir.**

**Format:**
```text
# type,numara,MAC,isim,read_cmd,timeout_ms,display_id
classic,12,AA:BB:CC:DD:EE:01,SalonSicaklik,READ,1000,103
classic,14,AA:BB:CC:DD:EE:03,Lamba,STATUS,500,0
```

**Alanlar:**

| # | Alan | Örnek | Açıklama |
|---|------|-------|----------|
| 1 | `type` | `classic` / `ble` | v3.6'da sadece `classic` aktif |
| 2 | `numara` | `12` | 1-999, Arduino komutlarındaki ID |
| 3 | `MAC` | `AA:BB:CC:DD:EE:01` | Bluetooth MAC adresi |
| 4 | `isim` | `SalonSicaklik` | Açıklama (opsiyonel) |
| 5 | `read_cmd` | `READ` | Okuma komutu |
| 6 | `timeout_ms` | `1000` | Cevap bekleme (100-30000) |
| 7 | `display_id` | `103` | Ekran nesne ID (0=yok) |

**Kullanım komutları:** `BL_READ_ALL`, `BL_READ,n`, `BL_SEND,n,cmd`, `BL_TIMER,sec`, `BL_LIST`, `BL_STATUS`

**Neden kökte?** `BL_*` komutları dosya adı almaz — sabit konumdan okur.

> 💡 **Dosya yoksa** Gateway komutları `ERR:BL:NO_DEVICES` döner.

---

### 💾 scene_N.json — Sahne Yedekleri (Kök)

`SAVE_SCENE,N` komutuyla kaydedilir, `RESTORE_SCENE,N` ile geri yüklenir. N = 0..9.

**Örnek dosyalar:**
```text
oledresim/
├── scene_0.json     → SAVE_SCENE,0
├── scene_1.json     → SAVE_SCENE,1
└── scene_9.json     → SAVE_SCENE,9
```

**İçerik:** Tüm sayfaların nesneleri + arka plan renkleri + arka plan resim dosya adları.

**Neden kökte?** Komut sadece slot numarası alır. Dosya adı **otomatik** üretilir (`scene_<N>.json`).

> ⚠️ **ÖNEMLİ — İki telefon arasında `scene_x.json` KOPYALAMAYIN!**
>
> Android'in **SAF (Storage Access Framework)** sistemi, kopyalanan
> `scene_0.json` … `scene_9.json` dosyalarının **hepsini aynı sahne**
> gibi görür. Sebep: dosya izinleri ve paylaşılan URI bilgisi
> (sharedprefs) yeni telefonda **eşleşmez**. Sonuç: hangi slotu
> çağırırsan çağır, hep aynı sahne yüklenir — üstelik 0-9 arası slotların
> **hepsi aynı veriyi** gösterir.
>
> **Çözüm:** `scene_x.json` dosyalarını **kopyalamayın**. Yeni telefonda
> sahneleri **tekrar** `SAVE_SCENE` ile kaydedin.
>
> ✅ **Diğer tüm dosyalar kopyalanabilir:** `images/`, `icons/`,
> `fonts/`, `radio.txt`, `radyo.m3u`, `bt_devices.txt`, `font.txt`,
> `matrix_font.txt` — bunlar sorunsuz taşınır. Sadece `scene_x.json`
> dosyaları bu kuralın dışındadır.

> 💡 **v3.5+ Yenilik:** Menüden **Sahne Geri Yükle**'ye bastığında 0-9
> arası slotları **renkli liste** olarak görebilirsin. Dolu slotlar
> siyah, boş slotlar gri görünür. Her satırda dosya boyutu ve son
> değişiklik tarihi yazar.

---

## 🔧 USB-OTG + Harici 5V Besleme (FT232RL / CH340 / CP2102)

EasyOLED, Android 6+ telefonlarda **USB-OTG** üzerinden harici USB-UART dönüştürücülerle (FT232RL, CH340, CP2102) çalışabilir. Ancak telefonun OTG çıkışı sınırlı akım (genelde ~500 mA) sağlar; FT232RL + Arduino gibi yüklerde gerilim düşmesi veya batarya tükenmesi yaşanabilir.

Bu bölümde, **telefonun OTG +V (VBUS) hattını hiç kullanmadan**, FT232RL tarafını **harici 5V** ile besleyen pratik ve test edilmiş devre anlatılmaktadır.

> ✅ **Avantajlar:**
> - Telefon OTG akım sınırına takılmaz
> - FT232RL + Arduino kararlı beslenir
> - Telefon bataryası hızlı tükenmez
> - Piyasadaki standart OTG adaptörü **değiştirilmeden** kullanılır (sadece dişi USB-A kontaklarına erişilir)

### Devre Topolojisi

```text
Android Telefon
   │ (USB-C / Micro-USB OTG)
   ▼
[Standart OTG Adaptörü]
   ├── D+  ──────────────────────┐
   ├── D-  ──────────────────────┤
   ├── GND ──────────────────────┼───────────┐
   └── VBUS (İZOLE / boşta)      │           │
                                 ▼           │
                          [USB-A Dişi Port]  │
                            ▲               │
                            │ +5V (VBUS)    │
                            │               │
                          [Harici 5V] ──────┘
                          (GND ortak)

[USB-A Dişi Port] ──► [FT232RL / CH340] ──► [Arduino UNO]
```

### Bağlantı Tablosu

| Hat | Kaynak | Hedef | Not |
|-----|--------|-------|-----|
| **D+** | Telefon (OTG adaptör dişi USB-A) | FT232RL USB D+ | Veri |
| **D-** | Telefon (OTG adaptör dişi USB-A) | FT232RL USB D- | Veri |
| **GND** | Telefon + Harici 5V + FT232RL | Ortak GND | **Zorunlu ortak referans** |
| **VBUS (+5V)** | Harici 5V adaptör | FT232RL VBUS | Telefon OTG VBUS **bağlanmaz** |
| **OTG VBUS** | Telefon | — | **İzole / boşta** |

### Malzemeler

- 1 × Standart USB-OTG adaptörü (Type-C veya Micro-USB → USB-A dişi)
- 1 × USB-A dişi port (perfboard üzerine)
- 1 × Micro-USB breakout (harici 5V girişi için)
- 1 × Delikli pertinaks (perfboard) + jumper kablolar
- 1 × FT232RL (veya CH340/CP2102) USB-UART modül
- 1 × Arduino UNO (veya 5V logic MCU)

### Yapım Adımları

1. **OTG adaptörünü açın:** Dişi USB-A soketinin arka kontaklarına (VBUS, D-, D+, GND) erişin.
   - İç PCB'de `R1`, `C1` gibi bileşenler ve Type-C/Micro plug tarafında host algılama dirençleri bulunur.
   - **Sokette veya plug'da hiçbir değişiklik yapmanız gerekmez.**
2. **Perfboard'a monte edin:** OTG adaptörünün dişi USB-A kontaklarını, harici 5V micro-USB breakout'u ve hedef USB-A dişi portu sabitleyin.
3. **Kablolamayı yapın:**
   - OTG **D+ / D-** → Hedef USB-A dişi portun D+ / D-
   - OTG **GND** + Harici **GND** + Hedef USB-A **GND** → Ortak GND
   - Harici **+5V** → Hedef USB-A **VBUS**
   - OTG **VBUS** → **Boşta bırakın (izole)**
4. **FT232RL bağlantısı:** Hedef USB-A porta FT232RL modülünü takın (siyah USB kablo).
5. **Arduino bağlantısı:** FT232RL `TX → Arduino RX`, `RX → Arduino TX`, `GND → GND`, `5V → Arduino 5V` (UNO'yu başka bir kaynaktan beslemeyin).
6. **Test:** Telefonu OTG adaptörüne takın. Android'de "USB Cihazı Seçin" penceresi açılır; `FT232R USB UART (VID:1027 PID:24577)` gibi cihazınızı seçip izin verin.

### Test Edilen Kurulum

- **Telefon:** Huawei P30 Lite (Android 6+ OTG destekli)
- **USB-UART:** FT232RL (`VID:1027 PID:24577`)
- **MCU:** Arduino UNO
- **Harici besleme:** 5V adaptör (micro-USB breakout ile)
- **Sonuç:** EasyOLED ↔ FT232RL ↔ Arduino UNO haberleşmesi kararlı çalışıyor.

> 📷 **Fotoğraflar:** 

<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_1.jpg?raw=true" width="300" alt="Perfboard üstten görünüm">
<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_2.jpg?raw=true" width="300" alt="Tam sistem (telefon + FT232RL + UNO)">
<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_3.jpg?raw=true" width="300" alt="Telefon USB cihaz seçim ekranı">
<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_4.jpg?raw=true" width="300" alt="OTG adaptör iç PCB (üst)">
<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_5.jpg?raw=true" width="300" alt="OTG adaptör iç PCB (alt, R1/C1)">
<img src="https://github.com/Easyoled/easyoled/blob/main/Docs/images/easyoled/usb_otg_harici_6.jpg?raw=true" width="300" alt="Perfboard bağlantı detayı">

### Telefon Uyumluluğu ve OTG Davranışı (Saha Notu)

- **Huawei P30 Lite (test edilen cihaz):** OTG adaptörü takıldığı anda telefon ID/CC pininden host modunu algılar ve **OTG VBUS pininden 5V vermeye başlar**; ekranda OTG bildirimi görünür.
- Bu kurulumda telefonun **OTG VBUS hattı kullanılmadığı (izole edildiği)** için telefon VBUS üzerinde bir yük/akım çekildiğini algılayamaz. Bu nedenle kullanıcı **"Yalnızca şarj"** seçse bile telefon dışarı 5V vermeyi kesmez ve host modunda kalır.
- Eğer FT232RL doğrudan telefonun OTG VBUS'una bağlansaydı, **"Yalnızca şarj" seçildiğinde telefon FT232RL enerjisini kesiyordu**.
- **Harici 5V + izole OTG VBUS** sayesinde telefonun bu davranışından bağımsız olarak FT232RL ve Arduino **kesintisiz beslenmeye devam eder**. Telefonun boşta 5V vermesi devreye zarar vermez; yalnızca telefonun OTG boost devresi gereksiz yere aktif kaldığı için batarya tüketimi bir miktar artar.
- **Genel not:** OTG davranışı telefon modeline ve Android sürümüne göre değişebilir. Bu devre, telefonun VBUS yönetiminden bağımsız harici besleme sağlamak için tasarlanmıştır; test edilen Huawei P30 Lite + FT232RL + Arduino UNO kurulumunda kararlı çalışmaktadır.

### Dikkat Edilecekler

- ⚠️ **Ortak GND zorunludur:** Telefon GND'si ile harici 5V GND'si birleştirilmeden UART çalışmaz.
- ⚠️ **OTG VBUS'u harici +5V'a bağlamayın:** Telefon çıkışına geri besleme yapmamak için izole bırakın.
- ⚠️ **Arduino'yu çift beslemeyin:** FT232RL 5V hattı UNO'yu besliyorsa, UNO'nun barrel/USB girişini kullanmayın.
- ⚠️ **3.3V MCU'lar (ESP32 vb.):** FT232RL'yi 3.3V moda alın veya seviye dönüştürücü kullanın.
- 💡 **Kablo boyu:** D+/D- kablolarını kısa tutun; uzun kabloda 12 Mbps haberleşme bozulabilir.

---

## 🚀 İlk Çalıştırma Adımları

### 🎨 Tasarım Yap (Önce Bu!)

Panelinizi tasarlamak için **EasyOLED Design** programını kullanın:

1. [**📥 EasyOLED Design İndir (Windows)**](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design)
2. Programı aç → Bluetooth'u bağla → nesneleri yerleştir
3. **File → Save** ile `.json` olarak kaydet
4. `.json`'u telefona `oledresim/` altına kopyala

> 💡 **Arduino kartı olmadan test:** Design, telefonla **doğrudan Bluetooth** üzerinden konuşur. Arduino'ya bağlanmadan tasarımı deneyebilirsin.

📖 Detaylı kılavuz → [EasyOLED Design Wiki](https://github.com/Easyoled/easyoled/wiki/EasyOLED%E2%80%90Design)

---

Klasör seçimi tamamlandıktan sonra Arduino ile test etmeye hazırsın.

### Bağlantı Seçenekleri

**Seçenek A — Bluetooth (HC-05 / HC-06)**

**Seçenek B — USB-OTG (FT232RL / CH340 / CP2102)** ← v3.5'ten beri

> 📌 USB-OTG için **harici 5V besleme** gerekiyorsa → yukarıdaki [🔧 USB-OTG + Harici 5V Besleme](#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102) bölümüne bakın.

### Adım 1 — Arduino'suz Test

Bluetooth bağlamadan da sahne oluşturabilirsin. Arduino'dan `CREATE`
komutlarını beklemek zorunda değilsin:

1. Uygulamayı aç
2. Sağ üstteki **☰ menü**'ye bas
3. **Bluetooth** veya **USB** → cihaz seç (bağlanmasa da sahne kalır)
4. Komut göndermek istersen başka bir terminal uygulaması kullan

### Adım 2A — HC-05 Bluetooth Eşleştirme

EasyOLED **sadece sistemde kayıtlı Bluetooth cihazlarını** listeler.

1. Telefon **Ayarlar** → **Bluetooth**'a git
2. HC-05'i aç (LED yavaş yanıp sönmeli)
3. **Yeni cihaz ara** → **HC-05** seç → **PIN: 1234** (ya da 0000)
4. Eşleştirme tamamlanınca **Ayarlar**'a dön

Artık EasyOLED menüsünden **Bluetooth** dediğinde HC-05 listede görünecektir.

> 💡 **Bluetooth kapalıysa ne olur?** Menüden **Bluetooth Bağlantısı**'na
> bastığında Bluetooth kapalıysa uygulama sana **"Bluetooth'u açmak ister
> misiniz?"** diye sorar. **Aç** dediğinde sistem izni gelir, onayladığında
> cihaz listesi açılır.

### Adım 2B — USB-OTG Bağlantı (v3.5+)

1. USB-OTG kablosunu telefona tak
2. FT232RL / CH340 / CP2102 modülünü kabloya tak (Arduino'ya bağlı olmalı)
3. EasyOLED **☰ menü** → **USB Bağlantısı**
4. Sistemde **USB izni dialogu** açılır → **İzin ver**
5. Cihaz listesinden Arduino'nu seç → **USB Bağlandı** mesajı görünür

> 💡 **Menü rengi yeşile döner** → bağlantı kuruldu.

> 📌 **Harici 5V besleme gerekiyorsa** (telefon OTG akımı yetmiyorsa) → yukarıdaki [🔧 USB-OTG + Harici 5V Besleme](#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102) bölümüne bakın.

### Adım 3 — İlk Komut

Arduino'ya şu kodu yükle (basit bir test):

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);  // RX, TX

void setup() {
  Serial.begin(9600);
  bt.begin(9600);           // HC-05 UART hızı
  delay(500);

  // Ekrana "Merhaba EasyOLED" yaz
  bt.println("TEXT,1,Merhaba EasyOLED,50,100,32,#FFFFFF,LEFT");
  bt.println("PING");
}

void loop() {
  if (bt.available()) {
    String incoming = bt.readStringUntil('\n');
    Serial.println("Gelen: " + incoming);
  }
}
```

**Beklenen sonuç:** EasyOLED ekranında **Merhaba EasyOLED** yazısı
görünür ve menü rengi **yeşile** döner (bağlantı kuruldu).

### Adım 4 — Yeni Sürüm Özelliklerini Test Et (opsiyonel)

**Renk geçişli gauge (gradient):**

```cpp
bt.println("GAUGE,10,540,500,300,0,100,70,95,#00FF00,#FFFF00,#FFFFFF,50,135,270,1,0,0,90,#FF0000,1,#00FF00,#FFFF00,#FF0000");
```

**Çok satırlı TEXT (v3.6 auto-box):**

```cpp
bt.println("TEXT,20,Sicaklik: 25\\u00B0C\\nNem: 65%\\nBasinc: 1013 hPa,100,100,28,#FFFFFF,CENTER,1,1,TRANSPARENT,1.0,0,0,0,0,TRANSPARENT,2,0,8,,1.0,0,0");
```

**LED Matrix:**

```cpp
bt.println("MATRIX_TEXT,30,100,600,8,32,16,0.05,#00FF00,#000000,#333333,MERHABA");
```

**TTS sayı okuma (dil-farkında):**

Menüden **Dil → Türkçe** veya **English** seç. Bir butona tıkladığında
sayı otomatik olarak kelimeyle okunur (Türkçe: "yüz doksan iki" /
İngilizce: "one hundred ninety two").

**BEEP komutu (v3.6.1):**

```cpp
// 1 saniye, 1500 Hz, %80 ses
bt.println("BEEP,1,1500,80");
delay(1500);

// 200ms kısa tiz bip (varsayılan 1000 Hz)
bt.println("BEEP,0.2,2000");

// Aktif bip'i kes
bt.println("BEEP_STOP");
```

**PROVIDER köprüsü (v3.6.1):**

Harici bir uygulamanın ContentProvider'ından veri okumak için:

```cpp
bt.println("PROVIDER_START,1,content://com.mikrobotik.cameracolor1.colorprovider/color,1500,sequence,frame,,1,15000,0");
// Yanıt: ACK_OK:PROVIDER_START:1:500
// Ardından periyodik olarak PROVIDER_DATA:1,#FF8800 gelir
```

Detay için → [Controls → PROVIDER_START](Controls#provider_start)

---

## 🔄 Güncelleme

### Mevcut Sürümü Kontrol Et

**☰ menü** → **Hakkında** → sürüm numarası görünür.

**Launcher'da:** Uygulama simgesi altında **"EasyOLED 3.6.1"** yazar.

### Güncelleme Adımları

1. [GitHub Releases](https://github.com/Easyoled/easyoled/releases)
   sayfasından yeni APK'yı indir
2. Eski APK'nın üzerine kur
3. **Sahneler, resimler ve fontlar silinmez** (klasör aynı kalır)

> ⚠️ **Kaldırma ve Yeniden Yükleme**: Uygulamayı **kaldırırsan** klasörün
> (`oledresim/`) silinmesi gerekmez — Android senden onay ister.
> "Hayır" dersen dosyalar korunur.

### v3.6.0 → v3.6.1 Yükseltme Notları

- ✅ **Aynı keystore** → imza değişmez
- ✅ **Aynı applicationId** (`com.mikrobotik.easyoled_ver_3_5`) → yükseltme algılanır
- ✅ **Kaydedilmiş sahneler** (SAVE_SCENE slot 0-9) **korunur**
- ✅ **Tercihler** (dil, son BT cihazı, son parça index) **korunur**
- ✅ **Radyo / müzik ayarları** (radio.txt, radyo.m3u) **korunur**

**Yeni özellikler:** `BEEP` / `BEEP_STOP` komutları, `PROVIDER_START/STOP/STATUS` köprüsü, `IMAGEMAP debugHits` parametresi, IMAGEMAP `hitCount` sınırı **10 → 20**.

**Yeni dosya:** Yok — mevcut `oledresim/` yapısı aynen geçerli.

**Kritik düzeltmeler:** TEXT `inputType`, ALARM_MESSAGE arka plan restore, IMAGE `isCircular`, ImageMapObj SETSTATE.

> 💡 **v3.5.x'ten geliyorsanız:** Doğrudan v3.6.1 kurabilirsiniz; tüm v3.6 yenilikleri (LISTBOXR, NEEDLE, LIQUID, MATRIX, FP_VERIFY, BL_* Gateway) dahildir. Detay → [Changelog](Changelog).

---

## 🆘 Sorun mu Var?

Kurulum sırasında bir sorunla karşılaşırsan:

- **Sorun Giderme** sayfasına bak → [Troubleshooting](Troubleshooting)
- **SSS** sayfasına bak → [FAQ](FAQ)
- **Issue aç** → [GitHub Issues](https://github.com/Easyoled/easyoled/issues)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Quick Start](Quick-Start)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Special Characters](Special-Characters)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026 — EasyOLED v3.6.1*