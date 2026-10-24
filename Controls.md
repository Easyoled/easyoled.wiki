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
- [MP_MODE](#mp_mode)
- [MP_PLAY](#mp_play)
- [MP_PAUSE](#mp_pause)
- [MP_STOP](#mp_stop)
- [MP_TOGGLE](#mp_toggle)
- [MP_NEXT](#mp_next)
- [MP_PREV](#mp_prev)
- [MP_VOL_UP](#mp_vol_up)
- [MP_VOL_DOWN](#mp_vol_down)
- [MP_MUTE](#mp_mute)
- [MP_STATUS](#mp_status)
- [SENSOR_LIST](#sensor_list)
- [SENSOR_INFO](#sensor_info)
- [SENSOR_START](#sensor_start)
- [SENSOR_STOP](#sensor_stop)
- [GPS_STATUS](#gps_status)
- [GPS_ENABLE](#gps_enable)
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
- Needle: angle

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
- **TextObj (text) ← v3.5.1 YENİ**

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

DESTEKLENEN NESNELER (v3.5 — genişletildi):
- Tek nokta (x,y): Pixel, Rect, Button, Text, Image, Triangle, Circle, Thermometer, Clock, Battery, TriState, QRCode, Wave, ImageMap, SegmentedBar, Message, ScrollText, RadioList, MediaPlayer, ActionButton, Ruler, Radio, Progress, Switch, ListBox, Slider, DigitalClock, MultiStateIcon, RectRnd, ComboBox, Group, Gif
- Merkez (cx,cy): RoundSlider/POT, Encoder, ColorPicker, Gauge, Needle
- cx + topY: Thermometer
- startX + startY: Line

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

SAVE_SCENE,slot (0-9)

KAYDEDİLEN:
- Tüm nesneler ve tüm parametreleri
- Sayfa arka plan renkleri + resimler
- SETSTATE ile yapılan kalıcı değişiklikler

KAYDEDİLMEYEN:
- UPDATE ile yapılan geçici değişiklikler
- U komutuyla yapılan hızlı güncellemeler
- Timer/radyo/mediaplayer runtime durumu

NOT (v3.5): Android 10+ SAF uyumlu. Dosya `scene_<slot>.json` olarak `oledresim/` kök klasörüne yazılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 0 |

---

## RESTORE_SCENE

Kaydedilmiş sahneyi geri yükler.

RESTORE_SCENE,slot (0-9)

NOT: Timer'lı nesneler (DCLOCK, Clock, ScrollText, Gif) yeniden başlatılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 0 |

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

NOT (v3.5): İlk istek öncesi otomatik ağ kontrolü yapılır. WiFi kapalıysa kullanıcıya dialog gösterilir, açması istenir. 5 saniye içinde bağlantı kurulamazsa `ERR:WEATHER:NETWORK_ERROR` döner.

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

## MP_MODE

MediaPlayer modunu değiştirir (v3.5).

PARAMETRELER:
  mode = 0 → MP3 (yerel müzik — MediaStore)
  mode = 1 → RADYO (FM uygulaması)

ÖRNEK:
  MP_MODE,201,0  → MP3 moduna geç
  MP_MODE,201,1  → Radyo moduna geç

Yanıt: ACK_OK:MP_MODE:<id>:<mode>

NOT: MP3 modunda müzik çalarken MediaStore taranır, son kayıtlı index'ten başlar. Radyo moduna geçildiğinde FM uygulaması arka planda kalır, tekrar MP3'e dönünce eski index korunur.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |
| 2 | `mode` | `choice` (0 / 1) | 0 |

---

## MP_PLAY

MediaPlayer'ı çalmaya başlar (v3.5).

DAVRANIŞ (MP3 modu):
  1) İlk açılış → MediaStore taranır, son kayıtlı index'ten başlar
  2) STOP sonrası → aynı şarkı BAŞTAN başlar
  3) PAUSE sonrası → kaldığı saniyeden devam eder
  4) Zaten çalıyorsa → hiçbir şey yapmaz

RADYO modunda: FM uygulamasını açar.

Yanıt: ACK_OK:MP_PLAY:<id>

NOT: UI kaynaklı tetiklemeler (MediaPlayerObj butonu, ActionButton) MEDIA_PLAY mesajı yollar ve ACK beklemez. Bu komut Arduino içindir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_PAUSE

MediaPlayer'ı duraklatır (v3.5). Şarkı kaldığı saniyede kalır; sonraki MP_PLAY aynı yerden devam eder.

Yanıt: ACK_OK:MP_PAUSE:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_STOP

MediaPlayer'ı durdurur ve player'ı serbest bırakır (v3.5).

ÖNEMLİ: STOP sonrası MP_PLAY çağrılırsa aynı şarkı BAŞTAN başlar (PAUSE'dan farkı budur).

Radyo modunda: radyo yayınını durdurur.

Yanıt: ACK_OK:MP_STOP:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_TOGGLE

MediaPlayer çal/duraklat geçişi (v3.5). Çalıyorsa duraklatır, duraklıysa çalar.

Yanıt: ACK_OK:MP_PLAY:<id> VEYA ACK_OK:MP_PAUSE:<id> (duruma göre)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_NEXT

Sonraki şarkıya geçer (v3.5). Sadece MP3 modunda geçerlidir.

Şarkı listesi MediaStore'dan gelir, alfabetik sıralıdır.

Yanıt: ACK_OK:MP_NEXT:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_PREV

Önceki şarkıya geçer (v3.5). Sadece MP3 modunda geçerlidir.

Listenin başındaysan son şarkıya döner (döngüsel).

Yanıt: ACK_OK:MP_PREV:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_VOL_UP

Sistem müzik sesini bir kademe artırır (v3.5).

STREAM_MUSIC kanalı kullanılır (Huawei uyumu için özellikle bu kanal seçildi).

Yanıt: ACK_OK:MP_VOL_UP:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_VOL_DOWN

Sistem müzik sesini bir kademe azaltır (v3.5).

STREAM_MUSIC kanalı kullanılır.

Yanıt: ACK_OK:MP_VOL_DOWN:<id>

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_MUTE

Sessize al/aç geçişi (v3.5).

⚠️ v3.5 SINIRLAMASI:
  Şu an sadece RADYO sesini toggle eder.
  MP3 modunda etkisizdir (v3.6'da düzeltilecek).

Yanıt: ACK_OK:MP_MUTE:<id>:<0|1> (0=sesli, 1=sessiz)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_STATUS

MediaPlayer anlık durum bilgisi ister (v3.5).

BİLGİ YANITI FORMATI:
  MP_STATUS:<id>:<mode>:<state>:<title>:<elapsed>:<duration>:<remaining>:<storage>

  mode      = MP3 | RADIO
  state     = PLAYING | PAUSED | STOPPED
  title     = Şarkı adı (virgül/iki nokta → boşluk)
  elapsed   = Geçen süre (saniye)
  duration  = Toplam süre (saniye)
  remaining = Kalan süre (saniye)
  storage   = INTERNAL | SD | NETWORK | NONE

ÖRNEK YANIT:
  MP_STATUS:201:MP3:PLAYING:VIDA LOCA:35:236:201:SD

NOT: MP_STATUS bilgi yanıtı olduğu için ek olarak genel ACK_OK de gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## SENSOR_LIST

Cihazda mevcut sensörleri listeler (v3.5).

YANIT FORMATI:
  SENSOR_LIST:<sensör1>,<sensör2>,...

ÖRNEK YANIT:
  SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps

NOT: Cihazda olmayan sensörler listede görünmez.

---

## SENSOR_INFO

Her sensörün detayını satır satır döner (v3.5).

SATIR FORMATI:
  SENSOR_INFO:<isim>,type=<n>,vendor=<str>,unit=<str>,range=<min>..<max>

BİTİŞ:
  SENSOR_INFO:DONE

ÖRNEK YANIT:
  SENSOR_INFO:light,type=5,vendor=...,unit=lux,range=0.0..3000.0
  SENSOR_INFO:accel,type=1,vendor=...,unit=m/s²,range=-39.2..39.2
  ...
  SENSOR_INFO:DONE

---

## SENSOR_START

Belirtilen sensörü başlatır (v3.5).

PARAMETRELER:
  name     = sensör ismi (aşağıdaki tablodan)
  interval = gönderim periyodu (ms), 50-60000 arası, default 500

KURAL: Aynı anda SADECE BİR sensör aktif olabilir.
Yeni SENSOR_START gelirse önceki sensör otomatik kapatılır.

DESTEKLENEN SENSÖRLER:

| İsim | Veri | Aralık | Birim |
|------|------|--------|-------|
| light | SENSOR_DATA:light,<lux> | 0 – 3000+ | lux |
| accel | SENSOR_DATA:accel,<x>,<y>,<z> | -39.2 – +39.2 | m/s² |
| gyro | SENSOR_DATA:gyro,<x>,<y>,<z> | -34.9 – +34.9 | rad/s |
| mag | SENSOR_DATA:mag,<x>,<y>,<z> | -200 – +200 | µT |
| prox | SENSOR_DATA:prox,<cm> | 0 – 5 | cm |
| step | SENSOR_DATA:step,<adım> | 0+ | adım |
| pressure | SENSOR_DATA:pressure,<hPa> | 300 – 1100 | hPa |
| battery | SENSOR_DATA:battery,<yüzde> | 0 – 100 | % |
| gps | SENSOR_DATA:gps,<lat>,<lon>,<alt>,<acc> | -90..90, -180..180 | °, m |

İlk gönderim interval ms sonra başlar.

Yanıt: ACK_OK:SENSOR_START:<name>:<interval>
Hata : ERR:SENSOR_NOT_FOUND:<name> / ERR:SENSOR_NOT_AVAILABLE:<name>

NOT: GPS için konum servisi açık olmalıdır. Kapalıysa `ERR:GPS_LOCATION_OFF` döner.

İlgili: SENSOR_STOP, SENSOR_LIST, SENSOR_INFO

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `name` | `choice` (light / accel / gyro / mag / prox / step / pressure / battery / gps) | light |
| 2 | `interval` | `int` | 500 |

---

## SENSOR_STOP

Sensörü durdurur (v3.5).

PARAMETRE:
  name = opsiyonel. Verilirse sadece o sensörü durdurur.
         Verilmezse TÜM aktif sensörü durdurur.

ÖRNEK:
  SENSOR_STOP,light  → sadece ışık sensörünü durdur
  SENSOR_STOP        → tümünü durdur

Yanıt: ACK_OK:SENSOR_STOP:<name> VEYA ACK_OK:SENSOR_STOP:ALL

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `name` | `str` | *(opsiyonel)* |

---

## GPS_STATUS

Mevcut GPS durumunu döner (v3.5).

YANIT FORMATI:
  GPS_STATUS:<on|off>:<streaming|idle>

  on/off    = sistem konum servisi açık mı?
  streaming = sensör olarak aktif mi (SENSOR_START,gps ile başlatıldı)
  idle      = şu an veri akmıyor

ÖRNEK YANITLAR:
  GPS_STATUS:on:idle       → konum açık ama veri akmıyor
  GPS_STATUS:on:streaming  → konum açık, gps sensörü aktif veri yolluyor
  GPS_STATUS:off:idle      → konum kapalı

NOT: GPS veri akışı SENSOR_START,gps,<ms> ile başlatılır.
     Ayrı bir GPS_START komutu YOKTUR.

---

## GPS_ENABLE

Sistem konum ayarları ekranını açar (v3.5). Kullanıcı manuel olarak konumu açar.

KULLANIM:
  1) GPS_STATUS → off dönerse
  2) GPS_ENABLE → ayarlar açılır
  3) Kullanıcı konumu açar
  4) SENSOR_START,gps,<ms> → veri akışı başlar

İZİNLER:
  - ACCESS_FINE_LOCATION (zorunlu)
  - ACCESS_COARSE_LOCATION (zorunlu)

Yanıt: ACK_OK:GPS_ENABLE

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

*Son güncelleme: 2026-10-17*