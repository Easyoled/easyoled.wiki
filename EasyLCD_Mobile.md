# EasyLCD Mobile

**EasyLCD Mobile**, çekmecede duran eski Android telefonlarınızı **HD44780 uyumlu karakter LCD ekran** olarak kullanmanızı sağlayan bir mobil uygulamadır. Donanım gerekmez — telefon ekranı karakter LCD gibi çalışır.

> 🎯 **Neden EasyLCD Mobile?**
> Elektronik kartlar, modüller ve LCD'ler pahalı hale geldi. Çoğumuzun çekmecesinde eski ama çalışan Android telefonlar var. EasyLCD Mobile, bu telefonları **sıfır maliyetle** birer karakter LCD'ye dönüştürerek hem bütçenize hem de doğaya katkı sağlar.

---

## 📋 Sistem Gereksinimleri

| Gereksinim | Değer |
|---|---|
| Android Sürümü | **2.3.6 ve üzeri** (Android 4.4+ önerilir) |
| Bluetooth | HC-05 / HC-06 (SPP) |
| USB OTG | FT232RL ile alternatif bağlantı (opsiyonel) |
| Depolama | Çok az (uygulama veritabanını kullanır) |
| İnternet | Gerekmez |

**Test Edilen En Düşük Cihaz:** Samsung Galaxy Young (Android 4.4)

---

## ✨ Özellikler

- **Kütüphanesiz Çalışma:** EasyLCD modülü gibi, Arduino tarafında **hiçbir kütüphane gerektirmez**. Seri porttan gönderilen basit ASCII komutları ile çalışır.
- **Geniş Uyumluluk:** Android 3.6'dan itibaren hemen hemen tüm eski telefonlarda çalışır.
- **Karakter Hafızası:** Uygulama, kendi veritabanında **24 adede kadar yeni karakter** saklayabilir. Arduino tarafında karakter tanımlamaya gerek kalmaz.
- **QR/Barkod Okuyucu:** (v3+) `BARRD` komutu ile telefonun kamerasını QR/Barkod okuyucu olarak kullanabilirsiniz.
- **Wi-Fi Desteği:** (v3+) Telefonun Wi-Fi yeteneklerinden faydalanabilirsiniz.
- **Kolay Komutlar:** EasyLCD modülü ile aynı, akılda kalıcı komut setini kullanır.

---

## 📥 İndirme

En son sürümü [Releases](https://github.com/Easyoled/easyoled/releases/tag/easylcd_mobile_v1.0.0) sayfasından indirin:

| Dosya | Açıklama |
|---|---|
| `EasyLCD-Mobile-v1.0.0.apk` | Android kurulum dosyası |
| `EasyLCD-Mobile-v1.0.0.aia` | Kaynak kod (MIT App Inventor) |

> 💡 **Kaynak kodu (.aia) kullanmak isteyenler:**
> [appinventor.mit.edu](https://appinventor.mit.edu/) üzerinden `.aia` dosyasını açıp kendi değişikliklerinizi yapabilirsiniz.

---

## 🚀 Kurulum

### Adım 1 — APK'yı Yükle

1. `EasyLCD-Mobile-v1.0.0.apk` dosyasını telefona indirin
2. **Bilinmeyen kaynak iznini** verin (Ayarlar → Güvenlik)
3. APK'ya dokunun → **Yükle** → **Aç**

### Adım 2 — HC-05 Eşleştir

1. Telefon **Ayarlar** → **Bluetooth** açın
2. **Yeni cihaz ara** → **HC-05** seçin
3. PIN: **`1234`** veya **`0000`**

### Adım 3 — Bağlan

1. EasyLCD Mobile uygulamasını açın
2. **Bağlan** butonuna dokunun → HC-05 seçin
3. Bağlantı sağlandığında durum göstergesi yeşile döner

---

## 💬 Komut Kullanımı

EasyLCD Mobile, EasyLCD modülü ile **aynı komut setini** kullanır. Arduino'dan seri port üzerinden komut gönderilir.

### Temel Komutlar

| Komut | Açıklama |
|---|---|
| `LCDWR 1,1,Metin` | 1. satıra yaz |
| `LCDWR 2,1,Metin` | 2. satıra yaz |
| `LCDWR 3,1,Metin` | 3. satıra yaz |
| `LCDWR 4,1,Metin` | 4. satıra yaz |
| `LCDDD` | Ekranı temizle |
| `LCDBL 1` | Arka ışığı aç |
| `LCDBL 0` | Arka ışığı kapat |
| `BARRD` | QR/Barkod oku (v3+) |

> 📖 **Tam komut seti** için [EasyLCD modülü blog yazısına](https://www.mikrobotik.com/wp2/2018/06/27/easylcd-hd44780-uyumlu-karakter-lcd-seri-modul/) bakın.

### Arduino Örneği

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);   // RX, TX

void setup() {
  bt.begin(9600);
  delay(500);
  
  bt.println("LCDDD");                          // Ekranı temizle
  bt.println("LCDWR 1,1,Merhaba Dunya");            // 1. satıra yaz
  bt.println("LCDWR 2,1,Sicaklik: 25.5 C");         // 2. satıra yaz
  bt.println("LCDWR 3,1,Nem: 60%");                 // 3. satıra yaz
  bt.println("LCDWR 4,1,Durum: OK");                // 4. satıra yaz
  bt.println("LCDBL 1");                         // Arka ışığı aç
}

void loop() {
  // Gelen mesajları dinle (opsiyonel)
  if (bt.available()) {
    String incoming = bt.readStringUntil('\n');
    // ...
  }
}
```

---

## ⚠️ Sürüm Stratejisi

EasyLCD Mobile **iki farklı sürüm** olarak sunulmaktadır:

### v1.0 — Eski Android (2.3.6 – 4.4)

- **MIT App Inventor** ile geliştirildi
- **Android 2.3.6** dahil çok eski telefonlarda çalışır
- 4.4 KitKat ve 5.0 Lollipop'ta da sorunsuz çalışır
- ⚠️ Android 10+ üzerinde depolama kısıtlamaları yaşanabilir
- ✅ **Şu an indirilebilir**

### v2.0 — Modern Android (6.0+) — HAZIR.

- **Android Studio (Kotlin)** ile yeniden yazılacak
- **Minimum SDK: 23** (Android 6.0 Marshmallow)
- SAF (Storage Access Framework) ile tam depolama erişimi
- Modern Bluetooth izinleri (Android 12+ desteği)
- Yeni Material Design arayüz
- ⏳ YAYINLANDI.

> 📌 **Not:** v2.0 **Android 6.0 ve üzeri** cihazları hedefler.
> Android 5.0 (Lollipop) üzerinde çalışıp çalışmadığı **test edilmemiştir** —
> teorik olarak çalışabilir ama garanti verilmez.

### Hangisini İndirmeliyim?

| Telefonun Android Sürümü | Önerilen Sürüm |
|---|---|
| **2.3.6 – 4.4** (çok eski) | **v1.0** (tek seçenek) |
| **5.0 – 5.1** (Lollipop) | **v1.0** (v2.0 için test edilmedi) |
| **6.0 – 9.0** (Marshmallow – Pie) | **v1.0** (v2.0 yayınlanınca v2.0) |
| **10.0 ve üzeri** | **v1.0** (v2.0 yayınlanınca v2.0) |

**Nasıl öğrenirim?** → Telefon **Ayarlar → Telefon Hakkında → Android Sürümü**

---

## 🔗 İlgili Projeler

## 📹 Videolar ve Blog Yazıları

EasyLCD Mobile ile ilgili tüm videolar ve detaylı blog yazıları:

👉 **[Mikrobotik — EasyLCD Mobile Kategorisi](https://www.mikrobotik.com/wp2/category/easylcd_mobile/)**

> 💡 **İpucu:** Bağlantıyı yeni sekmede açmak için **Ctrl + Click** (Windows/Linux) veya **Cmd + Click** (Mac) kullanabilirsiniz.

Bu sayfada şu konulara ulaşabilirsiniz:

- 📱 Eski Android telefonları hayata döndürme rehberleri
- 🔌 Bluetooth ve ESP8266 bağlantı örnekleri
- 📷 QR kod okuyucu yapımı
- 🏠 Basit ev otomasyonu projeleri
- 📟 4x20 karakter LCD simülasyonu videoları
- ☁️ ThingSpeak / bulut entegrasyonu

> 💡 **Not:** Her blog yazısının altında ilgili **YouTube video** bağlantısı bulunmaktadır.

| Proje | Açıklama |
|---|---|
| [**EasyLCD Modülü**](https://www.mikrobotik.com/wp2/2021/10/31/easylcd-modulu-acik-kaynak-olarak-paylasiliyor/) | HD44780 uyumlu seri LCD sürücü modülü (donanım) |
| [**EasyLCD HD44780 Blog**](https://www.mikrobotik.com/wp2/2018/06/27/easylcd-hd44780-uyumlu-karakter-lcd-seri-modul/) | Orijinal modül tanıtımı |
| [**EasyLCD Mobile v3 Blog**](https://www.mikrobotik.com/wp2/2022/07/29/easylcd_mobile_v3/) | v3 sürüm özellikleri v1.0 olarak yayınlandı |
| [**EasyOLED**](Home) | Arduino ve ESP için dokunmatik HMI paneli |

---

## 🆘 Sorun mu Var?

1. **Wiki'de ara** → [Troubleshooting](Troubleshooting)
2. **Issues'da ara** → [GitHub Issues](https://github.com/Easyoled/easyoled/issues)
3. **Yeni issue aç** → [Issues/new](https://github.com/Easyoled/easyoled/issues/new)
4. **Yine de çözülmediyse** → 📧 easyoledproject@gmail.com

**Sık karşılaşılan sorunlar:**

| Sorun | Çözüm |
|---|---|
| APK kurulmuyor | Bilinmeyen kaynak izni açık mı? |
| HC-05 eşleşmiyor | PIN `1234` veya `0000` dene |
| Bağlanıyor ama veri gelmiyor | Arduino'da `bt.begin(9600)` var mı? |
| Komutlar çalışmıyor | Satır sonu `\n` var mı? (`bt.println()`) |

---

## 📌 İlgili Sayfalar

- [EasyLCD_Mobile_v2.0](EasyLCD_Mobile_v2.0)
- [Home](Home)
- [Installation](Installation)
- [Python Setup](Python-Setup)

---

*Son güncelleme: 2026-10-04*