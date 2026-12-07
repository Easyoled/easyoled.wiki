# EasyOLED Design

**EasyOLED Design**, EasyOLED panellerini **PC'de tasarlamak** için kullanılan masaüstü programdır.

📥 **[Son Sürümü İndir](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design_v1_5_0)** ← Rolling tag

---

## 🎯 Neden Design Kullanmalıyım?

EasyOLED'in felsefesi **iş bölümü** üzerine kuruludur:

| Görev | Kim Yapar? | Nerede Yapılır? |
|-------|-----------|-----------------|
| **Tasarım** (nesne yerleştirme) | Sen | **EasyOLED Design** (PC) |
| **Veri** (sensör değeri, buton) | Arduino/ESP32 | Arduino kodu |
| **Görüntüleme** (ekrana çizim) | EasyOLED | Telefon |

Geleneksel ekranlarda (OLED, TFT, Nextion) **her şey Arduino'da** yapılırdı:

```
❌ Eski yöntem:
Arduino → Kütüphane (Adafruit_SSD1306) → I2C → Ekran
   ↑ Hem tasarım hem veri burada
```

EasyOLED'de iş bölümü vardır:

```
✅ EasyOLED yöntemi:
Tasarım:  EasyOLED Design (PC) → JSON → Telefon
Veri:     Arduino → Serial → EasyOLED → Ekran
                    ↑ Sadece UPDATE
```

**Sonuç:** Arduino **UNO'nun 2 KB RAM'i bile yeterli** — çünkü hiçbir görsel veri tutulmaz.

---

## 📥 Kurulum

### Gereksinimler

| | |
|---|---|
| **İşletim Sistemi** | Windows 7/10/11 (64-bit) |
| **Bluetooth** | Dahili veya USB dongle |
| **Diğer** | .NET Framework (genellikle hazır) |

### Adımlar

1. **[Son sürümü indir](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design_v1_5_0)**
2. `.zip` dosyasını bir klasöre çıkart
3. `EasyOLED_Design.exe` dosyasına çift tıkla
4. Windows SmartScreen uyarısı çıkarsa → **"Yine de çalıştır"**

---

## 🚀 Hızlı Başlangıç

### 1. Telefonu Bağla

1. Telefonda **EasyOLED'i aç**
2. HC-05 Bluetooth modülünü eşleştir (telefon Ayarları → Bluetooth)
3. Telefonda **☰ Menü → Bluetooth Bağlantısı → HC-05 seç**
4. Menü rengi **yeşile** dönsün

### 2. Design'ı PC'de Aç

1. `EasyOLED_Design.exe` çalıştır
2. **"Bağlan"** butonuna bas
3. PC'nin Bluetooth cihaz listesinden **telefonunu seç**
4. Bağlantı kurulunca **"Bağlı"** yazısı görünür

> 💡 **İpucu:** Arduino kartı olmadan bile bağlanabilirsin. Design doğrudan telefonla konuşur — Arduino araya girmez.

### 3. İlk Panelini Yap

1. Sol panelden nesne seç (örn. **TEXT**)
2. Canvas'a sürükle
3. Sağ panelden parametreleri ayarla (ID, pozisyon, renk...)
4. **"Gönder"** butonuna bas → telefonda anında görünür

### 4. Kaydet

1. **File → Save As** → `panel.json`
2. Bu dosyayı telefona kopyala (`oledresim/panel.json`)
3. Arduino'dan: `RESTORE_SCENE,0` veya dosya adına göre

---

## 🎨 Nesne Yerleştirme

Her nesnenin **benzersiz bir ID**'si olmalı. Bu ID'ler Arduino'da kullanılır:

| Nesne | Örnek ID | Arduino Kullanımı |
|-------|----------|-------------------|
| Thermometer | 10 | `UPDATE,10,22.5` |
| Text (değer) | 20 | `LINK,20,10,currentValue` |
| Button | 30 | `BTN_CLICK:0,30,...` |
| MediaPlayer | 201 | `MP_PLAY,201` |

### ID Aralığı Önerisi

| Sayfa | ID Aralığı |
|-------|------------|
| Sayfa 0 | 1-99 |
| Sayfa 1 | 100-199 |
| Sayfa 2 | 200-299 |
| Sayfa 3 | 300-399 |
| ... | ... |

Bu sayede ID çakışması olmaz.

---

## 🔗 LINK Kurma

TEXT'in bir nesneyi otomatik takip etmesi için **LINK** kullan:

**Design'da:**
1. TEXT nesnesi seç
2. Sağ panelde **"LINK"** bölümü
3. Hedef nesneyi seç (örn. THERM id=10)
4. Property seç: `currentValue`
5. **Uygula**

**Arduino'da:** Sadece hedefi güncelle:
```cpp
bt.println("UPDATE,10,22.5");   // TEXT id=20 otomatik güncellenir
```

---

## 💾 Kaydetme ve Telefona Aktarma

### Design'da Kaydet

- **File → Save** → `proje.json`

### Telefona Aktar

**Yol A — USB kablo:**
```bash
adb push proje.json /sdcard/oledresim/
```

**Yol B — Manuel:**
1. `proje.json`'u telefona kopyala (e-posta, cloud, USB)
2. `oledresim/` klasörüne taşı

### Telefonda Yükle

Arduino'dan:
```cpp
bt.println("RESTORE_SCENE,0");
```

Veya manuel: **☰ Menü → Sahne Geri Yükle → slot 0**

---

## 🔌 Canlı Test (Arduino'suz)

Design'ın en güçlü özelliği — **Arduino olmadan** test:

1. Design'da nesne oluştur
2. **"Gönder"** bas → telefonda anında görünür
3. Parametre değiştir → tekrar gönder → canlı dene
4. Beğendiğinde JSON'a kaydet

**Faydası:**
- Arduino'ya kod yükleme bekleme yok
- Anlık geri bildirim
- Hata ayıklama hızlı

---

## ⚠️ Sık Karşılaşılan Sorunlar

| Sorun | Çözüm |
|-------|-------|
| Design telefonu görmüyor | Telefonda Bluetooth açık mı? HC-05 eşleştirilmiş mi? |
| Bağlantı kopuyor | HC-05'i yeniden başlat, telefonu yakın tut |
| Gönderilen nesne görünmüyor | ID çakışması var mı? (aynı ID iki farklı nesnede) |
| Türkçe karakter bozuk | Design UTF-8 desteği var — yeni sürümü indir |
| Kaydedilen JSON açılmıyor | v1.0 uyumlu mu kontrol et (v2.0+ gerekebilir) |

---

## 📚 İlgili Sayfalar

- [Home](Home)
- [Quick Start](Quick-Start)
- [Objects](Objects)
- [Controls](Controls)
- [Examples](Examples)
- [Advanced Features](Advanced-Features)

---

## 🔗 Dış Bağlantı

📥 **[Design İndir (rolling tag)](https://github.com/Easyoled/easyoled/releases/tag/EasyOLED_Design_v1_5_0)**

---

*Son güncelleme: 2026-10-17*