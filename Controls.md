# Kontrol Komutları

Nesne oluşturma dışındaki tüm komutlar. Bunlar Arduino 
tarafından gönderilir ve uygulama tarafından işlenir.

---

## İçindekiler

- [UPDATE](#update)
- [U](#u)
- [SETSTATE](#setstate)
- [VIS](#vis)
- [DEL](#del)
- [MOVE](#move)
- [LINK](#link)
- [LINKS](#links)
- [BG_COLOR](#bg-color)
- [BG_IMAGE](#bg-image)
- [BG_REMOVE](#bg-remove)
- [SAVE_SCENE](#save-scene)
- [RESTORE_SCENE](#restore-scene)
- [TIMER_START](#timer-start)
- [TIMER_STOP](#timer-stop)
- [PAGE](#page)
- [CLEAR](#clear)
- [UNDO](#undo)
- [PING](#ping)
- [GET_ID_INFO](#get-id-info)
- [FONTLIST](#fontlist)
- [FONT_LOAD](#font-load)
- [ALARM_MESSAGE](#alarm-message)
- [WEATHER](#weather)
- [SET_WEATHER_API](#set-weather-api)
- [WEATHER_STOP](#weather-stop)
- [RADIO_OPEN](#radio-open)
- [RADIO_PAUSE](#radio-pause)
- [RADIO_PLAY](#radio-play)
- [RADIO_MUTE](#radio-mute)
- [RADIO_STOP](#radio-stop)
- [RADIO_STATUS](#radio-status)
- [VU_SOURCE](#vu-source)
- [VU_START](#vu-start)
- [VU_STOP](#vu-stop)
- [VU_GAIN](#vu-gain)
- [VU_STATUS](#vu-status)
- [GROUP_MOVE](#group-move)
- [GROUP_BGCOLOR](#group-bgcolor)
- [GROUP_ADD](#group-add)
- [GROUP_REMOVE](#group-remove)
- [LISTBOX_SET_ITEMS](#listbox-set-items)
- [LISTBOX_SET_INDEX](#listbox-set-index)
- [WAVE_DATA](#wave-data)
- [HIDE_MENU](#hide-menu)
- [SHOW_MENU](#show-menu)

---

## UPDATE

Nesne ana değerini günceller (runtime, SAVESCENE'e kaydedilmez).

UPDATE,id,yeni_değer
$
öneki ile delta: UPDATE,id,$+5 / UPDATE,id,$-3

Hedef değer:
- TEXT: metin
- Slider/Progress/Gauge/Thermometer/Ruler: currentValue
- Switch/Radio/TriState: state
- MultiStateIcon: currentState
- Image: rotation
- Circle/Triangle/Button: label
- RectRnd: currentValue
- Battery: currentLevel
- MediaPlayer: playState
- SegmentedBar: currentValue

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `value` | `str` |  |

---

## U

HIZLI sayısal güncelleme (fast-update). Parser atlanır, çok hızlıdır. VU metre ve sürekli güncellenen göstergeler için idealdir.

U,id,value
U,id1,val1,id2,val2,...

NOT: Tek mesajda birden fazla nesne güncellenebilir.
NOT: Sadece sayısal alanlar (currentValue, currentLevel, playState, state) desteklenir.
NOT: SAVESCENE'e kaydedilmez (runtime).

DESTEKLENEN NESNELER:
- SegmentedBar (currentValue)
- Slider (currentValue)
- ProgressBar (currentValue)
- Gauge (currentValue)
- Thermometer (currentValue)
- Ruler (currentValue)
- RoundSlider/POT (currentValue)
- Battery (currentLevel)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 5 |
| 2 | `value` | `float` | 120 |

---

## SETSTATE

Nesnenin KALICI bir alanını günceller. Değişiklik SAVESCENE'e kaydedilir.

SETSTATE,id,property,değer

Desteklenen property'ler için ilgili nesnenin params listesine bakın.

Örnek:
SETSTATE,5,bgColor,#FF0000
SETSTATE,5,textSize,32
SETSTATE,5,rotation,45
SETSTATE,5,currentState,2
SETSTATE,20,stepSize,5
SETSTATE,20,arcThickness,8

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `property` | `str` | bgColor |
| 3 | `value` | `str` | #FF0000 |

---

## VIS

Nesneyi görünür/gizli yapar.

VIS,id,0/1 (0=gizli, 1=görünür)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `state` | `choice` (0 / 1) | 1 |

---

## DEL

Nesneyi siler.

DEL,id

NOT: Silinen nesnenin arka plan kaynakları (radyo, müzik, timer) durdurulur.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |

---

## MOVE

Nesneyi yeni koordinata taşır. SAVESCENE'e kaydedilir (kalıcı).

MOVE,id,x,y

Desteklenen: Pixel, Image, Text, Rect, Triangle, Circle, Thermometer, Clock, Battery

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 0 |
| 3 | `y` | `float` | 0 |

---

## LINK

Bir nesnenin değerini Text'e otomatik bağlar.

LINK,textId,targetId,property

Property seçenekleri: currentValue, currentLevel, state, text, label

Örnek: LINK,10,5,currentValue → Slider id:5'in değeri Text id:10'da gösterilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `textId` | `int` | 10 |
| 2 | `targetId` | `int` | 5 |
| 3 | `property` | `str` | currentValue |

---

## LINKS

HTTP aracısı (proxy). Arduino URL gönderir → EasyOLED HTTP GET yapar → cevabı Arduino'ya iletir.

FORMAT:
LINKS,id,url
LINKS,id,url,KEYWORD
LINKS,id,url,KEYWORD,LENGTH

PARAMETRELER:
- id: Benzersiz istek kimliği (yanıtta aynen geri döner)
- url: Tam URL. http:// veya https:// ile başlamalı. Virgül İÇERMEMELİ (virgül yerine %2C kullanın). Max 2048 karakter.
- KEYWORD (opsiyonel): Cevap gövdesinde bu kelimeden sonrası alınır. Max 64 karakter. Boş bırakılırsa tüm gövde alınır.
- LENGTH (opsiyonel): Gönderilecek max karakter sayısı. 1-1024 arası, default 256.

ÖRNEK:
LINKS,1,https://api.example.com/data
LINKS,2,https://api.example.com/temp,TEMP
LINKS,3,http://192.168.1.50/status,OK,128

ARDUINO'YA DÖNEN MESAJLAR:
- LREQ,id,STARTED            → istek başladı
- LRESP,id,statusCode,body   → başarılı (body ile)
- LRESP,id,statusCode        → başarılı (body boş veya filtrelendi)
- LRESP,id,statusCode,NOTFOUND → KEYWORD bulunamadı
- LRESP,id,-1,NET_ERR        → DNS/bağlantı hatası
- LRESP,id,0,TIMEOUT         → zaman aşımı (15sn)
- LRESP,id,-4,SSL_ERR        → SSL hatası
- LRESP,id,4xx veya 5xx      → HTTP hata (body gönderilmez)

NOT:
- Zaman aşımı 15sn (connect/read/write).
- Yönlendirmeler (redirect) otomatik takip edilir.
- Eski ESP8266 kodlarındaki ' HTTP/1.0' son eki URL'den otomatik temizlenir.
- Cevaptaki 
 ve \r karakterleri boşluğa çevrilir (Arduino tek satırda okusun diye).
- Bu komut bir istek başlatır; cevap asenkron olarak Arduino'ya gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `url` | `str` | https:// |
| 3 | `keyword` | `str` |  |
| 4 | `length` | `int` | 256 |

---

## BG_COLOR

Sayfa arka plan rengini ayarlar (SAVE/RESTORE'a dahildir).

BG_COLOR,#RRGGBB,alpha

Not: alpha=0.0=şeffaf, 1.0=opak

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `color` | `color` | #000000 |
| 2 | `alpha` | `float` | 1.0 |

---

## BG_IMAGE

Sayfa arka plan resmi yükler (SAVE/RESTORE'a dahildir).

BG_IMAGE,dosya.png,alpha

Not: Resim sayfayı tamamen kaplar.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `file` | `str` | resim.png |
| 2 | `alpha` | `float` | 1.0 |

---

## BG_REMOVE

Sayfa arka plan resmini kaldırır.

---

## SAVE_SCENE

Tüm sayfaların kalıcı tasarımını JSON dosyasına kaydeder.

SAVE_SCENE,slot (1-10)

KAYDEDİLEN:
- Tüm nesneler ve tüm parametreleri
- Sayfa arka plan renkleri + resimler
- SETSTATE ile yapılan kalıcı değişiklikler

KAYDEDİLMEYEN:
- UPDATE ile yapılan geçici değişiklikler
- U komutuyla yapılan hızlı güncellemeler
- Timer/radyo/mediaplayer runtime durumu

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 1 |

---

## RESTORE_SCENE

Kaydedilmiş sahneyi geri yükler.

RESTORE_SCENE,slot (1-10)

NOT: Timer'lı nesneler (DCLOCK, Clock, ScrollText, Gif) yeniden başlatılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 1 |

---

## TIMER_START

Zamanlayıcı başlatır.

TIMER_START,id,ms,repeat,komut

repeat=0=sonsuz, >0=tekrar sayısı

Örnek: TIMER_START,1,1000,0,UPDATE,5,$+1

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `ms` | `int` | 1000 |
| 3 | `repeat` | `int` | 0 |
| 4 | `command` | `str` |  |

---

## TIMER_STOP

Zamanlayıcıyı durdurur.

TIMER_STOP,id (id vermezsen tüm timer'lar durur)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 0 *(opsiyonel)* |

---

## PAGE

Sayfa değiştirir.

PAGE,index (0-10)
PAGE,+1 (sonraki sayfa)

NOT: PAGE,+1 normal sayfalar arasında döner (0-9), Inspector (10) sayfasına gitmez.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `index` | `str` | 0 |

---

## CLEAR

Aktif sayfayı temizler (tüm nesneler silinir). Arka plan kaynakları (radyo/timer/müzik) durdurulur.

---

## UNDO

Son silme/ekleme işlemini geri alır.

---

## PING

Bağlantı testi. PONG yanıtı alınır.

---

## GET_ID_INFO

Aktif sayfadaki en büyük nesne ID'sini döner.

Yanıt: ID_INFO:PAGE=x,MAX=y

---

## FONTLIST

Yüklü fontların listesini döner.

Yanıt: FONT_LIST:1,SystemSans;2,SystemSerif;3,SystemMono;4,CustomFont...

---

## FONT_LOAD

KULLANILMIYOR. Fontlar font.txt dosyasına tanımlanıyor. Bu şekilde program açılırken tüm fontlar içeri alınır.

  Not: font dosyaları, oledresim/fonts/ klasöründen yüklenir.



---

## ALARM_MESSAGE

Alarm mesajı gösterir (ilgili sayfayı bulup kırmızı arka plan ile açar).

ALARM_MESSAGE,id,sensorId,title,text,button1,button2,color,bgColor,timeout

Not: timeout=0=süresiz, >0=ms cinsinden otomatik kapanma.
Yanıt: MSG_CLICK:id:buton

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `sensorId` | `int` | 1 |
| 3 | `title` | `str` | ALARM |
| 4 | `text` | `str` | Acil durum! |
| 5 | `button1` | `str` | Durdur |
| 6 | `button2` | `str` |  |
| 7 | `color` | `color` | #FF0000 |
| 8 | `bgColor` | `color` | #000000 |
| 9 | `timeout` | `int` | 0 |

---

## WEATHER

Hava durumu verisi çeker.

WEATHER,şehir,ülkeKodu,intervalDk

Yanıt: WEATHER_DATA:temp,feels,min,max,humidity,pressure,windSpeed,windDeg,main,desc,icon,sunrise,sunset

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `city` | `str` | Istanbul |
| 2 | `country` | `str` | TR |
| 3 | `interval` | `int` | 30 |

---

## SET_WEATHER_API

OpenWeatherMap API anahtarını ayarlar.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `apiKey` | `str` |  |

---

## WEATHER_STOP

Çalışan hava durumu timer'ını durdurur.

WEATHER komutu verildikten sonra otomatik periyodik veri çekimi başlar. Bu komut ile timer durdurulur ve yeni veri çekilmez.

Örnek: WEATHER_STOP

---

## RADIO_OPEN

FM Radyo uygulamasını açar.

RADIO_OPEN (radio.txt'den okur)
RADIO_OPEN,paketAdı (override)
RADIO_OPEN,paketAdı,activityAdı (tam override)

---

## RADIO_PAUSE

İnternet radyosunu duraklatır. (alias: RPAUSE)

---

## RADIO_PLAY

Duraklatılmış radyoya devam eder. (alias: RADIO_RESUME, RPLAY)

---

## RADIO_MUTE

Radyo sesini toggle eder. (alias: RMUTE)

---

## RADIO_STOP

Radyoyu durdurur. (alias: RSTOP)

---

## RADIO_STATUS

Radyo durumunu döner. (alias: RSTATUS)

Yanıt: RADIO_STATUS:PLAYING:UNMUTED:isim:url

---

## VU_SOURCE

Ses kaynağını VU barlarına bağlar (internal Visualizer API).

VU_SOURCE,barRmsId,barPeakId

- -1 = o bar kullanılmaz
- Bar1: hızlı RMS (vuruşlar)
- Bar2: yumuşak RMS (hacim)

NOT: RECORD_AUDIO izni istenir.
NOT: MP3 veya İnternet radyosu çalarken otomatik çalışır.
NOT: Bar'lar SegmentedBar olmalıdır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `barRmsId` | `int` | 5 |
| 2 | `barPeakId` | `int` | 6 |

---

## VU_START

VU sistemini manuel başlatır (aktif player session'ına bağlanır).

---

## VU_STOP

VU sistemini durdurur.

---

## VU_GAIN

VU hassasiyetini ayarlar.

VU_GAIN,değer (0.05-2.0)

- Düşük değer (0.2) → sadece yüksek seste hareket
- Default (0.35) → dengeli
- Yüksek değer (0.7) → düşük seste bile hareket

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `gain` | `float` | 0.35 |

---

## VU_STATUS

VU durumunu döner.

Yanıt: VU_STATUS:RUNNING:PLAYER=MP3:RMS=5:PEAK=6

---

## GROUP_MOVE

Grubu taşır.

GROUP_MOVE,id,x,y

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 0 |
| 3 | `y` | `float` | 0 |

---

## GROUP_BGCOLOR

Grup arka plan rengini değiştirir.

GROUP_BGCOLOR,id,color,alpha

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `color` | `color` | #000000 |
| 3 | `alpha` | `float` | 1.0 |

---

## GROUP_ADD

Gruba child nesne ekler.

GROUP_ADD,groupId,childType,childParams...

childType: RECT, CIRC, TEXT, LINE vb.

Örnek: GROUP_ADD,1,RECT,5,100,100,150,100,1,#FF0000

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `groupId` | `int` | 1 |
| 2 | `childType` | `str` | RECT |
| 3 | `childParams` | `str` | 1,0,0,50,50,1,#FF0000 |

---

## GROUP_REMOVE

Gruptan child nesneyi kaldırır.

GROUP_REMOVE,groupId,childId

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `groupId` | `int` | 1 |
| 2 | `childId` | `int` | 1 |

---

## LISTBOX_SET_ITEMS

ListBox öğelerini günceller.

LISTBOX_SET_ITEMS,id,item1|item2|item3

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `items` | `list` | Elma|Armut|Muz |

---

## LISTBOX_SET_INDEX

ListBox seçili indeksini günceller.

LISTBOX_SET_INDEX,id,index

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `index` | `int` | 0 |

---

## WAVE_DATA

Waveform grafiğine veri ekler.

WAVE_DATA,id,değer

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `value` | `float` | 0 |

---

## HIDE_MENU

Sağ üstteki ☰ menüyü gizler.

---

## SHOW_MENU

Gizlenmiş ☰ menüyü tekrar gösterir.

---


---

*Son güncelleme: 2026-10-03 10:40*
