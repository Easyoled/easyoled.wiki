# Özel Karakterler

EasyOLED, Türkçe karakterleri, emoji ve sembolleri destekler. Ancak
Arduino IDE'nin sürümüne ve kullandığın fontlara göre **3 farklı
yöntemden** birini seçmen gerekir.

Bu sayfa üç yöntemi, avantaj/dezavantajlarını ve her birinin örneklerini
içerir.

---

## 📋 Hızlı Karar Tablosu

| Yöntem | Ne zaman kullan? | Örnek |
|--------|------------------|-------|
| **1. UTF-8 doğrudan** | Arduino IDE 1.6+ + modern font | `"Merhaba Dünya"` |
| **2. Önek sistemi** | UTF-8 sorunluysa / garantili | `"Merhaba DUU_nya"` |
| **3. Unicode escape** | Emoji / özel sembol | `"Merhaba \u00DCnya"` |

> 💡 **Öneri:** Önce **1. yöntemi** dene. Çalışmazsa **2. yönteme** geç.
> Emoji veya nadir sembol için **3. yöntem** şart.

---

## 🌍 Yöntem 1 — UTF-8 Doğrudan Gönderim

Arduino IDE 1.6 ve üzeri UTF-8 destekler. Aşağıdaki gibi yazarsan
Türkçe karakterler doğrudan çalışır:

```cpp
bt.println("TEXT,1,Merhaba Dünya,50,100,32");
bt.println("TEXT,1,Sıcaklık: 25°C,50,150,24");
bt.println("TEXT,1,İstanbul Çok Güzel,50,200,24");
```

### ✅ Avantajları

- Kolay ve okunabilir
- Doğrudan Türkçe yaz
- Arduino IDE'de gözle görülür

### ❌ Dezavantajları

- **Bazı eski Arduino IDE sürümleri** UTF-8 göndermez
- **Seri monitör** farklı encoding gösterebilir
- **Kütüphane sorunu** olabilir (`SoftwareSerial`, `Serial` sürümü)

### ⚠️ Arduino IDE Ayarları

**1. Editör encoding kontrolü:**

Arduino IDE'de:
- **Dosya → Tercihler → Editör Dilini** UTF-8 yap
- Veya: **Dosya → Yeni** → UTF-8 olarak kaydet

**2. Kaydetme kontrolü:**

`.ino` dosyasının **UTF-8** olarak kaydedildiğinden emin ol. Windows
Notepad ile kaydediyorsan **"UTF-8"** seç (ANSI değil).

**3. Test:**

```cpp
bt.println("TEXT,1,Test: şğüöçıİ,50,100,24");
```

Ekranda **`Test: şğüöçıİ`** görünüyorsa yöntem çalışıyor.

### Neden Bazen Çalışmaz?

Bazı Arduino IDE sürümleri (özellikle **1.8.0 – 1.8.5 arası**) UTF-8
gönderirken **byte sırasını** bozar. Sonuç: "ş" yerine "ÅŸ" gibi
karakterler. Bu durumda **Yöntem 2**'ye geç.

---

## 🔤 Yöntem 2 — Önek Sistemi (Garantili)

Türkçe karakterleri **ASCII harflerle** temsil eder. EasyOLED parser'ı
bu önekleri otomatik tanır ve gerçek karaktere dönüştürür.

### Önek Tablosu

| Önek | Karakter | Örnek |
|------|----------|-------|
| `ss_` | ş | `baSS_arI` → başarı |
| `SS_` | Ş | `SS_eker` → Şeker |
| `oo_` | ö | `gOO_zl` → gözl |
| `OO_` | Ö | `OO_nder` → Önder |
| `cc_` | ç | `aCC_IK` → açık |
| `CC_` | Ç | `CC_ay` → Çay |
| `gg_` | ğ | `daGG_` → dağ |
| `GG_` | Ğ | `GG_azi` → Ğazi |
| `uu_` | ü | `gUU_n` → gün |
| `UU_` | Ü | `UU_skudar` → Üsküdar |
| `ii_` | ı | `kii_rmii_zii_` → kırmızı |
| `II_` | İ | `II_stanbul` → İstanbul |

> ⚠️ **Önek sonunda alt çizgi (`_`) unutulmamalı!** `SS_eker` doğru,
> `SSeker` yanlış.

### Kullanım Örnekleri

```cpp
// Basit
bt.println("TEXT,1,Merhaba DUU_nya,50,100,32");
//                              ↑ DÜnya

// Cümle
bt.println("TEXT,1,SS_imdi hava cok guzel,50,150,24");
//          ↑ Şimdi

// Karışık
bt.println("TEXT,1,II_stanbul'da hava 25CC_,50,200,24");
//          ↑ İstanbul            ↑ 25Ç

// Tüm harfler
bt.println("TEXT,1,ss_SS_oo_OO_cc_CC_gg_GG_uu_UU_ii_II_,50,250,24");
//          ↑ şŞöÖçÇğĞüÜıİ
```

### ✅ Avantajları

- **Her Arduino IDE sürümünde çalışır** (ASCII karakter)
- **Seri monitörde** bozulmaz
- **Kütüphane bağımsız**

### ❌ Dezavantajları

- Okunması zor (özellikle yoğun metin)
- Uzun string'lerde göz yorar
- IDE'de arama zorlaşır (`ş` aratamazsın, `ss_` aratmalısın)

### Ne Zaman Zorunlu?

- Arduino IDE sürümü **1.8.0 – 1.8.5** arasındaysa
- **Bazı Çin klonlu Arduino IDE** sürümleri
- **PlatformIO** eski sürümleri
- Seri monitörde Türkçe karakter sorunu varsa

---

## 🎨 Yöntem 3 — Unicode Escape

Herhangi bir Unicode karakteri `\uXXXX` formatıyla gönderir.
Emoji ve nadir semboller için **tek yol** budur.

### Türkçe Karakter Kodları

| Karakter | Unicode | Escape |
|----------|---------|--------|
| Ç | U+00C7 | `\u00C7` |
| ç | U+00E7 | `\u00E7` |
| Ğ | U+011E | `\u011E` |
| ğ | U+011F | `\u011F` |
| İ | U+0130 | `\u0130` |
| ı | U+0131 | `\u0131` |
| Ö | U+00D6 | `\u00D6` |
| ö | U+00F6 | `\u00F6` |
| Ş | U+015E | `\u015E` |
| ş | U+015F | `\u015F` |
| Ü | U+00DC | `\u00DC` |
| ü | U+00FC | `\u00FC` |

### Kullanım

```cpp
// Tek karakter
bt.println("TEXT,1,Merhaba \\u00DCnya,50,100,32");
//                              ↑ Ü

// Birçok karakter
bt.println("TEXT,1,\\u0130stanbul \\u00E7ok g\\u00FCzel,50,150,24");
//          ↑ İstanbul çok güzel
```

> ⚠️ **C++ string escape:** Arduino C++ olduğu için `\u` öncesinde
> **çift backslash** (`\\u`) kullanmalısın. Aksi halde C++ derleyicisi
> kendisi yorumlar ve bozar.

---

## 😀 Emoji Kullanımı

Emoji Unicode'da **tek karakter değil**, **iki kod noktası** (surrogate
pair) ile temsil edilir. Bu yüzden **iki escape** gerekir.

### Tek Emoji

```cpp
// 😀 (U+1F600)
bt.println("TEXT,1,Merhaba \\uD83D\\uDE00,50,100,32");

// ✅ (U+2705)
bt.println("TEXT,1,\\u2705 Basarili,50,150,24");

// ❌ (U+274C)
bt.println("TEXT,1,\\u274C Hata,50,200,24");
```

### Popüler Emoji Kodları

| Emoji | Unicode | Escape |
|-------|---------|--------|
| 😀 | U+1F600 | `\uD83D\uDE00` |
| 😊 | U+1F60A | `\uD83D\uDE0A` |
| 😢 | U+1F622 | `\uD83D\uDE22` |
| ❤️ | U+2764 U+FE0F | `\u2764\uFE0F` |
| ✅ | U+2705 | `\u2705` |
| ❌ | U+274C | `\u274C` |
| ⚠️ | U+26A0 U+FE0F | `\u26A0\uFE0F` |
| 🔥 | U+1F525 | `\uD83D\uDD25` |
| ⭐ | U+2B50 | `\u2B50` |
| 👍 | U+1F44D | `\uD83D\uDC4D` |
| 👎 | U+1F44E | `\uD83D\uDC4E` |
| ⚡ | U+26A1 | `\u26A1` |
| 🎵 | U+1F3B5 | `\uD83C\uDFB5` |
| 📡 | U+1F4E1 | `\uD83D\uDCE1` |
| 🔋 | U+1F50B | `\uD83D\uDD0B` |
| 🌡️ | U+1F321 U+FE0F | `\uD83C\uDF21\uFE0F` |
| 📊 | U+1F4CA | `\uD83D\uDCCA` |
| ⏰ | U+23F0 | `\u23F0` |
| 💡 | U+1F4A1 | `\uD83D\uDCA1` |
| 🚨 | U+1F6A8 | `\uD83D\uDEA8` |

> 💡 **Emoji listesi:** [unicode.org/emoji/charts](https://unicode.org/emoji/charts/full-emoji-list.html) — siteden istediğin emojiyi bulup "code points" sütunundan escape'i alabilirsin.

### Emoji Neden Bazen Görünmüyor?

**Emoji desteği font + Android sürümüne bağlıdır:**

| Durum | Sonuç |
|-------|-------|
| Font emoji içeriyor | ✅ Görünür |
| Font emoji içermiyor | ❌ Kutu (□) çıkar |
| Android 6-8 eski | ⚠️ Bazı yeni emojiler eksik |
| Android 9+ | ✅ Modern emoji desteği |

**Test:** `TEXT,1,Test: \uD83D\uDE00 \u2705 \u274C,50,100,32` — üç emoji de
görünüyorsa font destekliyor.

**Çözüm:** Emoji destekli font yükle (Noto Color Emoji, Google Emoji).
Ancak **renkli emoji desteği Android sürümüne bağlıdır** — EasyOLED
tek renk gösterir.

---

## 🔣 Sembol Karakterler

Sık kullanılan semboller:

| Sembol | Unicode | Escape |
|--------|---------|--------|
| ° (derece) | U+00B0 | `\u00B0` |
| ± (artı/eksi) | U+00B1 | `\u00B1` |
| × (çarpı) | U+00D7 | `\u00D7` |
| ÷ (bölü) | U+00F7 | `\u00F7` |
| µ (mikro) | U+00B5 | `\u00B5` |
| Ω (ohm) | U+03A9 | `\u03A9` |
| √ (karekök) | U+221A | `\u221A` |
| ∞ (sonsuz) | U+221E | `\u221E` |
| → (ok sağ) | U+2192 | `\u2192` |
| ← (ok sol) | U+2190 | `\u2190` |
| ↑ (ok yukarı) | U+2191 | `\u2191` |
| ↓ (ok aşağı) | U+2193 | `\u2193` |
| ↔ (çift ok) | U+2194 | `\u2194` |
| ⏵ (oynat) | U+23F5 | `\u23F5` |
| ⏸ (duraklat) | U+23F8 | `\u23F8` |
| ⏹ (durdur) | U+23F9 | `\u23F9` |
| ⏭ (ileri) | U+23ED | `\u23ED` |
| ⏮ (geri) | U+23EE | `\u23EE` |
| ☰ (hamburger menü) | U+2630 | `\u2630` |
| ⚙ (dişli) | U+2699 | `\u2699` |
| ♪ (nota) | U+266A | `\u266A` |
| ♫ (çift nota) | U+266B | `\u266B` |

### Kullanım

```cpp
// Sıcaklık
bt.println("TEXT,1,Sicaklik: 25\\u00B0C,50,100,32");
//                          ↑ °C

// Basınç
bt.println("TEXT,2,1013 hPa \\u2192 Yukseliyor,50,150,24");
//                    ↑ →

// Oynat
bt.println("TEXT,3,\\u23F5 Oynat,50,200,24");
//          ↑ ⏵
```

---

## 🩹 Mojibake Kurtarma (Otomatik)

EasyOLED, **eski ESP8266 kodlarından kalan bozuk karakterleri** otomatik
düzeltir. Bu sayede eski projelerin bozulmadan çalışır.

### Nasıl Çalışır?

Parser, gelen metinde aşağıdaki **mojibake çiftlerini** görürse otomatik
düzeltir:

| Bozuk | Düzeltilir |
|-------|-----------|
| `Ã§` | ç |
| `Ã‡` | Ç |
| `ÄŸ` | ğ |
| `ÄĞ` | Ğ |
| `Ä±` | ı |
| `Ä°` | İ |
| `Ã¶` | ö |
| `Ã–` | Ö |
| `ÅŸ` | ş |
| `ÅŞ` | Ş |
| `Ã¼` | ü |
| `Ãœ` | Ü |

### Nereden Geliyor?

Windows-1254 (Türkçe) veya Latin-9 encoding ile kaydedilmiş eski
kodlardan. UTF-8 tarafında okununca **mojibake** oluşur.

**Örnek bozuk gönderim:**
```cpp
// Eski kod (yanlış encoding)
bt.println("TEXT,1,Merhaba DÃ¼nya,50,100,32");
```

**EasyOLED parser'ında:**
```
DÃ¼nya → Dünya  (otomatik düzeltme)
```

### Ne Zaman Çalışmaz?

Mojibake kurtarma **sadece yaygın Türkçe çiftleri** için çalışır.
Farklı encoding (Korece, Arapça vb.) desteklenmez.

**Test:** Kodu UTF-8 olarak kaydet → mojibake oluşmaz → kurtarmaya gerek
kalmaz.

---

## 📝 Çok Satırlı Metin

Metinde `\n` (newline) kullanmak için:

### Arduino Kodu

```cpp
bt.println("TEXT,1,Satir 1\\nSatir 2\\nSatir 3,50,100,24");
```

**Çıktı:**
```
Satir 1
Satir 2
Satir 3
```

### Türkçe Karakter ile Kombine

```cpp
bt.println("TEXT,1,Sicaklik: 25\\u00B0C\\nNem: 65%\\nBasinc: 1013 hPa,50,100,24");
```

**Çıktı:**
```
Sicaklik: 25°C
Nem: 65%
Basinc: 1013 hPa
```

### Yeni Satır Önek Sistemi

`\\n` **çift backslash** ile — çünkü C++ derleyicisi `\n` yorumlar.

**Yanlış:**
```cpp
bt.println("TEXT,1,Satir 1\nSatir 2,50,100,24");   // ❌ C++'da tek \n olur
```

**Doğru:**
```cpp
bt.println("TEXT,1,Satir 1\\nSatir 2,50,100,24");  // ✅ Parser'a \n gider
```

---

## 🎯 Hangi Yöntemi Seçmeliyim?

### Karar Ağacı

```
Türkçe karakter göndereceksen:
  │
  ├─→ Arduino IDE 1.6+ mi?
  │     ├─ EVET → UTF-8 dene (Yöntem 1)
  │     │          ↓ Çalışmazsa
  │     │       Önek sistemi (Yöntem 2)
  │     │
  │     └─ HAYIR → Önek sistemi (Yöntem 2)
  │
Emoji göndereceksen:
  │
  └─→ Unicode escape (Yöntem 3) — tek yol

Sembol (°, ±, →) göndereceksen:
  │
  └─→ Unicode escape (Yöntem 3) — tek yol
```

### Pratik Öneri

| Proje Tipi | Önerilen |
|-----------|----------|
| **Modern Arduino IDE** + sade Türkçe | UTF-8 (Yöntem 1) |
| **Eski IDE** veya sorun çıkıyorsa | Önek (Yöntem 2) |
| **Emoji / sembol** kullanacaksan | Unicode (Yöntem 3) |
| **Karma proje** | Yöntem 1 + Yöntem 3 karışık |

### Hibrit Kullanım

Aynı projede **farklı yöntemleri** karıştırabilirsin:

```cpp
// Türkçe karakterler — önek sistemi
bt.println("TEXT,1,Sicaklik: 25\\u00B0C,50,100,32");
//                    ↑ Unicode       ↑ Unicode

bt.println("TEXT,2,Duurum: II_yi,50,150,24");
//                ↑ önek

// Emoji — Unicode
bt.println("TEXT,3,\\u2705 Aktif,50,200,24");
//          ↑ ✅
```

EasyOLED parser'ı **üçünü aynı anda** işleyebilir.

---

## 🔧 Font Uyumluluk Kontrolü

Bazı fontlar Türkçe karakterleri **desteklemez** — karakter yerine
kutu (□) çıkar.

### Test Yöntemi

```cpp
bt.println("TEXT,1,Test: ss_SS_oo_OO_cc_CC_gg_GG_uu_UU_ii_II_,50,100,24");
```

Ekranda **`Test: şŞöÖçÇğĞüÜıİ`** görünüyorsa font destekliyor.

### Destekleyen Fontlar

| Font | Türkçe | Emoji |
|------|:------:|:-----:|
| **Roboto** | ✅ | ⚠️ |
| **DejaVu Sans** | ✅ | ❌ |
| **Noto Sans** | ✅ | ⚠️ |
| **Noto Color Emoji** | ❌ | ✅ |
| **Arial** | ✅ | ⚠️ |
| **Verdana** | ✅ | ❌ |
| **Segoe UI** | ✅ | ⚠️ |
| **Consolas** | ✅ | ❌ |

> 💡 **Emoji için** ayrı bir font yüklemen gerekebilir. Türkçe + emoji
> ikisini birlikte destekleyen font nadirdir.

### Font Yükleme

Font dosyasını `fonts/` klasörüne koy, `font.txt`'ye ekle:

```
fonts/
├── font.txt
├── turkish_font.ttf       → 4 numara
└── emoji_font.ttf         → 5 numara
```

**font.txt:**
```
4,turkish_font.ttf
5,emoji_font.ttf
```

**Kullanım:**
```
TEXT,1,Türkçe Metin,50,100,24,...,4       # font=4
TEXT,2,Emoji 😀,50,150,24,...,5           # font=5
```

---

## 📊 Yöntem Karşılaştırma Tablosu

| Özellik | UTF-8 | Önek | Unicode |
|---------|:-----:|:----:|:-------:|
| Türkçe karakterler | ✅ | ✅ | ✅ |
| Emoji | ⚠️ | ❌ | ✅ |
| Semboller (°, ±) | ⚠️ | ❌ | ✅ |
| Arduino IDE 1.6+ | ✅ | ✅ | ✅ |
| Eski Arduino IDE | ⚠️ | ✅ | ✅ |
| Seri monitör uyumu | ⚠️ | ✅ | ⚠️ |
| Okunabilirlik | ✅ | ❌ | ⚠️ |
| Uzun metin | ✅ | ❌ | ⚠️ |
| Kısa metin | ✅ | ✅ | ✅ |

---

## 🎬 Gerçek Dünya Örneği

BMP280 sensöründen sıcaklık + basınç + nem gösteren kompakt bir panel:

```cpp
#include <SoftwareSerial.h>

SoftwareSerial bt(10, 11);

void setup() {
  Serial.begin(9600);
  bt.begin(9600);
  delay(500);

  // Başlık (önek sistemi ile Türkçe)
  bt.println("TEXT,1,SS_imdi Sens\\u00F6r Durumu,50,50,28,#FFFFFF,CENTER");

  // Sıcaklık (° sembolü Unicode)
  bt.println("TEXT,2,Sicaklik: \\u2014\\u00B0C,50,120,32,#FF8800,CENTER");
  bt.println("LINK,2,10,currentValue");

  // Nem (% sembolü normal ASCII)
  bt.println("TEXT,3,Nem: \\u2014%,50,180,32,#00AAFF,CENTER");
  bt.println("LINK,3,11,currentValue");

  // Basınç (hPa)
  bt.println("TEXT,4,Basinc: \\u2014 hPa,50,240,32,#FF00AA,CENTER");
  bt.println("LINK,4,12,currentValue");

  // Durum ikonu (emoji)
  bt.println("TEXT,5,\\u2705 Aktif,50,320,24,#00FF00,CENTER");
}

void loop() {
  // Sensör değerlerini oku ve gönder
  // ... (sensör kodu)
}
```

**Çıktı:**
```
┌────────────────────────────┐
│  Şimdi Sensör Durumu       │
│                            │
│  Sicaklik: 25°C            │
│  Nem: 65%                  │
│  Basinc: 1013 hPa          │
│                            │
│  ✅ Aktif                  │
└────────────────────────────┘
```

---

## 🆘 Sorun mu Var?

| Sorun | Çözüm |
|-------|-------|
| Türkçe karakter bozuk | Yöntem 2 (önek) kullan |
| Emoji görünmüyor | Emoji destekli font yükle |
| Kutu (□) çıkıyor | Font desteklemiyor, font değiştir |
| UTF-8 çalışmıyor | Arduino IDE'yi güncelle (1.8.13+) |
| Seri monitör bozuk | Bu ekran değil, PC tarafı sorunu — önemsiz |
| Mojibake görünüyor | EasyOLED otomatik düzeltir, ama tam değilse kaynak kod encoding'ini kontrol et |
| `\n` çalışmıyor | Çift backslash (`\\n`) kullan |

Detaylı sorun giderme → [Troubleshooting](Troubleshooting) · [FAQ](FAQ)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Objects](Objects)
- [Controls](Controls)
- [Examples](Examples)
- [Advanced Features](Advanced-Features)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

## 🔗 Dış Kaynaklar

- **[Unicode Character Table](https://unicode-table.com/)** — karakter kodları
- **[Emoji List](https://unicode.org/emoji/charts/full-emoji-list.html)** — tüm emojiler
- **[Google Noto Fonts](https://fonts.google.com/noto)** — Türkçe + emoji fontlar

---

*Son güncelleme: 2026-10-17*