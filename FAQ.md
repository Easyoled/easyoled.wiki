# Sıkça Sorulan Sorular (SSS)

EasyOLED Android uygulamasıyla ilgili en çok karşılaşılan sorular ve çözümleri.

---

## 📥 Kurulum ve İzinler

### ❓ Klasör seçiciyi yanlış yere tıkladım, ne olur?

**Cevap:** Klasör seçici **o an içinde bulunduğun klasörü** seçer. Eğer
`oledresim` klasörünün **içine girmeden** alt bardaki butona bastıysan,
üst dizin (Dahili depolama) seçilmiş olur. Bu durumda:

**Çözüm:**
1. **Ayarlar → Uygulamalar → EasyOLED → Depolama → Verileri Temizle**
2. Uygulamayı yeniden aç
3. Klasör seçici tekrar çıkar → **bu sefer `oledresim` klasörünün içine gir**, sonra seç

Ayrıntılı adımlar → [Installation](Installation#adım-adım-klasör-seçimi)

---

### ❓ Hangi izinler zorunlu, hangileri opsiyonel?

**Cevap:**

| İzin | Zorunlu mu? | Ne için? |
|------|-------------|----------|
| **Depolama** | ✅ Zorunlu | Klasör seçimi + dosya erişimi |
| **Bluetooth** (Android 12+) | ⚠️ Bağlantı için | HC-05/HC-06 |
| **Kamera** | ❌ Opsiyonel | QR kod okuma |
| **Mikrofon** | ❌ Opsiyonel | Internal VU metre |
| **Konum** | ❌ Opsiyonel | GPS sensörü |
| **Fiziksel Aktivite** | ❌ Opsiyonel | Adım sensörü (Android 10+) |

İlk ikisini (Depolama + Bluetooth) **reddetme**. Diğerleri kullanmadığın özellikler için gerekli değil.

---

### ❓ Android 13+ cihazımda müzik izni (`READ_MEDIA_AUDIO`) istiyor, neden?

**Cevap:** Android 13'ten itibaren depolama izni ikiye ayrıldı:
- Genel dosyalar → `READ_EXTERNAL_STORAGE`
- Müzik dosyaları → `READ_MEDIA_AUDIO` (ayrı)

EasyOLED müzik listesini gösterebilmek için bu izni ister. Vermezsen müzik listesi boş görünür — diğer özellikler çalışır.

---

## 📶 Bağlantı

### ❓ Bluetooth bağlanmıyor, ne yapmalıyım?

**Cevap:** Sırayla kontrol et:

1. **HC-05 eşleştirilmiş mi?** Telefon **Ayarlar → Bluetooth** → HC-05 listede olmalı
2. **HC-05 LED yanıp sönüyor mu?** Hızlı yanıp sönme → eşleşmemiş; yavaş yanıp sönme → bağlantı bekliyor
3. **EasyOLED menüsünde görünüyor mu?** Menü → Bluetooth → cihaz listesi
4. **Başka bir uygulama bağlı mı?** Aynı anda tek uygulama HC-05'e bağlanabilir — diğerini kapat
5. **Bluetooth kapalıysa** → menüden seçince uygulama sana sorar

---

### ❓ USB-OTG bağlanmıyor, hangi çipler destekliyor?

**Cevap:** EasyOLED şu USB-Serial çiplerini destekler:

| Çip | Durum |
|-----|-------|
| **FT232RL** | ✅ Test edildi |
| **CH340 / CH341** | ✅ Destekli |
| **CP2102 / CP2104** | ✅ Destekli |
| **PL2303** | ⚠️ Bazı sürümler (HXA/XA) çalışmayabilir |
| **Diğer** | ❌ Desteklenmiyor |

**Sorunlar:**
- **Cihaz listesi boş** → Çip desteklenmiyor veya OTG kablosu data desteklemiyor (bazı kablolar sadece şarj için)
- **Bağlanıyor ama veri gelmiyor** → Baud rate uyumsuzluğu (EasyOLED 115200 kullanır; Arduino `Serial.begin(115200)`)
- **İzin dialogu gelmiyor** → Telefonun OTG desteği kapalı olabilir (Ayarlar → Bağlantı → OTG)

---

### ❓ USB-OTG ile şarj olamıyorum, normal mi?

**Cevap:** Evet. USB-OTG kullanıldığında telefon **harici cihaza güç verir**, şarj almaz. Uzun oturumlar için telefonu başka bir kanaldan (kablosuz şarj) besleyebilirsin.

---

## 🎵 Müzik ve MediaPlayer

### ❓ Müzik listesi boş görünüyor, ne yapmalıyım?

**Cevap:** EasyOLED v3.5'ten itibaren **MediaStore API** kullanır — dizin taraması yapmaz. Müzikler aşağıdaki filtreye uymalı:

| Filtre | Değer |
|--------|-------|
| `IS_MUSIC` işareti | `≠ 0` (müzik olarak etiketli) |
| Süre | **> 10 saniye** |
| Uzantı | mp3, m4a, aac, wav, flac, ogg, opus |

**Kontrol listesi:**
1. **Müzik izni verilmiş mi?** (Ayarlar → Uygulamalar → EasyOLED → İzinler)
2. **Müzikler > 10 saniye mi?** Kısa ses kayıtları/bildirim sesleri filtrelenir
3. **Dosya uzantısı destekleniyor mu?**
4. **MediaStore indekslenmiş mi?** Telefona yeni müzik attıysan, telefonu yeniden başlat veya bir medya oynatıcı aç (MediaStore taraması tetiklenir)

> 💡 **Önemli:** Artık `Music/` klasörü **zorunlu değil**. Müzikler Downloads, WhatsApp sesleri, kendi klasörün — neresi olursa olsun MediaStore görür.

---

### ❓ MP_MUTE MP3 çalarken işe yaramıyor?

**Cevap:** Doğru — bu **v3.5'te bilinen bir sınırlama**. `MP_MUTE` komutu **şu an sadece radyo sesini** toggle eder. MP3 modunda etkisizdir.

**Geçici çözüm:**
- Sistem ses tuşlarını kullan (yan tuşlar → `STREAM_MUSIC`)
- Veya `MP_VOL_DOWN` komutunu birkaç kez gönder (sessize kadar indir)

**Kalıcı çözüm:** v3.6'da düzeltilecek (Yol Haritası'nda).

---

### ❓ Şarkı isimleri bozuk görünüyor (ör. "Ã¶" yerine "ö")?

**Cevap:** MediaStore'dan gelen başlıkta mojibake (encoding bozukluğu) vardır. EasyOLED otomatik düzeltme yapar (legacy mojibake kurtarma) ama bazı özel karakterler kaçabilir.

**Geçici çözüm:**
- Şarkı meta verisini bir tag editörü ile düzelt (MP3Tag, Mp3tag vb.)
- Ya da EasyOLED Design programında şarkı ismini TEXT ile manuel yaz

---

### ❓ Şarkı çalarken telefonu yeniden başlattım, çalmaya devam etmiyor?

**Cevap:** Bu **tasarım kararıdır**. Şarkı **index'i** (kaçıncı şarkıda olduğun) RAM'de tutulur, `onPause` / `onStop`'ta diske yazılır. Uygulama kapanınca:
- Şarkı index'i **hatırlanır** (son çaldığın sıraya yakın)
- Ama **kaldığı saniyeden değil, şarkının BAŞINDAN** başlar

Bu davranış bilinçli — Android arka plan kısıtlamaları nedeniyle pozisyon kaydedilmiyor.

---

## 💾 Sahne Kayıt / Restore

### ❓ İki telefon arasında `scene_x.json` kopyaladım, restore ettiğimde yanlış sahne geliyor!

**Cevap:** Bu **bilinen bir SAF sınırlamasıdır**. Kopyalanan `scene_0.json` … `scene_9.json` dosyalarının **hepsi aynı sahne** gibi yüklenir. Sebep: Android'in **SAF (Storage Access Framework)** sistemi, kopyalanan dosyaların **URI izinlerini** yeni telefonda eşleştiremez; sonuç olarak hangi slotu çağırırsan çağır **aynı içerik** gelir.

**Çözüm:**
- ❌ `scene_x.json` dosyalarını **kopyalamayın**
- ✅ Yeni telefonda sahneleri **tekrar `SAVE_SCENE` ile kaydedin** — bu sefer izinler yeni cihaza göre oluşturulur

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

### ❓ Menüden "Sahne Geri Yükle" boş slot gösteriyor ama dosya var?

**Cevap:** Slot listesi renk kodludur:
- **Siyah** → Dolu slot (dosya var)
- **Gri** → Boş slot

Eğer siyah görünüyorsa ve restore edemiyorsan:
1. **Dosya bozuk olabilir** → başka slottan kaydet
2. **SAF izni kaybolmuş olabilir** → Ayarlar → Verileri Temizle → klasörü yeniden seç
3. **Scene JSON eski versiyon** → EasyOLED v1/v2 formatını destekler, ama bozuksa restore başarısız olur

---

### ❓ Sahnemi kaydettim ama restore ederken nesneler kayboldu?

**Cevap:** Olası sebepler:

1. **UPDATE vs SETSTATE karışıklığı** — `UPDATE` ile yapılan değişiklikler **SAVE_SCENE'e kaydedilmez**. Kalıcı olmasını istediğin değişiklikler için `SETSTATE` kullan.
2. **Timer/radyo/mediaplayer runtime durumu** kaydedilmez — bunlar restore sonrası yeniden başlar
3. **Resim dosyaları eksik** — `images/` klasöründeki dosyalar taşınmamışsa nesneler görünmez

---

## 📡 Sensörler

### ❓ SENSOR_START gönderdim ama veri gelmiyor?

**Cevap:** Sırayla kontrol et:

1. **İzin verilmiş mi?**
   - Işık/ivme/jiroskop için özel izin **yok** (kamera izni gerekmez)
   - **GPS için** → `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION`
   - **Adım için** → `ACTIVITY_RECOGNITION` (Android 10+)
2. **Aynı anda başka sensör aktif mi?** — EasyOLED **tek seferde tek sensör** destekler. Yeni `SENSOR_START` gelirse öncekini otomatik kapatır. Yanıt: `ACK_OK:SENSOR_START:<name>:<ms>`
3. **Sensör cihazda var mı?** → `SENSOR_LIST` gönder, kontrol et
4. **İnterval çok uzun mu?** → 5000ms = 5 saniye; test için 200-500 ms kullan
5. **Seri port gerçekten bağlı mı?** → `PING` gönder, `PONG` dönmeli

---

### ❓ GPS başlatamıyorum, "GPS_LOCATION_OFF" hatası veriyor?

**Cevap:** Konum servisi kapalı. Yapılması gerekenler:

1. `GPS_STATUS` gönder → `GPS_STATUS:off:idle` dönerse konum kapalı
2. `GPS_ENABLE` gönder → sistem konum ayarları açılır
3. Kullanıcı **manuel olarak konumu açar**
4. `SENSOR_START,gps,1000` gönder → bu sefer çalışır

**Diğer hata:** `GPS_PERMISSION_DENIED` → Ayarlar → Uygulamalar → EasyOLED → İzinler → Konum → **İzin ver**

---

### ❓ Adım sensörü çalışmıyor (step counter)?

**Cevap:** İki olası sebep:

1. **Cihazda step counter donanımı yok** → `SENSOR_LIST` çıktısında `step` görünmüyorsa yok
2. **İzin verilmedi** (Android 10+) → `ACTIVITY_RECOGNITION` izni gerekli. Ayarlar → İzinler → Fiziksel Aktivite

**Not:** Step counter **cihaz açılışından bu yana** toplam adımı döner, günlük değil.

---

### ❓ Sensör verisi anlık değişiyor ama interval 1000ms gönderdim?

**Cevap:** Sensör **iç hızı** ile **gönderim hızı** farklıdır:
- Sensör donanımı **kendi hızında** okur (örn. 50 Hz)
- EasyOLED bu değeri **senin interval'ında** gönderir

Yani `SENSOR_START,accel,1000` → saniyede 1 kez güncel değer gönderilir. İçeride sensör çok daha hızlı okur ama tek değer gönderilir.

---

## 🎬 Nesneler (IMAGE, GIF, Font)

### ❓ IMAGE yuvarlak modda (`shape=1`) resim ortada görünmüyor?

**Cevap:** Yuvarlak modda koordinat anlamı değişir:

| Parametre | Kare Mod (`shape=0`) | Yuvarlak Mod (`shape=1`) |
|-----------|----------------------|---------------------------|
| `x, y` | Sol üst köşe | **MERKEZ** |
| `width` | Pencere genişliği | **ÇAP** (yarıçap = width/2) |
| `height` | Pencere yüksekliği | **Görmezden gelinir** |

**Örnek:**
```
IMAGE,10,200,200,150,150,kadran.png,100,1.0,...,1
```
- Merkez: (200, 200)
- Çap: 150 px → yarıçap 75 px
- Daire: (200,200) merkezli, 75 px yarıçap

`height` kullanılmaz — sadece `width` belirleyici.

---

### ❓ GIF çok hızlı / çok yavaş oynuyor, hızı ayarlayabilir miyim?

**Cevap:** Evet. **GIF_LOAD** komutunun **son parametresi** `speed`:

| Değer | Anlam |
|-------|-------|
| 0.25 | Çok yavaş |
| 0.5 | Yavaş |
| 1.0 | Normal (varsayılan) |
| 2.0 | Hızlı |
| 4.0 | Çok hızlı |

**Örnek:** `GIF_LOAD,5,100,100,200,200,anim.gif,1,TRANSPARENT,0,TRANSPARENT,2,0,2.0` → 2x hız

> ⚠️ `speed` **val** olduğu için **SETSTATE ile değiştirilemez**. Yeni hız istiyorsan GIF_LOAD'u tekrar gönder.

---

### ❓ Font yüklenmiyor, `font.txt` doğru ama bazı fontlar eksik?

**Cevap:** Kontrol listesi:

1. **`font.txt` UTF-8 mi?** Notepad ile kaydederken kodlamayı UTF-8 seç
2. **Dosya adı eşleşiyor mu?** `font.txt` içinde `4,digital.ttf` yazıyorsa `fonts/digital.ttf` olmalı (büyük/küçük harf duyarlı **değil** ama yazım doğru olmalı)
3. **Font numarası 4-255 arası mı?** 1/2/3 sistem fontları için rezerve
4. **Program yeniden açıldı mı?** Fontlar sadece uygulama açılışında yüklenir — yeni font eklersen programı yeniden başlat

---

### ❓ Resim görünmüyor, `ERR:IMAGE:id:FILE_NOT_FOUND` dönüyor?

**Cevap:**
1. **Dosya `images/` altında mı?** — IMAGE, BG_IMAGE, TEXT bgImageFile, BTN imageFile → `images/`
2. **Dosya `icons/` altında mı?** — ICON nesnesi **sadece `icons/`** kullanır (IMAGE `images/`'a bakar)
3. **Uzantı doğru mu?** — `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`
4. **Dosya adı Türkçe karakter içeriyor mu?** — `kadran_ı.png` yerine `kadran_i.png` önerilir (bazı SAF sürümlerinde sorun çıkarır)

---

## ⚡ Performans

### ❓ Pasif sayfadaki nesneler güncelleniyor mu, yoksa atlanıyor mu?

**Cevap:** **v3.5'ten itibaren akıllı davranış**:

| Durum | Davranış |
|-------|----------|
| Aktif sayfa | Normal çizim |
| Pasif sayfa | **Veri güncellenir, çizim atlanır** |

Yani Arduino pasif sayfaya `UPDATE,5,75` gönderdiğinde:
- Nesnenin değeri **75 olarak güncellenir** (veri kaybı yok)
- Ama ekranda **çizilmez** (pasif sayfada)
- Kullanıcı o sayfaya geçtiğinde **güncel değerle tam çizim** yapılır

**Avantaj:** Arka plandaki 9 sayfa sürekli çizilmediği için CPU tasarrufu.

---

### ❓ Çok sayfalı projemde CPU kullanımı yüksek, ne yapabilirim?

**Cevap:** v3.5'in **sayfa bazlı render optimizasyonu** bu sorunu çözer. Ek olarak:

1. **Timer'lı nesneleri azalt** — Her DCLOCK/Clock/ScrollText/Gif kendi timer'ını çalıştırır
2. **GIF hızını düşür** — `speed=0.5` CPU'yu yarıya indirir
3. **Pasif sayfa UPDATE'i azalt** — Arduino zaten aktif sayfa için güncelleme yapmalı
4. **Resim çözünürlüğü** — 4000×4000 resim yerine 800×800 kullan

---

## 🌍 Dil ve Karakter

### ❓ Türkçe karakterler bozuk görünüyor, ne yapmalıyım?

**Cevap:** İki farklı yol:

**1. Doğrudan UTF-8 gönderim (önerilen):**
```cpp
bt.println("TEXT,1,Merhaba Dünya,50,100,32");
```
Arduino derleyicisi UTF-8 destekliyse çalışır.

**2. Önek sistemi (garantili):**
```
ss_ → ş
oo_ → ö
CC_ → Ç
UU_ → Ü
II_ → İ
GG_ → ğ
```

**Örnek:** `TEXT,1,Merhaba DUU_nya,50,100,32` → "Merhaba DÜnya"

Ayrıntılı liste → [Special Characters](Special-Characters)

---

## 🔧 Hata Ayıklama

### ❓ Uygulama çalışırken aniden kapanıyor, nasıl hata raporlarım?

**Cevap:**
1. **Logcat çıktısı** — Android Studio veya bir log okuyucu uygulama ile `adb logcat` çıktısını kaydet
2. **Seri port logları** — Hangi komutu gönderdiğinde kapandığını not et
3. **GitHub Issues** → [Yeni Issue Aç](https://github.com/Easyoled/easyoled/issues)
   - Telefon marka/model + Android sürümü
   - Son gönderilen komut
   - Logcat çıktısı (mümkünse)

---

### ❓ Arduino'dan gönderdiğim komut çalışmıyor, nasıl test ederim?

**Cevap:** Adım adım:

1. **PING gönder** → `PONG` dönmeli (bağlantı sağlam)
2. **En basit komut** → `TEXT,1,Merhaba,50,100,32,#FFFFFF,LEFT`
3. **GET_ID_INFO** → `ID_INFO:PAGE=0,MAX=N` (kaç nesne var)
4. **Komut boşluğu kontrol** → `TEXT, 1, Merhaba` (virgülden sonra boşluk **sorun olabilir**, sadece `TEXT,1,Merhaba` kullan)
5. **`\n` sonu kontrol** → Her komut `\n` ile bitmeli (`println` kullan, `print` değil)

---

> 💡 **Aradığınız cevabı bulamadınız mı?**
> 
> - 📖 [Troubleshooting](Troubleshooting) sayfasına bak
> - 📚 [Wiki Ana Sayfa](Home)
> - 🐛 [GitHub Issues'da ara](https://github.com/Easyoled/easyoled/issues)
> - ✉️ Issue açarken **hangi proje** (EasyOLED / EasyLCD v1 / EasyLCD v2) olduğunu belirt

---

---

## 📟 EasyLCD Mobile

> 💡 **Not:** Bu bölüm, aynı repoda 2. proje olarak yer alan [EasyLCD Mobile](EasyLCD_Mobile_v2.0) içindir. Detaylı SSS için → [EasyLCD v2.0 Wiki](EasyLCD_Mobile_v2.0)

### ❓ Hangi sürümü indirmeliyim? (v1.0 vs v2.0)

**Cevap:**

| Telefonun Android Sürümü | Önerilen |
|--------------------------|----------|
| 2.3.6 – 5.1 | **v1.0** |
| 6.0+ | **v2.0** ⭐ |

**Sürümünü öğrenmek için:** Ayarlar → Telefon Hakkında → Android Sürümü

---

### ❓ EasyLCD Mobile açılmıyor / ekranda yazı çıkmıyor?

**Cevap:** Sırayla kontrol et:
1. **Bağlantı kuruldu mu?** Bluetooth / USB menüsünden cihaz seçili olmalı
2. **Arduino'dan komut geliyor mu?** — `LCDDD` ile temizleme + `LCDWR 1,1-Merhaba` gönder
3. **Satır / sütun doğru mu?** — Format: `LCDWR <satır>,<sütun>-<metin>` (satır 1-4, sütun 1-20)
4. **Baud rate uyumsuz mu?** — Arduino `9600`, uygulama otomatik ayarlar

Detaylı: [v2.0 Wiki](EasyLCD_Mobile_v2.0)

---

### ❓ EasyLCD Mobile USB-OTG ile çalışıyor mu?

**Cevap:** **v2.0'da evet.** v1.0'da USB-OTG **yok** (sadece Bluetooth). Desteklenen çipler EasyOLED ile aynı: FT232RL / CH340 / CP2102.

---

### ❓ Komut yapısı EasyOLED ile aynı mı?

**Cevap:** **Hayır, farklı proje.** EasyLCD Mobile, HD44780 uyumlu **karakter LCD** komutlarını kullanır:
- `LCDWR <satır>,<sütun>-<metin>` — yazı
- `LCDDD` — ekran temizle
- `LCDBL <seviye>` — arka ışık
- `LCDSC` — özel karakter tanımla

EasyOLED ise `TEXT`, `RECT`, `SLIDER` gibi grafiksel HMI komutları kullanır. **Karıştırmayın.**

Detaylı komut seti: [v2.0 Wiki — Komutlar](EasyLCD_Mobile_v2.0)

---

### ❓ TTS (sesli okuma) nasıl çalışıyor?

**Cevap:** v2.0'da satır bazlı sesli okuma yapılabilir. v1.0'da **TTS yok**.

Detaylı: [v2.0 Wiki — TTS](EasyLCD_Mobile_v2.0)

---

### 📚 Daha Fazla EasyLCD Sorunuz mu Var?

| Konu | Sayfa |
|------|-------|
| **v2.0 SSS (modern)** | [EasyLCD_Mobile_v2.0](EasyLCD_Mobile_v2.0) |
| **v1.0 SSS (eski)** | [EasyLCD_Mobile](EasyLCD_Mobile) |
| **Donanım (PCB modülü)** | [mikrobotik.com](https://www.mikrobotik.com/wp2/2021/10/31/easylcd-modulu-acik-kaynak-olarak-paylasiliyor/) |

*Son güncelleme: 2026-10-17*