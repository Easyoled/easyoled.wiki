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
- [Komut İşleme Sorunları](#komut-i̇şleme-sorunları)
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

### 🔴 Menü rengi kırmızı kalıyor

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

## Komut İşleme Sorunları

### 🚫 Komut gönderiyorum ama ekranda bir şey olmuyor

**Belirti:** Arduino'dan `TEXT,1,Merhaba,...` gönderiyorsun ama ekran boş.

**Sebep 1:** Komut sonunda `\n` yok. EasyOLED **satır sonu bekler**.

**Çözüm 1:** Arduino'da `Serial.println()` kullan (`print()` değil).
Ya da manuel `\n` ekle.

**Sebep 2:** Bluetooth menü rengi kırmızı (bağlı değil).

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

**Sebep:** O komut için ACK gönderilmiyor. Sadece bazı komutlar
`ACK_OK` gönderir (RESTORE_SCENE, SETSTATE, RADIO_* gibi).

**Çözüm:** `Objects.md` sayfasındaki ilgili nesnenin "update" bölümüne
bak — hangi komutların ACK döndürdüğü orada yazar.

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

**Çözüm 2:** Dosya adını komutla birebir eşleştir. `ARABA.png` ≠ `araba.png`
(bazı Android sürümlerinde). En güvenlisi **küçük harf** kullanmaktır.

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

> 💡 **İpucu:** `scene_N.json` dosyası `.bak` uzantılı yedek bırakır.
> Son başarılı sürüme dönmek için `.bak`'ı `.json` yap.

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

**Sebep:** Bellek sızıntısı (ImageObj clone), çok fazla Timer, ya da
seri port queue şişmesi.

**Çözüm:**
1. Uygulamayı kapat-aç
2. Sahneyi kaydet → **Verileri temizle** → RESTORE_SCENE
3. Aynı anda 3+ animasyonlu GIF çalıştırma

---

## Medya Sorunları

### 🎵 MP3 çalmıyor

**Belirti:** MEDIAPLAYER ekranda ama müzik yok.

**Sebep 1:** `Music/` klasörü yok.

**Çözüm 1:** Telefonun ana dizininde `Music/` klasörü aç ve MP3'leri
buraya koy:
```
/storage/emulated/0/Music/
├── sarki1.mp3
└── sarki2.mp3
```

**Sebep 2:** Desteklenmeyen format.

**Çözüm 2:** Desteklenen formatlar: `.mp3`, `.wav`, `.aac`, `.flac`, `.ogg`

**Sebep 3:** Medya izni yok.

**Çözüm 3:** Ayarlar → Uygulamalar → EasyOLED → İzinler → Müzik ve
ses → izin ver.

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

**Sebep:** Tam sayfa redraw her hareket için çalışıyor.

**Çözüm:** Bu bir **uygulama limiti**. Geliştirici tarafı ileride
partial render iyileştirmesi yapabilir. Şimdilik:
- Aynı sayfada çok fazla nesne olmasın
- Karmaşık resimleri daha küçük boyutlarda kullan

---

## Hâlâ Çözemedim

Sorunun burada yoksa:

1. **[FAQ](FAQ)** sayfasına bak
2. **[GitHub Issues](https://github.com/Easyoled/easyoled/issues)** — mevcut sorunları ara
3. **Yeni issue aç** — şu bilgileri ekle:
   - Android sürümü + cihaz modeli
   - EasyOLED sürümü (☰ → Hakkında)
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

*Son güncelleme: 2026-10-03*