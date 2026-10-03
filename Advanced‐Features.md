# Advanced Features

Standart nesne kullanımının ötesine geçen özellikler. Bu sayfa, dört ileri
seviye konuyu adım adım anlatır:

- **GROUP** — Nesneleri gruplayıp birlikte hareket ettirme
- **ICON** — Çok durumlu ikon (tek ID, birden fazla resim)
- **LINK** — Bir nesnenin değerini TEXT'e otomatik bağlama
- **TIMER** — Zamanlanmış komut zincirleri

> 💡 **Bu özellikler ne zaman gerekir?** Basit paneller `TEXT`, `BTN`,
> `SLIDER` ile kurulur. Ama karmaşık tasarımlar (menüler, dashboard,
> animasyonlu gösterge panelleri) için bu dört özellik şarttır.

---

## İçindekiler

- [GROUP — Nesne Gruplama](#group--nesne-gruplama)
- [ICON — Çok Durumlu İkon](#icon--çok-durumlu-i̇kon)
- [LINK — Değer Bağlama](#link--değer-bağlama)
- [TIMER — Zamanlanmış Komutlar](#timer--zamanlanmış-komutlar)

---

## GROUP — Nesne Gruplama

### 🤔 Neden Gerekli?

Birden fazla nesneyi **tek bir birim** gibi taşımak istediğinde kullanılır.
Örneğin:

- Bir buton + üstündeki yazı + yanındaki ikon → birlikte hareket etsin
- Bir panel grubu → hepsi birden sağa kaysın
- Bir menü → tıklanınca tüm alt nesneler gizlensin

**Grup olmadan** her nesneyi `MOVE` ile tek tek taşıman gerekir.
**Grup ile** tek `GROUP_MOVE` yeter.

### 📋 Komut Formatı

```
GROUP,groupId,x,y,bgColor,alpha,action
```

| Parametre | Açıklama |
|---|---|
| `groupId` | Grup kimliği (benzersiz olmalı) |
| `x,y` | Grubun referans noktası |
| `bgColor` | Grup arka planı (TRANSPARENT olabilir) |
| `alpha` | Saydamlık (0.0-1.0) |
| `action` | Gruba tıklanınca çalışacak komut (opsiyonel) |

### 🎯 Kullanım Adımları

**Adım 1 — Grubu oluştur:**

```c
GROUP,100,50,50,TRANSPARENT,1.0
```
Boş bir grup oluşturuldu, id=100.

**Adım 2 — Child nesneleri ekle:**

```c
GROUP_ADD,100,RECT,101,0,0,100,50,1,#FF0000
GROUP_ADD,100,TEXT,102,Etiket,10,15,16,#FFFFFF,LEFT
GROUP_ADD,100,CIRC,103,80,25,15,15,0,1,#00FF00
```

- `GROUP_ADD,groupId,childType,childParams...`
- Her child normal bir komut gibi yazılır
- Grup koordinatlarına göre **relative** konumlanır

**Adım 3 — Grubu taşı:**

```c
GROUP_MOVE,100,300,200
```
Grup ve tüm child'ları yeni konuma taşınır.

**Adım 4 — Arka planı değiştir (opsiyonel):**

```c
GROUP_BGCOLOR,100,#333333,0.8
```

**Adım 5 — Child kaldır (opsiyonel):**

```c
GROUP_REMOVE,100,102
```
102 numaralı child gruptan çıkarılır.

### 🎬 Grup Aksiyonu

Gruba `action` verilirse, tıklanınca **içindeki komut** çalışır:

```c
GROUP,100,50,50,TRANSPARENT,1.0,PAGE,+1
```

Gruba tıklanınca `PAGE,+1` çalışır → sonraki sayfaya geçer. Ayrıca
Arduino'ya `GROUP_CLICK:100` mesajı gider.

### 🎨 Kullanım Örneği — Alt Menü Paneli

```c
// Sayfa 0'da bir panel grubu oluştur
GROUP,200,20,400,TRANSPARENT,0.9

// Panel içine arka plan + 4 buton + başlık ekle
GROUP_ADD,200,RECT,201,0,0,400,120,1,#222222
GROUP_ADD,200,TEXT,202,Ana Menu,20,10,20,#FFFFFF,CENTER
GROUP_ADD,200,BTN,203,Ayarlar,30,50,80,40,#444444
GROUP_ADD,200,BTN,204,Sensor,120,50,80,40,#444444
GROUP_ADD,200,BTN,205,Grafik,210,50,80,40,#444444
GROUP_ADD,200,BTN,206,Cikis,300,50,80,40,#444444

// Paneli istediğin konuma taşı
GROUP_MOVE,200,20,400
```

### ⚠️ Dikkat Edilecekler

1. **Grup ID'si ve child ID'leri çakışmamalı.** `GET_ID_INFO` ile mevcut en büyük ID'yi alıp sonrakini kullan.
2. **Child koordinatları grup içinde relative'dir.** `GROUP_ADD` ile eklerken mutlak koordinat verme.
3. **Child'ın kendi `SETSTATE`'i çalışır.** Grup içindeki bir butonun rengi ayrıca değiştirilebilir.
4. **Grup üstüne gelen tıklama, child'ları değil grubu etkiler** — grup action'ı varsa çalışır.

---

## ICON — Çok Durumlu İkon

### 🤔 Neden Gerekli?

Aynı **konumda** farklı resimler göstermek için. Örneğin:

- Fan simgesi: duruyor / yavaş / hızlı / turbo (4 resim)
- Pil simgesi: boş / orta / dolu (3 resim)
- Trafik ışığı: kırmızı / sarı / yeşil
- Hava durumu: güneşli / bulutlu / yağmurlu / karlı

**Ayrı IMAGE nesneleriyle yapmak** 4 ID yönetmeni gerektirir. **ICON ile**
tek ID, içinde 4 resim.

### 📋 Komut Formatı

```
ICON,id,x,y,size,image1,image2,...,imageN,currentState
```

| Parametre | Açıklama |
|---|---|
| `id` | Benzersiz kimlik |
| `x,y` | Sol üst köşe |
| `size` | Kare boyut (piksel) |
| `image1..N` | Resim dosya adları (`icons/` klasöründen) |
| `currentState` | Başlangıç aktif resim indeksi (0'dan başlar) |

> ⚠️ **Son parametre sayıysa state olarak alınır.** Resim adları `.png`,
> `.jpg` gibi uzantı içerir; state sayı içerir. Karışıklık olmaz.

### 🎯 Kullanım Adımları

**Adım 1 — Resimleri `icons/` klasörüne koy:**

```
oledresim/icons/
├── fan_slow.png
├── fan_medium.png
├── fan_fast.png
└── fan_turbo.png
```

**Adım 2 — ICON nesnesi oluştur:**

```c
ICON,10,100,100,60,fan_slow.png,fan_medium.png,fan_fast.png,fan_turbo.png,0
```
- 4 resimli ikon, başlangıçta 0. resim (fan_slow) aktif.

**Adım 3 — Runtime'da değiştir:**

```c
UPDATE,10,2
```
İkon anında 2. resme (fan_fast) geçer. Arduino'ya `ICON_STATE:10:2` mesajı gider.

**Adım 4 — Kalıcı değiştir (SAVE_SCENE'e dahil):**

```c
SETSTATE,10,currentState,3
```
Bir sonraki `SAVE_SCENE` ile bu state kaydedilir.

### 🎨 Kullanım Örneği — Pil Göstergesi

```c
// 4 farklı pil resmi
ICON,20,300,50,40,battery_empty.png,battery_low.png,battery_medium.png,battery_full.png,3

// Arduino'dan pil seviyesine göre güncelle:
if (voltage < 3.3) {
    bt.println("UPDATE,20,0");   // boş
} else if (voltage < 3.5) {
    bt.println("UPDATE,20,1");   // az
} else if (voltage < 3.7) {
    bt.println("UPDATE,20,2");   // orta
} else {
    bt.println("UPDATE,20,3");   // dolu
}
```

### ⚠️ Dikkat Edilecekler

1. **Resimler `icons/` altında olmalı** — `images/` altına koyarsan bulunamaz.
2. **Resim sayısı sınırı yok** ama 2-8 arası önerilir (bellek).
3. **`size` tek değer** — tüm resimler aynı kare boyutta ölçeklenir.
4. **Index 0'dan başlar** — `currentState=0` ilk resim.
5. **Index aralık dışı verilirse** otomatik en yakın değere çekilir.

---

## LINK — Değer Bağlama

### 🤔 Neden Gerekli?

Bir nesnenin değerini başka bir TEXT nesnesinde **otomatik** göstermek için.
Örneğin:

- Slider'ı çekince üstündeki sayı güncellensin
- POT çevrilince karşı sayfadaki değer değişsin
- Termometre değeri büyük ekranda yazılsın
- Pil seviyesi rakam olarak ta görünsün

**LINK olmadan** her değişimde `UPDATE` + `TEXT` komutlarını ayrı ayrı
göndermen gerekir. **LINK ile** bir kez bağlarsın, sonsuza kadar senkron
kalır.

### 🎯 Çalışma Prensibi

`LINK` komutu bir **köprü** kurar:

```
[TARGET nesne] ──değişince──> [TEXT nesne]
```

Target'ta **`SETSTATE` veya `UPDATE`** olunca (Arduino'dan veya manuel
dokunma), bağlı text **anında** güncellenir.

### 📋 Komut Formatı

```
LINK,textId,targetId,property
```

| Parametre | Açıklama |
|---|---|
| `textId` | Güncellenecek TEXT nesnesinin ID'si |
| `targetId` | Değeri okunacak nesnenin ID'si |
| `property` | Hangi alan okunacak (aşağıdaki tabloya bak) |

### 📊 Desteklenen Property'ler

| Property | Hedef Nesne | Örnek Değer |
|---|---|---|
| `currentValue` | Slider, POT, Gauge, ProgressBar, Thermometer, Ruler | `75` |
| `currentLevel` | Battery | `3` |
| `state` | Switch, Radio, TriState | `1` |
| `text` | Text | `Merhaba` |
| `label` | Button, Circle, Triangle | `Ayar` |

### 🎯 Kullanım Adımları

**Adım 1 — Hem target hem text oluştur:**

```c
// Sayfa 0 — büyük değer göstergesi
TEXT,10,0,100,50,60,#FFFF00,CENTER

// Sayfa 3 — kaynak slider
SLIDER,5,50,200,300,40,0,100,50,#0000FF,#FFFFFF,#808080
```
Slider sayfa 3'te, text sayfa 0'da — **farklı sayfalar** ama LINK sayfa
bağımsız çalışır.

**Adım 2 — LINK kur:**

```c
LINK,10,5,currentValue
```
"Text id:10, slider id:5'in `currentValue` alanını göstersin."

**Adım 3 — Test et:**

```c
// Arduino'dan slider'ı güncelle
UPDATE,5,75
```
Sayfa 0'daki text otomatik olarak `75` gösterir. Sayfa 3'e geçmesen bile.

### 🎬 Kullanım Örneği — Termometre + Sayısal Gösterge

```c
// Termometre sayfa 2'de
THERM,20,100,50,40,200,0,100,25,#FF0000,80,#FFFFFF,-1,1

// Sayısal gösterge sayfa 0'da (başka bir sayfada)
TEXT,30,0,150,80,48,#FFFFFF,CENTER

// Link kur: termometre değeri text'te görünsün
LINK,30,20,currentValue

// Arduino'dan sıcaklık geldikçe:
// UPDATE,20,25.5  → Termometre dolar
//                 → Text otomatik "25.5" olur
```

### ⚠️ Dikkat Edilecekler

1. **LINK sadece TEXT'i günceller.** Başka bir nesneye link kurulamaz.
2. **Bir text'e tek link.** Yeni LINK gönderirsen eski bağlantı kopar.
3. **Sayfa bağımsız çalışır.** Farklı sayfalarda olsalar bile bağlantı aktif.
4. **UPDATE veya SETSTATE tetikler.** Manuel dokunma da (slider çekme) tetikler.
5. **Sayısal format:** Ondalık basamak için `inputType=2` ve `decimalPlaces`
   kullan (TEXT oluştururken).
6. **`text` property'si çok nadir kullanılır** — çünkü text zaten metin.

---

## TIMER — Zamanlanmış Komutlar

### 🤔 Neden Gerekli?

Belirli aralıklarla **otomatik** komut göndermek için. Örneğin:

- Her saniye saat güncelle (DCLOCK zaten otomatik ama özel durumlar için)
- Her 5 saniyede sensör değeri çek (`LINKS` ile HTTP isteği)
- Her 100ms'de animasyon adımı
- 3 saniye sonra mesajı kapat (`TIMER_START` + `DEL`)
- Klakson gibi kısa süreli blink

### 📋 Komut Formatı

```
TIMER_START,timerId,delayMs,repeatCount,command
```

| Parametre | Açıklama |
|---|---|
| `timerId` | Zamanlayıcı kimliği (bağımsız) |
| `delayMs` | İki çalıştırma arası süre (ms) |
| `repeatCount` | Kaç kez tekrar? `0 = sonsuz` |
| `command` | Çalıştırılacak komut (virgül içerebilir) |

**Durdurma:**
```
TIMER_STOP,timerId    → Belirli bir timer'ı durdur
TIMER_STOP            → Tüm timer'ları durdur
```

### 🎯 Kullanım Adımları

**Adım 1 — Basit sayaç:**

```c
TIMER_START,1,1000,0,UPDATE,10,$+1
```
- Her 1000ms (1sn)
- Sonsuz (0)
- Text id:10'un değerini 1 artır

**Adım 2 — 5 saniye sonra sil:**

```c
TIMER_START,2,5000,1,DEL,15
```
- 5 saniye bekle
- 1 kez çalıştır
- Nesne 15'i sil

**Adım 3 — Blink efekti:**

```c
TIMER_START,3,300,10,SETSTATE,20,color,#FF0000
TIMER_START,4,300,10,SETSTATE,20,color,#00FF00
```
- İki timer senkron çalışır
- 10 kez renk değiştirir (yaklaşık 3 saniye)

**Adım 4 — Durdur:**

```c
TIMER_STOP,3
```

### 🎬 Kullanım Örneği — Sensör Değeri Periyodik Çek

```c
// Her 10 saniyede LINKS ile hava durumu çek
TIMER_START,10,10000,0,LINKS,1,https://api.example.com/weather,TEMP,64

// Arduino tarafında:
// - Uygulama periyodik olarak cevabı gönderir: LRESP,1,200,25.5
// - Arduino cevabı yakalar ve gerekirse TEXT günceller
```

### 🎬 Kullanım Örneği — Anlık Mesaj

```c
// "Kaydedildi" mesajı göster
TEXT,50,Kaydedildi,300,400,24,#00FF00,CENTER

// 2 saniye sonra sil
TIMER_START,20,2000,1,DEL,50
```

### ⚠️ Dikkat Edilecekler

1. **Timer ID bağımsız.** `TIMER_START,1,...` ve `TIMER_START,2,...` paralel çalışır.
2. **Aynı ID tekrar verilirse eski timer iptal edilir.**
3. **Timer'ın içindeki komut `UPDATE,5,$+1` gibi parametreli olabilir.**
4. **CLEAR komutu sadece o sayfadaki timer'ları durdurur.** Başka sayfaların timer'ları korunur.
5. **`repeatCount=0` sonsuz döngüdür.** Durdurmak için `TIMER_STOP` şart.
6. **`repeatCount>0` ise** bitince Arduino'ya `TIMER_DONE:id` mesajı gider.
7. **Timer komutu içinde virgül olabilir.** `command` parametresi virgülden sonrasını tümüyle alır:
   ```
   TIMER_START,5,500,3,SETSTATE,20,color,#FF0000
                            ↑ command = "SETSTATE,20,color,#FF0000"
   ```

### 🎯 Yaygın Timer Kalıpları

| Kalıp | Komut |
|---|---|
| **Sayaç** | `TIMER_START,1,1000,0,UPDATE,10,$+1` |
| **Geri sayım** | `TIMER_START,2,1000,10,UPDATE,10,$-1` |
| **Anlık mesaj** | `TIMER_START,3,2000,1,DEL,50` |
| **Blink** | İki timer ile renk değişimi |
| **Periyodik HTTP** | `TIMER_START,4,30000,0,LINKS,1,...` |
| **Animasyon** | `TIMER_START,5,50,0,UPDATE,20,$+5` |

---

## 🎓 Özet — Ne Zaman Hangisi?

| İhtiyaç | Kullan |
|---|---|
| Birden fazla nesneyi birlikte taşımak | **GROUP** |
| Aynı yerde farklı resim göstermek | **ICON** |
| Bir değeri başka text'te göstermek | **LINK** |
| Otomatik tekrarlanan komut | **TIMER** |

## 🎯 Kombine Kullanım — Dashboard Örneği

```c
// ---- SAYFA 0: Dashboard ----

// 1. Termometre
THERM,10,80,50,40,180,0,100,22,#FF0000,80,#FFFFFF,-1,1

// 2. Büyük sayısal gösterge
TEXT,20,0,300,80,72,#FFFF00,CENTER

// 3. Termometre değerini text'e bağla
LINK,20,10,currentValue

// 4. Pil göstergesi (ikon)
ICON,30,400,50,40,bat0.png,bat1.png,bat2.png,bat3.png,3

// 5. Her 5 saniyede pil değerini kontrol et
TIMER_START,1,5000,0,LINKS,1,http://sensor.local/battery,V,8

// 6. Termometre panelini istediğin zaman taşı
GROUP,100,50,40,TRANSPARENT,1.0
GROUP_ADD,100,THERM,10,80,50,40,180,0,100,22,#FF0000,80,#FFFFFF,-1,1
GROUP_ADD,100,TEXT,21,Sicaklik,0,0,18,#FFFFFF,CENTER

// ---- Arduino tarafı ----
// LRESP,1,200,3.8     → 3.8V geldi
// if (volt > 3.7) bt.println("UPDATE,30,3");   // pil dolu
// if (temp > 30)  bt.println("SETSTATE,10,color,#FF0000");
```

Bu örnek; **GROUP**, **ICON**, **LINK**, **TIMER** dördünü birlikte kullanıyor.

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Objects](Objects)
- [Controls](Controls)
- [Events](Events)
- [Special Characters](Special-Characters)
- [Examples](Examples)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-03*