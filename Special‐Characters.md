# Special Characters

EasyOLED, Türkçe karakterleri, emoji'leri ve özel sembolleri **seri porttan**
alırken özel bir kodlama kullanır. Bu sayfa **her metin komutunu** etkiler —
`TEXT`, `TEXT` ile birlikte `BTN`, `LISTBOX`, `COMBOBOX`, `SCROLL_TEXT`,
`TRISTATE` etiketleri, `ALARM_MESSAGE` başlık/metni, `MESSAGE` butonları.

> ⚠️ **Bu sayfayı okumadan Türkçe metin göndermeyin.** Yanlış kodlama
> bozuk karakterlere (``, `ÅŸ`, `Ã¼`) yol açar.

---

## 🤔 Neden Özel Kodlama Gerekli?

Arduino seri port **8-bit** veri gönderir. Türkçe karakterler ve emoji
ise Unicode tablosunda **8 bitten fazlasını** gerektirir:

| Karakter | Unicode | Byte Sayısı | Sorun |
|---|---|---|---|
| `A` (İngilizce) | U+0041 | 1 byte | ✅ Sorunsuz |
| `ö` | U+00F6 | 2 byte (UTF-8) | ❌ HC-05 8-bit'te gönderemez |
| `ş` | U+015F | 2 byte (UTF-8) | ❌ Aynı sorun |
| `Ω` (Ohm) | U+03A9 | 2 byte | ❌ Aynı |
| `😀` | U+1F600 | 4 byte | ❌ Kesinlikle gönderilemez |

Bu yüzden EasyOLED **alternatif kodlama** kabul eder. Komutta ASCII
karakterler kullanılır, uygulama bunları gerçek karaktere çevirir.

---

## 📚 3 Yöntem — Hangisini Kullanmalı?

| Yöntem | Kolaylık | Kapasite | Önerilen mi? |
|---|---|---|---|
| **Türkçe önek** (`oo_`, `ss_`) | ⭐⭐⭐ | Sadece Türkçe | ✅ Sık kullanılan |
| **Unicode escape** (`\uXXXX`) | ⭐⭐ | Her karakter | ✅ Emoji/sembol için |
| **Doğrudan UTF-8** | ⭐⭐⭐⭐ | — | ⚠️ Bozulabilir |

**Altın kural:** Sık kullanılan Türkçe harfler için **önek**, geri kalan
her şey için (emoji, matematiksel semboller, uzak diller) **Unicode**.

---

## 🇹🇷 Yöntem 1 — Türkçe Önekler

Küçük kodlar (2-3 harfli) ile Türkçe karakterler yazılır.

### Tam Liste

| Yaz | Anlamı | Örnek Giriş | Sonuç |
|---|---|---|---|
| `ss_` | `ş` (küçük) | `baSS_lass_tss_` | `başlaşt` |
| `SS_` | `Ş` (büyük) | `SS_eker` | `Şeker` |
| `oo_` | `ö` (küçük) | `gOO_zel`* | `gözel` |
| `OO_` | `Ö` (büyük) | `OO_nder`* | `Önder` |
| `cc_` | `ç` (küçük) | `saaCC_l`* | `saçl` |
| `CC_` | `Ç` (büyük) | `CC_anakkale` | `Çanakkale` |
| `gg_` | `ğ` (küçük) | `daGG_`* | `dağ` |
| `GG_` | `Ğ` (büyük) | `GG_azi` | `Ğazi` |
| `uu_` | `ü` (küçük) | `gUU_zel`* | `güzel` |
| `UU_` | `Ü` (büyük) | `UU_skudar` | `Üsküdar` |
| `ii_` | `ı` (noktasız küçük) | `kii_rmii_zii_` | `kırmızı` |
| `II_` | `İ` (noktalı büyük) | `II_stanbul` | `İstanbul` |

*Örneklerde `O` yerine `OO_` yazılır ama karışıklık olmasın diye burada
büyük harfle gösterdim. Gerçek komutta küçük harf kullanılır.

### Örnek Komutlar

```c
// "Çağrı" yaz
bt.println("TEXT,1,CC_agg_rII_,100,200,32,#FFFFFF,LEFT");

// "Şişli" başlıklı buton
bt.println("BTN,5,SS_iiSS_li,50,50,120,40,#FFFFFF");

// "İstanbul" + "Üsküdar" + "Çengelköy"
bt.println("LISTBOX,10,50,50,200,150,II_stanbul|UU_skudar|CC_engelkOO_y");
```

### ⚠️ Dikkat Edilecekler

1. **Önek sonunda `_` (underscore) VAR.** `oo` yazmak = bozuk, `oo_` = doğru.
2. **Büyük/küçük harf farklıdır.** `ss_` ≠ `SS_`.
3. **Önek ortada da çalışır:** `Merhaba dOO_nya` → `Merhaba dönya`.
4. **Önek yoksa ASCII kalır:** `Merhaba` → `Merhaba` (aynı).

---

## 🌍 Yöntem 2 — Unicode Escape (`\uXXXX`)

Herhangi bir Unicode karakteri `\uXXXX` formatıyla gönderilir. `XXXX`
4 haneli **hexadecimal** koddur.

### Nasıl Çalışır?

Kod bloğu **iki karakter** olarak gönderilir: `\` (backslash) + `u` + 4 hex.
EasyOLED bunu okur, gerçek karaktere çevirir.

### Örnekler

| Karakter | Unicode Kodu | Arduino Komutu |
|---|---|---|
| `Ω` (Ohm) | U+03A9 | `TEXT,1,\\u03A9,100,200,32` |
| `°` (Derece) | U+00B0 | `TEXT,1,25\\u00B0C,100,200,32` |
| `µ` (Mikro) | U+00B5 | `TEXT,1,5\\u00B5A,100,200,32` |
| `√` (Kare kök) | U+221A | `TEXT,1,\\u221A2,100,200,32` |
| `→` (Ok) | U+2192 | `TEXT,1,A\\u2192B,100,200,32` |
| `π` (Pi) | U+03C0 | `TEXT,1,\\u03C0=3.14,100,200,32` |
| `♥` (Kalp) | U+2665 | `TEXT,1,\\u2665,100,200,32` |
| `★` (Yıldız) | U+2605 | `TEXT,1,\\u2605,100,200,32` |

### Arduino C++ Özel Notu

C++ string içinde backslash **özel karakterdir**. Bu yüzden **çift
backslash** gerekir:

```c
// YANLIŞ - C++ derleyicisi \u'yu escape sanır
bt.println("TEXT,1,\u03A9,100,200,32");

// DOĞRU - çift backslash ile gerçek \u gönderilir
bt.println("TEXT,1,\\u03A9,100,200,32");
```

### Unicode Kodu Nereden Bulunur?

- **unicode-table.com** → karakteri ara, `U+XXXX` kodunu kopyala
- **Windows:** `Win + .` (nokta) → emoji klavyesi açılır
- **Google:** "ohm sign unicode" gibi ara

---

## 😀 Yöntem 3 — Emoji ve Semboller

Emoji'ler Unicode'un **BMP dışı** bölgesindedir (U+10000 ve üstü). Bu
yüzden **iki `\u` bloğu** gerekir: surrogate pair.

### Örnek Emoji Kodları

| Emoji | Kod | Arduino Komutu |
|---|---|---|
| 😀 | `\uD83D\uDE00` | `TEXT,1,\\uD83D\\uDE00,100,200,32` |
| ❤️ | `\u2764\uFE0F` | `TEXT,1,\\u2764\\uFE0F,100,200,32` |
| 🔥 | `\uD83D\uDD25` | `TEXT,1,\\uD83D\\uDD25,100,200,32` |
| ⚡ | `\u26A1` | `TEXT,1,\\u26A1,100,200,32` |
| ⚠️ | `\u26A0\uFE0F` | `TEXT,1,\\u26A0\\uFE0F,100,200,32` |
| ✅ | `\u2705` | `TEXT,1,\\u2705,100,200,32` |
| ❌ | `\u274C` | `TEXT,1,\\u274C,100,200,32` |

> 💡 **Emoji kodlarını bulmak zor mu?** Unicode escape'in dezavantajı:
> karmaşık kodlar. Sık kullandığın sembolleri **bir kez** öğrenip
> `#define` ile sabitle:

```c
#define EMOJI_FIRE  "\\uD83D\\uDD25"
#define EMOJI_HEART "\\u2764\\uFE0F"
#define EMOJI_CHECK "\\u2705"

// Kullanım
bt.print("TEXT,1,");
bt.print(EMOJI_FIRE);
bt.println(",100,200,32");
```

---

## 🔄 Yöntem 4 — Legacy Mojibake (Otomatik Kurtarma)

Bazı eski ESP8266 / Arduino kodları UTF-8'i **Latin-1 gibi** gönderir.
Bu durumda `ö` = `Ã¶` olarak bozulur. EasyOLED bunu **otomatik kurtarır**.

| Bozuk | Doğru | Nasıl Olur? |
|---|---|---|
| `Ã¶` | `ö` | UTF-8 `ö` = 0xC3 0xB6 → Latin-1 `Ã¶` |
| `Ã¼` | `ü` | UTF-8 `ü` = 0xC3 0xBC |
| `ÅŸ` | `ş` | UTF-8 `ş` = 0xC5 0x9F |
| `Ã§` | `ç` | UTF-8 `ç` = 0xC3 0xA7 |
| `Ä±` | `ı` | UTF-8 `ı` = 0xC4 0xB1 |
| `ÄŸ` | `ğ` | UTF-8 `ğ` = 0xC4 0x9F |

> ⚠️ **Bunu bilerek kullanma.** Sadece eski kodlardan gelen veriyi
> kurtarmak için var. Yeni kod yazıyorsan **Yöntem 1 veya 2** kullan.

---

## ✅ Test Yöntemi

Türkçe karakter kodlaması çalışıyor mu? Arduino'ya şu komutu gönder:

```c
bt.println("TEXT,1,Test: OO_ ss_ SS_ CC_ UU_ II_ ,50,100,24");
```

**Beklenen ekran:**
```
Test: Ö ş Ş Ç Ü İ
```

**Bozuk çıkarsa:**
- `Test: OO_ ss_ ...` → Kodlama çalışmıyor (yazılım sorunu)
- `Test: Ã– ÅŸ ÅŞ Ã‡ ...` → Mojibake kurtarma devrede (kabul edilebilir)
- `Test: ? ? ? ? ...` → Font Türkçe karakterleri desteklemiyor

---

## 🎯 Hızlı Referans

| Ne Yazacaksın | Ne Göndereceksin |
|---|---|
| `Merhaba dünya` | `Merhaba dUU_nya` |
| `Çağrı` | `CC_agg_rII_` |
| `Şişli` | `SS_iiSS_li` |
| `İstanbul` | `II_stanbul` |
| `Ω` | `\\u03A9` |
| `°C` | `\\u00B0C` |
| `😀` | `\\uD83D\\uDE00` |
| `⚠️` | `\\u26A0\\uFE0F` |
| Yeni satır | `\\n` (2 karakter) |

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Advanced-Features](Advanced-Features)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-03*