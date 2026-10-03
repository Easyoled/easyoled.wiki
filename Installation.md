# Kurulum

EasyOLED, Android 6.0 (API 23) ve üzeri tüm cihazlarda çalışır. Bu sayfa
kurulumun her adımını, izin açıklamalarını ve ilk çalıştırma akışını
kapsar.

---

## 📋 Sistem Gereksinimleri

| Gereksinim | Değer |
|---|---|
| Android sürümü | 6.0 (Marshmallow) ve üzeri |
| Depolama | ~50 MB (uygulama + sahneler) |
| Bluetooth | SPP (Serial Port Profile) destekli |
| İnternet | Hava durumu, LINKS, internet radyosu için |
| Kamera | QR kod okuma için (opsiyonel) |
| Mikrofon | Internal VU metre için (opsiyonel) |

**Önerilen:** Android 10+ cihazlar (SAF klasör erişimi için modern akış).

---

## 📥 APK İndirme ve Kurulum

### 1. APK'yı indir

En son sürümü [GitHub Releases](https://github.com/Easyoled/easyoled/releases)
sayfasından indir. Sayfada en üstte yer alan sürüm her zaman günceldir.

- **`app-release.apk`** → telefona doğrudan kurulur
- Dosya boyutu: ~15 MB

### 2. Bilinmeyen kaynak iznini aç

Android 8+ için:

1. **Ayarlar** → **Uygulamalar** → **Özel uygulama erişimi** → **Bilinmeyen uygulamaları yükle**
2. Tarayıcını (Chrome, Firefox vb.) seç
3. **İzin ver**'i seç

Android 6-7 için:

1. **Ayarlar** → **Güvenlik** → **Bilinmeyen kaynaklar** → **Aç**

### 3. APK'yı yükle

1. **Dosyalar** uygulamasından indirdiğin APK'ya git
2. Dokun → **Yükle** → **Aç**

> ⚠️ **Play Store uyarısı**: EasyOLED yayınlanmış bir Play Store uygulaması
> değildir. Kurulum sırasında "bilinmeyen kaynak" uyarısı normaldir.

---

## 🔐 İzin Açıklamaları

EasyOLED ilk açılışta çeşitli izinler ister. Her bir iznin **ne için**
kullanıldığı aşağıda açıklanmıştır.

### 📁 Depolama Erişimi

| Android | Yöntem | Ne için |
|---|---|---|
| 6.0 – 9.0 | Doğrudan `READ/WRITE_EXTERNAL_STORAGE` | `oledresim/` klasörünü oku/yaz |
| 10.0+ | **SAF** (Storage Access Framework) | Sen seçersin, uygulama senin izninle erişir |

**SAF nedir?** Android 10'dan itibaren uygulamalar doğrudan dış depolamaya
erişemez. EasyOLED ilk açılışta senden bir **klasör seçmeni** ister.
Bu klasör uygulamanın tüm dosyalarını (resim, font, sahne) tutacağı yerdir.

### 📶 Bluetooth

| Android | İzin |
|---|---|
| 6.0 – 11.0 | `BLUETOOTH`, `BLUETOOTH_ADMIN` (otomatik) |
| 12.0+ | `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (sen onaylarsın) |

Bluetooth izni Arduino ile HC-05 / HC-06 üzerinden veri alışverişi için
zorunludur. **Konum izni istemez** (Android 12+).

### 📷 Kamera (opsiyonel)

Sadece **QR kod okuma** özelliğini kullanacaksan gerekir. Kullanmazsan
izin vermesen de uygulama sorunsuz çalışır.

### 🎤 Mikrofon (opsiyonel)

Sadece **Internal VU metre** (müzik çalarken barların hareket etmesi)
için gerekir. Android güvenlik kuralı gereği ses çıkışını yakalamak için
`RECORD_AUDIO` izni şarttır. Kayıt yapılmaz — sadece dalga formu okunur.

---

## 🗂️ İlk Açılış — Klasör Seçimi

Uygulama ilk açıldığında (Android 10+) senden bir **klasör seçmeni** ister:

1. Ekranda Android'in dosya seçicisi açılır
2. Telefonun ana dizinine git (**Dahili depolama**)
3. Mevcut değilse **Yeni klasör** → `oledresim` oluştur
4. `oledresim` klasörünü **seç** → **Bu klasörü kullan** → **İzin ver**

> 💡 **Neden `oledresim`?** Uygulamanın tüm dosyaları bu klasörde tutulur.
> Kolay yedekleme, kolay paylaşım.

### Klasör Yapısı (Otomatik Oluşturulur)
### Klasör Yapısı (Otomatik Oluşturulur)

Uygulama seçtiğin klasörün içinde şu alt klasörleri otomatik oluşturur:

```
oledresim/
├── images/         → Resimler, GIF'ler, arka plan resimleri
├── icons/          → Çok durumlu ikonlar (ICON nesnesi)
├── fonts/          → TTF/OTF fontlar + font.txt
├── radio.txt       → FM radyo uygulaması yapılandırması
├── radyo.m3u       → İnternet radyosu istasyon listesi
└── scene_N.json    → SAVE_SCENE ile kaydedilen sahneler (N = 1..10)
```

#### Neden Bu Yapı?

| Klasör / Dosya | Nerede | Neden burada? |
|---|---|---|
| **`images/`** | Alt klasör | Tüm görsel nesneler buradan okur. Tek yerde toplu olması yedekleme ve temizliği kolaylaştırır. |
| **`icons/`** | Alt klasör | Sadece ICON nesnesi için. ICON birden fazla resim tutar — karışıklık olmasın diye ayrı klasör. |
| **`fonts/`** | Alt klasör | Font dosyaları büyük olur. `font.txt` haritası da burayla birlikte tutulur. |
| **`radio.txt`** | **Kök** | Tek bir uygulama tanımı tutar. Alt klasör gereksiz. |
| **`radyo.m3u`** | **Kök** | `RADIO_LOAD` komutu sadece dosya adını alır (alt klasör yolu verilmez). |
| **`scene_N.json`** | **Kök** | `SAVE_SCENE,N` komutu sadece numara alır. Dosya adı otomatik üretilir. |

---

### 📁 images/ — Görsel Dosyalar

EasyOLED'de görsel kullanan **tüm nesneler** bu klasörden okur. Desteklenen formatlar:

| Uzantı | Kullanan Nesneler |
|---|---|
| `.png`, `.jpg`, `.jpeg`, `.webp` | IMAGE, IMAGEMAP, BG_IMAGE, TEXT (bgImageFile), CLOCK (bgImageFile), BTN (imageFile), ACTION_BTN (imageFile) |
| `.gif` | GIF_LOAD (animasyonlu) |

**Örnek dosya adları:**
```
images/
├── araba.png         → IMAGEMAP için dokunma haritası
├── kadran.png        → IMAGE (NEEDLE ile birlikte gauge)
├── arka_plan.jpg     → BG_IMAGE
├── logo.png          → BTN resmi
└── animasyon.gif     → GIF_LOAD
```

> 💡 Resim adları **büyük/küçük harf duyarlı değil** — `Araba.PNG` ile `araba.png` aynı kabul edilir.

---

### 📁 icons/ — Çok Durumlu İkonlar

Sadece **ICON** nesnesi bu klasörü kullanır. ICON, birden fazla resmi tek bir nesnede tutar ve `UPDATE,id,state` komutuyla aralarında geçiş yapar.

**Örnek kullanım:**
```
ICON,10,50,50,80,fan_slow.png,fan_medium.png,fan_fast.png
```

Bu durumda `icons/` klasöründe üç dosya olmalı:
```
icons/
├── fan_slow.png
├── fan_medium.png
└── fan_fast.png
```

**Neden ayrı klasör?** ICON birden fazla dosyaya referans verir. `images/` ile karıştırılırsa hangi dosyanın ICON'a ait olduğu belirsizleşir.

> ⚠️ **Önemli:** ICON resimleri `images/` altına konursa **bulunamaz**. Mutlaka `icons/` altında olmalıdır.

---

### 📁 fonts/ — Font Dosyaları ve font.txt

Bu klasörde **iki tür dosya** bulunur:

1. **`font.txt`** — Font haritası
2. **`.ttf` / `.otf`** — Gerçek font dosyaları

**`font.txt` içeriği:**
```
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

**Neden fonts/ altında?** Font dosyaları 100 KB – 2 MB arası olabilir. `images/` ile karıştırılırsa yedeklemesi ve taşıması zorlaşır.

> 💡 **Font numarasını nasıl kullanırım?** Komutlarda `fontType` parametresine bu numarayı yaz: `TEXT,1,Merhaba,50,100,32,#FFFFFF,LEFT,4` → 4 numaralı font kullanılır.

---

### 📄 radio.txt — FM Radyo Uygulaması (Kök)

Telefonda yüklü bir FM radyo uygulamasını EasyOLED'den açmak için kullanılır.

**Formatlar:**
```
# Paket + Activity (tam belirtim)
com.asus.fmradio,com.asus.fmradio.FMRadioUIv3

# Sadece paket (activity otomatik bulunur)
com.asus.fmradio

# Ya da tek satır (paket.activity)
com.asus.fmradio.FMRadioUIv3
```

**Neden kökte?** Tek bir config dosyası — alt klasör açmak gereksiz. `RADIO_OPEN` komutu **otomatik olarak** kökten okur.

> ❌ **Dosya yoksa:** `RADIO_OPEN` komutu `ERR:NO_RADIO_APP` döner ve Toast mesajı gösterir.

---

### 🎵 radyo.m3u — İnternet Radyosu (Kök)

İnternet radyosu istasyonlarını içerir. `RADIO_LOAD` komutuyla yüklenir.

**Standart M3U formatı:**
```
#EXTM3U
#EXTINF:-1,Radyo 1
http://stream.example.com/radio1
#EXTINF:-1,Radyo 2
http://stream.example.com/radio2
#EXTINF:-1,Rock FM
http://stream.example.com/rock
```

**Kullanım komutu:**
```
RADIO_LOAD,1,50,50,200,200,radyo.m3u,-1,0
```

**Neden kökte?** `RADIO_LOAD` komutu sadece **dosya adını** alır — `RADIO_LOAD,1,...,radyo.m3u,...`. Alt klasör yolu vermez. Bu yüzden dosya kökte olmalıdır.

> 💡 Dosya **UTF-8** kodlamada olmalıdır (Türkçe karakterler için).

---

### 💾 scene_N.json — Sahne Yedekleri (Kök)

`SAVE_SCENE,N` komutuyla kaydedilir, `RESTORE_SCENE,N` ile geri yüklenir. N = 1..10.

**Örnek dosyalar:**
```
oledresim/
├── scene_1.json     → SAVE_SCENE,1
├── scene_2.json     → SAVE_SCENE,2
└── scene_10.json    → SAVE_SCENE,10
```

**İçerik:** Tüm sayfaların nesneleri + arka plan renkleri + arka plan resim dosya adları.

**Neden kökte?** Komut sadece slot numarası alır. Dosya adı **otomatik** üretilir (`scene_<N>.json`).

> ⚠️ **Silme uyarısı:** `scene_N.json` dosyalarını **dosya yöneticisinden elle silmek**, kaydedilmiş sahneleri kaybettirir. Uygulama üzerinden yönetmek (üzerine yazmak) daha güvenlidir.