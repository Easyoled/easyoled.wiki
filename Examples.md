# Examples

Bu sayfa **5 tam çalışan proje** içerir. Her biri farklı bir EasyOLED
özelliğini gösterir ve Arduino kodunu içerir.

| # | Proje | Öne Çıkan Özellik |
|---|---|---|
| 1 | [Sıcaklık Göstergesi](#1-sıcaklık-göstergesi) | THERM + LINK + TIMER |
| 2 | [VU Metre](#2-vu-metre) | SEGMENTBAR + VU_SOURCE |
| 3 | [İnternet Radyosu](#3-i̇nternet-radyosu) | RADIO_LOAD + QR + MEDIAPLAYER |
| 4 | [Kadran + İbre](#4-kadran--ibre) | IMAGE + NEEDLE + UPDATE |
| 5 | [Buton Paneli](#5-buton-paneli) | BTN + ACTION_BTN + PAGE + GROUP |

> 💡 **Her örnek bağımsız çalışır.** Kopyala-yapıştır ile Arduino'na yükle,
> HC-05 üzerinden EasyOLED'e bağlan, çalışır.

---

## 1. Sıcaklık Göstergesi

### 🎯 Hedef

LM35 veya DHT22 sensöründen okunan sıcaklığı **analog termometre +
sayısal gösterge** olarak sun. Sıcaklık kritik seviyeyi aşarsa **renk
kırmızıya** dönsün.

### 🧰 Gerekli

- Arduino + HC-05
- LM35 sensör (A0'a bağlı)
- EasyOLED `oledresim/` klasörü kurulu

### 📝 EasyOLED Komutları

```cpp
// Termometre (sayfa 0'da)
// THERM,id,cx,topY,width,height,minVal,maxVal,currentValue,color,criticalVal,textColor,textSize,isBold
bt.println("THERM,10,120,60,50,220,0,50,22,#00AA00,40,#FFFFFF,-1,1");

// Büyük sayısal gösterge (sağ tarafta)
bt.println("TEXT,20,240,180,72,#FFFF00,CENTER");

// Etiket
bt.println("TEXT,21,Sicaklik,240,120,20,#AAAAAA,CENTER");

// LINK: termometre değeri text'te görünsün
bt.println("LINK,20,10,currentValue");
```

### 🎬 Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);
const int SENSOR_PIN = A0;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);
  
  // Panel nesneleri
  bt.println("THERM,10,120,60,50,220,0,50,22,#00AA00,40,#FFFFFF,-1,1");
  bt.println("TEXT,20,240,180,72,#FFFF00,CENTER");
  bt.println("TEXT,21,Sicaklik,240,120,20,#AAAAAA,CENTER");
  bt.println("LINK,20,10,currentValue");
  
  // Her 500ms'de sensör oku
  bt.println("TIMER_START,1,500,0,NOP");
}

float readTemp() {
  int val = analogRead(SENSOR_PIN);
  float mv = val * (5000.0 / 1024.0);
  return mv / 10.0;   // LM35: 10mV / °C
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();
    
    // Her 500ms'de TIMER tetikler (Arduino kendi timer'ı ile)
    if (msg.indexOf("NOP") >= 0) {
      float temp = readTemp();
      
      // Termometreye yaz (LINK text'i otomatik günceller)
      bt.print("UPDATE,10,");
      bt.println(temp, 1);
      
      // Kritik sıcaklık kontrolü
      if (temp > 40.0) {
        bt.println("SETSTATE,10,color,#FF0000");
      } else {
        bt.println("SETSTATE,10,color,#00AA00");
      }
    }
  }
  
  // Arduino kendi timer'ı (500ms)
  static unsigned long lastRead = 0;
  if (millis() - lastRead > 500) {
    lastRead = millis();
    float temp = readTemp();
    
    bt.print("UPDATE,10,");
    bt.println(temp, 1);
    
    if (temp > 40.0) {
      bt.println("SETSTATE,10,color,#FF0000");
    } else {
      bt.println("SETSTATE,10,color,#00AA00");
    }
  }
}
```

### 🔍 Püf Noktaları

- **LINK bir kez kurulur**, sonsuza kadar çalışır. Aynı text'i sürekli
  güncellemeye gerek yok.
- **`criticalVal=40`** termometrenin kırmızı eşiği. Değeri değiştirmek için
  `SETSTATE,10,criticalVal,45`.
- **Timer kullanımı** — Arduino'da 500ms'de bir `UPDATE` gönderiyoruz.
  Bunu EasyOLED timer'ıyla da yapabilirsin ama sensör Arduino'da olduğu
  için burada Arduino zamanlıyor.

---

## 2. VU Metre

### 🎯 Hedef

MP3 müzik çalarken **iki SegmentBar** (RMS + Peak) canlı olarak hareket
etsin — gerçek VU metre gibi.

### 🧰 Gerekli

- EasyOLED'de `Music/` klasöründe MP3 dosyaları
- `RECORD_AUDIO` izni (uygulama otomatik ister)
- MEDIAPLAYER nesnesi + iki SegmentBar

### 📝 EasyOLED Komutları

```cpp
// MP3 oynatıcı (müzik çalar)
// MEDIAPLAYER,id,x,y,width,height,color,bgColor,playState,mode
bt.println("MEDIAPLAYER,1,300,50,120,120,#FF0000,#333333,0,0");

// Sol bar - RMS (hızlı vuruş)
// SEGMENTBAR,id,x,y,width,height,segmentCount,isVertical,min,max,val,
//            segColor,warnColor,critColor,warnVal,critVal,gap,bgColor,borderColor
bt.println("SEGMENTBAR,5,50,50,40,300,20,1,0,100,0,#00FF00,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF");

// Sağ bar - Peak (yumuşak hacim)
bt.println("SEGMENTBAR,6,110,50,40,300,20,1,0,100,0,#00FFFF,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF");

// VU kaynağını bağla (RMS=5, Peak=6)
bt.println("VU_SOURCE,5,6");

// Gain ayarı (isteğe göre)
bt.println("VU_GAIN,0.4");
```

### 🎬 Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);
  
  bt.println("MEDIAPLAYER,1,300,50,120,120,#FF0000,#333333,0,0");
  bt.println("SEGMENTBAR,5,50,50,40,300,20,1,0,100,0,#00FF00,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF");
  bt.println("SEGMENTBAR,6,110,50,40,300,20,1,0,100,0,#00FFFF,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF");
  bt.println("VU_SOURCE,5,6");
  bt.println("VU_GAIN,0.4");
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();
    
    // MP3 oynat butonuna basıldı
    if (msg.startsWith("MEDIA_PLAY")) {
      // EasyOLED kendi MP3'ünü çalar ve VU otomatik hareket eder
      Serial.println("Muzik basladi, VU aktif");
    }
  }
}
```

### 🔍 Püf Noktaları

- **`VU_SOURCE` çağrılmadan barlar hareket etmez.** İki barı bağlamalısın.
- **RECORD_AUDIO izni** ilk kullanımda sorulur. Reddedilirse barlar
  hareket etmez — Ayarlar'dan tekrar izin ver.
- **`VU_GAIN`** ile hassasiyet ayarı:
  - `0.2` → sadece yüksek seste hareket
  - `0.35` → dengeli (default)
  - `0.7` → düşük seste bile hareket
- **Bar1 (RMS):** Müziğin vuruşlarını yakalar (attack yüksek)
- **Bar2 (Peak):** Müziğin hacmini gösterir (yumuşak geçiş)
- **Manuel mod:** VU_SOURCE olmadan Arduino `U,5,120,6,80` ile veri
  gönderebilir (ESP32 için ideal).

---

## 3. İnternet Radyosu

### 🎯 Hedef

`radyo.m3u` dosyasındaki istasyonları liste halinde göster. Kullanıcı
seçince çalsın + **QR kod** üretsin (başka telefonla paylaşmak için).

### 🧰 Gerekli

- `oledresim/radyo.m3u` dosyası (UTF-8)
- MEDIAPLAYER nesnesi (mode=1)
- İnternet bağlantısı

### 📄 radyo.m3u Örneği

```
#EXTM3U
#EXTINF:-1,Radyo 7
http://stream.radyo7.com/live
#EXTINF:-1,Power FM
http://stream.powerfm.com/live
#EXTINF:-1,TRT FM
http://stream.trtfm.com/live
#EXTINF:-1,Classic FM
http://stream.classicfm.com/live
```

### 📝 EasyOLED Komutları

```cpp
// MP3/Radyo oynatıcı - mode=1 (radyo modu)
bt.println("MEDIAPLAYER,1,20,20,100,100,#FF0000,#333333,0,1");

// Radyo liste + QR (QR boyutu 100px)
// RADIO_LOAD,id,x,y,width,height,m3uFileName,selectedIndex,autoPlay,
//            bgColor,textColor,selectColor,textSize,qrSize
bt.println("RADIO_LOAD,10,150,20,400,300,radyo.m3u,-1,0,#000000,#FFFFFF,#FF00FF,16,100");

// Başlık
bt.println("TEXT,20,Radyo,300,350,24,#FFFF00,CENTER");
```

### 🎬 Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);
  
  bt.println("MEDIAPLAYER,1,20,20,100,100,#FF0000,#333333,0,1");
  bt.println("RADIO_LOAD,10,150,20,400,300,radyo.m3u,-1,0,#000000,#FFFFFF,#FF00FF,16,100");
  bt.println("TEXT,20,Radyo,300,350,24,#FFFF00,CENTER");
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();
    
    // İstasyon seçildi mi?
    // Format: RADIO_CHANGE:id:index:isim:url
    if (msg.startsWith("RADIO_CHANGE:")) {
      int sep1 = msg.indexOf(':', 13);
      int sep2 = msg.indexOf(':', sep1 + 1);
      int sep3 = msg.indexOf(':', sep2 + 1);
      
      String stationName = msg.substring(sep2 + 1, sep3);
      Serial.println("Secilen: " + stationName);
    }
  }
}
```

### 🔍 Püf Noktaları

- **`mode=1`** MEDIAPLAYER'ı radyo moduna alır (ikondaki metin "RADYO").
- **`qrSize=100`** → sağ altta QR kod görünür. Seçilen istasyonun URL'si
  QR'a kodlanır. Başka bir telefonla okutunca aynı stream'i çalabilir.
- **`radyo.m3u` kökte olmalı** — alt klasörde değil.
- **UTF-8 kodlama** — Türkçe istasyon adları için şart.
- **`selectedIndex=-1`** → başlangıçta hiçbir istasyon seçili değil.
- **QR kod yok** istiyorsan `qrSize=0` yap.

---

## 4. Kadran + İbre

### 🎯 Hedef

Bir **hız göstergesi** yap: arka planda kadran resmi, üstünde döner ibre.
Arduino'dan gelen değere göre ibre döner.

### 🧰 Gerekli

- `oledresim/images/kadran.png` (0-180° arası gösterge kadranı)
- Arduino'da potansiyometre veya sensör

### 📝 EasyOLED Komutları

```cpp
// Kadran resmi (arka plan)
// IMAGE,id,x,y,width,height,fileName,scale,alpha,bgColor,borderColor,
//       cornerRadius,rotation,pivotPx,pivotPy,scaleType,bgColorAlpha
bt.println("IMAGE,10,50,50,300,300,kadran.png,100,1.0,TRANSPARENT,TRANSPARENT,0,0,-1,-1,0,1.0");

// İbre (kadranın üstüne gelir)
// NEEDLE,id,cx,cy,length,thickness,needleColor,centerColor,
//        centerFilled,centerRadius,angle
bt.println("NEEDLE,20,200,200,130,6,#FF0000,#FFFFFF,1,15,0");

// Değer yazısı (alt köşede)
bt.println("TEXT,30,0,400,48,#00FF00,CENTER");
bt.println("LINK,30,20,angle");
```

### 🎬 Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);
const int POT_PIN = A0;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);
  
  bt.println("IMAGE,10,50,50,300,300,kadran.png,100,1.0,TRANSPARENT,TRANSPARENT,0,0,-1,-1,0,1.0");
  bt.println("NEEDLE,20,200,200,130,6,#FF0000,#FFFFFF,1,15,0");
  bt.println("TEXT,30,0,400,48,#00FF00,CENTER");
  bt.println("LINK,30,20,angle");
}

void loop() {
  static unsigned long lastUpdate = 0;
  
  // Her 100ms'de potansiyometre oku
  if (millis() - lastUpdate > 100) {
    lastUpdate = millis();
    
    int potVal = analogRead(POT_PIN);
    
    // 0-1023 arası → 0-270 derece
    float angle = (potVal / 1023.0) * 270.0;
    
    // İbreyi döndür
    bt.print("UPDATE,20,");
    bt.println(angle, 1);
  }
  
  // Gelen mesajları dinle (butona basıldı vs.)
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    Serial.println(msg);
  }
}
```

### 🔍 Püf Noktaları

- **Açı konvansiyonu:** `0°` = sağa, `90°` = aşağı, `180°` = sola,
  `270°` = yukarı. Text/Image rotation ile **aynı**.
- **IMAGE + NEEDLE z-order:** Image önce eklenmeli (altta), NEEDLE sonra
  (üstte). Zaten kod sırası böyle çalışır.
- **Pivot:** Kadran resminin merkezi = NEEDLE `cx,cy` ile aynı olmalı.
- **Kadran resmi nasıl hazırlanır?** Herhangi bir çizim programı (GIMP,
  Photoshop, Inkscape) ile çiz. Boyut: örn 300×300 px. Kaydet:
  `oledresim/images/kadran.png`.
- **Kadranın açısı ibreyle uyumlu olmalı.** 0-270° aralığı istiyorsan
  kadranı ona göre çiz.
- **`LINK,30,20,angle`** → TEXT id=30, NEEDLE id=20'nin `angle` alanını
  gösterir. Ama TEXT `angle` değeri yuvarlanır.

---

## 5. Buton Paneli

### 🎯 Hedef

Birden fazla sayfalı, gruplu, aksiyonlu bir **kontrol paneli**.
Sayfa geçiş butonları + alt menü + LED durum göstergesi.

### 🧰 Gerekli

- 3 sayfa (0, 1, 2)
- Her sayfada farklı içerik
- Sayfa geçiş için ACTION_BTN

### 📝 EasyOLED Komutları

```cpp
// ====== SAYFA 0: ANA MENÜ ======
bt.println("BG_COLOR,#001122,1.0");
bt.println("TEXT,1,Ana Menu,0,50,48,#FFFFFF,CENTER");
bt.println("TEXT,2,Kontrol Paneli,0,110,18,#AAAAAA,CENTER");

// Menü butonları (aktif sayfa 0)
bt.println("BTN,10,Sicaklik,100,200,250,60,#00AA00,#FFFFFF,20");
bt.println("BTN,11,Iik,100,290,250,60,#0088FF,#FFFFFF,20");   // Işık
bt.println("BTN,12,Ayarlar,100,380,250,60,#FF8800,#FFFFFF,20");

// Alt menü grubu
bt.println("GROUP,100,0,480,TRANSPARENT,1.0");
bt.println("GROUP_ADD,100,TEXT,101,MENU,0,0,16,#AAAAAA,CENTER");
bt.println("GROUP_ADD,100,BTN,102,1,50,0,80,30,#333333,#FFFFFF,14");

// ====== SAYFA 1: SICAKLIK ======
bt.println("PAGE,1");
bt.println("BG_COLOR,#220000,1.0");
bt.println("TEXT,20,Sicaklik,0,50,36,#FF8800,CENTER");
bt.println("THERM,21,150,150,60,250,0,50,22,#00AA00,40,#FFFFFF,-1,1");
bt.println("TEXT,22,0,450,48,#FFFF00,CENTER");
bt.println("LINK,22,21,currentValue");

// Geri butonu
bt.println("ACTION_BTN,90,20,20,80,40,#FFFFFF,TRANSPARENT,,,20,1,1,PAGE,0");
bt.println("TEXT,91,Geri,20,20,16,#FFFFFF,CENTER");

// ====== SAYFA 2: IŞIK ======
bt.println("PAGE,2");
bt.println("BG_COLOR,#002200,1.0");
bt.println("TEXT,30,Iik,0,50,36,#00FF88,CENTER");
bt.println("BTN,31,Iik Ac,100,200,250,60,#00AA00,#FFFFFF,20");
bt.println("BTN,32,Iik Kapat,100,290,250,60,#AA0000,#FFFFFF,20");
bt.println("TEXT,33,Durum: Kapali,0,400,24,#FFFF00,CENTER");
bt.println("ACTION_BTN,92,20,20,80,40,#FFFFFF,TRANSPARENT,,,20,1,1,PAGE,0");
bt.println("TEXT,93,Geri,20,20,16,#FFFFFF,CENTER");

// Ana sayfaya dön
bt.println("PAGE,0");
```

### 🎬 Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);
const int LED_PIN = 13;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  pinMode(LED_PIN, OUTPUT);
  delay(500);
  buildPanel();
}

void buildPanel() {
  // Sayfa 0
  bt.println("BG_COLOR,#001122,1.0");
  bt.println("TEXT,1,Ana Menu,0,50,48,#FFFFFF,CENTER");
  bt.println("TEXT,2,Kontrol Paneli,0,110,18,#AAAAAA,CENTER");
  bt.println("BTN,10,Sicaklik,100,200,250,60,#00AA00,#FFFFFF,20");
  bt.println("ACTION_BTN,11,100,290,250,60,Iik,#FFFFFF,#0088FF,,20,1,1,PAGE,2");
  bt.println("BTN,12,Ayarlar,100,380,250,60,#FF8800,#FFFFFF,20");

  // Sayfa 1
  bt.println("PAGE,1");
  bt.println("BG_COLOR,#220000,1.0");
  bt.println("TEXT,20,Sicaklik,0,50,36,#FF8800,CENTER");
  bt.println("THERM,21,150,150,60,250,0,50,22,#00AA00,40,#FFFFFF,-1,1");
  bt.println("TEXT,22,0,450,48,#FFFF00,CENTER");
  bt.println("LINK,22,21,currentValue");
  bt.println("ACTION_BTN,90,20,20,80,40,#FFFFFF,TRANSPARENT,,,20,1,1,PAGE,0");
  bt.println("TEXT,91,Geri,20,20,16,#FFFFFF,CENTER");

  // Sayfa 2
  bt.println("PAGE,2");
  bt.println("BG_COLOR,#002200,1.0");
  bt.println("TEXT,30,Iik,0,50,36,#00FF88,CENTER");
  bt.println("BTN,31,Iik Ac,100,200,250,60,#00AA00,#FFFFFF,20");
  bt.println("BTN,32,Iik Kapat,100,290,250,60,#AA0000,#FFFFFF,20");
  bt.println("TEXT,33,Durum: Kapali,0,400,24,#FFFF00,CENTER");
  bt.println("ACTION_BTN,92,20,20,80,40,#FFFFFF,TRANSPARENT,,,20,1,1,PAGE,0");
  bt.println("TEXT,93,Geri,20,20,16,#FFFFFF,CENTER");

  // Ana sayfaya dön
  bt.println("PAGE,0");
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();
    
    // Ana menü - Sıcaklık butonu → sayfa 1
    if (msg.startsWith("BTN_CLICK:0,10,")) {
      bt.println("PAGE,1");
    }
    
    // LED aç
    else if (msg.startsWith("BTN_CLICK:2,31,")) {
      digitalWrite(LED_PIN, HIGH);
      bt.println("UPDATE,33,Durum: Acik");
      bt.println("SETSTATE,33,color,#00FF00");
    }
    
    // LED kapat
    else if (msg.startsWith("BTN_CLICK:2,32,")) {
      digitalWrite(LED_PIN, LOW);
      bt.println("UPDATE,33,Durum: Kapali");
      bt.println("SETSTATE,33,color,#FF0000");
    }
  }
}
```

### 🔍 Püf Noktaları

- **`PAGE,0`** ile başlangıç sayfasına dön — Arduino setup sonunda bunu
  yap.
- **`ACTION_BTN`** `action` parametresi ile sayfa geçişi:
  `...,PAGE,0` — sonda virgülü koru, `action = "PAGE,0"`.
- **`LINK,22,21,currentValue`** — termometre değeri text'te gösterilir.
- **GROUP ile alt menü** — tüm menüyü bir grup olarak istediğin yere taşı.
- **Türkçe karakter:** `Işık` → `Iik` (ı ve ş yok, `I` ve `i` kullan).
  Detaylar → [Special Characters](Special-Characters).
- **Sayfa ID çakışması:** Her sayfada farklı ID aralığı kullan
  (0-19, 20-39, 40-59 gibi) — karmaşıklığı azaltır.

---

## 🎓 Ortak Kalıplar

Tüm örneklerde tekrar eden yapılar:

| Kalıp | Kullanım |
|---|---|
| **`setup()` içinde panel kur** | Arduino açılınca nesneler oluşsun |
| **`delay(500)`** | HC-05 UART bağlantısı otursun |
| **`bt.begin(9600)`** | HC-05 default UART hızı |
| **`bt.println(...)`** | Her komut satır sonu ile gönderilsin |
| **`msg.startsWith("...")`** | Gelen mesajı yakala |
| **`LINK` bir kez** | Kalıcı bağlantı kur |
| **`UPDATE` runtime** | Değer güncelle |
| **`SETSTATE` kalıcı** | Renk, boyut gibi tasarım değişikliği |
| **ID aralığı** | Sayfa başına farklı numara bloğu |

---

## 🚀 Sıradaki Adım

Bu 5 örneği kurduktan sonra kendi projeni geliştirebilirsin. Yardım:

- **Nesne detayları** → [Objects](Objects)
- **Tüm komutlar** → [Controls](Controls)
- **İleri özellikler** → [Advanced Features](Advanced-Features)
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

*Son güncelleme: 2026-10-03*