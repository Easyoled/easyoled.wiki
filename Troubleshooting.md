# Troubleshooting

Bu sayfa EasyOLED kullanırken karşılaşabileceğin yaygın sorunları ve
çözümlerini listeler. Önce buraya bak — büyük olasılıkla cevabı
buradadır.

**Format:** Her sorun 3 bölümden oluşur:
- **Belirti** — Ekranda ne görüyorsun?
- **Sebep** — Neden oluyor?
- **Çözüm** — Nasıl düzeltilir?

---

## İçindekiler

- [Bağlantı Sorunları](#bağlantı-sorunları)
- [USB-OTG Sorunları](#usb-otg-sorunları)
- [Komut İşleme Sorunları](#komut-i̇şleme-sorunları)
- [MP_* Medya Kontrol Sorunları](#mp_-medya-kontrol-sorunları)
- [Sensör Sorunları](#sensör-sorunları)
- [GPS Sorunları](#gps-sorunları)
- [Dosya ve Resim Sorunları](#dosya-ve-resim-sorunları)
- [Font Sorunları](#font-sorunları)
- [Sahne (SAVE/RESTORE) Sorunları](#sahne-saverestore-sorunları)
- [Uygulama Çökme / Donma](#uygulama-çökme--donma)
- [Medya Sorunları](#medya-sorunları)
- [VU Metre Sorunları](#vu-metre-sorunları)
- [QR Kod Sorunları](#qr-kod-sorunları)
- [Performans Sorunları](#performans-sorunları)

---

## Bağlantı Sorunları

### 🔌 Bluetooth cihaz listede görünmüyor

**Belirti:** ☰ menü → Bluetooth dediğinde HC-05 / HC-06 listede yok.

**Sebep:** HC-05 telefona eşleştirilmemiş. EasyOLED **sadece eşleştirilmiş**
cihazları gösterir (Android güvenlik kısıtlaması).

**Çözüm:**
1. Telefon **Ayarlar** → **Bluetooth** aç
2. HC-05'in LED'i yavaş yanıp sönene kadar bekle (eşleşme modu)
3. **Yeni cihaz ara** → **HC-05** seç
4. PIN: **1234** veya **0000**
5. EasyOLED'i yeniden aç

---

### 🔵 "Bluetooth'u Aç" dialogu gelmiyor

**Belirti:** Menüden **Bluetooth Bağlantısı**'na basıyorsun, hiçbir şey olmuyor.

**Sebep:** Cihazda Bluetooth donanımı yok.

**Çözüm:** Uygulama otomatik olarak **"Bu cihazda Bluetooth donanımı yok"**
mesajı gösterir. USB-OTG kullanabilirsin.

---

### 🟢 Menü rengi yeşile dönmüyor

**Belirti:** Bağlanıyorsun ama ☰ menü yazısı yeşile dönmüyor.

**Sebep:** `BluetoothSocket.connect()` başarısız. HC-05 zaten başka cihaza
bağlı olabilir, ya da UART hızı yanlış olabilir.

**Çözüm:**
1. HC-05'in başka bir cihaza bağlı **olmadığından** emin ol
2. Arduino'da `bt.begin()` hızı ile telefonun varsayımı uyumlu olmalı
3. HC-05 modülünü **yeniden başlat** (güç kes-ver)
4. Farklı bir HC-05 ile dene (modül bozuk olabilir)

---

### ⚠️ "Bluetooth Hatası" Toast mesajı

**Belirti:** Bağlanırken `Bluetooth Hatası: ...` mesajı çıkıyor.

**Sebep:** IOException — soket koptu, izin yok, ya da modül başka bir
işlemle meşgul.

**Çözüm:** Toast'ta yazan **tam mesajı** not al. Sık görülenler:
- `read failed, socket might closed` → HC-05 yeniden başlat
- `Permission denied` → Ayarlar → Uygulamalar → EasyOLED → İzinler → Bluetooth'u aç

---

## USB-OTG Sorunları

### 🔌 USB cihaz listesi boş

**Belirti:** ☰ → USB Bağlantısı → "Desteklenen USB Cihaz Bulunamadı" mesajı.

**Sebep 1:** Bağlı USB-Serial çip desteklenmiyor.

**Çözüm 1:** Desteklenen çipler:
- ✅ FT232RL
- ✅ CH340 / CH341
- ✅ CP2102 / CP2104
- ⚠️ PL2303 (bazı sürümler HXA/XA)
- ❌ Diğerleri

**Sebep 2:** OTG kablosu data desteklemiyor (sadece şarj).

**Çözüm 2:** Farklı bir OTG kablosu dene (data transferi destekleyen).

**Sebep 3:** Telefonun OTG desteği kapalı.

**Çözüm 3:** Ayarlar → Bağlantı → **OTG** (bazı telefonlarda) → aç

---

### 🔒 USB izin dialogu gelmiyor

**Belirti:** Cihazı seçiyorsun ama "İzin ver" dialogu açılmıyor.

**Sebep:** Android `PendingIntent` bayrağı (FLAG_MUTABLE) uyumsuz.

**Çözüm:** EasyOLED zaten Android sürümüne göre otomatik bayrak seçer.
Sorun devam ederse:
1. Uygulamayı kapat-aç
2. Kabloyu çıkar-tak
3. Başka bir USB port (varsa) dene

---

### ⚠️ "USB bağlantısı başarısız"

**Belirti:** İzin veriliyor ama bağlantı kurulmuyor.

**Sebep 1:** Baud rate uyumsuz.

**Çözüm 1:** EasyOLED **115200** kullanır. Arduino `Serial.begin(115200)`
olmalı.

**Sebep 2:** USB başka bir uygulama tarafından işgal edilmiş.

**Çözüm 2:** Başka seri terminal (Arduino Serial Monitor vb.) açıksa kapat.

**Sebep 3:** Kablo temassızlığı.

**Çözüm 3:** Kabloyu sıkıca tak, farklı kablo/kart dene.

---

### 🔋 USB-OTG ile telefon şarj olmuyor

**Belirti:** Bağlantı sırasında pil azalıyor.

**Sebep:** USB-OTG standardı — telefon **harici cihaza güç verir**,
şarj almaz.

**Çözüm:** Bu normaldir. Uzun oturumlar için:
- Kablosuz şarj (destekliyorsa)
- Y veya splitter kablo (harici güç kaynağı ile)
- Şarjı dolu telefon kullan

---

## Komut İşleme Sorunları

### 🚫 Komut gönderiyorum ama ekranda bir şey olmuyor

**Belirti:** Arduino'dan `TEXT,1,Merhaba,...` gönderiyorsun ama ekran boş.

**Sebep 1:** Komut sonunda `\n` yok. EasyOLED **satır sonu bekler**.

**Çözüm 1:** Arduino'da `Serial.println()` kullan (`print()` değil).
Ya da manuel `\n` ekle.

**Sebep 2:** Bluetooth / USB menü rengi kırmızı (bağlı değil).

**Çözüm 2:** Önce bağlantıyı kur. Sorun bağlantı ise yukarıdaki
"Bağlantı Sorunları"na bak.

**Sebep 3:** Komut sözdizimi hatalı.

**Çözüm 3:** Arduino'ya PING gönder:
```cpp
bt.println("PING");
```
`PONG` alıyorsan bağlantı iyi. Almıyorsan bağlantı sorunu.

---

### ❌ `ERR:PARSE_EXCEPTION` alıyorum

**Belirti:** Ekranda veya Arduino'da `ERR:PARSE_EXCEPTION:...` mesajı.

**Sebep:** Komut parametreleri hatalı (örn. sayı yerine harf).

**Çözüm:** Sorunlu komutu **ikiye böl** — hangi parametrenin hatalı
olduğunu bul. Örnek:
```
# Yanlış
TEXT,1,Merhaba,abc,100,32
#                          ↑ x koordinatı sayı olmalı

# Doğru
TEXT,1,Merhaba,50,100,32
```

---

### 📋 Cevap gelmiyor — `ACK_OK` bekliyorum

**Belirti:** Komut gönderiyorsun ama `ACK_OK:...` gelmiyor.

**Sebep 1:** O komut için ACK gönderilmiyor. ACK alan komutlar:

```
UPDATE, UPD, U, WAVE_DATA, DEL, CLEAR, UNDO, MOVE, VIS
MP_MODE, MP_PLAY, MP_PAUSE, MP_TOGGLE, MP_STOP,
MP_NEXT, MP_PREV, MP_VOL_UP, MP_VOL_DOWN, MP_MUTE, MP_STATUS
SENSOR_START, SENSOR_STOP
```

**Sebep 2:** UI tetiklemeli komutlar (ActionButton / butona basımı) ACK
**beklemez** — Arduino komut göndermediği için.

**Çözüm:** Doğru komutu kullandığından emin ol. Ayrıntılı liste →
[Controls](Controls)

---

## MP_* Medya Kontrol Sorunları

### 🎵 MP_PLAY çalışmıyor

**Belirti:** `MP_PLAY,201` gönderiyorsun ama müzik başlamıyor.

**Sebep 1:** MediaPlayerObj id yanlış.

**Çözüm 1:** `GET_ID_INFO` ile kontrol et — `ID_INFO:PAGE=x,MAX=y`

**Sebep 2:** MediaStore boş (hiç müzik bulunamadı).

**Çözüm 2:** Müzik iznini ver ve `MEDIAPLAYER` nesnesini yeniden oluştur.
MediaStore ilk taramada listeyi doldurur.

**Sebep 3:** Müzik izni yok.

**Çözüm 3:** Ayarlar → Uygulamalar → EasyOLED → İzinler → Müzik ve ses
(Android 13+) veya Depolama (Android 12-)

---

### 🎵 MP3 çalıyor ama şarkı listesi boş / şarkı seçilemiyor

**Belirti:** Çalıyor ama listede şarkı yok.

**Sebep:** MediaStore filtrelerine uyan müzik yok.

**Çözüm:** EasyOLED v3.5 filtresi:
- `IS_MUSIC != 0` (müzik olarak işaretli)
- Süre > 10 saniye
- Uzantı: mp3, m4a, aac, wav, flac, ogg, opus

**Kontrol:**
- Müziklerin 10 saniyeden uzun mu?
- Telefonu yeniden başlat (MediaStore yeniden taranır)
- Bir medya oynatıcı aç (MediaStore tetiklenir)

> 💡 **Müzik klasörü artık ZORUNLU DEĞİL.** MediaStore kullanılıyor —
> müzikler hangi klasörde olursa olsun (Downloads, WhatsApp, kendi
> klasörün) otomatik listelenir.

---

### 🔇 MP_MUTE MP3 modunda işe yaramıyor

**Belirti:** MP3 çalarken `MP_MUTE,201` gönderiyorsun ama ses kesilmiyor.

**Sebep:** **v3.5'te bilinen sınırlama.** `MP_MUTE` şu an sadece
**radyo sesini** toggle eder.

**Çözüm (geçici):**
- Sistem ses tuşlarını kullan
- `MP_VOL_DOWN,201` birkaç kez gönder

**Kalıcı çözüm:** v3.6'da düzeltilecek (Yol Haritası'nda).

---

### 📊 MP_STATUS yanıt vermiyor

**Belirti:** `MP_STATUS,201` gönderiyorsun, cevap yok.

**Sebep 1:** MediaPlayerObj id yok.

**Çözüm 1:** `GET_ID_INFO` ile kontrol et. Yanıt:
```
MP_STATUS:201:MP3:PLAYING:Şarkı Adı:35:236:201:SD
```
Veya hata:
```
ERR:MP_STATUS:OBJ_NOT_FOUND:201
```

**Sebep 2:** Cevap hem `MP_STATUS:...` hem `ACK_OK` olarak gelir.
İkisini de dinle.

---

### 🎵 MP_STOP sonrası MP_PLAY aynı yerden devam ediyor

**Belirti:** STOP sonrası PLAY aynı saniyeden başlıyor, baştan değil.

**Sebep:** Bu davranış yanlış — STOP **baştan** başlatmalı.

**Çözüm:** v3.5'te doğru davranış:
- `MP_STOP` → player serbest bırakılır
- `MP_PLAY` → **aynı şarkı BAŞTAN** başlar
- `MP_PAUSE` → kaldığı saniyeden devam

Eğer baştan başlamıyorsa, `MP_PLAY` yerine `MP_TOGGLE` kullanmış
olabilirsin. `MP_TOGGLE` duraklatılmış oynatıcıyı **devam ettirir**.

---

## Sensör Sorunları

### 📡 SENSOR_START gönderdim, veri gelmiyor

**Belirti:** `SENSOR_START,light,500` gönderiyorsun, veri akmıyor.

**Sebep 1:** Aynı anda başka sensör aktif.

**Çözüm 1:** EasyOLED **tek seferde tek sensör** destekler. Yeni
`SENSOR_START` gelirse öncekini **otomatik kapatır**. `ACK_OK:SENSOR_START:<name>:<ms>`
yanıtını kontrol et.

**Sebep 2:** Sensör cihazda yok.

**Çözüm 2:** `SENSOR_LIST` gönder → mevcut sensörleri gör:
```
SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps
```

**Sebep 3:** İnterval çok uzun.

**Çözüm 3:** Test için 200-500 ms kullan (5000 ms çok uzun).

**Sebep 4:** GPS veya adım sensörü için izin yok.

**Çözüm 4:** GPS → Konum izni; Adım → Fiziksel Aktivite izni.

---

### ❌ `ERR:SENSOR_NOT_FOUND:name`

**Belirti:** Sensör ismini yanlış yazdın.

**Çözüm:** Desteklenen isimler **tam olarak** şunlar:
```
light, accel, gyro, mag, prox, step, pressure, battery, gps
```

`ışık` değil → **`light`**
`ivme` değil → **`accel`**

---

### 📊 Sensör verisi çok hızlı/yavaş geliyor

**Belirti:** İnterval ayarladığın gibi çalışmıyor.

**Sebep:** İnterval 50-60000 ms arası olmalı. Altı/üstü kırpılır.

**Çözüm:** Geçerli aralık: **50 - 60000 ms**. Test için 500 önerilir.

---

### 🔋 Battery sensörü 0 dönüyor

**Belirti:** `SENSOR_DATA:battery,0` geliyor.

**Sebep:** BatteryManager sadece belirli Android sürümlerinde çalışır.

**Çözüm:** Android 5.0+ gerekir. Çoğu cihazda çalışır — sorun devam
ederse GitHub Issue aç.

---

## GPS Sorunları

### 🛰️ `ERR:GPS_LOCATION_OFF` alıyorum

**Belirti:** `SENSOR_START,gps,1000` → hata.

**Sebep:** Sistem konum servisi kapalı.

**Çözüm:**
1. `GPS_STATUS` gönder → `GPS_STATUS:off:idle` dönerse konum kapalı
2. `GPS_ENABLE` gönder → sistem konum ayarları açılır
3. Kullanıcı **manuel olarak konumu açar**
4. `SENSOR_START,gps,1000` yeniden gönder

---

### 🛰️ `ERR:GPS_PERMISSION_DENIED`

**Belirti:** İzin verilmemiş.

**Çözüm:** Ayarlar → Uygulamalar → EasyOLED → İzinler → **Konum** →
**İzin ver** (Hem "Hassas" hem "Yaklaşık" açık olmalı)

> ⚠️ Android 12+ iki konum izni ister: `ACCESS_FINE_LOCATION` +
> `ACCESS_COARSE_LOCATION`. İkisini de ver.

---

### 🛰️ GPS_STATUS:on:idle ama veri gelmiyor

**Belirti:** GPS açık ama streaming değil.

**Sebep:** GPS henüz kilitlenmedi.

**Çözüm:**
- Açık alanda dene (kapalı alanda GPS kilidi zor)
- 30-60 saniye bekle (ilk kilit uzun sürer)
- `SENSOR_START,gps,1000` gönder
- `GPS_STATUS` ile **streaming** durumunu kontrol et

---

## Dosya ve Resim Sorunları

### 🖼️ `ERR:IMAGE:FILE_NOT_FOUND` alıyorum

**Belirti:** `IMAGE` komutu gönderiyorsun ama resim görünmüyor, hata
mesajı geliyor.

**Sebep 1:** Dosya `images/` klasöründe değil.

**Çözüm 1:** Resmi `oledresim/images/` altına kopyala:
```
oledresim/
└── images/
    └── araba.png     ← Burada olmalı
```

**Sebep 2:** Dosya adı yanlış yazılmış (büyük/küçük harf).

**Çözüm 2:** EasyOLED v3.5 **case-insensitive** arama yapar (`Araba.PNG`
ile `araba.png` aynı kabul edilir). Ama yazım hatası varsa bulunamaz.

**Sebep 3:** Dosya bozuk (0 byte ya da bozuk PNG).

**Çözüm 3:** Resmi bilgisayarda aç — açılıyorsa Android'de de açılır.
Açılmıyorsa resmi yeniden indir/kaydet.

---

### 🎨 Resim çok bulanık / taşmış

**Belirti:** Resim görünüyor ama kalitesiz.

**Sebep:** `scaleType` yanlış. Default `0=FIT` oranı koruyup sığdırır.
`2=STRETCH` bozar.

**Çözüm:** `SETSTATE,id,scaleType,1` (FILL) dene. `1=FILL` pencereyi
tamamen kaplar (kırpma olabilir ama net görünür).

---

### ⭕ Yuvarlak resim (`shape=1`) görünmüyor

**Belirti:** `shape=1` verdin ama daire ortada değil.

**Sebep:** Yuvarlak modda **x,y = MERKEZ**, **width = ÇAP**.

**Çözüm:** Koordinatları gözden geçir:

```
# YANLIŞ: x,y sol üst zannetme
IMAGE,10,50,50,150,150,kadran.png,...,1

# DOĞRU: x,y = merkez (200,200), width = çap (150)
IMAGE,10,200,200,150,150,kadran.png,...,1
```

`height` görmezden gelinir. Sadece `width` (çap) belirleyicidir.

---

### 🗂️ Klasör seçim ekranı açılmıyor

**Belirti:** Android 10+ cihazda ilk açılışta klasör seçici çıkmıyor.

**Sebep:** SAF izni zaten verilmiş ama klasör silinmiş.

**Çözüm:**
1. Ayarlar → Uygulamalar → EasyOLED → Depolama → **Verileri temizle**
2. Uygulamayı yeniden aç → klasör seçici çıkar
3. `oledresim` klasörünü yeniden seç

---

## Font Sorunları

### 🔤 Özel font yüklenmiyor

**Belirti:** `FONTLIST` gönderiyorsun ama kendi fontun listede yok.

**Sebep 1:** Font dosyası `fonts/` altında değil.

**Çözüm 1:** Yeri kontrol et:
```
oledresim/
└── fonts/
    ├── font.txt
    └── myfont.ttf     ← Burada olmalı
```

**Sebep 2:** `font.txt` yanlış formatta.

**Çözüm 2:** Doğru format:
```
4,myfont.ttf
5,digital.ttf
```
- Her satır: `numara,dosya_adı`
- Numara 4-255 arası olmalı
- 1, 2, 3 rezerve (sistem fontları)

**Sebep 3:** Font dosyası desteklenmeyen formatta.

**Çözüm 3:** Sadece `.ttf` ve `.otf` desteklenir. `.woff`, `.woff2` çalışmaz.

---

### 🌍 Türkçe karakterler bozuk görünüyor

**Belirti:** "Merhaba" yerine "Merhaba" gibi karakter hataları.

**Sebep:** Font Türkçe karakterleri desteklemiyor.

**Çözüm:** Türkçe destekli font kullan (DejaVu, Noto gibi). Font
editöründe karakter setini kontrol et.

---

## Sahne (SAVE/RESTORE) Sorunları

### 💾 `SAVE_SCENE` çalışmıyor

**Belirti:** `SAVE_SCENE,1` gönderiyorsun ama `scene_1.json` oluşmuyor.

**Sebep 1:** Klasör seçilmemiş (SAF izni yok).

**Çözüm 1:** Uygulamayı yeniden başlat — klasör seçici çıkar.

**Sebep 2:** Disk dolu.

**Çözüm 2:** Telefonun boş alanını kontrol et (100 MB yeter).

**Sebep 3:** Dosya yazma izni yok.

**Çözüm 3:** Ayarlar → Uygulamalar → EasyOLED → İzinler → Depolama
açık mı kontrol et.

---

### ⚠️ `scene_x.json` kopyaladım ama restore çalışmıyor

**Belirti:** Telefon A'dan telefon B'ye `scene_0.json` … `scene_9.json`
kopyaladın, ama restore ettiğinde **yanlış sahne** yükleniyor —
üstelik hangi slotu çağırırsan çağır **hep aynı içerik** geliyor.

**Sebep:** Android'in **SAF (Storage Access Framework)** sistemi,
kopyalanan dosyaların **URI izinlerini** yeni cihazda eşleştiremez.
Sonuç: hangi slotu çağırırsan çağır **aynı sahne** yüklenir.
0-9 arası slotların hepsi aynı veriyi gösterir.

**Çözüm:**
- ❌ `scene_x.json` dosyalarını **kopyalamayın**
- ✅ Yeni telefonda sahneleri **tekrar `SAVE_SCENE` ile kaydedin**
  — bu sefer izinler yeni cihaza göre oluşturulur

**Kopyalanabilen dosyalar (sorunsuz):**
- ✅ `images/` (tüm resimler)
- ✅ `icons/` (ICON resimleri)
- ✅ `fonts/` (font.txt + .ttf/.otf)
- ✅ `radio.txt`
- ✅ `radyo.m3u`

**Kopyalanmayan (sadece bu dosyalar):**
- ❌ `scene_0.json` … `scene_9.json`

> 💡 **Detaylı açıklama:** [Installation — scene_N.json uyarısı](Installation#-scene_njson--sahne-yedekleri-kök)

---

### 🔄 `RESTORE_SCENE` eski sahneyi geri getiriyor

**Belirti:** Yeni değişiklikler kaybolmuş, eski hali geri gelmiş.

**Sebep:** `SAVE_SCENE` çağrılmadı. `SETSTATE` yaptın ama sahneyi
kaydetmedin.

**Çözüm:**
- `SETSTATE` → kalıcı olur ama **sadece uygulama açıkken**
- `SAVE_SCENE,N` → diske yazar, uygulama kapanıp açılsa da kalır

**Kural:** Değişiklikleri kalıcı yapmak için `SAVE_SCENE` şart.

---

### ⚠️ Scene dosyası bozuk

**Belirti:** `RESTORE_SCENE` → `ERR:RESTORE_SCENE:JSON_PARSE_ERROR`.

**Sebep:** Dosya yarıda kesilmiş yazılmış, ya da elle bozulmuş.

**Çözüm:**
- Farklı bir slot dene
- Bozuk dosyayı sil (`scene_N.json`)
- Sahneyi yeniden oluştur ve kaydet

---

### 📂 Menüden "Sahne Geri Yükle" boş slot gösteriyor

**Belirti:** Menüden restore edeceksin ama tüm slotlar gri görünüyor.

**Sebep 1:** Hiç sahne kaydedilmemiş.

**Çözüm 1:** Arduino'dan `SAVE_SCENE,0` … `SAVE_SCENE,9` gönder.

**Sebep 2:** SAF izni kayboldu.

**Çözüm 2:** Ayarlar → Verileri temizle → klasörü yeniden seç.

---

## Uygulama Çökme / Donma

### 💥 Arduino hızlı komut gönderince uygulama kapanıyor

**Belirti:** Arka arkaya 10+ komut gönderince ekran donuyor ya da
uygulama kapanıyor.

**Sebep:** HC-05 tamponu 230 byte. Bluetooth bir anda büyük paket
gönderir → UI thread bloke olur → ANR/crash.

**Çözüm 1 (önerilen):** Arduino'da **WAIT/RESUME** destekle:
```cpp
// Uygulama gönderiyor: CMD:WAIT  → Arduino durur
// Uygulama gönderiyor: CMD:RESUME → Arduino devam eder
```

Arduino kodunda:
```cpp
bool paused = false;

void loop() {
  if (bt.available()) {
    String line = bt.readStringUntil('\n');
    if (line.startsWith("CMD:WAIT")) paused = true;
    else if (line.startsWith("CMD:RESUME")) paused = false;
  }
  
  if (paused) {
    delay(10);
    return;   // Komut göndermeyi duraklat
  }
  
  // Normal komut gönderimi
  sendCommands();
}
```

**Çözüm 2:** Komutları **100-200ms arayla** gönder (delay ile).

**Çözüm 3:** Büyük burst'ler için `U` komutu (fast-update) kullan.
Parser atlanır, hızlıdır.

---

### 🐌 Uygulama yavaşlıyor

**Belirti:** Zamanla her hareket gecikmeli.

**Sebep:** Bellek sızıntısı, çok fazla Timer, ya da seri port queue şişmesi.

**Çözüm:**
1. Uygulamayı kapat-aç
2. Sahneyi kaydet → **Verileri temizle** → RESTORE_SCENE
3. Aynı anda 3+ animasyonlu GIF çalıştırma

---

## Medya Sorunları

### 🎵 MP3 çalmıyor

**Belirti:** MEDIAPLAYER ekranda ama müzik yok.

**Sebep 1:** MediaStore boş (hiç müzik bulunamadı).

**Çözüm 1:** v3.5'ten itibaren müzikler **MediaStore API** ile okunur.
Filtreler:
- Uzantı: mp3, m4a, aac, wav, flac, ogg, opus
- Süre > 10 saniye
- `IS_MUSIC != 0` (müzik olarak etiketli)

**Kontrol:**
- Müzik > 10 saniye mi?
- Telefonu yeniden başlat (MediaStore taraması)
- Bir medya oynatıcı aç (tarama tetiklenir)

> 💡 **Müzik klasörü ZORUNLU DEĞİL** — `Music/` altında olması
> gerekmiyor. Downloads, WhatsApp, kendi klasörün — neresi olursa
> olsun MediaStore görür.

**Sebep 2:** Medya izni yok.

**Çözüm 2:** 
- Android 13+ → Ayarlar → İzinler → **Müzik ve ses**
- Android 12- → Ayarlar → İzinler → **Depolama**

---

### 📻 İnternet radyosu çalmıyor

**Belirti:** RADIO_LOAD, istasyon seçildi ama ses yok.

**Sebep 1:** Stream URL geçersiz.

**Çözüm 1:** URL'yi tarayıcıda test et — çalıyor mu?

**Sebep 2:** `radyo.m3u` dosyası kökte değil.

**Çözüm 2:** Dosya `oledresim/radyo.m3u` olmalı (alt klasör değil).

**Sebep 3:** Format hatalı.

**Çözüm 3:** Doğru M3U formatı:
```
#EXTM3U
#EXTINF:-1,Radyo Adı
http://stream.example.com/radio
```

---

### 🔊 Radyo sesi çok kısık / hiç yok

**Belirti:** Stream yükleniyor ama ses yok.

**Sebep:** Radyo mute'lu, ya da ses seviyesi 0.

**Çözüm:**
```
RADIO_MUTE    → toggle et
RADIO_STATUS  → durum kontrol
```

---

## VU Metre Sorunları

### 📊 VU barlar hareket etmiyor

**Belirti:** Müzik çalıyor ama SegmentBar'lar hareketsiz.

**Sebep 1:** `VU_SOURCE` çağrılmadı.

**Çözüm 1:** Önce barları oluştur, sonra bağla:
```
SEGMENTBAR,5,10,10,40,300,20,1,0,100,0,#00FF00,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF
SEGMENTBAR,6,60,10,40,300,20,1,0,100,0,#00FF00,#FFAA00,#FF0000,70,90,3,#333333,#FFFFFF
VU_SOURCE,5,6
```

**Sebep 2:** RECORD_AUDIO izni yok.

**Çözüm 2:** Ayarlar → Uygulamalar → EasyOLED → İzinler → Mikrofon →
izin ver. Uygulamayı yeniden başlat.

**Sebep 3:** Aktif player yok.

**Çözüm 3:** Önce müzik/radyo çal, sonra VU_SOURCE gönder.

---

### 📉 Barlar çok hassas / az hareket ediyor

**Belirti:** Müzik sırasında barlar ya hiç oynamıyor ya da hep full.

**Sebep:** `VU_GAIN` default 0.35 — bazı cihazlar için ayarsız.

**Çözüm:** Kalibrasyon yap:
- **Çok hareketli:** `VU_GAIN,0.2`
- **Çok az hareketli:** `VU_GAIN,0.7`
- **Dengeli:** `VU_GAIN,0.35` (default)

---

## QR Kod Sorunları

### 📷 QR tarayıcı açılmıyor

**Belirti:** QRCodeObj'ye dokunuyorsun ama kamera gelmiyor.

**Sebep:** Kamera izni yok.

**Çözüm:** Ayarlar → Uygulamalar → EasyOLED → İzinler → Kamera →
izin ver. QRCodeObj'ye tekrar dokun.

---

### ❌ QR okunmuyor

**Belirti:** Kamera açık ama QR algılanmıyor.

**Çözüm:**
1. **Işık:** Karanlıkta çalışmaz, aydınlık ortam
2. **Mesafe:** QR'ı 15-30 cm arasından göster
3. **Açı:** Düz tut, eğme
4. **Kalite:** QR net ve büyük olsun

---

## Performans Sorunları

### 🐢 Arduino'dan gelen komutlar gecikiyor

**Belirti:** Komut gönderiyorsun ama ekranda 1-2 sn sonra görünüyor.

**Sebep 1:** Bluetooth tamponu birikmiş.

**Çözüm 1:** HC-05 UART hızını düşür. 115200 → 38400:
```
AT+UART=38400,0,0
```
(HC-05'i AT moduna alma: KEY pinini VCC'ye bağla, USB'den AT komutlarını gönder)

**Sebep 2:** Seri port queue şişmiş.

**Çözüm 2:** Uygulamayı yeniden başlat.

**Sebep 3:** Çok fazla animasyonlu nesne.

**Çözüm 3:** Aynı anda çalışan GIF / ScrollText / DCLOCK sayısını azalt.

---

### ⚡ Ekran yenilenmesi yavaş

**Belirti:** Slider/POT çekerken kare atlıyor.

**Sebep 1:** Çok sayfalı projede pasif sayfa render'ı — **v3.5'te
çözüldü.** Sayfa bazlı optimizasyonla pasif sayfalar çizilmez.

**Çözüm 1:** v3.5'e güncelle.

**Sebep 2:** Aktif sayfada çok fazla karmaşık nesne.

**Çözüm 2:**
- Karmaşık resimleri daha küçük boyutlarda kullan
- GIF hızını düşür (`speed=0.5`)
- Aynı sayfada çok fazla nesne olmasın

**Sebep 3:** Aynı anda birden fazla animasyonlu nesne.

**Çözüm 3:** Aynı sayfada en fazla 2 animasyonlu nesne (GIF, ScrollText,
DCLOCK) tut.

---

## 📌 Bilinen Sınırlamalar

### Android 6.0'da Sayfa 10 Titremesi
Sayfa 10 (Inspector) dolu olduğunda **Android 6.0** cihazlarda görsel titreme olabilir. Android'in eski `Bitmap` yönetiminden kaynaklanır. Android 7.0+ cihazlarda sorun yoktur. *(Program bug'ı değildir.)*

### UNO SoftwareSerial + 115200 Baud
Bazı Arduino UNO klonlarında 115200 baud'da soft-serial bit hatası görülebilir. Eğer USB üzerinden veri kaybı yaşıyorsanız Arduino'da `SoftwareSerial.begin(38400)` kullanın. *(v3.6.0'da uygulama içinden USB hız seçimi eklenecek).*

## Hâlâ Çözemedim

Sorunun burada yoksa:

1. **[FAQ](FAQ)** sayfasına bak
2. **[GitHub Issues](https://github.com/Easyoled/easyoled/issues)** — mevcut sorunları ara
3. **Yeni issue aç** — şu bilgileri ekle:
   - Android sürümü + cihaz modeli
   - EasyOLED sürümü (☰ → Hakkında)
   - Bağlantı türü (Bluetooth / USB-OTG)
   - Hata mesajının **tam metni**
   - Adımlar (yeniden üretme yolu)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Examples](Examples)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-17*