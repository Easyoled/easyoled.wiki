# İleri Seviye Özellikler

Bu sayfa EasyOLED'in **temel nesne/komut kullanımının ötesindeki**
yeteneklerini bir arada anlatır. Her bölüm bağımsızdır — ihtiyacın olanı
seçip okuyabilirsin.

> 💡 **Temel referans için:** [Objects](Objects) (nesneler) · [Controls](Controls) (komutlar) · [Events](Events) (Arduino'ya giden mesajlar)

---

## İçindekiler

- [🔗 LINK — Otomatik Değer Bağlama](#-link--otomatik-değer-bağlama)
- [📦 GROUP — Nesne Gruplama](#-group--nesne-gruplama)
- [🎨 ICON — Çok Durumlu İkon](#-icon--çok-durumlu-i̇kon)
- [⏱️ TIMER — Zamanlanmış Komutlar](#️-timer--zamanlanmış-komutlar)
- [🌐 LINKS — HTTP Aracısı](#-links--http-aracısı)
- [📡 PROVIDER — ContentProvider Köprüsü](#-provider--contentprovider-köprüsü)
- [🚨 ALARM_MESSAGE — Sensör Alarmları](#-alarm_message--sensör-alarmları)
- [🔊 VU Metre — Internal Visualizer](#-vu-metre--internal-visualizer)
- [🎵 MediaPlayer + VU Entegrasyonu](#-mediaplayer--vu-entegrasyonu)
- [📡 Telefon Sensörleri (v3.5)](#-telefon-sensörleri-v35)
- [💾 SAF + SAVE/RESTORE Derinlemesine](#-saf--saverestore-derinlemesine)
- [⚡ Sayfa Bazlı Render Optimizasyonu (v3.5)](#-sayfa-bazlı-render-optimizasyonu-v35)
- [🌤️ Hava Durumu Entegrasyonu](#️-hava-durumu-entegrasyonu)
- [🔤 Türkçe Karakter ve Unicode Escape](#-türkçe-karakter-ve-unicode-escape)
- [🎯 En İyi Pratikler](#-en-i̇yi-pratikler)

---

## 🔗 LINK — Otomatik Değer Bağlama

**LINK**, bir nesnenin değerini **Text** nesnesine **otomatik** bağlar.
Bağlı Text, hedef nesnenin değeri değiştikçe **kendiliğinden güncellenir** —
Arduino'dan ekstra komut göndermeye gerek kalmaz.

### Ne Zaman Kullanılır?

- Slider değerini ekranda göstermek istiyorsun
- Potansiyometre değerini dijital gösterge olarak yaz
- Battery seviyesini yüzde olarak metin olarak göster
- Switch / Radio / TriState state'ini okunabilir metin olarak göster

### Temel Kullanım

```
LINK,<textId>,<targetId>,<property>
```

| Parametre | Açıklama |
|-----------|----------|
| `textId` | Hangi TextObj güncellenecek |
| `targetId` | Hangi nesneyi izleyecek |
| `property` | İzlenecek alan |

**Property seçenekleri:**

| Property | Kaynak Nesne | Değer |
|----------|--------------|-------|
| `currentValue` | Slider, POT, Gauge, Progress, Therm, Ruler, RectRnd | Sayı |
| `currentLevel` | Battery | 0..totalSegments |
| `state` | Switch, Radio, TriState | 0/1/2 |
| `text` | Text | metin |
| `label` | Circle, Triangle, Button | metin |

### Örnek 1 — Slider Değerini Göster

```
# Slider oluştur (id 5)
SLIDER,5,100,200,300,40,0,100,50,#0000FF,#FFFFFF,#808080,0

# Değeri gösterecek Text (id 10)
TEXT,10,50,50,20,#FFFFFF,CENTER,1,1

# Bağla
LINK,10,5,currentValue
```

**Sonuç:** Slider çekildiğinde Text **otomatik** değişir. Arduino'ya
ekstra `UPDATE,10,..` göndermene gerek yok.

### Örnek 2 — Sıcaklık Birimi Ekle

```
TEXT,10,Sıcaklık: 0 C,100,50,24,#FFFFFF,LEFT
LINK,10,5,currentValue
```

Slider değeri 25 olduğunda Text "Sıcaklık: 25 C" olur — **elle** yazma
zorunluluğu kalkar.

### Çoklu Bağlama

Aynı Text'i birden fazla nesneye bağlarsan **son eklenen** geçerli olur.
Farklı Text'ler için farklı LINK kur:

```
LINK,10,5,currentValue    # Text 10 → Slider 5
LINK,11,6,currentLevel    # Text 11 → Battery 6
LINK,12,7,state           # Text 12 → Switch 7
```

### Bağlama Kaldırma

LINK'i kaldırmak için Text id'yi **başka** bir LINK'te hedef olarak
kullan veya Text'i sil. Doğrudan "unlink" komutu yoktur.

### Sayfa Bağımsız Çalışır

v3.5'te LINK, **sayfa bağımsız** çalışır. Slider bir sayfadaysa, Text
başka bir sayfadaysa **yine de** güncellenir. Kullanıcı Text'in sayfasına
geldiğinde güncel değeri görür.

---

## 📦 GROUP — Nesne Gruplama

**GROUP**, birden fazla nesneyi **tek bir kap** altında toplar. Grup
taşındığında, çocuklar (child) birlikte hareket eder.

### Ne Zaman Kullanılır?

- Panel bölümü oluştur (başlık + buton + slider bir arada)
- Karmaşık arayüzü tek parça gibi taşı
- Aynı anda birden fazla nesneye tek tıkla aksiyon bağla

### Temel Kullanım

```
GROUP,<id>,<x>,<y>,<bgColor>,<alpha>
```

**Örnek:**
```
GROUP,100,50,50,#000000,0.5
```

Bu noktadan sonra `GROUP_ADD` ile çocuk ekleyebilirsin:

```
GROUP_ADD,100,TEXT,1,Panel Başlığı,60,60,20,#FFFFFF
GROUP_ADD,100,BTN,2,Kapat,60,90,100,40,#CC0000
GROUP_ADD,100,SLIDER,3,60,150,200,40,0,100,50
```

### Koordinat Sistemi

**ÖNEMLİ:** Çocukların koordinatları **grup içinde** değil, **canvas
üzerinde** belirtilir. Grup taşınınca, çocukların konumları **offset**
olarak güncellenir.

Grup başlangıç noktası `(50, 50)` → taşındığında `(100, 100)`:

- Grup içindeki tüm çocuklar `+50, +50` kayar

### Grup Aksiyonu

Gruba `action` vererek **tıklama ile komut** çalıştırabilirsin:

```
GROUP,100,50,50,#000000,0.5,PAGE,+1
```

Gruba tıklandığında `PAGE,+1` **çalışır** ve Arduino'ya
`GROUP_CLICK:100` mesajı gider.

### Grup Yönetimi

| Komut | Ne yapar? |
|-------|-----------|
| `GROUP_ADD,<gid>,<childType>,<params>` | Gruba çocuk ekler |
| `GROUP_REMOVE,<gid>,<childId>` | Çocuğu çıkarır |
| `GROUP_MOVE,<gid>,<x>,<y>` | Grubu taşır (kalıcı) |
| `GROUP_BGCOLOR,<gid>,<color>,<alpha>` | Arka plan değiştirir |

### Yeniden Boyutlandırma

Grup boyutu (`width`, `height`) **otomatik** hesaplanır:
- Çocuk eklendiğinde → yeniden hesaplanır
- Çocuk çıkarıldığında → yeniden hesaplanır

**Not:** Grup boyutunu elle ayarlamak için komut yoktur.

### Örnek — Küçük Bir Panel

```
# Grup kabı
GROUP,100,20,20,#222222,0.8

# Başlık
GROUP_ADD,100,TEXT,1,Sensör Paneli,30,30,22,#FFFFFF,LEFT,1,1

# Sıcaklık göstergesi
GROUP_ADD,100,THERM,2,80,60,30,120,0,100,45,#FF0000,0,#FFFFFF,-1,1

# Ayar düğmesi
GROUP_ADD,100,SLIDER,3,140,80,200,40,0,100,45

# Kapatma butonu
GROUP_ADD,100,BTN,4,Kapat,140,150,120,45,#CC0000,#FFFFFF,18
```

**Sonuç:** Panel tek parça gibi taşınır — `GROUP_MOVE,100,200,200`
dediğinde tüm içerik birlikte hareket eder.

### Sınırlamalar

- İç içe grup (nested group) **desteklenmez**
- Grup içindeki nesneler **ayrı** id'lere sahip olmalı (çakışmamalı)
- Grup içindeki child'ları tek tek `UPDATE` edebilirsin (id ile)

---

## 🎨 ICON — Çok Durumlu İkon

**ICON** (MultiStateIcon), **tek bir id ile birden fazla resmi** yönetir.
Aktif resim `UPDATE` komutuyla değiştirilir.

### Ne Zaman Kullanılır?

- Fan hızı göstergesi (yavaş/orta/hızlı resimleri)
- Pil durumu (dolu/orta/boş ikonları)
- Ağ bağlantı durumu (WiFi/4G/5G ikonları)
- Buton basılı/normal görünümü

### Temel Kullanım

```
ICON,<id>,<x>,<y>,<size>,<img1>,<img2>,<img3>,...
```

**Örnek — Fan hızı:**
```
ICON,10,100,100,80,fan_slow.png,fan_medium.png,fan_fast.png
```

**Kullanım:** `icons/` klasörüne üç resim koy:
```
oledresim/
└── icons/
    ├── fan_slow.png
    ├── fan_medium.png
    └── fan_fast.png
```

### Resim Değiştirme

```
UPDATE,10,0    # fan_slow.png göster
UPDATE,10,1    # fan_medium.png
UPDATE,10,2    # fan_fast.png
```

Arduino'ya da `ICON_STATE:10:2` mesajı geri döner.

### Başlangıç State'i

Başlangıçta hangi resmin gösterileceğini **son parametre** ile belirt:

```
ICON,10,100,100,80,fan_slow.png,fan_medium.png,fan_fast.png,1
```

> ⚠️ **Dikkat:** Son parametre **sayı** ise `currentState` olarak
> algılanır. Resim adlarının uzantıları (`.png`) sayı içermediği için
> karışıklık olmaz.

### Kalıcı Değişiklik

`UPDATE` **geçici**dir (uygulama kapanınca unutulur). Kalıcı yapmak için:

```
SETSTATE,10,currentState,2
```

`SAVE_SCENE` ile birlikte kullanılırsa state korunur.

### Klasör Kuralı

> ⚠️ **ICON resimleri `icons/` klasöründedir**, `images/` altında değil.
> Yanlış klasörde olurlarsa bulunamazlar.

---

## ⏱️ TIMER — Zamanlanmış Komutlar

**TIMER_START**, belirli aralıklarla **komut zinciri** çalıştırır.
Sayaçları, animasyonları, periyodik güncellemeleri Arduino'ya yüklemeden
EasyOLED içinde yönetebilirsin.

### Temel Kullanım

```
TIMER_START,<id>,<ms>,<repeat>,<komut>
```

| Parametre | Anlam |
|-----------|-------|
| `id` | Timer id (birden fazla timer için) |
| `ms` | Aralık (ms) |
| `repeat` | 0=sonsuz, N=N kez |
| `komut` | Çalıştırılacak komut (virgül içerebilir) |

### Örnek 1 — Sayaç

Her saniyede bir Text'i +1 artır:

```
TEXT,5,0,100,100,48,#FFFFFF,CENTER
TIMER_START,1,1000,0,UPDATE,5,$+1
```

**Sonuç:** Text 0 → 1 → 2 → 3... otomatik artar.

### Örnek 2 — Sınırlı Tekrar

Sadece 10 kez çalış:

```
TIMER_START,2,500,10,UPDATE,5,$+1
```

10 kez çalıştıktan sonra Arduino'ya `TIMER_DONE:2` gönderir.

### Örnek 3 — Renk Döngüsü

Her 300ms'de bir Rect rengini değiştir:

```
TIMER_START,3,300,0,SETSTATE,10,color,#FF0000
```

> 💡 **Not:** Aynı komutu iki farklı timer ile çalıştırırsan, ikisi
> birbirini etkiler. Farklı id'ler kullan.

### Timer Durdurma

```
TIMER_STOP,1     # Sadece 1 numaralı timer'ı durdur
TIMER_STOP       # TÜM timer'ları durdur
```

### Komut Zinciri

Timer'ın `komut` parametresi **virgül içerebilir** — bu sayede bir
timer içinde **sadece bir** komut değil, tek komut gibi görünen komut
zinciri çalıştırılabilir:

```
TIMER_START,5,2000,0,ALARM_MESSAGE,99,3,Sıcaklık,Yüksek!,Tamam,,#FF0000,#000000,5000
```

Bu örnek 2 saniyede bir alarm mesajı açar.

### Sayfa Bağımlılığı

v3.5'te timer, başlatıldığı **sayfaya bağlıdır**:
- Sayfa 2'de başlatılan timer, sayfa 2'de kalır
- Sayfa 3'e geçince **çalışmaya devam eder**
- Sayfa 2'ye dönünce sonuçlar ekranda görünür

`CLEAR` komutu **aktif sayfadaki** timer'ları durdurur (diğer sayfalar
korunur).

### Kullanım Alanları

| Senaryo | Timer Örneği |
|---------|--------------|
| Sayaç | `TIMER_START,1,1000,0,UPDATE,5,$+1` |
| Periyodik ölçüm | `TIMER_START,2,5000,0,LINKS,99,http://sensor/api` |
| Animasyon | `TIMER_START,3,300,0,SETSTATE,10,angle,45` |
| Otomatik test | `TIMER_START,4,100,50,UPDATE,5,$+1` |

---

## 🌐 LINKS — HTTP Aracısı

**LINKS**, Arduino'nun **doğrudan yapamadığı** HTTP/HTTPS isteklerini
EasyOLED'in telefon üzerinden yapmasını sağlar. Özellikle **HTTPS**
(ESP8266'nın yapamadığı) ve **JSON parse** (Arduino'nun zorlandığı)
işlemler için idealdir.

### Neden LINKS?

| ESP8266 | EasyOLED (LINKS) |
|---------|------------------|
| HTTP (çok kısıtlı) | HTTP + HTTPS ✅ |
| RAM sınırı (SSL bellek ister) | Telefon RAM'i ✅ |
| Sertifika yönetimi yok | Sistem sertifikaları ✅ |
| JSON parse zor | Telefon parse eder, kısa yollar ✅ |

### Temel Kullanım

```
LINKS,<id>,<url>
LINKS,<id>,<url>,<KEYWORD>
LINKS,<id>,<url>,<KEYWORD>,<LENGTH>
```

| Parametre | Açıklama |
|-----------|----------|
| `id` | Benzersiz istek kimliği (yanıtta geri döner) |
| `url` | Tam URL (http:// veya https://, virgül içermemeli) |
| `KEYWORD` | (opsiyonel) Bu kelimeden sonrası alınır |
| `LENGTH` | (opsiyonel) Max karakter (1-1024, default 256) |

### Örnek 1 — Basit GET

```
LINKS,1,https://api.example.com/status
```

**Arduino'ya dönen:**
```
LREQ,1,STARTED                  → İstek başladı
LRESP,1,200,{"ok":true}         → Başarılı yanıt
```

### Örnek 2 — KEYWORD ile Filtre

```
LINKS,2,https://api.example.com/weather,TEMP
```

**Dönen:**
```
LRESP,2,200,TEMP:25.3          → TEMP kelimesinden sonra
LRESP,2,200,NOTFOUND           → KEYWORD bulunamazsa
```

### Örnek 3 — Yerel Sensör (Dahili Ağ)

```
LINKS,3,http://192.168.1.50/status,OK,128
```

### Hata Mesajları

| Dönen | Anlam |
|-------|-------|
| `LRESP,id,-1,NET_ERR` | İnternet yok / DNS hatası |
| `LRESP,id,0,TIMEOUT` | 15 saniye zaman aşımı |
| `LRESP,id,-4,SSL_ERR` | SSL hatası (sertifika sorunu) |
| `LRESP,id,4xx` | İstemci hatası (URL yanlış vb.) |
| `LRESP,id,5xx` | Sunucu hatası |

### WiFi Kontrolü (v3.5)

LINKS çağrılmadan önce EasyOLED otomatik ağ kontrolü yapar:

1. **Ağ varsa** → istek hemen gönderilir
2. **WiFi açık ama internet yok** → toast: "İnternet bağlantısı kurulamadı"
3. **WiFi kapalı** → dialog: "WiFi açmak ister misiniz?" → 5 saniye timeout

Bağlantı yoksa `LRESP,id,-1,NET_ERR` döner, Arduino bunu bilir.

### URL Notu

URL **virgül içermemelidir** — virgül parametre ayırıcıdır. URL'de
virgül gerekiyorsa `%2C` kullan:

```
# YANLIŞ
LINKS,1,https://api.example.com/data?id=1,2

# DOĞRU
LINKS,1,https://api.example.com/data?id=1%2C2
```

### TIMER ile Otomatik Çekme

Her 30 saniyede bir hava durumu çek:

```
TIMER_START,10,30000,0,LINKS,1,https://api.example.com/weather
```

Arduino `LRESP` mesajını yakalayıp parse eder.

### Kullanım Senaryoları

| Senaryo | LINKS Kullanımı |
|---------|-----------------|
| Hava durumu | `LINKS,1,https://api.openweathermap.org/...` |
| ThingSpeak | `LINKS,2,https://api.thingspeak.com/update?...` |
| Telegram | `LINKS,3,https://api.telegram.org/bot.../sendMessage?...` |
| Yerel API | `LINKS,4,http://192.168.1.100/sensor/read` |
| JSON API | `LINKS,5,https://api.example.com/data,status` |

---

## 📡 PROVIDER — ContentProvider Köprüsü

**PROVIDER**, harici bir Android uygulamasının **ContentProvider**'ından periyodik veri okur ve Arduino'ya iletir. **LINKS**'in tersi yönde çalışır: LINKS telefon → internet → Arduino akışı sağlarken, PROVIDER başka bir uygulamanın veritabanından → Arduino akışı sağlar.

### Ne Zaman Kullanılır?

- Kamera/renk okuyucu gibi yan uygulamalardan veri almak (**cameracolor1**)
- Başka bir Android uygulamasının sensör/veri deposunu okumak
- Harici bir uygulamanın hesapladığı değerleri OLED panelde göstermek
- İki Android uygulaması arasında **veri köprüsü** kurmak

### LINKS ile PROVIDER Farkı

| Özellik | LINKS | PROVIDER |
|---------|-------|----------|
| Veri kaynağı | HTTP/HTTPS URL | Başka uygulamanın ContentProvider'ı |
| Tetikleme | Arduino `LINKS` komutu gönderir | Arduino `PROVIDER_START` başlatır, sonra otomatik akar |
| Veri akışı | Tek seferlik istek → yanıt | Sürekli periyodik poll |
| Timeout/recovery | Sadece tek istek | **Otomatik izleme** (`PROVIDER_TIMEOUT` / `PROVIDER_RECOVERED`) |
| Veri formatı | Metin (body) | Kolon değerleri (structured) |
| Tipik kullanım | Hava durumu, REST API | Kamera, sistem uygulamaları, sensör uygulamaları |

### Temel Kullanım

```
PROVIDER_START,id,uri,intervalMs[,seqCol][,dataCol][,nameCol][,mode][,timeoutMs][,timeoutAlarm]
```

| Parametre | Açıklama |
|-----------|----------|
| `id` | Sağlayıcı kimliği (1–255). Yanıtlarda bu id döner. |
| `uri` | ContentProvider URI'si. Virgül içermemeli (`%2C` kullanın). |
| `intervalMs` | İstenen poll aralığı (ms). Sistem otomatik optimize eder. |
| `seqCol` | Sequence kolon adı. Değişim tespiti için. |
| `dataCol` | Asıl veri kolon adı (Arduino'ya gönderilir). |
| `nameCol` | İsim/etiket kolon adı (opsiyonel). |
| `mode` | `0=RAW` (her seq'te gönder), `1=DEDUP` (default, sadece değişince) |
| `timeoutMs` | Belirtilen süre veri gelmezse `PROVIDER_TIMEOUT` gönder |
| `timeoutAlarm` | `1`=timeout'ta `ALARM_MESSAGE` benzeri uyarı tetikle |

### Otomatik Poll Optimizasyonu

Sistem istenen aralığı **CPU/pil dengesi** için otomatik ayarlar:

| İstenen (intervalMs) | Gerçek poll | Neden? |
|----------------------|-------------|--------|
| 900+ ms | /3 (1500 → 500ms) | Yavaş değişen veride gereksiz poll yok |
| 400–900 ms | /2 (900 → 450ms) | Orta hız — dengeli |
| <400 ms | /2 (min 100ms) | Hızlı veri, alt sınır 100ms |

> 💡 **İpucu:** `intervalMs=1500` istesen bile gerçekte 500ms'de poll yapılır — yani **daha sık** güncelleme alırsın. Ama Arduino'ya gönderim `mode`'a bağlıdır (DEDUP modunda sadece değişince gider).

### Mode — RAW vs DEDUP

**RAW (mode=0):** Her yeni sequence değerinde Arduino'ya gönderir. Veri değişmese bile gönderim olur.

```
PROVIDER_START,1,content://.../color,1500,sequence,frame,,0
```

**DEDUP (mode=1, default):** Sadece veri **değiştiğinde** gönderir. Arduino tarafında gereksiz trafiği önler.

```
PROVIDER_START,1,content://.../color,1500,sequence,frame,,1
```

| Senaryo | Önerilen Mode |
|---------|---------------|
| Renk/sıcaklık gibi sürekli akan veri | **DEDUP** (default) |
| Sayaç/durum değişimi izleme | **DEDUP** |
| Her tick'i kaçırmadan işlemek isteyen | **RAW** |
| Debug / simülasyon | **RAW** |

> 💡 **İpucu:** Emin değilsen **DEDUP** kullan. Arduino tarafında veri işleme yükü önemli ölçüde azalır.

### Örnek — cameracolor1

Kamera görüntüsünden renk okuyan yan uygulama. OLED panelin arka planını kameradaki renge göre değiştirmek için:

```
PROVIDER_START,1,content://com.mikrobotik.cameracolor1.colorprovider/color,1500,sequence,frame,,1,15000,0
```

**Parametreler:**
- `id=1` → sağlayıcı kimliği
- `uri` → cameracolor1'in ContentProvider'ı
- `intervalMs=1500` → istenen poll (sistem ~500ms'ye optimize eder)
- `seqCol=sequence` → sequence kolon adı
- `dataCol=frame` → renk verisi (hex olarak)
- `mode=1` → DEDUP (sadece renk değişince gönder)
- `timeoutMs=15000` → 15 saniye veri gelmezse timeout
- `timeoutAlarm=0` → timeout'ta alarm gösterme

**Arduino'ya dönen:**
```
ACK_OK:PROVIDER_START:1:500
PROVIDER_DATA:1,#FF8800
PROVIDER_DATA:1,#FFCC00       (değişince)
PROVIDER_DATA:1,#00CCFF
```

**Arduino kodu (örnek):**
```cpp
void handleProviderData(String msg) {
  if (msg.startsWith("PROVIDER_DATA:1,")) {
    String colorHex = msg.substring(16);  // "#FF8800"
    // BG_COLOR komutu ile arka planı değiştir
    Serial.println("BG_COLOR," + colorHex + ",1.0");
  }
}
```

> 💡 **Not:** cameracolor1'i Android 9+ cihazlarda kullanırken **split-screen** veya **yüzer pencere** modunda açmalısın — kamera arka plan kısıtlaması nedeniyle.

### Timeout & Recovery

`timeoutMs > 0` verildiğinde sistem veri akışını **izler**:

| Durum | Arduino'ya Dönen |
|-------|------------------|
| Veri normal akıyor | `PROVIDER_DATA:id,frame[,name]` |
| Belirtilen süre veri yok | `PROVIDER_TIMEOUT:id` (tek sefer) |
| Veri geri geldi | `PROVIDER_RECOVERED:id` (tek sefer) |

**Örnek akış:**
```
PROVIDER_DATA:1,#FF8800
PROVIDER_DATA:1,#FFCC00
… (15 sn veri yok)
PROVIDER_TIMEOUT:1
… (veri geri geldi)
PROVIDER_RECOVERED:1
PROVIDER_DATA:1,#00CCFF
```

> ⚠️ `PROVIDER_TIMEOUT` ve `PROVIDER_RECOVERED` **tek sefer** gönderilir — her poll'da tekrar etmez. Arduino tarafında state machine kurabilirsin.

### Durdurma

```
PROVIDER_STOP,id     → Belirli provider'ı durdur
PROVIDER_STOP        → Tüm provider'ları durdur
```

**Yanıt:** `ACK_OK:PROVIDER_STOP:id` veya `ACK_OK:PROVIDER_STOP:ALL`

> 💡 Durdurulduktan sonra aynı `id` ile tekrar `PROVIDER_START` çağrılabilir.

### Durum Sorgulama

```
PROVIDER_STATUS
```

**Yanıt:**
```
PROVIDER_STATUS:1:RUNNING:uri=content://...:lastSeq=42:lastMs=1200
PROVIDER_STATUS:2:TIMEOUT:uri=content://...:lastSeq=18:lastMs=18000
PROVIDER_STATUS:DONE
```

| Durum | Anlamı |
|-------|--------|
| `RUNNING` | Veri akışı sağlıklı |
| `TIMEOUT` | `timeoutMs` aşıldı, veri gelmiyor |
| `STOPPED` | Manuel durduruldu |

### Başlatma Yanıtı — pollMs

`ACK_OK:PROVIDER_START:id:pollMs` yanıtındaki `pollMs` **gerçek** poll aralığıdır (otomatik optimizasyondan sonra):

```
→ PROVIDER_START,1,content://...,1500,...
← ACK_OK:PROVIDER_START:1:500      (1500ms istenmişti, 500ms'ye optimize edildi)
```

Arduino bu değeri kullanarak kendi timer'larını kalibre edebilir.

### Sınırlamalar

- ⚠️ **Harici uygulama elle açık olmalı** — PROVIDER arka planda çalışan uygulamayı **başlatmaz**. (`SIDEAPP_OPEN` komutu v3.7'de planlanıyor.)
- ⚠️ **RESTORE_SCENE sonrası** PROVIDER runtime state sıfırlanır — Arduino yeniden `PROVIDER_START` göndermelidir.
- ⚠️ **Aynı URI'ye birden fazla provider** bağlanabilir (farklı id'lerle) ama önerilmez — gereksiz poll trafiği.
- ⚠️ **İzinler:** Harici uygulama `android:exported="true"` ve `android:grantUriPermissions="true"` olmalı.
- ⚠️ **Android 9+ kamera kısıtlaması:** cameracolor1 gibi kamera kullanan uygulamalar için split-screen gerekebilir.

### En İyi Pratikler

| Pratik | Neden? |
|--------|--------|
| `mode=1` (DEDUP) kullan | Arduino tarafında gereksiz işlem yok |
| `timeoutMs` ver | Veri kaynağı çökerse haberin olur |
| `timeoutAlarm=1` (kritik projede) | Kullanıcıya görsel uyarı |
| `intervalMs` gerçekçi tut | 100ms altı sistem kısıtı |
| `PROVIDER_STATUS` ile periyodik kontrol | Uzun süreli projelerde sağlık izleme |
| Harici uygulamayı otomatik başlatma | `SIDEAPP_OPEN` v3.7'de |

### Kullanım Senaryoları

| Senaryo | Komut |
|---------|-------|
| Kamera rengi → OLED arka plan | `PROVIDER_START,1,content://.../color,1500,sequence,frame,,1,15000,0` |
| Harici sensör uygulaması | `PROVIDER_START,2,content://.../sensor,500,seq,value,,1,10000,0` |
| Sayaç/durum takibi | `PROVIDER_START,3,content://.../counter,2000,seq,count,,1` |
| Debug (her tick gönder) | `PROVIDER_START,4,content://.../debug,1000,seq,data,,0` |

### İlgili Sayfalar

- [Controls → PROVIDER_START/STOP/STATUS](Controls#provider_start) — Komut referansı
- [Events → PROVIDER Event'leri](Events#16-provider-eventleri-v361) — Arduino'ya dönen mesajlar
- [cameracolor1 v1.0.0](https://github.com/Easyoled/easyoled/releases/tag/sideapp-cameracolor1-v1.0.0) — Örnek yan uygulama

---

## 🚨 ALARM_MESSAGE — Sensör Alarmları

**ALARM_MESSAGE**, özel bir **alarm penceresi** açar. Sensör değeri
eşiği aştığında otomatik tetiklemek için idealdir.

### Ne Zaman Kullanılır?

- Sıcaklık kritik seviyeyi geçince uyarı
- Gaz sensörü alarm
- Uzaktan kumandadan bildirim
- Hata durumunda kullanıcı bilgisi

### Temel Kullanım

```
ALARM_MESSAGE,<id>,<sensorId>,<title>,<text>,<button1>,<button2>,<color>,<bgColor>,<timeout>
```

| Parametre | Açıklama |
|-----------|----------|
| `id` | Mesaj id |
| `sensorId` | Hangi sayfaya gidileceği (sensörün bulunduğu) |
| `title` | Başlık |
| `text` | Mesaj metni |
| `button1` | Sol buton etiketi |
| `button2` | Sağ buton etiketi (boş olabilir) |
| `color` | Metin rengi |
| `bgColor` | Arka plan rengi |
| `timeout` | 0=süresiz, N=otomatik kapanma (ms) |

### Örnek — Sıcaklık Alarmı

```cpp
// Arduino'da sıcaklık 80'i geçince
if (sicaklik > 80) {
  bt.println("ALARM_MESSAGE,99,3,DIKKAT,Sicaklik 80 C yi gecti!,Tamam,,#FF0000,#000000,10000");
}
```

**Sonuç:**
- Ekran otomatik **sayfa 3'e** geçer (sensörün bulunduğu)
- Sayfa arka planı **kırmızı** olur
- Alarm mesajı görünür
- 10 saniye sonra otomatik kapanır (`timeout=10000`)

### Buton Tıklaması

Kullanıcı butona bastığında Arduino'ya döner:

```
MSG_CLICK:99:Tamam      → Sol buton (Tamam) basıldı
MSG_CLICK:99:Vazgec     → Sağ buton
```

### Timeout ile Otomatik Kapanma

`timeout > 0` verilirse:
- Belirtilen ms sonra pencere **otomatik kapanır**
- Sayfa arka planı **orijinal rengine** döner
- Arduino'ya `MSG_TIMEOUT:99` mesajı gider

`timeout=0` → kullanıcı elle kapatana kadar durur.

> 🐛 **v3.6.1 düzeltmesi:** Önceden alarm dismiss edildiğinde sayfa arka planı her zaman **siyaha** resetleniyordu. Artık alarm öncesi arka plan rengi hatırlanıp geri yükleniyor.

### Kullanım Senaryoları

| Durum | sensorId | Mesaj |
|-------|----------|-------|
| Sıcaklık kritik | Sıcaklık sayfası | "Fırın sıcaklığı 90°C!" |
| Gaz kaçağı | Gaz sayfası | "LPG tespit edildi!" |
| Basınç düşük | Basınç sayfası | "Basınç kritik seviyede" |
| Pil az | Batarya sayfası | "Pil %10" |

---

## 🔊 VU Metre — Internal Visualizer

EasyOLED, **Android Visualizer API** ile ses çıkışını yakalayıp
**gerçek zamanlı VU metre** oluşturabilir. MP3 veya internet radyosu
çalarken SegmentBar'lar müzikle hareket eder.

### Nasıl Çalışır?

1. Ses çalma başlar (MediaPlayer veya ExoPlayer)
2. **`VU_SOURCE,<barRmsId>,<barPeakId>`** ile barlar bağlanır
3. Android `Visualizer` API ses dalga formunu okur
4. RMS + Peak hesaplanır → 30-60 Hz'de barlara yazılır

### Temel Kurulum

**1. İki SegmentBar oluştur:**
```
SEGMENTBAR,5,50,100,40,300,20,1,0,255,0,#00FF00,#FFAA00,#FF0000,180,230,3,#333333,#FFFFFF
SEGMENTBAR,6,100,100,40,300,20,1,0,255,0,#00FF00,#FFAA00,#FF0000,180,230,3,#333333,#FFFFFF
```

**2. VU kaynağını bağla:**
```
VU_SOURCE,5,6
```

**3. Müzik çal:**
```
MP_PLAY,201
```

Barlar otomatik müzikle hareket etmeye başlar.

### İki Bar Farkı

| Bar | Özellik |
|-----|---------|
| **Bar 1 (RMS)** | Hızlı — vuruşları yakalar |
| **Bar 2 (Peak)** | Yumuşak — "hacmi" gösterir |

Bu iki farklı **attack/release** hızı ile yapılır:
- Bar 1: Hızlı attack (0.85) + hızlı release (0.25)
- Bar 2: Yavaş attack (0.30) + yavaş release (0.08)

### Manuel Kontrol

| Komut | Ne yapar? |
|-------|-----------|
| `VU_START` | VU'yu manuel başlatır (aktif player'a bağlanır) |
| `VU_STOP` | VU'yu durdurur |
| `VU_STATUS` | Durum bilgisi ister |
| `VU_GAIN,<değer>` | Hassasiyet ayarı (0.05-2.0) |

### Hassasiyet Kalibrasyonu

`VU_GAIN` (default 0.35):

| Değer | Etki |
|-------|------|
| 0.2 | Sadece yüksek seste hareket |
| 0.35 | Dengeli |
| 0.7 | Düşük seste bile hareket |

**Kalibrasyon:** Barlar çok hareketliyse düşür, az hareketliyse yükselt.

### Ne Zaman Otomatik Başlar?

- `MP_PLAY` (MP3) → 300ms sonra VU başlar
- `RADIO_LOAD` / radyo çalma → `STATE_READY` sonrası VU başlar
- Bağlantı kurulunca otomatik devreye girer

**Manuel müdahale gerekmez** — sistem kendi yönetir.

### VU_STATUS Yanıtı

```
VU_STATUS:RUNNING:PLAYER=MP3:RMS=5:PEAK=6
VU_STATUS:STOPPED:PLAYER=NONE:RMS=5:PEAK=6
```

### Sınırlamalar

- `RECORD_AUDIO` izni gerekir (Android güvenlik kuralı)
- Bir seferde **tek VU** çalışır (iki bar aynı kaynağa bağlı)
- Bağlı olmayan bar `-1` olarak ayarlanır (`VU_SOURCE,5,-1`)

### ESP32 ile Dışarıdan VU

Visualizer yerine Arduino/ESP32'den `U` komutu ile VU verisi
gönderebilirsin:

```cpp
// ESP32'den her 50ms'de bir
bt.print("U,5,");   // Bar 5'e
bt.print(sesSeviyesi);
bt.print(",6,");    // Bar 6'ya
bt.println(sesSeviyesi);
```

Bu yol `RECORD_AUDIO` izni gerektirmez ve daha hızlıdır.

---

## 🎵 MediaPlayer + VU Entegrasyonu

**MediaPlayer** nesnesi, **MP3** ve **FM Radyo** kontrolü yapar.
v3.5'ten itibaren `MP_*` komutları ile **Arduino'dan tam kontrol**
mümkündür.

### MediaPlayer Nesnesi Oluştur

```
MEDIAPLAYER,201,300,300,120,120,#FF0000,#333333,0,0
```

| Son iki param | Anlam |
|---------------|-------|
| `0` | playState (0=play, 1=pause) |
| `0` | mode (0=MP3, 1=RADYO) |

### Mod Değiştirme

```
MP_MODE,201,0     # MP3 modu
MP_MODE,201,1     # Radyo modu
```

### MP3 Kontrolü

```
MP_PLAY,201       # Çal
MP_PAUSE,201      # Duraklat
MP_STOP,201       # Durdur (baştan başlar)
MP_TOGGLE,201     # Çal/duraklat geçişi
MP_NEXT,201       # Sonraki şarkı
MP_PREV,201       # Önceki şarkı
MP_VOL_UP,201     # Ses +
MP_VOL_DOWN,201   # Ses -
MP_MUTE,201       # Sessize al (⚠️ v3.5'te sadece radyo)
```

### Durum Bilgisi

```
MP_STATUS,201
```

**Yanıt:**
```
MP_STATUS:201:MP3:PLAYING:VIDA LOCA:35:236:201:SD
```

| Alan | Değer |
|------|-------|
| id | 201 |
| mode | MP3 |
| state | PLAYING |
| title | VIDA LOCA |
| elapsed | 35 (saniye) |
| duration | 236 |
| remaining | 201 |
| storage | SD |

### VU Entegrasyonu

```
# Barları oluştur
SEGMENTBAR,5,50,100,40,300,20,1,0,255,0,#00FF00,#FFAA00,#FF0000,180,230,3,#333333,#FFFFFF
SEGMENTBAR,6,100,100,40,300,20,1,0,255,0,#00FF00,#FFAA00,#FF0000,180,230,3,#333333,#FFFFFF

# Kaynağı bağla
VU_SOURCE,5,6

# Müziği başlat
MP_PLAY,201
```

### STOP vs PAUSE Davranışı

| Komut | Sonuç |
|-------|-------|
| `MP_PAUSE` | Kaldığı saniyeden devam eder |
| `MP_STOP` | Aynı şarkı **BAŞTAN** başlar |
| Uygulama yeniden açılırsa | Son çalınan index hatırlanır, **baştan** çalar |

### MediaStore Filtreleri

v3.5'ten itibaren müzik listesi **MediaStore API** ile okunur:

- Uzantı: mp3, m4a, aac, wav, flac, ogg, opus
- Süre > 10 saniye
- `IS_MUSIC != 0` (müzik olarak etiketli)

> 💡 **Music/ klasörü zorunlu değil** — müzik nerede olursa olsun
> (Downloads, WhatsApp, kendi klasörün) otomatik listelenir.

### Kullanım Senaryoları

| Senaryo | Komut Zinciri |
|---------|---------------|
| Playlist başlat | `MP_MODE,201,0` + `MP_PLAY,201` |
| Sonraki şarkı | `MP_NEXT,201` |
| Ses kontrolü | `MP_VOL_UP,201` / `MP_VOL_DOWN,201` |
| Radyo başlat | `MP_MODE,201,1` + `MP_PLAY,201` |

---

## 📡 Telefon Sensörleri (v3.5)

v3.5'ten itibaren EasyOLED **telefonun kendi donanımını** okur ve seri
porta yollar. Arduino'nun kendi sensörleri olmasa bile uygulama
telefondaki 9 farklı sensörü kullanabilir.

### Desteklenen Sensörler

| Sensör | Veri | Birim |
|--------|------|-------|
| `light` | Işık seviyesi | lux |
| `accel` | İvme (x,y,z) | m/s² |
| `gyro` | Açısal hız (x,y,z) | rad/s |
| `mag` | Manyetik alan (x,y,z) | µT |
| `prox` | Yakınlık | cm |
| `step` | Adım sayısı | adım |
| `pressure` | Basınç | hPa |
| `battery` | Batarya | % |
| `gps` | Konum (lat,lon,alt,acc) | °, m |

### Kullanım — Adım 1: Mevcut Sensörleri Öğren

```
SENSOR_LIST
```

**Yanıt:**
```
SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps
```

Cihazda olmayan sensörler listede görünmez.

### Kullanım — Adım 2: Sensörü Başlat

```
SENSOR_START,light,500
```

**Yanıt:**
```
ACK_OK:SENSOR_START:light:500
```

Sonra her 500ms'de:
```
SENSOR_DATA:light,234.5
SENSOR_DATA:light,240.1
...
```

### Kullanım — Adım 3: Durdur

```
SENSOR_STOP,light    # Sadece ışık sensörünü durdur
SENSOR_STOP          # Tümünü durdur
```

### TEK SENSÖR KURALI

> ⚠️ **Aynı anda SADECE BİR sensör aktif olabilir.** Yeni
> `SENSOR_START` gelirse önceki sensör **otomatik kapatılır**.

Bu tasarım kararıdır — pil tasarrufu ve basitlik için. Birden fazla
sensör istiyorsan sırayla başlat/durdur.

### GPS Özel Durum

GPS diğerlerinden farklıdır:
- Konum servisi açık olmalı (`GPS_ENABLE` ile yönlendirilir)
- `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION` izni gerekir
- İlk kilit için 30-60 saniye gerekebilir

**Başlatma:**
```
SENSOR_START,gps,1000
```

**Durum kontrolü:**
```
GPS_STATUS
# Yanıt: GPS_STATUS:on:streaming
```

**Konum kapalıysa:**
```
ERR:GPS_LOCATION_OFF
```

Çözüm: `GPS_ENABLE` komutu sistem konum ayarlarını açar → kullanıcı
manuel açar → `SENSOR_START,gps,1000` yeniden gönderilir.

### Sensör Bilgileri

```
SENSOR_INFO
```

**Yanıt (satır satır):**
```
SENSOR_INFO:light,type=5,vendor=...,unit=lux,range=0.0..3000.0
SENSOR_INFO:accel,type=1,vendor=...,unit=m/s²,range=-39.2..39.2
...
SENSOR_INFO:DONE
```

Her sensörün:
- Vendor (üretici)
- Unit (birim)
- Range (min-max aralık)

### İnterval Önerileri

| Sensör | Önerilen Aralık |
|--------|-----------------|
| `light` | 500-2000 ms |
| `accel` | 50-200 ms (titiz uygulama) |
| `gyro` | 50-200 ms |
| `mag` | 100-500 ms |
| `prox` | 200-500 ms |
| `step` | 1000-5000 ms |
| `pressure` | 500-2000 ms |
| `battery` | 30000+ ms (yavaş değişir) |
| `gps` | 1000-5000 ms |

### Kullanım Senaryoları

**1. Işık Sensörü ile Arka Plan Kontrolü:**
```
SENSOR_START,light,500
# Arduino: SENSOR_DATA:light,25 → BG_COLOR,#000000
#           SENSOR_DATA:light,200 → BG_COLOR,#FFFFFF
```

**2. İvme ile Sarsıntı Tespit:**
```
SENSOR_START,accel,100
# Arduino: SENSOR_DATA:accel,15.2,-3.1,9.8 → sarsıntı var mı kontrol
```

**3. GPS ile Konum Takibi:**
```
SENSOR_START,gps,2000
# Arduino: SENSOR_DATA:gps,41.0082,28.9784,50.0,5.0
```

**4. Adım Sayacı:**
```
SENSOR_START,step,5000
# Arduino: SENSOR_DATA:step,12345
```

### TIMER ile Sensör Değişimi

Birden fazla sensörü sırayla dinlemek için:

```
# Işık sensörünü başlat, 10 sn sonra ivmeye geç
SENSOR_START,light,500
TIMER_START,1,10000,1,SENSOR_START,accel,200
```

> ⚠️ İki sensör **aynı anda** aktif olamaz — bu timer örneği sırayla
> değişim için kullanılır.

---

## 💾 SAF + SAVE/RESTORE Derinlemesine

**SAVE_SCENE / RESTORE_SCENE** sahneni JSON olarak kaydeder.
v3.5'ten itibaren **Android 10+ scoped storage** ile tam uyumludur.

### Kaydedilen Veriler

`SAVE_SCENE,<slot>` (0-9):

| Kategori | İçerik |
|----------|--------|
| **Nesneler** | Tüm sayfalardaki tüm nesneler + parametreleri |
| **Arka plan** | Sayfa arka plan renkleri + resim dosya adları |
| **SETSTATE** | Kalıcı değişiklikler |

### Kaydedilmeyenler

| Kategori | Neden? |
|----------|--------|
| **UPDATE** | Geçici (runtime) |
| **U** | Fast-update (runtime) |
| **Timer durumu** | Runtime — restore'da yeniden başlar |
| **Radyo/MP3 pozisyon** | Runtime — restore'da baştan çalar |
| **VU metre durumu** | Runtime |

### JSON Yapısı

```json
{
  "version": 2,
  "pages": {
    "0": [ {obj1}, {obj2}, ... ],
    "1": [ ... ]
  },
  "backgrounds": {
    "0": { "color": -16777216, "colorAlpha": 1.0, "imageFile": null, "imageAlpha": 1.0 },
    "1": { ... }
  }
}
```

### SAF-Aware Yazım

v3.5'ten itibaren `SAVE_SCENE`:
- **Android 6-9:** `FileOutputStream` doğrudan
- **Android 10+:** `ContentResolver.openOutputStream(uri, "wt")` — SAF üzerinden

**Avantaj:** Temp+rename mantığına gerek yok — "wt" modu truncate yapar.

### Restore Sırasında

`RESTORE_SCENE,<slot>`:

1. **JSON parse** (v1/v2 format otomatik tespit)
2. **Sayfalar boşaltılır**
3. **Nesneler yeniden oluşturulur** (clone + pageIndex ataması)
4. **Arka plan restore edilir**
5. **Timer'lı nesneler yeniden başlar**
   - DCLOCK, Clock, ScrollText, Gif → `onRedraw` callback + timer
6. **LINK bağlantıları yeniden kurulur**

### ⚠️ scene_x.json KOPYALAMA Bug'ı

**Bilinen sorun:** İki telefon arası `scene_0.json` … `scene_9.json`
kopyalandığında **hepsi aynı sahne gibi** yüklenir.

**Sebep:** SAF, kopyalanan dosyaların **URI izinlerini** yeni cihazda
eşleştiremez. Sharedprefs bilgisi yeni telefonda farklı olduğu için
hangi slotu çağırırsan çağır aynı veri gelir.

**Çözüm:** Yeni telefonda sahneleri **tekrar `SAVE_SCENE` ile kaydet**.

**Kopyalanabilir (sorunsuz):**
- ✅ `images/`, `icons/`, `fonts/`
- ✅ `radio.txt`, `radyo.m3u`

**Kopyalanamaz:**
- ❌ `scene_0.json` … `scene_9.json`

### Arka Plan Resmi Yönetimi

Sayfa arka planı resim yüklemek:

```
BG_IMAGE,arka.png,1.0
```

**Kaydederken** sadece **dosya adı** JSON'a yazılır, bitmap yazılmaz.
**Restore'da** dosya `images/` klasöründen yeniden yüklenir.

Bu sayede:
- JSON küçük kalır
- Resim değiştirilirse restore'da yeni resim gelir

### Sahne Yönetim İpuçları

| İpucu | Açıklama |
|-------|----------|
| **Slot dağılımı** | 0-3 test, 4-7 üretim, 8-9 yedek |
| **İsimlendirme** | README'de slot listesi tut |
| **Manuel yedek** | Sahneleri bilgisayara kopyalama (bug) |
| **Kademeli kayıt** | Önemli değişikliklerden sonra hemen SAVE_SCENE |

---

## ⚡ Sayfa Bazlı Render Optimizasyonu (v3.5)

**v3.5'in en büyük mimari değişikliği.** Pasif sayfalardaki nesneler
artık **çizilmez** — sadece veri güncellenir.

### Önceki Sorun (v3.0 ve öncesi)

- Arduino pasif sayfaya `UPDATE,5,75` gönderdiğinde → render tetiklenir
- 10 sayfalı projede her güncelleme tüm sayfayı etkiler
- Çok sayfalı projelerde CPU yorulur, pil azalır

### v3.5 Çözümü

**`GraphicObject.pageIndex`:**
- Her nesne hangi sayfada olduğunu bilir
- `addObject()` ve `addObjectToPage()` otomatik atar
- JSON'a yazılmaz (runtime)

**`RenderManager.markDirtyForObject(obj, rect)`:**
- **Aktif sayfa** → normal çizim
- **Pasif sayfa** → çizim **atlanır** (veri yine güncellenir)

**`mute()` / `unmute()` mekanizması:**
- UPDATE hedefi pasif sayfadaysa render susturulur
- İşlem bitince geri açılır

### Timer'lı Nesneler

| Nesne | Öncesi | Sonrası |
|-------|--------|---------|
| DCLOCK | Her sayfada render | Sadece kendi sayfasında |
| Clock | Her sayfada render | Sadece kendi sayfasında |
| ScrollText | Her sayfada render | Sadece kendi sayfasında |
| Gif | Her sayfada render | Sadece kendi sayfasında |

### Sayfa Geçiş Davranışı

Pasif sayfada veri güncellendiğinde:
- ✅ **Nesne değeri 75 oldu** (veri korunur)
- ❌ **Ekranda çizilmedi** (pasif sayfa)
- ✅ **Kullanıcı o sayfaya geçtiğinde** — `redrawActivePage()` tam çizim

**Yani:** Kayıp yok, sadece boşuna çizim yok.

### Sonuç

| Metrik | v3.0 | v3.5 |
|--------|------|------|
| Pasif sayfa CPU | Yüksek | **~0** |
| Timer'lı nesne CPU | Her sayfada | **Sadece aktif** |
| Çok sayfalı proje | Yavaşlar | **Rahat** |

### Kullanıcı İçin Anlamı

- **Çok sayfalı projeler artık rahat** — 10 sayfa da olsa performans düşmez
- **Arka planda veri toplama** — Arduino pasif sayfaya UPDATE gönderir, veri saklanır
- **Pil tasarrufu** — pasif sayfa çizmediği için CPU az çalışır

### Optimizasyon İpuçları

1. **Aktif sayfada** çok karmaşık nesne tutma
2. **Pasif sayfalarda** veri güncelleme rahat (CPU etkisi yok)
3. **GIF hızını** `speed` ile düşür (0.5 = yarı CPU)
4. **Aynı sayfada** 2'den fazla animasyonlu nesne tutma

---

## 🌤️ Hava Durumu Entegrasyonu

**WEATHER** komutu, OpenWeatherMap API'sinden hava durumu çeker.
Arduino'nun yapamayacağı HTTPS + JSON parse işini telefon üstlenir.

### Kurulum

**1. API anahtarı al:**
- [openweathermap.org](https://openweathermap.org/api) üye ol
- Ücretsiz plan: 1000 istek/gün
- API anahtarını kopyala

**2. API anahtarını EasyOLED'e tanıt:**
```
SET_WEATHER_API,senin_api_anahtarın
```

**3. Hava durumunu başlat:**
```
WEATHER,Istanbul,TR,30
```
- `Istanbul`: şehir adı
- `TR`: ülke kodu
- `30`: 30 dakikada bir güncelle

### Yanıt Formatı

```
WEATHER_DATA:22.5,21.8,20.1,24.3,65,1013,3.5,180,Clear,clear sky,01d,06:45,19:20
```

| Alan | Değer |
|------|-------|
| Sıcaklık | 22.5°C |
| Hissedilen | 21.8°C |
| Min | 20.1°C |
| Max | 24.3°C |
| Nem | %65 |
| Basınç | 1013 hPa |
| Rüzgar hızı | 3.5 m/s |
| Rüzgar yönü | 180° |
| Ana durum | Clear |
| Açıklama | clear sky |
| İkon | 01d |
| Gün doğumu | 06:45 |
| Gün batımı | 19:20 |

### Ekranda Gösterim

```
# Hava durumu paneli
TEXT,1,İstanbul,50,50,24,#FFFFFF,CENTER
TEXT,2,22.5 C,50,90,48,#00FF00,CENTER
TEXT,3,Nem: 65%,50,150,20,#FFFFFF,CENTER
TEXT,4,Rüzgar: 3.5 m/s,50,180,18,#FFFFFF,CENTER

# Arduino parse edip UPDATE gönderir
```

### WiFi Kontrolü (v3.5)

`WEATHER` çağrılmadan önce otomatik ağ kontrolü:
- Ağ yoksa → dialog: "WiFi açmak ister misiniz?"
- 5 saniye timeout → `ERR:WEATHER:NETWORK_ERROR`

### Durdurma

```
WEATHER_STOP
```

Timer durur, yeni veri çekilmez.

### Hata Mesajları

| Dönen | Anlam |
|-------|-------|
| `ERR:WEATHER:API_KEY_NOT_SET` | API anahtarı ayarlanmadı |
| `ERR:WEATHER:NETWORK_ERROR` | Ağ hatası |
| `ERR:WEATHER:HTTP_401` | API anahtarı geçersiz |
| `ERR:WEATHER:HTTP_404` | Şehir bulunamadı |
| `ERR:WEATHER:PARSE_ERROR` | JSON parse hatası |

### TIMER ile Manuel Kontrol

```
# 15 dakikada bir İstanbul
TIMER_START,1,900000,0,WEATHER,Istanbul,TR,15
```

---

## 🔤 Türkçe Karakter ve Unicode Escape

Türkçe karakterleri Arduino'dan gönderirken iki yol vardır.

### Yol 1 — Doğrudan UTF-8 (Önerilen)

Arduino IDE son sürümleri UTF-8 destekler. Doğrudan yaz:

```cpp
bt.println("TEXT,1,Merhaba Dünya,50,100,32");
bt.println("TEXT,1,Sıcaklık: 25°C,50,150,24");
```

**Ama:** Bazı Arduino derleyicileri eski kodlamada takılabilir.

### Yol 2 — Önek Sistemi (Garantili)

Türkçe karakterleri ASCII ile temsil eden önekler:

| Önek | Karakter |
|------|----------|
| `ss_` | ş |
| `SS_` | Ş |
| `oo_` | ö |
| `OO_` | Ö |
| `cc_` | ç |
| `CC_` | Ç |
| `gg_` | ğ |
| `GG_` | Ğ |
| `uu_` | ü |
| `UU_` | Ü |
| `ii_` | ı |
| `II_` | İ |

**Örnek:**
```
TEXT,1,Merhaba DUU_nya,50,100,32   → Merhaba DÜnya
TEXT,2,Sicaklik: 25CC_,50,150,24   → Sicaklik: 25Ç
```

### Yol 3 — Unicode Escape

`\uXXXX` formatıyla herhangi bir Unicode karakter:

```cpp
bt.println("TEXT,1,Merhaba \\u00DCnya,50,100,32");
```

| Karakter | Kod |
|----------|-----|
| Ü | `\u00DC` |
| ü | `\u00FC` |
| Ş | `\u015E` |
| ş | `\u015F` |
| 😀 | `\uD83D\uDE00` (surrogate pair) |

### Emoji Kullanımı

Emoji, `\u` escape ile iki parça (surrogate pair):

```cpp
// 😀 (U+1F600)
bt.println("TEXT,1,Merhaba \\uD83D\\uDE00,50,100,32");
```

| Emoji | Kod |
|-------|-----|
| 😀 | `\uD83D\uDE00` |
| ✅ | `\u2705` |
| ❌ | `\u274C` |
| ⚠️ | `\u26A0\uFE0F` |
| 🔥 | `\uD83D\uDD25` |

### Mojibake Kurtarma

Eski ESP8266 kodlarından gelen mojibake (encoding bozulması) otomatik
düzeltilir:

| Bozuk | Düzeltilir |
|-------|-----------|
| `Ã§` | ç |
| `Ã¶` | ö |
| `ÄŸ` | ğ |
| `ÅŸ` | ş |
| `Ã¼` | ü |

Bu sayede eski kodlar da çalışır.

### Karakter Sınırları

| Kategori | Limit |
|----------|-------|
| TEXT metin | ~500 karakter (pratik) |
| Önek sayısı | Sınırsız |
| Unicode escape | Sınırsız |
| Emoji | Tek hücre (font destekliyorsa) |

### Font Uyumu

Bazı fontlar Türkçe karakterleri **desteklemez**:
- ❌ ASCII-only fontlar
- ✅ DejaVu, Noto, Roboto (Türkçe destekli)

**Test:** Font yüklendikten sonra `TEXT` ile "ĞÜŞİÖÇğüşıöç" gönder,
bozuk karakter varsa font değiştir.

---

## 🎯 En İyi Pratikler

### Sayfa Tasarımı

| Pratik | Neden? |
|--------|--------|
| Sayfa başına 20-30 nesne | Çok kalabalık = yavaş render |
| Pasif sayfalarda veri güncelle | v3.5 optimizasyonu sayesinde rahat |
| Aktif sayfayı basit tut | Render aktif sayfada olur |
| Sayfa geçişini minimum tut | Her geçiş tam redraw |

### Komut Kullanımı

| Pratik | Örnek |
|--------|-------|
| **UPDATE** → runtime | Sıcaklık, sensör değeri |
| **SETSTATE** → kalıcı | Renk, pozisyon, label |
| **U** → çok hızlı | VU metre, animasyon |
| **MP_** → media kontrol | Şarkı değişimi |
| **MP_STATUS** → durum al | Şarkı bilgisi |

### Timer Kullanımı

| Pratik | Neden? |
|--------|--------|
| Farklı id'ler | Çakışma önlenir |
| `repeat=0` → sonsuz | Sürekli görevler |
| `repeat=N` → sınırlı | Tek seferlik test |
| `TIMER_STOP` temizle | Kaynak sızdırmaz |

### Sensör Kullanımı

| Pratik | Neden? |
|--------|--------|
| Tek sensör aktif | Kural |
| Uygun interval | Pil tasarrufu |
| `SENSOR_STOP` sonra yeni | Temiz geçiş |
| GPS için bekleyin | İlk kilit uzun |

### Bağlantı Tercihi

| Durum | Öneri |
|-------|-------|
| Kablosuz proje | **Bluetooth (HC-05)** |
| Sabit proje | **USB-OTG (FT232RL)** |
| Hızlı veri (VU) | **USB-OTG** (115200) |
| Uzak mesafe | **Bluetooth** (10m) |

### Sahne Yönetimi

| Pratik | Neden? |
|--------|--------|
| Her büyük değişiklikte SAVE | Geri dönüş kolay |
| Slotları isimlendir | README'de tut |
| Yeni telefonda yeniden kaydet | SAF bug'ı |
| Sahne JSON'ları yedekleme | Yerel bilgisayara |

### Performans

| Pratik | Etki |
|--------|------|
| Sayfa başına az nesne | Yüksek |
| GIF hızı düşük | Orta |
| Aynı anda 2+ animasyon yok | Yüksek |
| Pasif sayfa UPDATE | Sıfır (v3.5) |
| USB-OTG > Bluetooth | Yüksek |

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Examples](Examples)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-12 — EasyOLED v3.6.1*