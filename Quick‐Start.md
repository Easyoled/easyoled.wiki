# Quick Start

**5 dakikada ilk EasyOLED panelini kur.**

Bu sayfa, kurulumu tamamlamış varsayar
([Installation](Installation)). Hiç Arduino bilmene gerek yok — 
telefondan komut göndererek ilk panelini kurabilirsin.

> ⚡ **Hedef:** 3 nesneli (yazı + buton + slider) çalışan bir panel.

---

## ✅ Ön Koşullar

Başlamadan önce kontrol et:

- [ ] EasyOLED APK'sı telefona kurulu
- [ ] Uygulama açılıyor, klasör seçimi yapıldı (`oledresim/`)
- [ ] Bluetooth ya da bir terminal uygulaması hazır

**Arduino'n yoksa sorun değil.** Aşağıdaki "Yöntem B" ile sadece
telefondan test edebilirsin.

---

## 🚀 Hızlı Başlangıç — 5 Adım

### Adım 1 — EasyOLED'i Aç

Uygulamayı başlat. Karşına çıkan:

- **Sol üstte ☰ menü** — kırmızı ise bağlantı yok
- **Ana ekranda siyah tuval** — buraya nesne çizeceğiz
- **Alt kısımda** — şu an boş

> 💡 Sağ üstteki sayfa numarası (`☰0`) → aktif sayfa 0'dasın.

### Adım 2 — Bağlantı Kur

**Yöntem A — Arduino + HC-05 ile:**

1. Telefon Ayarları → Bluetooth → **HC-05** eşleştir (PIN: `1234` veya `0000`)
2. EasyOLED'de **☰ menü** → **Bluetooth**
3. Listeden **HC-05** seç
4. Menü yazısı **yeşile** döner → bağlantı hazır

**Yöntem B — Arduino'suz (terminal ile):**

1. Play Store'dan **"Serial Bluetooth Terminal"** uygulamasını indir
2. Veya Arduino IDE'nin **Serial Monitor**'ünü kullan (USB üzerinden)
3. HC-05 simülasyonu için: bir ESP32 varsa onunla da test edebilirsin

> 💡 **İpucu:** Bluetooth bağlanmasa bile komutları göndermek için
> Serial USB Terminal uygulaması yeterlidir — HC-05 gerekmez.

### Adım 3 — İlk Komutu Gönder

Terminal uygulamasında (veya Arduino kodunda) şu satırı gönder:

```
TEXT,1,Merhaba EasyOLED,50,100,32,#FFFFFF,LEFT
```

**Beklenen sonuç:** Ekranda sol üstten **Merhaba EasyOLED** yazısı
görünür.

**Ne oldu?**

| Parametre | Değer | Anlamı |
|---|---|---|
| `TEXT` | — | Nesne tipi (metin) |
| `1` | ID | Benzersiz kimlik |
| `Merhaba EasyOLED` | İçerik | Gösterilecek metin |
| `50` | x | Sol kenardan 50 piksel |
| `100` | y | Üstten 100 piksel |
| `32` | Boyut | Yazı boyutu |
| `#FFFFFF` | Renk | Beyaz |
| `LEFT` | Hizalama | Sola hizalı |

### Adım 4 — Buton Ekle

Yazının altına bir buton ekleyelim:

```
BTN,2,Başla,50,200,150,50,#00AA00,#FFFFFF,20
```

**Beklenen sonuç:** Yeşil bir buton görünür.

⚠️ **Türkçe karakter uyarısı:** `Başla` yazdık — burada `ş` karakteri
**doğrudan gönderilemez**. Seri port 8-bit'tir. Bunun yerine **önek**
kullanmalıyız:

```
BTN,2,BaSS_la,50,200,150,50,#00AA00,#FFFFFF,20
```

**Sonuç:** Ekranda **Başla** yazısı görünür. `ss_` öneki otomatik `ş`'ye
çevrildi. Detaylar için → [Special Characters](Special-Characters).

### Adım 5 — Slider Ekle

Bir kaydırıcı ekleyelim:

```
SLIDER,3,50,300,300,40,0,100,50,#0088FF,#FFFFFF,#444444
```

**Beklenen sonuç:** Yatay mavi bir slider görünür, ortada (%50) konumlanır.

---

## 🎮 Etkileşim Testi

Şimdi nesnelerle etkileşime geçelim.

### Butona Bas

Ekranda butona **dokun**. Ne olur?

1. Buton kısa süre **basılı efekt** gösterir (rengi koyulaşır)
2. Seri porta şu mesaj gider:
   ```
   BTN_CLICK:0,2,Başla
   ```

**Format:** `BTN_CLICK:sayfa,id,etiket`

Arduino tarafında bunu şöyle yakalarsın:

```cpp
if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    
    if (msg.startsWith("BTN_CLICK:0,2,")) {
        // Başla butonuna basıldı!
        Serial.println("Basla tusu aktif");
    }
}
```

### Slider'ı Çek

Slider'ın topuzunu sağa-sola çek:

1. Topuz hareket eder
2. **300ms throttle** ile seri porta gönderilir:
   ```
   SLIDER_CHANGE:3:72
   ```
3. Parmak kalkınca **son değer kesin gönderilir**

**Format:** `SLIDER_CHANGE:id:değer`

---

## 🎯 İlk Projen — Uygulama Fikri

Şimdi öğrendiklerini birleştirelim: **Basit LED kontrol paneli.**

### Arduino Kodu

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);  // RX, TX
const int LED_PIN = 13;

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  pinMode(LED_PIN, OUTPUT);
  delay(500);
  
  // Panel nesnelerini oluştur
  bt.println("TEXT,1,LED Kontrol,80,50,36,#FFFFFF,CENTER");
  bt.println("BTN,2,Led Ac,80,150,200,60,#00AA00,#FFFFFF,24");
  bt.println("BTN,3,Led Kapat,80,250,200,60,#AA0000,#FFFFFF,24");
  bt.println("TEXT,4,Durum: Kapali,80,400,24,#FFFF00,CENTER");
}

void loop() {
  if (bt.available()) {
    String msg = bt.readStringUntil('\n');
    msg.trim();
    
    if (msg.startsWith("BTN_CLICK:0,2,")) {
      digitalWrite(LED_PIN, HIGH);
      bt.println("UPDATE,4,Durum: Acik");
      bt.println("SETSTATE,4,color,#00FF00");
    }
    else if (msg.startsWith("BTN_CLICK:0,3,")) {
      digitalWrite(LED_PIN, LOW);
      bt.println("UPDATE,4,Durum: Kapali");
      bt.println("SETSTATE,4,color,#FF0000");
    }
  }
}
```

### Nasıl Çalışıyor?

1. **Başlangıçta** Arduino 4 nesne oluşturur: başlık, iki buton, durum yazısı
2. **"Led Ac"** butonuna basılınca:
   - Arduino `BTN_CLICK:0,2,...` mesajını alır
   - LED'i yakar
   - Durum yazısını günceller + rengini yeşil yapar
3. **"Led Kapat"** butonuna basılınca:
   - LED söner
   - Durum yazısı kırmızıya döner

**Harika, ilk çalışan panelin hazır!** 🎉

---

## 🧠 Ne Öğrendin?

| Kavram | Örnek |
|---|---|
| Nesne oluşturma | `TEXT,1,...`, `BTN,2,...` |
| ID atama | Her nesneye benzersiz numara |
| Türkçe karakter | `ss_` = `ş`, `oo_` = `ö` |
| Etkileşim | Dokunma → Arduino'ya mesaj |
| Runtime güncelleme | `UPDATE,4,Yeni metin` |
| Kalıcı değişiklik | `SETSTATE,4,color,#00FF00` |

---

## 🚀 Sıradaki Adımlar

| Nereye Gitmek İstersin? | Sayfa |
|---|---|
| Tüm nesneleri öğren | [Objects](Objects) |
| Kontrol komutlarını öğren | [Controls](Controls) |
| Türkçe/emoji kodlama | [Special Characters](Special-Characters) |
| İleri özellikler (GROUP, LINK, TIMER) | [Advanced Features](Advanced-Features) |
| Hazır örnekler (VU, radyo, dashboard) | [Examples](Examples) |
| Sorun mu var? | [Troubleshooting](Troubleshooting) |

---

## 🎓 3 Dakikalık Video Rehberi

> 🎬 **Video demo yakında eklenecek.**

<!-- 
Video eklendiğinde:
[![Quick Start Video](thumbnail.png)](https://youtu.be/VIDEO_ID)
-->

---

## 💡 Sık Yapılan Hatalar

### ❌ "Komut gönderiyorum ama ekranda bir şey yok"

**Sebep:** Komut sonunda `\n` yok.

**Çözüm:** Arduino'da `bt.println()` kullan (satır sonu otomatik ekler).
Manuel terminalde **Enter** tuşuna bas.

### ❌ "Türkçe karakterler bozuk görünüyor"

**Sebep:** `ş` yerine `ss_` kullanmalısın.

**Çözüm:** `Başla` değil `BaSS_la` yaz. Detaylar →
[Special Characters](Special-Characters).

### ❌ "Butona bastım, Arduino'ya bir şey gelmiyor"

**Sebep:** Mesaj formatı uyuşmuyor.

**Çözüm:** Arduino'da serial print ile gelen mesajı ekrana yaz:
```cpp
if (bt.available()) {
    Serial.println(bt.readStringUntil('\n'));
}
```
Gelen mesajı gözle gör, kendi `startsWith` çağrınla karşılaştır.

### ❌ "Slider'ı çekince değer 5-5 artıyor"

**Sebep:** Throttle — çok sık gönderim engellenir.

**Çözüm:** Normaldir. Parmak kalkınca son değer **kesin** gönderilir.
Anlık hareketleri görmek için ekranda simge zaten senkron güncellenir.

---

## 🎯 Bir Sonraki Hedef

Bu sayfa **başlangıçtı.** Şimdi sıradaki adımlar:

1. **Birden fazla sayfa** kullan (`PAGE,1` ile geçiş)
2. **LINK** ile bir değeri başka sayfada göster
3. **GROUP** ile nesneleri organize et
4. **SAVE_SCENE** ile tasarımı kaydet
5. **LINKS** ile HTTP isteği yap

Detaylar → [Advanced Features](Advanced-Features)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Special Characters](Special-Characters)
- [Advanced Features](Advanced-Features)
- [Examples](Examples)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-03*