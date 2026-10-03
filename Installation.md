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

Uygulama seçtiğin klasörün içinde şu alt klasörleri otomatik oluşturur:

### `font.txt` Format

```
1,sans.ttf
2,serif.ttf
3,digital.ttf
```

Her satır: `<font_no>,<dosya_adı>`. Font numarası 4-255 arasında serbesttir.
Fontlar `fonts/` alt klasörüne konur.

### `radio.txt` Format

```
com.asus.fmradio,com.asus.fmradio.FMRadioUIv3
```

Ya da tek satır:

```
com.asus.fmradio.FMRadioUIv3
```

Dosya yoksa `RADIO_OPEN` komutu çalışmaz.
