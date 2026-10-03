# Contributing

EasyOLED **açık kaynaklı** bir projedir ve her türlü katkıya açıktır.
İster hata bildir, ister yeni özellik ekle, ister wiki düzelt — hepsi
değerli.

Bu sayfa, katkı sürecini ve projenin iç yapısını açıklar.

---

## İçindekiler

- [Nasıl Katkı Yapılır?](#nasıl-katkı-yapılır)
- [Geliştirici Ortamı](#geliştirici-ortamı)
- [Proje Mimarisi](#proje-mimarisi)
- [Kod Standartları](#kod-standartları)
- [Yeni Nesne Ekleme Rehberi](#yeni-nesne-ekleme-rehberi)
- [Yeni Komut Ekleme Rehberi](#yeni-komut-ekleme-rehberi)
- [Pull Request Süreci](#pull-request-süreci)
- [Lisans ve Atıf](#lisans-ve-atıf)

---

## Nasıl Katkı Yapılır?

Dört yol var. Hangisi senin ilgi alanına uyuyorsa seç.

### 🐛 1. Hata Bildir (Bug Report)

Bir hata buldun mu? [GitHub Issues](https://github.com/Easyoled/easyoled/issues)
sayfasında yeni issue aç. **İyi bir hata raporu** şunları içerir:

- **Başlık:** Kısa ve net (örn. "Slider 0 konumundayken başlıyor")
- **Ortam:**
  - Android sürümü + cihaz modeli
  - EasyOLED sürümü (☰ → Hakkında)
  - Arduino modeli + HC-05/06 modülü
- **Adımlar:** "Şunu yap, sonra bunu yap..."
- **Beklenen:** "Şu olmalıydı"
- **Gerçekleşen:** "Ama bu oldu"
- **Ekran görüntüsü / log:** Mümkünse ekle

**Şablon:**
```markdown
**Ortam:**
- Cihaz: Samsung A52, Android 13
- EasyOLED: 3.0
- Arduino: Uno + HC-05

**Adımlar:**
1. Uygulamayı aç
2. `SLIDER,5,50,100,300,40,0,100,0` gönder
3. Slider'ı sağa çek

**Beklenen:** Değer artmalı
**Gerçekleşen:** Değer 0'da kalıyor
**Log:** SLIDER_CHANGE:5:0 gönderiliyor
```

### 💡 2. Özellik İste (Feature Request)

Yeni bir nesne, komut veya özellik mi istiyorsun? Issue aç ve şu
şablonu kullan:

```markdown
**Özellik:** Sesli komut desteği

**Kullanım senaryosu:**
Arduino'dan "motor çalıştı" mesajı gelince telefon
"Motor çalıştı" desin.

**Önerilen komut:**
SPEAK,text

**Alternatif çözümler düşündün mü?**
TTS zaten var ama otomatik tetiklenmiyor.
```

**Not:** Tüm özellik istekleri kabul edilmez. Şu kriterler önemli:

- **Genel kullanıma uygun mu?** (herkes kullanabilir mi)
- **Mevcut yapıyla uyumlu mu?**
- **Bakımı sürdürülebilir mi?**

### 📝 3. Dokümantasyon Düzelt

Bu wiki'yi düzenlemek **en kolay** katkı yoludur:

1. Herhangi bir wiki sayfasında sağ üstteki **Edit** butonuna bas
2. Değişikliği yap
3. **Save Page** → otomatik commit

**Nelere dikkat et:**
- Yazım hataları, dilbilgisi düzeltmeleri
- Yanlış/eksik örnekler
- Eksik parametre açıklamaları
- Kırık linkler

### 💻 4. Kod Katkısı (Pull Request)

Kod yazmak istiyorsan aşağıdaki [Geliştirici Ortamı](#geliştirici-ortamı)
ve [Pull Request Süreci](#pull-request-süreci) bölümlerine bak.

---

## Geliştirici Ortamı

### 📦 Gereksinimler

| Araç | Sürüm | Not |
|---|---|---|
| **Android Studio** | Ladybug (2024.2) veya üstü | [İndir](https://developer.android.com/studio) |
| **JDK** | 17 veya üstü | Android Studio ile gelir |
| **Kotlin** | 1.9.x | Projede tanımlı |
| **Gradle** | 8.x | Projede tanımlı |
| **Android SDK** | API 34 (target), API 23 (min) | SDK Manager'dan yükle |

### 🚀 İlk Kurulum

```bash
# 1. Repo'yu klonla
git clone https://github.com/Easyoled/easyoled.git
cd easyoled

# 2. Android Studio'da aç
# File → Open → easyoled klasörünü seç

# 3. Gradle senkronizasyonunu bekle
# (ilk seferde 2-5 dakika sürer)

# 4. Debug build
./gradlew assembleDebug

# 5. Cihaza yükle (USB debugging açık)
./gradlew installDebug
```

### 🧪 Test Etme

Projede **otomatik test yoktur** — manuel test önerilir:

1. APK'yı telefona kur
2. HC-05 simülasyonu için **Serial Bluetooth Terminal** kullan
3. Test komutlarını gönder, ekranda bekle
4. Farklı ekran boyutlarında test et

**Test komutları** için → [Examples](Examples) sayfasına bak.

---

## Proje Mimarisi

### 📂 Dosya Yapısı

```
easyoled/
├── app/src/main/java/com/mikrobotik/easyoled_ver_3/
│   ├── MainActivity.kt           → Ana aktivite, UI + event yönetimi
│   ├── BtManager.kt              → Bluetooth SPP bağlantısı
│   ├── CommandParser.kt          → Seri port komutlarını parse eder
│   ├── OledController.kt         → Sayfa + nesne yönetimi + çizim
│   ├── OledFileManager.kt        → Dosya I/O + SAF + font yükleme
│   ├── RenderManager.kt          → Dirty rect + render zamanlama
│   ├── SceneManager.kt           → SAVE_SCENE / RESTORE_SCENE
│   └── L.kt                      → Çoklu dil (TR/EN) çeviriler
├── app/src/main/res/
│   ├── layout/                   → XML layout dosyaları
│   ├── values/                   → String, color, style
│   └── mipmap/                   → Uygulama ikonları
├── commands.json                 → Komut referansı (makine okunabilir)
└── wiki/                         → Bu dokümantasyon
```

### 🧩 Ana Bileşenler

| Dosya | Rol | Sorumluluk |
|---|---|---|
| **MainActivity** | Orkestra şefi | Kullanıcı dokunma, gesture, menü, timer, radyo, TTS |
| **BtManager** | Seri iletişim | Bağlan, veri gönder/al, `@Synchronized sendData` |
| **CommandParser** | Tercüman | Ham string → `CommandResult` sealed class |
| **OledController** | Ressam | Sayfa listesi, nesne ekle/sil, canvas çiz, pivot sync |
| **OledFileManager** | Arşivci | SAF köprüsü, font yükle, scene yaz/oku |
| **RenderManager** | Zamanlayıcı | Dirty rect birleştir, `post()` ile partial render |
| **SceneManager** | Yedekleyici | Tüm sayfaları JSON'a yaz, geri yükle |

### 🔄 Komut Akışı

```
[Arduino] 
   │ bt.println("TEXT,1,Merhaba,50,100,32,#FFFFFF,LEFT")
   ▼
[HC-05] ─Bluetooth SPP─► [BtManager.onDataReceived]
   │
   ▼
[MainActivity.parseAndExecuteCommand]
   │
   ▼
[CommandParser.parse] → CommandResult.Add(TextObj)
   │
   ▼
[OledController.addObject] → pageObjects[page].add(obj)
   │
   ▼
[SceneManager.onObjectAdded] → scenePages[page].add(obj.clone())
   │
   ▼
[RenderManager.markDirty] → handler.postDelayed(frameRunnable)
   │
   ▼
[OledController.redrawRegion] → canvas.drawXXX
   │
   ▼
[BitmapDrawable] → ImageView.setImageDrawable
```

### 🎯 Kritik Kavramlar

| Kavram | Anlamı |
|---|---|
| **Dirty Rect** | Sadece değişen bölgeyi yeniden çizme — performans için |
| **Scene vs Page** | `pageObjects` canlı, `scenePages` kalıcı kopya |
| **CommandResult** | Sealed class — her komut tipi için ayrı alt sınıf |
| **SAF Köprüsü** | `OledFileManager.resolveFile()` — URI → cache File |
| **Timer** | `DCLOCK`, `ScrollText`, `Gif` gibi kendi timer'ı olan nesneler |
| **Pivot Sync** | Image'ın pivot'u bir Pixel'in konumuna bağlıysa otomatik güncelle |

---

## Kod Standartları

### 📝 Kotlin Konvansiyonları

- **Sınıf isimleri:** `PascalCase` → `OledController`, `BtManager`
- **Fonksiyonlar:** `camelCase` → `parseAndExecuteCommand()`
- **Sabitler:** `SCREAMING_SNAKE_CASE` → `SERIAL_MAX_BATCH`
- **Özel değişkenler:** `_prefix` → `_internalCounter`
- **Yorumlar:** `// ✅ YENİ:` veya `// 🔧 FIX:` ile başlat — commit
  geçmişini takip etmek için

### 📌 Girintileme ve Format

- **4 boşluk** girinti (tab değil)
- **120 karakter** satır sınırı
- **Kotlin kod stili:** Android Studio'nun default'u

### 📢 Commit Mesaj Formatı

```
<KATEGORİ>: <kısa açıklama>

<detaylı açıklama (opsiyonel)>

<referans issue (opsiyonel)>
```

**Kategoriler:**

| Kategori | Anlamı |
|---|---|
| `feat` | Yeni özellik |
| `fix` | Hata düzeltme |
| `docs` | Dokümantasyon |
| `refactor` | Kod düzenleme (davranış değişmez) |
| `perf` | Performans iyileştirme |
| `style` | Biçim düzeltme |
| `test` | Test ekleme |
| `chore` | Bakım (bağımlılık güncelleme vb.) |

**Örnekler:**
```
feat: NEEDLE nesnesi eklendi

- IBRE alias'ı eklendi
- UPDATE,id,angle ile runtime döndürme
- Scene save/restore desteği

Closes #42

---

fix: RadioListObj restore sonrası istasyon listesi boş geliyor

m3uFileName alanı artık JSON'a yazılıyor, restore'da dosyadan
yeniden okunuyor.

Fixes #58
```

### 🌳 Branch İsimleri

| Tip | Format | Örnek |
|---|---|---|
| Yeni özellik | `feature/<isim>` | `feature/needle-object` |
| Hata düzeltme | `fix/<isim>` | `fix/radio-restore` |
| Dokümantasyon | `docs/<isim>` | `docs/wiki-update` |
| Refactor | `refactor/<isim>` | `refactor/command-parser` |

---

## Yeni Nesne Ekleme Rehberi

Yeni bir nesne (örn. `SPEEDOMETER`) eklemek istiyorsan 6 adım:

### Adım 1 — `GraphicObject` alt sınıfı ekle

`OledController.kt` içinde `GraphicObject` sealed class'ının içine yeni
bir `class` ekle:

```kotlin
class SpeedometerObj(
    id: Int,
    var cx: Float,
    var cy: Float,
    val radius: Float,
    var currentValue: Float = 0f,
    val color: Int = Color.GREEN
) : GraphicObject(id) {

    override fun draw(canvas: Canvas, paint: Paint) {
        // Çizim kodları
        paint.reset()
        paint.isAntiAlias = true
        paint.color = color
        // ... canvas.drawCircle, drawArc, vb.
    }

    fun isTouched(tx: Float, ty: Float): Boolean {
        val dx = tx - cx
        val dy = ty - cy
        return dx * dx + dy * dy <= radius * radius
    }

    override fun clone(): GraphicObject = SpeedometerObj(
        id, cx, cy, radius, currentValue, color
    ).also { it.isVisible = this.isVisible }
}
```

**Kurallar:**
- `draw()` — nasıl çizileceğini söyler
- `isTouched()` — dokunma alanını bildirir
- `clone()` — kopya üretir (scene için **şart**)
- `var` alanlar `SETSTATE` ile değişebilir

### Adım 2 — `CommandParser.kt`'ye komut ekle

`when (cmd)` bloğuna yeni case ekle:

```kotlin
"SPEEDOMETER", "SPEEDO" -> {
    if (parts.size >= 5) {
        val id = parts[1].trim().toIntOrNull() ?: return CommandResult.Unknown
        val cx = parts[2].trim().toFloatOrNull() ?: 0f
        val cy = parts[3].trim().toFloatOrNull() ?: 0f
        val radius = parts[4].trim().toFloatOrNull() ?: 80f
        val currentValue = if (parts.size >= 6) parts[5].trim().toFloatOrNull() ?: 0f else 0f
        val color = if (parts.size >= 7) parseColor(parts[6].trim()) else Color.GREEN

        CommandResult.Add(
            GraphicObject.SpeedometerObj(id, cx, cy, radius, currentValue, color)
        )
    } else CommandResult.Unknown
}
```

### Adım 3 — `MainActivity.kt`'ye handler ekle

`when (val result = CommandParser.parse(command))` bloğuna `Add` case'i
zaten var. Ancak özel işlem gerekiyorsa (örn. timer başlatma) buraya
eklenir:

```kotlin
is CommandResult.Add -> {
    val obj = result.obj
    // ...
    // Speedometer için özel işlem (varsa)
    if (obj is GraphicObject.SpeedometerObj) {
        // ...
    }
    oledController.addObject(obj)
}
```

### Adım 4 — `SETSTATE` desteği

`OledController.createUpdatedObject()` içinde `when` bloğuna case ekle:

```kotlin
is GraphicObject.SpeedometerObj -> {
    val v = newValue.toFloatOrNull() ?: return oldObj
    clone.currentValue = v.coerceIn(0f, 300f)
}
```

**Not:** `clone()` + `mutate` yaklaşımı sayesinde tüm alanlar otomatik
korunur. Sadece **değişecek alanı** yazman yeter.

### Adım 5 — `MOVE` desteği

`OledController.applyMoveToObject()` içinde case ekle:

```kotlin
is GraphicObject.SpeedometerObj -> {
    obj.cx = newX
    obj.cy = newY
    true
}
```

### Adım 6 — `SceneManager` serialize/deserialize

`SceneManager.kt` içinde iki yere ekle:

**Serialize** (`serialize` fonksiyonu):
```kotlin
if (src is GraphicObject.SpeedometerObj) {
    return JsonObject().apply {
        addProperty("type", "SpeedometerObj")
        addProperty("id", src.id)
        addProperty("cx", src.cx)
        addProperty("cy", src.cy)
        addProperty("radius", src.radius)
        addProperty("currentValue", src.currentValue)
        addProperty("color", src.color)
        addProperty("isVisible", src.isVisible)
    }
}
```

**Deserialize** (`deserialize` fonksiyonundaki `when (type)`):
```kotlin
"SpeedometerObj" -> deserializeSpeedometerObj(obj)
```

Ve yardımcı fonksiyon:
```kotlin
private fun deserializeSpeedometerObj(obj: JsonObject): GraphicObject.SpeedometerObj {
    return GraphicObject.SpeedometerObj(
        id = obj.get("id").asInt,
        cx = obj.get("cx")?.asFloat ?: 0f,
        cy = obj.get("cy")?.asFloat ?: 0f,
        radius = obj.get("radius")?.asFloat ?: 80f,
        currentValue = obj.get("currentValue")?.asFloat ?: 0f,
        color = obj.get("color")?.asInt ?: android.graphics.Color.GREEN
    ).also {
        it.isVisible = obj.get("isVisible")?.asBoolean ?: true
    }
}
```

### Adım 7 — `commands.json`'a ekle

Wiki otomasyonu için `commands.json`'daki `objects` bölümüne ekle:

```json
"SPEEDOMETER": {
  "description": "...",
  "params": [ ... ],
  "update": [ ... ]
}
```

---

## Yeni Komut Ekleme Rehberi

Yeni bir **kontrol komutu** (örn. `BEEP`) eklemek 4 adım:

### Adım 1 — `CommandResult` sealed class'a ekle

`CommandParser.kt`'nin başında:

```kotlin
data class Beep(val frequency: Int, val durationMs: Int) : CommandResult()
```

### Adım 2 — Parser'a ekle

`when (cmd)` bloğuna:

```kotlin
"BEEP" -> {
    if (parts.size >= 3) {
        val freq = parts[1].trim().toIntOrNull() ?: 1000
        val dur = parts[2].trim().toIntOrNull() ?: 100
        CommandResult.Beep(freq, dur)
    } else CommandResult.Unknown
}
```

### Adım 3 — MainActivity'ye handler ekle

`when (val result = CommandParser.parse(command))` bloğuna:

```kotlin
is CommandResult.Beep -> {
    try {
        val toneGen = ToneGenerator(AudioManager.STREAM_MUSIC, 100)
        toneGen.startTone(ToneGenerator.TONE_PROP_BEEP, result.durationMs)
        btManager.sendData("ACK_OK:BEEP:${result.frequency}\n")
    } catch (e: Exception) {
        btManager.sendData("ERR:BEEP:${e.message}\n")
    }
}
```

### Adım 4 — `commands.json`'a ekle

`controls` bölümüne:

```json
"BEEP": {
  "description": "...",
  "params": [ ... ]
}
```

---

## Pull Request Süreci

### 🔧 Adım Adım

1. **Fork** et (sağ üstteki Fork butonu)
2. **Klonla:**
   ```bash
   git clone https://github.com/SENIN_KULLANICI_ADIN/easyoled.git
   cd easyoled
   git remote add upstream https://github.com/Easyoled/easyoled.git
   ```
3. **Branch aç:**
   ```bash
   git checkout -b feature/yeni-ozellik
   ```
4. **Kodla ve test et** (fiziksel cihazda)
5. **Commit:**
   ```bash
   git add .
   git commit -m "feat: yeni özellik eklendi"
   ```
6. **Push:**
   ```bash
   git push origin feature/yeni-ozellik
   ```
7. **PR aç** → GitHub'da "Compare & Pull Request" butonu

### ✅ PR Kontrol Listesi

PR açmadan önce:

- [ ] Kod **fiziksel cihazda test edildi**
- [ ] **Mevcut özellikler bozulmadı**
- [ ] **`commands.json`** güncellendi (yeni komut/nesne varsa)
- [ ] **Commit mesajları** standart formatta
- [ ] **Kod stili** uyumlu (4 boşluk, 120 karakter)
- [ ] **Yeni dosya** eklendiyse **dokümantasyon** eklendi
- [ ] **Test sahnesi** varsa PR açıklamasına eklendi

### 🎯 PR Açıklama Şablonu

```markdown
## Ne yapar?

[Kısa açıklama]

## Neden?

[Motivasyon — hangi sorunu çözer]

## Nasıl test edilir?

1. APK'yı kur
2. `SPEEDOMETER,10,200,200,80,0,#00FF00` gönder
3. Ekranda ibre görmelisin

## Ekran görüntüsü

[Varsa]

## Kontrol listesi

- [x] Fiziksel cihazda test edildi
- [x] Mevcut özellikler bozulmadı
- [x] commands.json güncellendi
- [x] Kod stili uyumlu

Closes #123
```

### 📝 İnceleme Süreci

1. **Otomatik kontrol** — GitHub Actions (varsa) derleme testi yapar
2. **Manuel inceleme** — Proje sahibi kodu inceler
3. **Tartışma** — Gerekirse ek değişiklik istenir
4. **Merge** — Onay sonrası `main` branch'e alınır
5. **Release** — Sürüm hazır olduğunda APK yayınlanır

---

## Lisans ve Atıf

**Katkı sağlayarak** aşağıdaki şartları kabul etmiş sayılırsın:

1. **Kodun CC BY-NC 4.0** ile lisanslanır (ana proje ile aynı)
2. **Ticari kullanım** için özel izin gerekir → easyoledproject@gmail.com
3. **Kaynak kod** her zaman açık kalır
4. **Yazarlık hakkı** — Katkı sağlayanlar `CONTRIBUTORS.md`'ye eklenir

Detaylar → [License](License)

---

## 🤔 Soruların mı Var?

- **Hata bildirim:** [GitHub Issues](https://github.com/Easyoled/easyoled/issues)
- **Özellik isteği:** [GitHub Issues](https://github.com/Easyoled/easyoled/issues)
- **Genel sorular:** [GitHub Discussions](https://github.com/Easyoled/easyoled/discussions)
- **Özel iletişim:** easyoledproject@gmail.com

---

## 🙏 Teşekkür

EasyOLED'e katkı sağlayan herkes projeyi daha iyi hale getiriyor.
Küçük bir yazım hatası düzeltmesi bile değerli.

**Katkı sağlayanlar** (alfabetik):

- *Henüz dış katkı yok — ilk sen ol!*

Katkı sağladığında bu listeye eklenirsin.

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Changelog](Changelog)
- [License](License)
- [Objects](Objects)
- [Controls](Controls)

---

*Son güncelleme: 2026-10-03*