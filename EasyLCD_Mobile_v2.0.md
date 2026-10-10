# EasyLCD Mobile v2.0

**EasyLCD Mobile v2.0**, çekmecedeki eski Android telefonları **HD44780 uyumlu karakter LCD ekrana** dönüştüren uygulamanın **Kotlin ile yeniden yazılmış** modern sürümüdür. v1.0'a göre çok daha kararlı, hızlı ve zengin özelliklere sahiptir.

> 🎯 **v1.0'dan farkı nedir?**
> v1.0 MIT App Inventor ile geliştirildi ve Android 2.3.6'ya kadar iniyordu. v2.0 Kotlin + Android Studio ile **sıfırdan** yazıldı, **Android 6.0+** hedefliyor. Aynı donanım (HC-05 / FT232RL) ile çalışır ve **aynı komut yapısını** kullanır; ama daha hızlı, daha stabil ve daha zengin.

> 📱 **Eski telefonunuz Android 5 veya altı mı?** → [EasyLCD Mobile v1.0](EasyLCD_Mobile) sayfasına bakın.

---

## 📋 Sistem Gereksinimleri

| Gereksinim | Değer |
|---|---|
| Android Sürümü | **6.0 (Marshmallow) ve üzeri** |
| Min SDK | 23 |
| Target SDK | 34 (Android 14) |
| Bluetooth | HC-05 / HC-06 (SPP) — opsiyonel |
| USB OTG | FT232RL / CH340 / CP2102 — opsiyonel |
| Depolama | `easylcd/` klasörü (SAF) |
| İnternet | Sadece ESP/WiFi komutları için |

**Test cihazı:** Asus (Android 6.0, düşük piksel)

---

## ✨ v2.0'da Yeni Olanlar

| Özellik | v1.0 | v2.0 |
|---|---|---|
| Kod tabanı | MIT App Inventor | **Kotlin + ViewBinding** |
| Min Android | 2.3.6 | 6.0 |
| Bağlantı | Sadece Bluetooth | **Bluetooth + USB-OTG (FT232RL)** |
| Komut yapısı | `LCDWR 1,1-Metin` | **`LCDWR 1,1-Metin`** (aynı) |
| EPROM | Zor | **JSON, 24 slot, tek komutla** |
| Türkçeleştirme | Sınırlı | **SS_=Ş, OO_=Ö, \uXXXX** |
| Emoji / Unicode | Yok | **Tek hücre, tam destek** |
| TTS (sesli okuma) | Yok | **TR/EN + satır bazlı seçim** |
| QR / Barkod | `BARRD` | `BARRD` + **ML Kit** |
| ESP/WiFi | `ESPON/ESPOF` | **`ESPGO/ESPSD` (URL passthrough)** |
| Termal/Idle uyarı | Yok | **Var (pil ısısı + boşta kalma)** |
| Büyük mod (2x20) | Yok | **Var** |
| Ayarlar kalıcılığı | Yok | **settings.json** |
| Hata log dosyası | Yok | **error.log + debug.log** |

---

## 📥 İndirme

En son sürüm: [Releases — easylcd-mobile-v2.0.0](En son sürüm: [Releases — easylcd_mobile_v2.0.0](https://github.com/Easyoled/easyoled/releases/tag/easylcd_mobile_v2.0.0))

| Dosya | Açıklama |
|---|---|
| `easylcd_mobile_v2.0.0.apk` | Android kurulum dosyası (imzalı) |

> 💡 **Kaynak kod:** [github.com/Easyoled/easyoled](https://github.com/Easyoled/easyoled) → `EasyLCD_Mobile_v2.0.0/`

---

## 🚀 Kurulum

### Adım 1 — APK'yı Yükle
1. APK dosyasını telefona indirin
2. **Bilinmeyen kaynak iznini** verin
3. APK'ya dokunun → Yükle → Aç

### Adım 2 — Klasör Seçimi (İlk Açılış)
1. Uygulama otomatik olarak **klasör seçici** açar
2. **Dahili depolama** → yeni klasör oluştur → `easylcd` seç
3. İzin ver → klasör hazır

> Bu klasörde şu dosyalar otomatik oluşur:
> `eprom.json`, `settings.json`, `error.log`, `debug.log`

### Adım 3 — Bağlantı Tipini Seç

**Bluetooth ile:**
1. Ayarlar → Bluetooth → HC-05 eşleştir (PIN: `1234` veya `0000`)
2. Uygulama → **Bluetooth ile Bağlan** → HC-05 seç

**USB-OTG ile:**
1. OTG adaptörü + FT232RL takın
2. Uygulama → **USB (OTG) ile Bağlan** → FT232RL seç
3. İzin ver → "Her zaman izin ver" işaretle

---

## 💬 Komut Seti

Tüm komutlar **5 karakter prefix** kullanır. Arduino'dan seri porta `\n` (satır sonu) ile gönderilir.

> 💡 **Komut yapısı EasyLCD Mobile v1.0 ve EasyLCD Modülü PCB ile aynıdır.** v2.0 sadece bazı komutları kaldırmış (ESPON/ESPOF), bazılarını eklemiştir (LCDBM, LCDF1-4, ESPGO/ESPSD).

### 📺 Ekran Komutları

| Komut | Format | İşlev |
|---|---|---|
| `LCDWR` | `LCDWR <satır>,<sütun>-<metin>` | Yazı yaz |
| `LCDDD` | `LCDDD` | Ekranı temizle |
| `LCDSC` | `LCDSC <konum>,<slot>` | EPROM slot → ekranda konum |
| `LCDTW` | `LCDTW` | Telefon saatini gönder |
| `LCDBL` | `LCDBL <0-9>` | Backlight seviye |
| `LCDBC` | `LCDBC` | Backlight kapat |
| `LCDBO` | `LCDBO` | Backlight aç |
| `LCDRC` | `LCDRC <satır>,<sütun>` | Karakter oku |
| `LCDCR` / `LCDCL` | — | Cursor sağ / sol |
| `LCDCU` / `LCDCB` | — | Cursor underline / block |
| `LCDCH` / `LCDHO` | — | Cursor gizle / home |
| `LCDFA` | `LCDFA <fontNo>` | Tüm satırlara font |
| `LCDF1`…`LCDF4` | `LCDF1 <fontNo>` | Satır bazlı font |
| `LCDBM` | `LCDBM <0\|1>` | 0=4x20, 1=2x20 büyük |
| `LCDSL` / `LCDSR` | `LCDSL <satır>,<adım>` | Sola / sağa kaydır |

### 🎨 EPROM Komutları (Karakter Hafızası)

| Komut | Format | İşlev |
|---|---|---|
| `LCDEW` | `LCDEW <slot>,\uXXXX` | Unicode → EPROM'a yaz |
| `LCDER` | `LCDER <slot>` | EPROM'dan oku → cursor konumuna yaz |

> 24 slot, `easylcd/eprom.json`'da saklanır. Uygulamadan da **⋮ Menü → EPROM Karakter Yönetimi** üzerinden düzenlenebilir.

### 📷 QR / Barkod

| Komut | İşlev |
|---|---|
| `BARRD` | QR okuyucuyu başlat → `QR_DATA:<metin> LCD R` |

### 🌐 ESP / WiFi (URL Passthrough)

| Komut | Format | İşlev |
|---|---|---|
| `ESPGO` | `ESPGO <url>` | HTTP **GET** — yanıt gövdesi Arduino'ya döner |
| `ESPSD` | `ESPSD <url>` | HTTP **POST** (boş gövde) |
| `ESPSD` | `ESPSD <url>\|<body>` | HTTP **POST** (özel gövde) |

> **v2.0 felsefesi:** Uygulama sadece HTTP'yi yapar. Kanal/API key **saklamaz**. Tam URL'i Arduino gönderir, gelen yanıt olduğu gibi Arduino'ya iletilir. Parse işi Arduino'nun sorumluluğunda.

> ⚠️ **v1.0'daki `ESPON` / `ESPOF` komutları kaldırıldı.** Wi-Fi durumunu artık OkHttp kendisi kontrol eder. Telefon ağı kapalıysa anlamlı hata kodu döner:
> `ESPR ERR:WIFI_KAPALI LCD R`

### 📡 Yanıt Formatları

| Format | Anlam |
|---|---|
| `LCD R` | Ready — komut işlendi |
| `LCD B` | Busy — TTS konuşuyor |
| `QR_DATA:<metin> LCD R` | QR okundu |
| `OKUNAN DEGER : X LCD R` | LCDRC cevabı |
| `ESPR:<gövde> LCD R` | HTTP başarılı |
| `ESPR ERR:<kod> LCD R` | HTTP hatası |

**Hata kodları:** `WIFI_KAPALI`, `DNS_HATASI`, `ZAMAN_ASIMI`, `BAGLANTI_YOK`, `SSL_HATASI`, `GECERSIZ_URL`, `HTTP_4xx/5xx`, `NET_HATASI`

### ⚠️ Otomatik Bilgi Mesajları (Arduino'ya gider)

| Mesaj | Tetikleyici |
|---|---|
| `ESPR INFO:HOT:<N>C LCD R` | Pil sıcaklığı eşiği aştı (varsayılan 42°C) |
| `ESPR INFO:IDLE:<N>MIN LCD R` | ESP komutu gelmeden N dk geçti |

---

## 🔧 Türkçeleştirme Sistemi

v2.0 üç yöntem sunar:

1. **Kısa prefix:** `SS_` → Ş, `OO_` → Ö, `CC_` → Ç, `GG_` → Ğ, `UU_` → Ü, `II_` → İ (küçükleri de var)
2. **Unicode escape:** `\uXXXX` (örn. `\u03A9` = Ω)
3. **charmap.txt:** Kullanıcı kendi prefix haritasını tanımlayabilir

**Örnek:**
```
LCDWR 1,1-Sicaklik: 25\u00B0C
```
→ `Sicaklik: 25°C`

---

## 🌡️ Termal / Idle Uyarı Sistemi

Pil ısındığında veya uzun süre ESP kullanılmadığında Arduino'ya **bilgi mesajı** gider. Arduino bu mesajı ekranda Türkçe uyarıya çevirir.

**Varsayılan eşikler:**
- Sıcaklık: **42°C**
- Idle: **5 dakika**

**Arduino tarafında örnek yakalayıcı:**

```cpp
void handleEspInfo(String msg) {
  if (msg.indexOf("HOT:") >= 0) {
    int s = msg.indexOf("HOT:") + 4;
    int e = msg.indexOf("C", s);
    String temp = msg.substring(s, e);
    lcdWrite(1, 1, "Telefon isindi");
    lcdWrite(2, 1, "(" + temp + "C) WiFi kapat");

  } else if (msg.indexOf("IDLE:") >= 0) {
    int s = msg.indexOf("IDLE:") + 5;
    int e = msg.indexOf("MIN", s);
    String m = msg.substring(s, e);
    lcdWrite(1, 1, "WiFi " + m + " dk bosta");
    lcdWrite(2, 1, "Kapatmak icin pili cikar");
  }
}
```

**Ayarlar:** `easylcd/settings.json` dosyasında `thermal` bloğu:

```json
"thermal": {
  "enabled": true,
  "hotThresholdC": 42,
  "idleMinutes": 5,
  "hotRepeatMinutes": 5,
  "idleRepeatMinutes": 5
}
```

> Ağ kapalıyken **hiçbir uyarı gönderilmez** (zaten Wi-Fi kapalı, uyarı anlamsız).

---

## 🔌 USB-OTG ve Şarj Sorunu

USB-OTG adaptörü takıldığında telefon **host** moduna geçer ve normal şarj **devre dışı** kalır. Bu, USB standardının doğal bir kısıtıdır.

### Çözüm 1: PD (Power Delivery) Destekli OTG Adaptörü

**USB-C** çıkışlı telefonlar için piyasada **PD destekli OTG adaptörleri** bulunur. Bu adaptörler hem veri iletişimini hem de hızlı şarjı aynı anda destekler.

**Micro-USB** çıkışlı eski telefonlar için ne yazık ki **hazır PD'li OTG adaptörü yok**. Bunun yerine:

### Çözüm 2: FT232RL'yi Harici Besleme (PCB Yöntemi)

FT232RL'nin VCC'sini telefondan değil, **harici bir 5V adaptörden** besleyin. Böylece:

- FT232RL'nin çektiği ~20 mA telefondan çekilmez
- Telefon pili **%10-15 daha uzun** dayanır
- USB-OTG'yi çıkarıp normal şarj kablosunu takarak şarj edilirsiniz

**Basit şema:**

```
Micro USB Erkek (telefona)
Pin 1 VBUS  ──► BOŞTA (bağlama!)
Pin 2 D-    ──► FT232RL TX
Pin 3 D+    ──► FT232RL RX
Pin 4 ID    ──► GND
Pin 5 GND   ──► Ortak GND
                 ▲
Harici 5V ──► FT232RL VCC
Harici GND ──► Ortak GND
```

**Kritik:** FT232RL modülünde `VCCIO` jumper'ı **Arduino 5V ise 5V**, **ESP32 3.3V ise 3.3V** olmalı. Telefon USB hattı her zaman 3.3V'dur (FT232RL iç transceiver), VCCIO jumper bunu etkilemez.

### Çözüm 3: Batarya Sökme (Son Çare)

Eski telefonlarda batarya sökülebiliyorsa, BMS kartı üzerinden harici 3.7V besleme yapılabilir. **Ciddi risk**: yanlış voltaj telefonu bozar, batarya BMS'i ile konuşmayan telefonlar açılmaz. **Önerilmez.**

### Kullanım Tavsiyesi

- **Kullanırken:** OTG + FT232RL bağlı, telefon pille çalışır
- **Bitince:** OTG'yi çıkar, normal şarj kablosunu tak
- **İhtiyaç anında:** Şarjdan çıkar, PCB'yi tak, kullanmaya devam et

---

## 📝 Arduino Örneği (Basit)

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);   // HC-05 veya FT232RL

void setup() {
  Serial.begin(9600);     // (USB teşhis için)
  bt.begin(9600);
  delay(500);

  bt.println("LCDDD");                              // Ekranı temizle
  bt.println("LCDWR 1,1-EasyLCD Mobile v2.0");
  bt.println("LCDWR 2,1-Sicaklik: 25.5 C");
  bt.println("LCDWR 3,1-Nem: 60%");
  bt.println("LCDWR 4,1-Durum: OK");
  bt.println("LCDBL 7");                            // Arka ışık
}

void loop() {
  if (bt.available()) {
    String incoming = bt.readStringUntil('\n');
    incoming.trim();

    if (incoming.indexOf("ESPR INFO:HOT:") >= 0) {
      // Termal uyarı — ekrana bas
    } else if (incoming.indexOf("LCD R") >= 0) {
      // Önceki komut tamamlandı — yeni komut gönderebilirsin
    }
  }
}
```

---

## 📡 ESP / WiFi Örnekleri (ThingSpeak)

### Yazma (Kanal: esp8266, Kanal No: 507490)

```cpp
String url = "https://api.thingspeak.com/update?api_key=YOUR_WRITE_KEY&field1=";
url += String(sicaklik, 2);
bt.println("ESPGO " + url);
// Gelen: ESPR:12345 LCD R   (entry_id)
```

### Son Değeri Okuma (Kanal: INPUTS_1, Kanal No: 2053406)

```cpp
String url = "https://api.thingspeak.com/channels/2053406/fields/1.json?api_key=YOUR_READ_KEY&results=1";
bt.println("ESPGO " + url);
// Gelen: ESPR:{"channel":{...},"feeds":[{"field1":"11"}]} LCD R
// ArduinoJson ile parse et → feeds[0].field1
```

> ⚠️ **`results=1` veya `results=2` kullanın.** Tüm geçmişi istemeyin, yanıt çok uzun olur (uygulama 1024 karakterle sınırlar).

---

## 🆘 Sorun Giderme

| Sorun | Çözüm |
|---|---|
| HC-05 görünmüyor | Ayarlar → Bluetooth → Eşleştir (PIN `1234`) |
| Komut çalışmıyor | `\n` (satır sonu) gönderildi mi? |
| Yazı çıkmıyor | `LCDWR 1,1-` formatı doğru mu? |
| ESPR ERR:WIFI_KAPALI | Telefondan WiFi aç |
| ESPR ERR:DNS_HATASI | İnternet yok — bağlantıyı kontrol et |
| USB FT232RL görünmüyor | OTG adaptörü takılı mı? Orijinal FTDI çip mi? |
| USB izni her seferinde çıkıyor | Klon FT232RL olabilir; "always allow" işaretle |
| Renkli Toast görünmüyor | Normal gri Toast'a düşmüş olabilir — yine de çalışır |

**Log dosyaları:** `easylcd/error.log` (sadece hatalar) ve `easylcd/debug.log` (tüm olaylar). Kullanıcı dosya yöneticisinden silebilir.

---

## 🔗 İlgili Sayfalar

- [EasyLCD Mobile v1.0](EasyLCD-Mobile) — Android 2.3.6 – 5.1 için
- [Home](Home)
- [Mikrobotik Blog — EasyLCD Mobile](https://www.mikrobotik.com/wp2/category/easylcd_mobile/)

---

*Son güncelleme: 2026-10-11*