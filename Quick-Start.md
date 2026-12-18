# Hızlı Başlangıç

**5 dakikada ilk panelini oluştur.** Bu sayfa, EasyOLED'i indirdikten
sonra ilk adımdan itibaren tüm kritik adımları kapsar:

1. Uygulama kurulumu ve klasör seçimi (özet)
2. HC-05 Bluetooth veya FT232RL USB-OTG ile Arduino bağlantısı
3. İlk test komutu
4. **Arduino'suz test** — EasyOLED Design programı ile PC'den deneme 
📥 **[Son Sürümü İndir](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design)** ← Rolling tag


> 💡 **İlk kez kullanıyorsan:** Önce [Installation](Installation) sayfasını
> oku. Orada izinler, klasör yapısı ve yaygın kurulum hataları detaylı
> açıklanmıştır.

---

## 🎯 Ön Koşullar

| Gereksinim | Açıklama |
|-----------|----------|
| **Telefon** | Android 6.0 (Marshmallow) ve üzeri |
| **EasyOLED APK** | [En son sürüm](https://github.com/Easyoled/easyoled/releases/latest) (~22 MB) |
| **Bağlantı** | HC-05/HC-06 Bluetooth modülü **veya** FT232RL USB-OTG adaptörü |
| **Arduino** | Uno, Nano, Mega, ESP32, ESP8266 vb. (opsiyonel — Design ile gerekmez) |
| **Kablolama** | Jumper kablo, direnç (5V Arduino + HC-05 için), breadboard |
| **PC (opsiyonel)** | EasyOLED Design programı — Arduino'suz test için |

---

## 📂 Adım 1 — Klasörünü Hazırla

Uygulamayı **ilk açmadan önce** dosya yöneticisinden `oledresim`
klasörünü oluştur:

1. Telefonun **Dosyalar** uygulamasını aç
2. **Dahili depolama** / **Ana dizin**'e git
3. **Yeni klasör** → `oledresim` → **Oluştur**

Sonra EasyOLED'i aç → **Depolama iznini ver** → açılan klasör seçicide
`oledresim` klasörünün **İÇİNE GİR** → alt bar butonuna bas.

> ⚠️ **Kritik:** Klasörün içine girmeden seçersen, üst dizin (Dahili
> depolama) seçilir → program çalışmaz. Ayrıntılı → [Installation](Installation#adım-adım-klasör-seçimi)

Uygulama klasörün içine otomatik olarak şu alt klasörleri oluşturur:

```text
oledresim/
├── images/      → Resim, GIF, arka plan resimleri
├── icons/       → ICON nesnesi resimleri
└── fonts/       → TTF/OTF fontlar + font.txt
```

---

## 🔌 Adım 2 — Bağlantı Seç

EasyOLED iki farklı bağlantı yöntemini destekler. **İkisini aynı anda kullanma** — birini seç.

| Yöntem | Artı | Eksi |
|--------|------|------|
| **HC-05 Bluetooth** | Kablosuz, esnek | Kablolama + level shifter gerekebilir |
| **FT232RL USB-OTG** | Kablolu, kararlı | USB kablosu + adaptör gerekir |

---

## 📶 Adım 2A — HC-05 Bluetooth Bağlantısı

### Kablolama (Arduino Uno / 5V)

```text
HC-05          Arduino Uno
──────         ────────────
VCC     →      5V
GND     →      GND
TXD     →      D10  (SoftwareSerial RX)
RXD     →      D11  (SoftwareSerial TX)  ⚠️ aşağıya bak
```

> ⚠️ **ÖNEMLİ — HC-05 RXD gerilim bölücü:**
> HC-05'in **RXD** pini **3.3V** mantığı ile çalışır. Arduino Uno
> **5V** gönderir → doğrudan bağlarsan HC-05 zamanla bozulur.
>
> **Basit çözüm:** RXD hattına **1 kΩ + 2 kΩ gerilim bölücü** koy:
> ```text
> Arduino D11 ──[1kΩ]──┬── HC-05 RXD
>                      │
>                    [2kΩ]
>                      │
>                     GND
> ```
> Arduino D11 → 1kΩ → HC-05 RXD, bu nokta ile GND arasına 2kΩ.
> Sonuç: 5V → ~3.3V'a iner.

> 💡 **Bazı HC-05 breakout kartları** üzerinde dahili gerilim bölücü
> vardır ve **doğrudan 5V ile** güvenle çalışır. Modülünün datasheet'ini
> kontrol et. Emin değilsen bölücü koy — zararsızdır.

### Kablolama (ESP32 / ESP8266 — 3.3V)

```text
HC-05          ESP32
──────         ─────
VCC     →      3V3
GND     →      GND
TXD     →      GPIO16  (SoftwareSerial RX — ESP32'de sınırlı)
RXD     →      GPIO17  (SoftwareSerial TX)
```

> 💡 ESP32/ESP8266 **3.3V** mantığı ile çalıştığı için gerilim bölücü
> **gerekmez** — doğrudan bağlanabilir.

> ⚠️ **ESP32 notu:** Bazı ESP32 kartlarında SoftwareSerial sadece belirli
> pinlerde çalışır. `HardwareSerial` tercih edilir (UART2 gibi).

### Arduino Kodu

```cpp
#include <SoftwareSerial.h>

// RX = D10, TX = D11 (HC-05 RXD'ye gerilim bölücüyle bağlanır)
SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);      // PC debug
  bt.begin(9600);          // HC-05 UART hızı (bazı modüller 38400)
  delay(500);

  // Ekrana test metni
  bt.println("TEXT,1,Merhaba EasyOLED,50,100,32,#FFFFFF,LEFT");
  bt.println("PING");
}

void loop() {
  // Arduino → HC-05 → Telefon
  if (bt.available()) {
    String incoming = bt.readStringUntil('\n');
    Serial.println("Gelen: " + incoming);   // PC'de gör
  }

  // Telefondan gelen buton/slider olaylarını işle (isteğe bağlı)
}
```

### Telefon Tarafı

1. Telefon **Ayarlar → Bluetooth** aç
2. HC-05'i aç (LED hızlı yanıp söner — eşleşmemiş)
3. **Yeni cihaz ara** → **HC-05** seç → **PIN: 1234** (veya 0000)
4. Eşleştirme tamamlanınca HC-05 LED'i **yavaş yanıp söner**
5. EasyOLED **☰ Menü** → **Bluetooth Bağlantısı** → HC-05 seç

> 💡 **Bluetooth kapalıysa** uygulama sana **"Açmak ister misiniz?"** diye
> sorar. **Aç** dediğinde sistem izni gelir, onayladıktan sonra cihaz
> listesi açılır.

**Sonuç:** Ekranda **Merhaba EasyOLED** yazısı + menü yeşile döner.

---

## 🔌 Adım 2B — FT232RL USB-OTG Bağlantısı

> 📌 **Harici 5V besleme (opsiyonel):** Telefon OTG akımı FT232RL + Arduino için yetmiyorsa (ör. batarya hızlı düşüyor, bağlantı kopuyor), FT232RL tarafını harici 5V ile besleyebilirsin. Detaylı devre şeması ve test edilmiş kurulum → [Installation → USB-OTG + Harici 5V Besleme](Installation#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102)

> ℹ️ **Huawei OTG notu:** Bazı Huawei modelleri (ör. P30 Lite) OTG adaptörü takıldığı anda host moduna geçip OTG VBUS'tan 5V vermeye başlar. Harici 5V + izole VBUS kurulumunda bu davranış FT232RL + Arduino'yu etkilemez (kesintisiz çalışır). Detay → [Installation](Installation#telefon-uyumluluğu-ve-otg-davranışı-saha-notu)

### Kablolama (Arduino Uno / 5V)

```text
FT232RL        Arduino Uno
───────        ────────────
VCC     →      5V
GND     →      GND
TXD     →      D0 (Arduino RX)
RXD     →      D1 (Arduino TX)
```

> ⚠️ **Çakışma notu:** D0/D1 Arduino'nun **donanımsal UART** pinleridir.
> Aynı anda hem PC'den program yükleme hem FT232RL bağlı olursa
> çakışabilir. Program yüklerken FT232RL'yi **çıkar**.
>
> Alternatif: SoftwareSerial kullan (aşağıdaki kodda `D10/D11` gibi).

### Kablolama (ESP32 / ESP8266 — 3.3V)

```text
FT232RL        ESP32
───────        ─────
VCC     →      3V3
GND     →      GND
TXD     →      GPIO16  (RX)
RXD     →      GPIO17  (TX)
```

### 🔧 FT232RL 3V3/5V Jumper Ayarı

**ÇOK ÖNEMLİ:** FT232RL kartlarında genellikle **3V3 / 5V jumper** bulunur.
Bu jumper çıkış voltajını belirler.

| Kart | Jumper Ayarı |
|------|--------------|
| **Arduino Uno / Mega** (5V) | Jumper **5V** konumunda |
| **Arduino Nano 3.3V** | Jumper **3V3** konumunda |
| **ESP32 / ESP8266** | Jumper **3V3** konumunda ⚠️ **kesinlikle** |
| **Raspberry Pi Pico** | Jumper **3V3** konumunda |

> ⚠️ **ESP32 / ESP8266'ya 5V verme!** Modül kalıcı olarak bozulabilir.
> Jumper'ın **3V3** konumunda olduğundan emin ol.

### Arduino Kodu (SoftwareSerial ile)

```cpp
#include <SoftwareSerial.h>

// RX = D10, TX = D11 (FT232RL'ye bağlı)
SoftwareSerial serial(10, 11);

void setup() {
  Serial.begin(9600);
  serial.begin(115200);    // FT232RL hızlı çalışır
  delay(500);

  serial.println("TEXT,1,Merhaba USB-OTG,50,100,32,#00FF00,LEFT");
  serial.println("PING");
}

void loop() {
  if (serial.available()) {
    String incoming = serial.readStringUntil('\n');
    Serial.println("Gelen: " + incoming);
  }
}
```

> 💡 **Baud rate:** FT232RL, HC-05'e göre çok daha hızlıdır. **115200**
> kullanabilirsin — özellikle VU metre / hızlı grafikler için idealdir.

### Telefon Tarafı

1. USB-OTG kablosunu telefona tak
2. FT232RL'yi kabloya tak (Arduino'ya bağlı olmalı)
3. EasyOLED **☰ Menü** → **USB Bağlantısı**
4. Sistem **USB izni dialogu** → **İzin ver**
5. Cihaz listesinden Arduino'nu seç

**Sonuç:** Ekranda **Merhaba USB-OTG** yazısı + menü yeşile döner.

---

## 🧪 Adım 3 — İlk Komutunu Gönder

Bağlantı kurulduktan sonra Arduino'dan komut göndermeye başlayabilirsin.
Basit bir test paneli:

```cpp
// Ekrana başlık yaz
bt.println("TEXT,1,Deneme Paneli,20,20,28,#FFFFFF,LEFT,1,1");

// Sıcaklık göstergesi
bt.println("GAUGE,5,200,200,90,0,100,80,50,#00FF00,#FF0000,#FFFFFF,32");

// Buton
bt.println("BTN,10,Kapat,50,350,200,60,#CC0000,#FFFFFF,24");

// Slider
bt.println("SLIDER,15,300,350,400,60,0,255,128,#0000FF,#FFFFFF,#808080,0");

// İlk veriyi hemen gönder (Arduino'dan değer)
bt.println("UPDATE,5,45");

// Bekle ve güncelle (loop içinde)
delay(1000);
bt.println("UPDATE,5,72");

// v3.6.1 — BEEP komutu testi (buzzer yerine telefon hoparlörü)
bt.println("BEEP,1,1500,80");   // 1 sn, 1500 Hz, %80 ses
delay(1500);
bt.println("BEEP_STOP");
```

### Beklenen Davranış

| Komut | Ne olur? |
|-------|----------|
| `TEXT,1,...` | Ekranda "Deneme Paneli" yazısı |
| `GAUGE,5,...` | İbreli gösterge çizilir |
| `BTN,10,...` | "Kapat" butonu — tıklayınca `BTN_CLICK:0,10,Kapat` gelir |
| `SLIDER,15,...` | Kaydırıcı — kaydırınca `SLIDER_CHANGE:15,<değer>` gelir |
| `UPDATE,5,72` | Gauge değeri 45 → 72'ye hareket eder |
| `BEEP,1,1500,80` | Telefon hoparlöründen 1 saniyelik 1500 Hz ton çalar |

### Telefondan Arduino'ya Ne Gönderilir?

Butona veya slider'a dokunduğunda Arduino'ya şu mesajlar gelir:

```text
BTN_CLICK:0,10,Kapat           ← Butona tıklandı
SLIDER_CHANGE:15:180           ← Slider kaydırıldı
POT_CHANGE:3:75                ← Potansiyometre çevrildi
SWITCH_CHANGE:8:1              ← Switch açıldı
```

Arduino tarafında `bt.readStringUntil('\n')` ile bunları okuyup işleyebilirsin.

---

## 🖥️ Adım 4 — Arduino'suz Test (EasyOLED Design)

**Arduino kartı olmadan** da EasyOLED'i test edebilirsin. **EasyOLED Design**
programı PC üzerinde çalışır ve Bluetooth üzerinden **Arduino gibi davranır**.

### Neden Kullanışlı?

- Arduino kartı olmadan tüm nesneleri (TEXT, GAUGE, IMAGE, GIF...) test edebilirsin
- Komutları **canlı yazıp** ekranda anında görebilirsin
- Bağlantı sorunu Arduino'da mı, telefonda mı — ayrıştırmak kolay
- Yeni panel tasarımını **hızlıca** deneyebilirsin

### Kurulum

1. **EasyOLED Design** programını PC'ye indir ve kur
   (Ayrı bir repo — bkz. [EasyOLED](https://github.com/Easyoled/easyoled) ana sayfa)
2. PC'de Bluetooth aç (dizüstünde dahili, masaüstünde USB dongle)
3. PC Bluetooth'unu telefonun **HC-05 gibi** görünmesini sağla (veya doğrudan
   telefonun Bluetooth menüsünden PC'ye bağlan)
4. EasyOLED Design'da **"Bağlan"** tuşuna bas → telefonla eşleştir

### Kullanım

EasyOLED Design penceresinde bir **komut satırı** ve **butonlar** bulunur:

```text
TEXT,1,Merhaba,50,100,32
```

Yazıp **Enter**'a bastığında telefon ekranında anında görünür. Ayrıca
program içinde **hazır nesne şablonları** (Gauge, Slider, Button) olabilir —
tek tıkla komutu gönderir.

> 💡 **İpucu:** EasyOLED Design'da yazdığın komutları kopyalayıp
> Arduino koduna yapıştırabilirsin. Böylece panel tasarımı bilgisayarda
> denerken Arduino'ya geçişte sıfırdan kod yazmazsın.

---

## ⚠️ Donanım Uyarıları

### 3.3V Modüller ve Level Shifter

Bazı Arduino modülleri **3.3V ile çalışır** (bazı HC-05 breakout'ları,
ESP32, ESP8266, Raspberry Pi Pico). Bu modüllere **5V Arduino'dan sinyal
gönderirsen**:

- **HC-05 RXD'ye** doğrudan 5V → modül zamanla bozulur
- **ESP32 GPIO'ya** 5V → **kalıcı hasar** riski

**Çözüm: Level Shifter (Seviye Dönüştürücü)**

- Hazır modül: **TXS0108E**, **TXB0104**, veya basit **BSS138** tabanlı 4 kanallı
- Kendin yap: **1 kΩ + 2 kΩ gerilim bölücü** (tek yön, TX hattı için)
- **Sadece 5V → 3.3V** yönü için gerekli (TXD hattı)
- **3.3V → 5V** yönü (RXD) genelde sorunsuz — ama emin olmak için çift yönlü level shifter ideal

### FT232RL Jumper — Tekrar Hatırlatma

| Arduino / Kart | FT232RL Jumper |
|----------------|----------------|
| **Uno / Mega / Nano (5V)** | **5V** |
| **Nano (3.3V versiyon)** | **3V3** |
| **ESP32 / ESP8266** | **3V3** ⚠️ |
| **Raspberry Pi Pico** | **3V3** |

> ⚠️ **ESP32/ESP8266 kullanıyorsan jumper 3V3'te OLMALI.** Aksi halde
> modül kalıcı hasar görebilir.

---

## 📋 Sık Kullanılan Komutlar (Hızlı Referans)

| Komut | Ne yapar? |
|-------|-----------|
| `TEXT,id,metin,x,y,boyut,renk,hizalama` | Metin yaz |
| `BTN,id,label,x,y,w,h,renk,textRenk` | Buton ekle |
| `SLIDER,id,x,y,w,h,min,max,başlangıç` | Slider ekle |
| `GAUGE,id,cx,cy,r,min,max,warn,başlangıç` | Gauge ekle |
| `UPDATE,id,değer` | Değer güncelle (runtime) |
| `SETSTATE,id,property,değer` | Kalıcı alan güncelle |
| `MOVE,id,x,y` | Nesneyi taşı (kalıcı) |
| `DEL,id` | Nesneyi sil |
| `CLEAR` | Aktif sayfayı temizle |
| `PAGE,N` | Sayfaya geç (0-9) |
| `MP_PLAY,id` | MediaPlayer çal |
| `SENSOR_START,light,500` | Işık sensörünü başlat |
| `BEEP,durationSec,freqHz,volumePct` | Telefon hoparlöründen bip (v3.6.1) |
| `PROVIDER_START,id,uri,intervalMs,...` | ContentProvider köprüsü başlat (v3.6.1) |

Tam liste → [Objects](Objects) · [Controls](Controls)

---

## 📚 Sonraki Adımlar

| Konu | Sayfa |
|------|-------|
| Tüm nesnelerin parametreleri | [Objects](Objects) |
| Komut referansı | [Controls](Controls) |
| Arduino'ya giden mesajlar | [Events](Events) |
| USB-OTG harici 5V besleme | [Installation → USB-OTG + Harici 5V](Installation#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102) |
| Sensörler ve GPS | [Controls — SENSOR_START](Controls#sensor_start) |
| MediaPlayer kontrolü | [Controls — MP_PLAY](Controls#mp_play) |
| Örnek projeler | [Examples](Examples) |
| Sorun giderme | [Troubleshooting](Troubleshooting) |
| SSS | [FAQ](FAQ) |

---

## 🆘 Sorun mu Var?

- **Bağlantı kurulmuyor** → [Troubleshooting](Troubleshooting)
- **Klasör seçimi yanlış** → [Installation — Sık Yapılan Hata](Installation#-sık-yapılan-hata)
- **USB-OTG akım yetmiyor** → [Installation → USB-OTG + Harici 5V](Installation#-usb-otg--harici-5v-besleme-ft232rl--ch340--cp2102)
- **Komut çalışmıyor** → [FAQ — Hata Ayıklama](FAQ#-hata-ayıklama)
- **Issue aç** → [GitHub Issues](https://github.com/Easyoled/easyoled/issues)

---

*Son güncelleme: 2026 — EasyOLED v3.6.1*