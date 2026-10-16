# Örnek Projeler

Bu sayfa **5 tam çalışan proje** içerir. Ancak önce projenin **temel felsefesini** anlamak kritik:

---

## 🎯 EasyOLED'in İş Bölümü

Diğer HMI çözümlerinden (OLED, TFT, Nextion vb.) **temel farkımız**:

| Klasik Yaklaşım (OLED/TFT/Nextion) | EasyOLED Yaklaşımı |
|---|---|
| Arduino hem **tasarlar** hem **veri** gönderir | Arduino **sadece veri** gönderir |
| Ekran kütüphanesi gerekir (Adafruit_SSD1306, TFT_eSPI vb.) | **Kütüphane gerekmez** |
| Her nesne için ayrı kod | Nesneler Design'da tanımlı |
| Renk/pozisyon değişikliği için yeniden derleme | `SETSTATE` ile canlı değişiklik |
| RAM/Flash sınırı (UNO'da zor) | Arduino'da sadece veri |

### 📌 Neden Kütüphane Gerekmez?

**Geleneksel ekranlarda:**
```
Arduino → Kütüphane (Adafruit_SSD1306) → I2C/SPI → Fiziksel Ekran
         ↑ Burada sürücü, framebuffer, font yönetimi Arduino'da
```

**EasyOLED'de:**
```
Tasarım:  EasyOLED Design (PC) → .json → Telefon
Veri:     Arduino → Serial (BT/USB) → EasyOLED → Ekran
                    ↑ Sadece UPDATE/SETSTATE
```

Yani **tüm ekran işi telefondadır** — Arduino sadece değişen değeri yollar.
UNO'nun 2 KB RAM'i bile yeterli çünkü hiçbir görsel veri tutulmaz.

### 🎨 Tasarım Nerede Yapılır?

Tüm görsel tasarım **EasyOLED Design** programında yapılır:

1. PC'de EasyOLED Design aç
2. Nesneleri sürükle-bırak ile yerleştir (TEXT, GAUGE, BTN, SLIDER...)
3. Her nesneye **benzersiz bir ID** ver (örn. termometre → id=10)
4. `.json` olarak kaydet
5. Telefona aktar → `RESTORE_SCENE` veya `SAVE_SCENE`

**Arduino artık bu tasarımı bilmez.** Sadece **ID'lerle** konuşur:

```
Arduino → "UPDATE,10,22.5"     → Termometre 22.5°C göster
Arduino → "UPDATE,20,45"       → İbre 45° döndür
Arduino → "SETSTATE,5,color,#FF0000"  → Butonu kırmızı yap
```

### ⚡ Arduino'nun Rolü Nedir?

Arduino'nun **yapacağı 4 şey**:

| # | Görev | Komutlar |
|---|-------|----------|
| 1 | **Veri gönder** | `UPDATE`, `U`, `WAVE_DATA` |
| 2 | **Kalıcı değişiklik** | `SETSTATE` (renk, pozisyon, boyut) |
| 3 | **Kontrol komutu** | `MP_PLAY`, `VU_START`, `SENSOR_START`, `BG_COLOR` |
| 4 | **Olay yakala** | `BTN_CLICK`, `SLIDER_CHANGE`, `RADIO_CHANGE` (dinle) |

**Arduino YAPMAZ:**
- ❌ Nesne oluşturma (`TEXT,1,...`, `GAUGE,5,...`, `BTN,10,...`)
- ❌ Sürükle-bırak tasarım
- ❌ Font yönetimi
- ❌ Resim/GIF yükleme

---

## 🔄 İki Çalışma Modu

EasyOLED'de **iki farklı tasarım yaklaşımı** vardır:

### Mod 1 — PC Tasarım (Önerilen, Kalıcı)

```
┌──────────────────────────────────────────────────┐
│  1. PC'de EasyOLED Design                        │
│     → Tüm nesneleri yerleştir                    │
│     → JSON olarak kaydet                         │
│                                                  │
│  2. Telefona aktar (USB / cloud / dosya)         │
│     → RESTORE_SCENE,0 ile yükle                  │
│     → SAVE_SCENE,0 ile kalıcı kaydet             │
│                                                  │
│  3. Arduino sadece veri gönderir                 │
│     → UPDATE,10,22.5                             │
│     → MP_PLAY,201                                │
└──────────────────────────────────────────────────┘
```

**Avantaj:** Tasarım sürüm kontrolü altında, tekrar kullanılabilir, telefon değişse bile aynı görünüm.

### Mod 2 — Arduino ile Geçici Değişiklik (Hızlı Test)

Bazı durumlarda **küçük bir değişikliği hemen test etmek** isteyebilirsin:

- "Buton kırmızı olsa nasıl olur?"
- "Termometre 50°C'de kırmızı olsun mu?"

**İki yol var:**

**A) Design'da düzelt + yeniden yükle:**
```
1. Design'da rengi değiştir
2. Yeni .json'u telefona aktar
3. RESTORE_SCENE ile yeniden yükle
```

**B) Arduino'dan SETSTATE ile geçici müdahale:**
```
Arduino → "SETSTATE,10,color,#FF0000"   → Termometre kırmızı
Arduino → "SETSTATE,10,textSize,48"     → Yazıyı büyüt
```

**Kalıcı olması istiyorsan:**
```
1. Arduino → SETSTATE gönder
2. Gözle kontrol et (ekranda)
3. Beğendiysen → Arduino'dan SAVE_SCENE,N gönder
4. Design'da da aynı değeri güncelle (senkron için)
```

**Ama unutma:** Kalıcı tasarım Design'da tutulur. Arduino sadece **test/geçici** için kullanılır.

---

## 📚 Bu Sayfadaki Örnekler

Tüm örnekler **Mod 1** (Design + Veri) mantığıyla yazılmıştır. Her örnek 3 bölümden oluşur:

1. **🎨 Design Tarafı** — EasyOLED Design'da ne yapılır (kısa)
2. **⚡ Arduino Tarafı** — Arduino ne gönderir/dinler
3. **🔍 Püf Noktaları** — Pratik öneriler

| # | Proje | Öne Çıkan |
|---|-------|-----------|
| 1 | [Sıcaklık Göstergesi](#1-sıcaklık-göstergesi) | UPDATE + SETSTATE (kritik renk) |
| 2 | [VU Metre](#2-vu-metre) | VU_START/STOP + MP_* kontrol |
| 3 | [İnternet Radyosu](#3-i̇nternet-radyosu) | MP_MODE + MP_PLAY + olay yakalama |
| 4 | [Kadran + İbre](#4-kadran--ibre) | UPDATE ile angle |
| 5 | [Akıllı Buton Paneli](#5-akıllı-buton-paneli) | SETSTATE (label) + MP kontrol + Alarm |

---

## 1. Sıcaklık Göstergesi

### 🎯 Hedef

LM35 veya DHT22'den okunan sıcaklığı **termometre + sayısal gösterge**
olarak sun. Sıcaklık kritik seviyeyi aşınca **kırmızıya** dönsün.

### 🎨 Design Tarafı

EasyOLED Design'da şu nesneleri yerleştir:

| Nesne | ID | Örnek Parametreler |
|-------|-----|-------------------|
| **THERM** | 10 | `cx=120, topY=60, w=50, h=220, min=0, max=50` |
| **TEXT** | 20 | `x=240, y=180, size=72, color=#FFFF00` |
| **TEXT** | 21 | `x=240, y=120, size=20, color=#AAAAAA` (başlık "Sıcaklık") |

**Design'da ekstra:** TEXT id=20'ye **LINK** ekle → `LINK,20,10,currentValue`.

Kaydet → `sicaklik.json` → telefona aktar → `RESTORE_SCENE,0`

### ⚡ Arduino Tarafı

Arduino **sadece veri** gönderir:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);
const int SENSOR_PIN = A0;

unsigned long lastRead = 0;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);

  // ❌ NESNE OLUŞTURMA YOK — Design'da hazır
  // ✅ Sadece kritik eşiği bildir (Design'daki default 40°C'yi 45 yap)
  bt.println("SETSTATE,10,criticalVal,45");
}

float readTemp() {
  int val = analogRead(SENSOR_PIN);
  float mv = val * (5000.0 / 1024.0);
  return mv / 10.0;   // LM35: 10mV / °C
}

void loop() {
  if (millis() - lastRead > 500) {
    lastRead = millis();

    float temp = readTemp();

    // ✅ Termometreye yeni değeri gönder
    //    (LINK sayesinde TEXT id=20 de otomatik güncellenir)
    bt.print("UPDATE,10,");
    bt.println(temp, 1);

    // ✅ Kritik eşiğe göre renk değiştir (kalıcı)
    //    SAVE_SCENE yapılırsa sonraki açılışta bu renk korunur
    if (temp > 45.0) {
      bt.println("SETSTATE,10,color,#FF0000");
    } else if (temp > 35.0) {
      bt.println("SETSTATE,10,color,#FFAA00");
    } else {
      bt.println("SETSTATE,10,color,#00AA00");
    }
  }

  // Arduino'dan gelen buton tıklamalarını dinle
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();

    if (msg.startsWith("BTN_CLICK:")) {
      // Tasarım üzerindeki butonlar (varsa) burada işlenir
      Serial.println("Buton: " + msg);
    }
  }
}
```

### 🔍 Püf Noktaları

- **Design'da LINK kurulur**, Arduino'da değil. Bu sayede TEXT id=20'yi
  güncellemek için ayrı kod gerekmez.
- **`SETSTATE` ile renk değişikliği kalıcıdır** — `SAVE_SCENE,0` yaparsan
  sonraki açılışta termometre son rengiyle gelir.
- **Eşik değerleri** Design'da ayarlanır (criticalVal=40), Arduino sadece
  istenirse değiştirir.
- **Termometreye sadece UPDATE** gönder — Design'daki tüm görsel detaylar
  (çubuk, daire, renk geçişi) otomatik yönetilir.

---

## 2. VU Metre

### 🎯 Hedef

Telefonda MP3 çalarken **iki SegmentBar** canlı hareket etsin. Kullanıcı
müzik başlattığında VU otomatik başlasın, durunca dursun.

### 🎨 Design Tarafı

EasyOLED Design'da şu nesneleri yerleştir:

| Nesne | ID | Parametreler |
|-------|-----|--------------|
| **SEGMENTBAR (RMS)** | 5 | `x=50, y=50, w=40, h=300, segments=20` |
| **SEGMENTBAR (Peak)** | 6 | `x=110, y=50, w=40, h=300, segments=20` |
| **MEDIAPLAYER** | 201 | `x=300, y=50, w=120, h=120, mode=0` (MP3) |
| **TEXT** | 10 | Başlık "VU METRE" |

**Design'da ekstra:** `VU_SOURCE,5,6` komutunu Design'ın **otomatik
kurulum** bölümüne ekle (varsa) veya telefon açılışında Arduino bir
kez göndersin.

Kaydet → `vumetre.json` → `RESTORE_SCENE,0`

### ⚡ Arduino Tarafı

Arduino **sadece kontrol** komutları gönderir:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);

  // ✅ VU kaynağını bağla (bir kez)
  bt.println("VU_SOURCE,5,6");

  // ✅ Hassasiyet ayarı (Design'da default, burada ince ayar)
  bt.println("VU_GAIN,0.4");
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();

    // Kullanıcı telefondan MP3 başlattı
    if (msg.startsWith("MEDIA_PLAY")) {
      Serial.println("Muzik basladi - VU otomatik aktif");
      // VU otomatik başlar, ekstra komut gerekmez
    }

    // Kullanıcı MP3'ü duraklattı
    else if (msg.startsWith("MEDIA_PAUSE")) {
      Serial.println("Muzik durdu - VU durdu");
      // VU otomatik durur
    }

    // Arduino'dan müziği kontrol etmek istersen:
    // (Design'daki MediaPlayer'ı uzaktan yönet)
    else if (msg == "CMD:STOP") {
      bt.println("MP_STOP,201");
      // Yanıt: ACK_OK:MP_STOP:201
    }
  }

  // Arduino üzerinden MP3 çal (opsiyonel senaryo)
  // Örn. bir butona basıldığında
  static bool started = false;
  if (!started && millis() > 5000) {
    started = true;
    bt.println("MP_MODE,201,0");   // MP3 modu
    bt.println("MP_PLAY,201");     // Çal
    // ACK_OK:MP_PLAY:201 beklenir
  }
}
```

### 🔍 Püf Noktaları

- **`VU_SOURCE` bir kez** gönderilir. Tekrar göndermek gerekmez (uygulama
  yeniden başlayınca Arduino tekrar yollar).
- **VU otomatik yönetilir** — MP3/radyo başlayınca barlar hareket eder,
  durunca susar.
- **`MP_*` komutları Arduino için** — kullanıcı telefon ekranından
  MediaPlayerObj'e dokunursa `MEDIA_*` mesajı Arduino'ya gelir (ACK yok).
- **Arduino müziği durdurmak isterse** → `MP_STOP,201` gönderir ve
  `ACK_OK:MP_STOP:201` bekler.
- **ESP32 alternatifi:** Arduino/ESP32 kendi VU verisi üretebilir →
  `U,5,120,6,80` komutuyla barları besler. Bu durumda `VU_SOURCE`
  bağlanmaz.

---

## 3. İnternet Radyosu

### 🎯 Hedef

Design'da hazır bir istasyon listesi olsun. Arduino **şarkı değiştirme
butonları** üzerinden radyoyu kontrol etsin. Duraklat/devam/şarkı değiştir
komutları Arduino'dan gelsin.

### 🎨 Design Tarafı

| Nesne | ID | Parametreler |
|-------|-----|--------------|
| **RADIO_LOAD** | 10 | `radyo.m3u`, `qrSize=100` |
| **MEDIAPLAYER** | 201 | `mode=1` (RADYO) |
| **TEXT** | 20 | Şu an çalan istasyon adı |
| **BTN** | 30 | "Sonraki" butonu |

Kaydet → `radyo.json` → `RESTORE_SCENE,0`

### ⚡ Arduino Tarafı

Arduino **olayları yakalar** ve **kontrol komutları** gönderir:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);

  // ✅ Radyo moduna al
  bt.println("MP_MODE,201,1");

  // ✅ Son seçili istasyondan devam et (varsa)
  //    Design'daki selectedIndex kullanılır, sıfırdan başlamaz
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();

    // Kullanıcı listeden istasyon seçti
    if (msg.startsWith("RADIO_CHANGE:")) {
      // Format: RADIO_CHANGE:id:index:isim:url
      int sep1 = msg.indexOf(':');
      int sep2 = msg.indexOf(':', sep1 + 1);
      int sep3 = msg.indexOf(':', sep2 + 1);
      int sep4 = msg.indexOf(':', sep3 + 1);

      String stationName = msg.substring(sep3 + 1, sep4);
      Serial.println("Secilen: " + stationName);

      // ✅ İstasyon adını göster (Design'daki TEXT id=20)
      bt.print("UPDATE,20,");
      bt.println(stationName);
    }

    // Design'daki "Sonraki" butonu tıklandı
    else if (msg.startsWith("BTN_CLICK:0,30,")) {
      bt.println("MP_NEXT,201");   // Sonraki istasyon
      // ACK_OK:MP_NEXT:201 beklenir
    }

    // MediaPlayerObj'e dokunuldu (Design'daki player)
    else if (msg.startsWith("MEDIA_PLAY")) {
      Serial.println("Radyo calmaya basladi");
    }
    else if (msg.startsWith("MEDIA_PAUSE")) {
      Serial.println("Radyo durdu");
    }
  }

  // 60 saniye sonra otomatik durdurma örneği
  static unsigned long startTime = 0;
  static bool started = false;

  if (!started && millis() > 2000) {
    started = true;
    startTime = millis();
    bt.println("MP_PLAY,201");
  }

  if (started && millis() - startTime > 60000) {
    bt.println("MP_STOP,201");
    started = false;
  }
}
```

### 🔍 Püf Noktaları

- **Radyo listesi Design'da tanımlıdır** (`radyo.m3u` dosyası kökten okunur).
  Arduino komutla liste oluşturmaz.
- **`MP_MODE,201,1`** MediaPlayer'ı radyo moduna alır. İkon "RADYO" olur.
- **`MP_PLAY/MP_PAUSE/MP_NEXT/MP_PREV`** Arduino için — ACK döner.
- **`RADIO_CHANGE`** olayı Arduino'ya gelir — kullanıcı listeden istasyon
  seçince. Bu mesajı işleyerek istasyon adını TEXT'e yazabilirsin.
- **QR kod** Design'da `qrSize>0` ile aktif — kullanıcı başka telefonla
  aynı stream'i paylaşabilir.

---

## 4. Kadran + İbre

### 🎯 Hedef

Design'da hazır bir hız göstergesi. Arduino potansiyometre veya sensör
değerine göre **sadece ibreyi döndürsün**.

### 🎨 Design Tarafı

| Nesne | ID | Parametreler |
|-------|-----|--------------|
| **IMAGE** | 10 | `kadran.png`, 300×300, merkez (200,200) |
| **NEEDLE** | 20 | `cx=200, cy=200, length=130` |
| **TEXT** | 30 | Değer yazısı (sağ alt) |

**Design'da ekstra:** `LINK,30,20,angle` (ibre açısı text'te görünsün).

Kaydet → `kadran.json` → `RESTORE_SCENE,0`

### ⚡ Arduino Tarafı

Arduino **sadece açıyı gönderir**:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);
const int POT_PIN = A0;

unsigned long lastUpdate = 0;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);
}

void loop() {
  if (millis() - lastUpdate > 100) {
    lastUpdate = millis();

    int potVal = analogRead(POT_PIN);

    // 0-1023 arası → 0-270 derece
    // (Design'daki kadran 0-270° arası çizilmişse)
    float angle = (potVal / 1023.0) * 270.0;

    // ✅ İbreyi döndür (TEXT id=30 LINK ile otomatik güncellenir)
    bt.print("UPDATE,20,");
    bt.println(angle, 1);
  }

  // Gelen olayları dinle
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    Serial.println(msg);
  }
}
```

### 🔍 Püf Noktaları

- **Kadran resmi Design'da** `images/kadran.png` olarak referans verilir.
  Arduino resim bilmez.
- **İbrenin açısı** 0-270° arası — kadranın çizimiyle uyumlu olmalı.
- **TEXT id=30** Design'da LINK ile bağlıysa, Arduino sadece `UPDATE,20,angle`
  gönderir, TEXT otomatik güncellenir.
- **Yuvarlak pencere** istiyorsan: IMAGE'a `shape=1` ver (Design'da).
  Arduino tarafında değişiklik yok.
- **İbre rengi** Design'da ayarlanır. Arduino değiştirmek isterse:
  `SETSTATE,20,needleColor,#FF0000` (kalıcı).

---

## 5. Akıllı Buton Paneli

### 🎯 Hedef

Design'da 3 sayfalık bir kontrol paneli. Arduino:
- Buton tıklamalarını **işler**
- Text label'ları **günceller** (`SETSTATE,id,label`)
- MP3/radyo **kontrol eder**
- Alarm **gösterir** (kritik durum)

### 🎨 Design Tarafı

**Sayfa 0 — Ana Menü:**
| Nesne | ID | Açıklama |
|-------|-----|----------|
| TEXT | 1 | "Ana Menü" başlık |
| BTN | 10 | "Sıcaklık" → sayfa 1 |
| BTN | 11 | "Müzik" → sayfa 2 |
| BTN | 12 | "Ayarlar" |

**Sayfa 1 — Sıcaklık:**
| Nesne | ID | Açıklama |
|-------|-----|----------|
| THERM | 100 | Sıcaklık göstergesi |
| TEXT | 101 | Değer (LINK'li) |
| ACTION_BTN | 102 | Geri → `PAGE,0` |

**Sayfa 2 — Müzik:**
| Nesne | ID | Açıklama |
|-------|-----|----------|
| MEDIAPLAYER | 201 | Kontroller |
| TEXT | 210 | Şu an çalan |
| ACTION_BTN | 220 | Geri |

Kaydet → `panel.json` → `RESTORE_SCENE,0`

### ⚡ Arduino Tarafı

Arduino **olayları işler + kontrol eder**:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

// Uygulama durumu
bool sıcaklıkYüksek = false;
unsigned long lastSensorRead = 0;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);

  // ✅ Design'da default değerler vardır, Arduino gerekirse override eder
  bt.println("SETSTATE,101,textSize,48");    // Değer yazısını büyüt
}

void loop() {
  // --- Sensör okuma + uyarı ---
  if (millis() - lastSensorRead > 1000) {
    lastSensorRead = millis();
    float temp = readTemp();

    bt.print("UPDATE,100,");
    bt.println(temp, 1);

    // Kritik sıcaklık → alarm göster
    if (temp > 60.0 && !sıcaklıkYüksek) {
      sıcaklıkYüksek = true;

      // ✅ Alarm mesajı (Design'da mesaj yoksa Arduino geçici oluşturur)
      bt.println("ALARM_MESSAGE,99,1,DIKKAT,Sicaklik 60 C!,Tamam,,#FF0000,#000000,0");
    } else if (temp <= 60.0) {
      sıcaklıkYüksek = false;
    }
  }

  // --- Gelen olayları işle ---
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();

    // Butona tıklandı — sayfa ID'si + buton ID'si
    if (msg.startsWith("BTN_CLICK:0,11,")) {
      // "Müzik" butonu → sayfa 2'ye geç (Design'daki ActionButton ile)
      // Ancak Arduino'dan PAGE göndermek istersen:
      bt.println("PAGE,2");
    }

    else if (msg.startsWith("BTN_CLICK:2,201,")) {
      // MediaPlayer'ın orta tuşuna basıldı (Design'da)
      // Arduino karar verir: çal mı duraklat mı?
      bt.println("MP_TOGGLE,201");
    }

    else if (msg.startsWith("MEDIA_NEXT")) {
      Serial.println("Kullanici sonraki sarkiya gecti");
      // Design otomatik güncelledi, Arduino'nun bir şey yapması gerekmez
    }

    else if (msg.startsWith("MSG_CLICK:99,")) {
      // Alarm kapatıldı
      Serial.println("Alarm kapatildi");
    }
  }
}

float readTemp() {
  int val = analogRead(A0);
  return val * (5000.0 / 1024.0) / 10.0;
}
```

### 🔍 Püf Noktaları

- **Buton etiketlerini Arduino güncelleyebilir:**
  ```
  SETSTATE,10,label,Yeni Başlık
  ```
  Bu **kalıcıdır** — `SAVE_SCENE` ile korunur.

- **MP3 kontrolü iki yol:**
  - Kullanıcı telefondan MediaPlayerObj'e dokunur → Arduino `MEDIA_*` mesajı alır
  - Arduino'ya bağlı fiziksel buton → Arduino `MP_*` gönderir

- **Alarm otomatik sayfa bulur:** `ALARM_MESSAGE,99,1,...` → `sensorId=1`
  olan sayfa aktif olur (Design'daki nesne id'si).

- **`ACTION_BTN` Design'da tanımlıdır** — sayfa geçişleri Arduino'suz
  çalışır. Arduino sadece **bildirim** alır (`BTN_CLICK`).

- **Geri butonu** Design'da `action = "PAGE,0"` ile — Arduino dokunmaz.

---

## 🎓 Ortak Prensipler

Tüm örneklerde tekrar eden yapı:

### ✅ Arduino Yapar

| Kalıp | Örnek |
|-------|-------|
| Sensör oku → UPDATE | `bt.println("UPDATE,10,22.5");` |
| Eşiğe göre renk değiştir | `SETSTATE,10,color,#FF0000` |
| Olay yakala | `if (msg.startsWith("BTN_CLICK:"))` |
| Medya kontrol et | `MP_PLAY,201` / `MP_NEXT,201` |
| VU başlat | `VU_SOURCE,5,6` |
| Alarm göster | `ALARM_MESSAGE,...` |

### ❌ Arduino YAPMAZ

| Kalıp | Neden? |
|-------|--------|
| `TEXT,1,...` | Design'da tasarlanır |
| `GAUGE,5,...` | Design'da tasarlanır |
| `SEGMENTBAR,5,...` | Design'da tasarlanır |
| `MEDIAPLAYER,201,...` | Design'da tasarlanır |
| `IMAGE,10,...` | Design'da tasarlanır |
| Kütüphane include | Gerekmez |

### 🔄 Kalıcı vs Geçici

| İşlem | Kullanım |
|-------|----------|
| `UPDATE,id,değer` | Geçici — uygulama kapanınca unutulur |
| `U,id,val` | Fast-update — geçici, hızlı |
| `SETSTATE,id,prop,val` | Kalıcı — `SAVE_SCENE` ile korunur |
| `MOVE,id,x,y` | Kalıcı — Design'daki pozisyon güncellenir |
| `PAGE,N` | Runtime — sayfa değişimi |

---

## 🎨 Design + Veri İş Akışı (Özet)

```
┌─────────────────────────────────────────────────────────┐
│  ADIM 1 — PC'de EasyOLED Design                         │
│                                                          │
│  • Nesneleri sürükle-bırak                               │
│  • Her nesneye benzersiz ID ver (örn. THERM → id=10)     │
│  • LINK bağlantıları kur (TEXT ↔ THERM)                  │
│  • Kaydet → proje.json                                   │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│  ADIM 2 — Telefona Aktar                                 │
│                                                          │
│  • proje.json → telefona kopyala                         │
│  • EasyOLED → RESTORE_SCENE,0 ile yükle                  │
│  • SAVE_SCENE,0 ile kalıcı yap                           │
└─────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────┐
│  ADIM 3 — Arduino Kodu                                   │
│                                                          │
│  • Sensör oku                                            │
│  • UPDATE,10,değer gönder                                │
│  • Olay yakala: BTN_CLICK, SLIDER_CHANGE                │
│  • Kalıcı değişiklik için SETSTATE kullan                │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 Sıradaki Adım

Bu örnekleri kurduktan sonra kendi projeni geliştirebilirsin:

- **Design rehberi** → [Objects](Objects) (her nesnenin parametreleri)
- **Veri komutları** → [Controls](Controls) (UPDATE, SETSTATE, MP_*)
- **Olay mesajları** → [Events](Events) (Arduino'ya gelen mesajlar)
- **İleri özellikler** → [Advanced-Features](Advanced-Features) (LINK, GROUP, TIMER, VU)
- **Sorun giderme** → [Troubleshooting](Troubleshooting)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Special Characters](Special-Characters)
- [Advanced Features](Advanced-Features)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-17*