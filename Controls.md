# Kontrol Komutları

Nesne oluşturma dışındaki tüm komutlar. Bunlar Arduino tarafından gönderilir ve uygulama tarafından işlenir.

**Sürüm:** 3.6.1

---

## İçindekiler

**Değer Güncelleme**
- [UPDATE](#update) · [U](#u) · [SETSTATE](#setstate) · [WAVE_DATA](#wave-data)

**Yaşam Döngüsü**
- [VIS](#vis) · [DEL](#del) · [MOVE](#move) · [CLEAR](#clear) · [UNDO](#undo)

**Sayfa & Sahne**
- [PAGE](#page) · [SAVE_SCENE](#save-scene) · [RESTORE_SCENE](#restore-scene)

**Timer**
- [TIMER_START](#timer-start) · [TIMER_STOP](#timer-stop)

**Link**
- [LINK](#link) · [LINKS](#links)

**Arka Plan**
- [BG_COLOR](#bg-color) · [BG_IMAGE](#bg-image) · [BG_REMOVE](#bg-remove)

**Font & Bilgi**
- [FONTLIST](#fontlist) · [FONT_LOAD](#font-load) · [GET_ID_INFO](#get-id-info) · [PING](#ping) · [GET_TIME](#get-time)

**Uyarı**
- [ALARM_MESSAGE](#alarm-message)

**Hava Durumu**
- [WEATHER](#weather) · [SET_WEATHER_API](#set-weather-api) · [WEATHER_STOP](#weather-stop)

**Radyo (İnternet)**
- [RADIO_OPEN](#radio-open) · [RADIO_PAUSE](#radio-pause) · [RADIO_PLAY](#radio-play) · [RADIO_MUTE](#radio-mute) · [RADIO_STOP](#radio-stop) · [RADIO_STATUS](#radio-status)

**MediaPlayer (MP3 / FM)**
- [MP_MODE](#mp-mode) · [MP_PLAY](#mp-play) · [MP_PAUSE](#mp-pause) · [MP_STOP](#mp-stop) · [MP_TOGGLE](#mp-toggle) · [MP_NEXT](#mp-next) · [MP_PREV](#mp-prev) · [MP_VOL_UP](#mp-vol-up) · [MP_VOL_DOWN](#mp-vol-down) · [MP_MUTE](#mp-mute) · [MP_STATUS](#mp-status)

**Sensörler & GPS**
- [SENSOR_LIST](#sensor-list) · [SENSOR_INFO](#sensor-info) · [SENSOR_START](#sensor-start) · [SENSOR_STOP](#sensor-stop) · [GPS_STATUS](#gps-status) · [GPS_ENABLE](#gps-enable)

**VU Metre**
- [VU_SOURCE](#vu-source) · [VU_START](#vu-start) · [VU_STOP](#vu-stop) · [VU_GAIN](#vu-gain) · [VU_STATUS](#vu-status)

**Grup**
- [GROUP_MOVE](#group-move) · [GROUP_BGCOLOR](#group-bgcolor) · [GROUP_ADD](#group-add) · [GROUP_REMOVE](#group-remove)

**Liste**
- [LISTBOX_SET_ITEMS](#listbox-set-items) · [LISTBOX_SET_INDEX](#listbox-set-index)

**Matrix**
- [MATRIX_ROW](#matrix-row) · [MATRIX_CLEAR](#matrix-clear)

**Parmak İzi**
- [FP_VERIFY](#fp-verify) · [FP_STATUS](#fp-status) · [FP_CANCEL](#fp-cancel)

**Bluetooth**
- [BT_STATUS](#bt-status) · [BT_SEND](#bt-send)

**Bluetooth Gateway**
- [BL_READ_ALL](#bl-read-all) · [BL_READ](#bl-read) · [BL_SEND](#bl-send) · [BL_TIMER](#bl-timer) · [BL_TIMER_STOP](#bl-timer-stop) · [BL_LIST](#bl-list) · [BL_RELOAD](#bl-reload) · [BL_STATUS](#bl-status)

**Menü**
- [HIDE_MENU](#hide-menu) · [SHOW_MENU](#show-menu)

**Bip / Ses**
- [BEEP](#beep) · [BEEP_STOP](#beep_stop)

**ContentProvider Köprüsü**
- [PROVIDER_START](#provider_start) · [PROVIDER_STOP](#provider_stop) · [PROVIDER_STATUS](#provider_status)

---

## BEEP

Telefon hoparlöründen sinüs dalgası ile ton üretir. Arduino'da buzzer modülüne gerek yoktur.

```
BEEP
BEEP,durationSec
BEEP,durationSec,freqHz
BEEP,durationSec,freqHz,volumePct
```

| Parametre | Aralık | Varsayılan | Açıklama |
|-----------|--------|------------|----------|
| `durationSec` | 0.05 – 30 | 0.1 | Süre (saniye) |
| `freqHz` | 100 – 8000 | 1000 | Frekans (Hz) |
| `volumePct` | 0 – 100 | 100 | Ses yüzdesi |

**Örnekler:**
```
BEEP                        → 100ms kısa bip
BEEP,3                      → 3 saniye bip
BEEP,3,1500                 → 3s, 1500 Hz (daha tiz)
BEEP,3,1500,80              → 3s, 1500 Hz, %80 ses
```

**Yanıt:** `ACK_OK:BEEP`

> ⚠️ Aynı anda yalnızca bir bip çalar. Yeni `BEEP` gelirse önceki kesilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `durationSec` | `float` | 0.1 |
| 2 | `freqHz` | `int` | 1000 |
| 3 | `volumePct` | `int` | 100 |

---

## BEEP_STOP

Aktif bip'i durdurur.

```
BEEP_STOP
```

**Yanıt:** `ACK_OK:BEEP_STOP`

---



## UPDATE

Nesne ana değerini günceller (runtime, SAVESCENE'e kaydedilmez).

```
UPDATE,id,yeni_değer
UPDATE,id,$+5      (delta +5)
UPDATE,id,$-3      (delta -3)
```

**Hedef değer:**
- TEXT: metin (virgülsüz; virgüllü metin için `SETSTATE` kullanın)
- Slider / Progress / Gauge / Thermometer / Ruler / SegmentBar: currentValue
- Switch / Radio / TriState: state
- MultiStateIcon: currentState
- Image: rotation
- Circle / Triangle / Button: label
- RectRnd: (trigger — yeni random üretir)
- Battery: currentLevel
- MediaPlayer: playState
- **Needle: angle** (pivot korunur)
- **Liquid: currentValue**
- **Line: angle** (pivot korunur)

**NOT (3.6.0):** `$` işareti sadece UPDATE'te çalışır (`SETSTATE` içinde literal yorumlanır).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `value` | `str` | (boş) |

---

## U

HIZLI sayısal güncelleme (fast-update). Parser atlanır, çok hızlıdır. VU metre ve sürekli güncellenen göstergeler için idealdir.

```
U,id,value
U,id1,val1,id2,val2,...
```

**NOT:** Tek mesajda birden fazla nesne güncellenebilir.
**NOT:** Sadece sayısal alanlar (`currentValue`, `currentLevel`, `playState`, `state`, `text`) desteklenir.
**NOT:** SAVESCENE'e kaydedilmez (runtime).

**DESTEKLENEN NESNELER:**
- Text (text — float → string otomatik formatlanır)
- SegmentedBar (currentValue)
- Slider (currentValue)
- ProgressBar (currentValue)
- Gauge (currentValue)
- Thermometer (currentValue)
- Ruler (currentValue)
- RoundSlider/POT (currentValue)
- Battery (currentLevel)

> ⚠️ **Not:** Liquid ve diğer nesneler `U` komutunu **desteklemez** — bunlar için `UPDATE` kullanın.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 5 |
| 2 | `value` | `float` | 120 |

---

## SETSTATE

Nesnenin KALICI bir alanını günceller. Değişiklik SAVESCENE'e kaydedilir.

```
SETSTATE,id,property,değer
```

Desteklenen property'ler için ilgili nesnenin params listesine bakın.

**Örnek:**
```
SETSTATE,5,bgColor,#FF0000
SETSTATE,5,textSize,32
SETSTATE,5,rotation,45
SETSTATE,5,currentState,2
SETSTATE,20,stepSize,5
SETSTATE,20,arcThickness,8
```

> ⚠️ **Not (3.6.0):** Bazı parametreler `val` (salt-okunur) olduğu için SETSTATE ile değiştirilemez:
> - `IMAGE,shape` (dairesel / dikdörtgen mod)
> - `GIF_LOAD,speed` (oynatma hızı)
> 
> Bu parametreler sadece `CREATE` aşamasında belirlenir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `property` | `str` | bgColor |
| 3 | `value` | `str` | #FF0000 |

---

## WAVE_DATA

Waveform grafiğine yeni veri noktası ekler.

```
WAVE_DATA,id,değer
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `value` | `float` | 0 |

---

## VIS

Nesneyi görünür / gizli yapar.

```
VIS,id,0/1     (0=gizli, 1=görünür)
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `state` | `choice` (0 / 1) | 1 |

---

## DEL

Nesneyi siler.

```
DEL,id
```

**NOT:** Silinen nesnenin arka plan kaynakları (radyo, müzik, timer) durdurulur. UNDO ile geri alınabilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |

---

## MOVE

Nesneyi yeni koordinata taşır. SAVESCENE'e kaydedilir (kalıcı).

```
MOVE,id,x,y
```

**DESTEKLENEN NESNELER:**

| Konum Tipi | Nesneler |
|------------|----------|
| **Tek nokta (x,y)** | Pixel, Rect, Button, Text, Image, Triangle, Circle, Thermometer, Clock, Battery, TriState, QRCode, Wave, ImageMap, SegmentedBar, Message, ScrollText, RadioList, MediaPlayer, ActionButton, Ruler, Radio, Progress, Switch, ListBox, **ListBoxR**, Slider, DigitalClock, MultiStateIcon, RectRnd, ComboBox, Group, Gif, **Liquid** |
| **Merkez (cx,cy)** | RoundSlider/POT, Encoder, ColorPicker, Gauge, **Needle** |
| **cx + topY** | Thermometer |
| **startX + startY** | **Line** |

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 0 |
| 3 | `y` | `float` | 0 |

---

## CLEAR

Aktif sayfayı temizler (tüm nesneler silinir). O sayfaya ait timer'lar durdurulur; diğer sayfaların timer'ları korunur.

**NOT:** Sayfa arka plan rengi (BG_COLOR) ve resmi (BG_IMAGE) **korunur**.

**NOT:** UNDO ile tek tek geri alınabilir.

---

## UNDO

Son silme/ekleme işlemini geri alır (tek adım).

---

## PAGE

Sayfa değiştirir.

```
PAGE,index       (0-10)
PAGE,+1          (sonraki sayfa, 0-9 arası döner)
```

**NOT:** `PAGE,+1` Inspector (sayfa 10) sayfasına gitmez.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `index` | `str` | 0 |

---

## SAVE_SCENE

Tüm sayfaların kalıcı tasarımını JSON dosyasına kaydeder.

```
SAVE_SCENE,slot     (0-9)
```

**KAYDEDİLEN:**
- Tüm nesneler ve tüm parametreleri
- Sayfa arka plan renkleri + resimler
- SETSTATE ile yapılan kalıcı değişiklikler

**KAYDEDİLMEYEN:**
- UPDATE ile yapılan geçici değişiklikler
- U komutuyla yapılan hızlı güncellemeler
- Timer / radyo / mediaplayer runtime durumu

**NOT (v3.5+):** Android 10+ SAF uyumlu. Dosya `scene_<slot>.json` olarak `oledresim/` kök klasörüne yazılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 0 |

---

## RESTORE_SCENE

Kaydedilmiş sahneyi geri yükler.

```
RESTORE_SCENE,slot     (0-9)
```

**NOT:** Timer'lı nesneler (DCLOCK, CLOCK, SCROLL_TEXT, GIF, NEEDLE, LINE, LIQUID, MATRIX) yeniden başlatılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `slot` | `int` | 0 |

---

## TIMER_START

Zamanlayıcı başlatır.

```
TIMER_START,id,ms,repeat,komut
```

- `repeat=0` → sonsuz
- `repeat>0` → belirtilen sayıda tekrar

**Örnek:**
```
TIMER_START,1,1000,0,UPDATE,5,$+1
```
→ Her 1 sn'de Slider 5'i +1 arttır.

**İLİŞKİLİ NESNE TIMER'LARI** (nesne silinince otomatik durur):

| Nesne | Periyot |
|-------|---------|
| DCLOCK | 1000 ms |
| CLOCK | 1000 ms |
| SCROLL_TEXT | 30 ms |
| GIF_LOAD | 50 ms / speed |
| NEEDLE (smooth) | 16 ms |
| NEEDLE (autoRotate) | 33 ms |
| LINE (autoRotate) | 33 ms |
| LIQUID (wave) | 33 ms |
| MATRIX (scroll) | scrollSpeed × 1000 ms |

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `ms` | `int` | 1000 |
| 3 | `repeat` | `int` | 0 |
| 4 | `command` | `str` | (boş) |

---

## TIMER_STOP

Zamanlayıcıyı durdurur.

```
TIMER_STOP,id
TIMER_STOP          (id yoksa tüm timer'lar durur)
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 0 *(opsiyonel)* |

---

## LINK

Bir nesnenin değerini Text'e otomatik bağlar.

```
LINK,textId,targetId,property
```

**Property seçenekleri:** `currentValue`, `currentLevel`, `state`, `text`, `label`

**Örnek:**
```
LINK,10,5,currentValue
```
→ Slider id:5'in değeri Text id:10'da gösterilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `textId` | `int` | 10 |
| 2 | `targetId` | `int` | 5 |
| 3 | `property` | `str` | currentValue |

---

## LINKS

HTTP aracısı (proxy). Arduino URL gönderir → EasyOLED HTTP GET yapar → cevabı Arduino'ya iletir.

```
LINKS,id,url
LINKS,id,url,KEYWORD
LINKS,id,url,KEYWORD,LENGTH
```

**PARAMETRELER:**
- `id`: Benzersiz istek kimliği (yanıtta aynen geri döner)
- `url`: Tam URL. `http://` veya `https://` ile başlamalı. Virgül **İÇERMEMELİ** (virgül yerine `%2C`). Max 2048 karakter.
- `KEYWORD` (opsiyonel): Cevap gövdesinde bu kelimeden sonrası alınır. Max 64 karakter.
- `LENGTH` (opsiyonel): Gönderilecek max karakter sayısı. 1-1024 arası, default 256.

**ÖRNEK:**
```
LINKS,1,https://api.example.com/data
LINKS,2,https://api.example.com/temp,TEMP
LINKS,3,http://192.168.1.50/status,OK,128
```

**ARDUINO'YA DÖNEN MESAJLAR:**
- `LREQ,id,STARTED` → istek başladı
- `LRESP,id,statusCode,body` → başarılı (body ile)
- `LRESP,id,statusCode` → başarılı (body boş veya filtrelendi)
- `LRESP,id,statusCode,NOTFOUND` → KEYWORD bulunamadı
- `LRESP,id,-1,NET_ERR` → DNS/bağlantı hatası
- `LRESP,id,0,TIMEOUT` → zaman aşımı (15sn)
- `LRESP,id,-4,SSL_ERR` → SSL hatası
- `LRESP,id,4xx` veya `5xx` → HTTP hata (body gönderilmez)

**NOT:**
- Zaman aşımı 15sn (connect/read/write).
- Yönlendirmeler (redirect) otomatik takip edilir.
- Eski ESP8266 kodlarındaki ` HTTP/1.0` son eki URL'den otomatik temizlenir.
- Cevaptaki `\n` ve `\r` karakterleri boşluğa çevrilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `url` | `str` | https:// |
| 3 | `keyword` | `str` | (boş) |
| 4 | `length` | `int` | 256 |

---

## BG_COLOR

Sayfa arka plan rengini ayarlar (SAVE/RESTORE'a dahildir).

```
BG_COLOR,#RRGGBB,alpha
```

**Not:** `alpha=0.0` = şeffaf, `1.0` = opak.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `color` | `color` | #000000 |
| 2 | `alpha` | `float` | 1.0 |

---

## BG_IMAGE

Sayfa arka plan resmi yükler (SAVE/RESTORE'a dahildir).

```
BG_IMAGE,dosya.png,alpha
```

**Not:** Resim sayfayı tamamen kaplar.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `file` | `str` | resim.png |
| 2 | `alpha` | `float` | 1.0 |

---

## BG_REMOVE

Sayfa arka plan resmini kaldırır.

```
BG_REMOVE
```

---

## FONTLIST

Yüklü fontların listesini döner.

**Yanıt:** `FONT_LIST:1,SystemSans;2,SystemSerif;3,SystemMono;4,CustomFont...`

---

## FONT_LOAD

KULLANILMIYOR. Fontlar `font.txt` dosyasına tanımlanıyor. Bu şekilde program açılırken tüm fontlar içeri alınır.

**Not:** Font dosyaları `oledresim/fonts/` klasöründen yüklenir.

---

## GET_ID_INFO

Aktif sayfadaki en büyük nesne ID'sini döner.

**Yanıt:** `ID_INFO:PAGE=x,MAX=y`

---

## PING

Bağlantı testi.

**Yanıt:** `PONG`

---

## GET_TIME *(3.6 YENİ)*

Sistem saatini döner.

```
GET_TIME
```

**Yanıt:** `TIME:yyyy-MM-dd HH:mm:ss`

**Örnek:**
```
TIME:2026-11-15 14:32:07
```

**Alias:** `TIME`

---

## ALARM_MESSAGE

Alarm mesajı gösterir (ilgili sayfayı bulup kırmızı arka plan ile açar).

```
ALARM_MESSAGE,id,sensorId,title,text,button1,button2,color,bgColor,timeout
```

**Not:**
- `timeout=0` = süresiz
- `timeout>0` = ms cinsinden otomatik kapanma

**Yanıt:** `MSG_CLICK:id:buton` veya `MSG_TIMEOUT:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `sensorId` | `int` | 1 |
| 3 | `title` | `str` | ALARM |
| 4 | `text` | `str` | Acil durum! |
| 5 | `button1` | `str` | Durdur |
| 6 | `button2` | `str` | (boş) |
| 7 | `color` | `color` | #FF0000 |
| 8 | `bgColor` | `color` | #000000 |
| 9 | `timeout` | `int` | 0 |

---

## WEATHER

Hava durumu verisi çeker.

```
WEATHER,şehir,ülkeKodu,intervalDk
```

**Yanıt:** `WEATHER_DATA:temp,feels,min,max,humidity,pressure,windSpeed,windDeg,main,desc,icon,sunrise,sunset`

**NOT (v3.5):** İlk istek öncesi otomatik ağ kontrolü yapılır. WiFi kapalıysa kullanıcıya dialog gösterilir, açması istenir. 5 saniye içinde bağlantı kurulamazsa `ERR:WEATHER:NETWORK_ERROR` döner.

**NOT:** `WEATHER` komutundan önce `SET_WEATHER_API` çağrılmalı, aksi halde `ERR:WEATHER:API_KEY_NOT_SET`.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `city` | `str` | Istanbul |
| 2 | `country` | `str` | TR |
| 3 | `interval` | `int` | 30 |

---

## SET_WEATHER_API

OpenWeatherMap API anahtarını ayarlar. `WEATHER` komutundan **önce** çağrılmalı.

```
SET_WEATHER_API,apiKey
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `apiKey` | `str` | (boş) |

---

## WEATHER_STOP

Çalışan hava durumu timer'ını durdurur.

```
WEATHER_STOP
```

---

## PROVIDER_START

Harici bir uygulamanın **ContentProvider**'ından periyodik veri okur ve Arduino'ya iletir.

```
PROVIDER_START,id,uri,intervalMs[,seqCol][,dataCol][,nameCol][,mode][,timeoutMs][,timeoutAlarm]
```

| Parametre | Açıklama |
|-----------|----------|
| `id` | Sağlayıcı kimliği (1–255) |
| `uri` | ContentProvider URI'si (virgül içermemeli) |
| `intervalMs` | İstenen poll aralığı (ms) |
| `seqCol` | Sequence kolon adı (değişim tespiti için) |
| `dataCol` | Veri kolon adı |
| `nameCol` | İsim kolon adı (opsiyonel) |
| `mode` | `0=RAW` (her seq'te gönder), `1=DEDUP` (default, sadece değişince) |
| `timeoutMs` | Veri gelmezse timeout (ms) |
| `timeoutAlarm` | `1`=timeout'ta alarm gönder |

**Otomatik poll aralığı:**
- 900+ ms → /3 (1500 → 500ms)
- 400–900 ms → /2 (900 → 450ms)
- <400 ms → /2 (min 100ms)

**Örnek — cameracolor1:**
```
PROVIDER_START,1,content://com.mikrobotik.cameracolor1.colorprovider/color,1500,sequence,frame,,1,15000,0
```

**Yanıt:** `ACK_OK:PROVIDER_START:id:pollMs`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `uri` | `str` | content:// |
| 3 | `intervalMs` | `int` | 1000 |
| 4 | `seqCol` | `str` | (boş) |
| 5 | `dataCol` | `str` | (boş) |
| 6 | `nameCol` | `str` | (boş) |
| 7 | `mode` | `choice` (0 / 1) | 1 |
| 8 | `timeoutMs` | `int` | 0 |
| 9 | `timeoutAlarm` | `choice` (0 / 1) | 0 |

---

## PROVIDER_STOP

```
PROVIDER_STOP,id     → Belirli provider'ı durdur
PROVIDER_STOP        → Tüm provider'ları durdur
```

**Yanıt:** `ACK_OK:PROVIDER_STOP:id` veya `ACK_OK:PROVIDER_STOP:ALL`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 0 *(opsiyonel — yoksa tümü durur)* |

---

## PROVIDER_STATUS

Aktif provider'ların durumunu raporlar.

```
PROVIDER_STATUS
```

**Yanıt:**
```
PROVIDER_STATUS:id:RUNNING:uri=...:lastSeq=N:lastMs=...
PROVIDER_STATUS:id:TIMEOUT:...
PROVIDER_STATUS:DONE
```

---

## RADIO_OPEN

FM Radyo uygulamasını açar.

```
RADIO_OPEN                           (radio.txt'den okur)
RADIO_OPEN,paketAdı                  (override)
RADIO_OPEN,paketAdı,activityAdı      (tam override)
```

---

## RADIO_PAUSE

İnternet radyosunu duraklatır. **Alias:** `RPAUSE`

---

## RADIO_PLAY

Duraklatılmış radyoya devam eder. **Alias:** `RADIO_RESUME`, `RPLAY`

---

## RADIO_MUTE

Radyo sesini toggle eder. **Alias:** `RMUTE`

---

## RADIO_STOP

Radyoyu durdurur. **Alias:** `RSTOP`

---

## RADIO_STATUS

Radyo durumunu döner. **Alias:** `RSTATUS`

**Yanıt:** `RADIO_STATUS:PLAYING:UNMUTED:isim:url`

---

## MP_MODE

MediaPlayer modunu değiştirir (v3.5).

```
MP_MODE,id,0/1     (0=MP3, 1=RADYO)
```

**Örnek:**
```
MP_MODE,201,0    → MP3 moduna geç
MP_MODE,201,1    → Radyo moduna geç
```

**Yanıt:** `ACK_OK:MP_MODE:id:mode`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |
| 2 | `mode` | `choice` (0 / 1) | 0 |

---

## MP_PLAY

MediaPlayer'ı çalmaya başlar (v3.5).

```
MP_PLAY,id
```

**DAVRANIŞ (MP3 modu):**
1. İlk açılış → MediaStore taranır, son kayıtlı index'ten başlar
2. STOP sonrası → aynı şarkı BAŞTAN başlar
3. PAUSE sonrası → kaldığı saniyeden devam eder
4. Zaten çalıyorsa → hiçbir şey yapmaz

**RADYO modunda:** FM uygulamasını açar.

**Yanıt:** `ACK_OK:MP_PLAY:id`

**NOT:** UI kaynaklı tetiklemeler (MediaPlayerObj butonu, ActionButton) `MEDIA_PLAY` mesajı yollar ve ACK beklemez. Bu komut Arduino içindir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_PAUSE

MediaPlayer'ı duraklatır (v3.5). Şarkı kaldığı saniyede kalır.

**Yanıt:** `ACK_OK:MP_PAUSE:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_STOP

MediaPlayer'ı durdurur ve player'ı serbest bırakır (v3.5).

⚠️ STOP sonrası MP_PLAY çağrılırsa aynı şarkı **BAŞTAN** başlar (PAUSE'dan farkı).

**Yanıt:** `ACK_OK:MP_STOP:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_TOGGLE

MediaPlayer çal/duraklat geçişi (v3.5).

**Yanıt:** `ACK_OK:MP_PLAY:id` VEYA `ACK_OK:MP_PAUSE:id` (duruma göre)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_NEXT

Sonraki şarkıya geçer (v3.5). Sadece MP3 modunda geçerlidir.

**Yanıt:** `ACK_OK:MP_NEXT:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_PREV

Önceki şarkıya geçer (v3.5). Listenin başındaysan son şarkıya döner.

**Yanıt:** `ACK_OK:MP_PREV:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_VOL_UP

Sistem müzik sesini bir kademe artırır (v3.5). STREAM_MUSIC kanalı kullanılır.

**Yanıt:** `ACK_OK:MP_VOL_UP:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_VOL_DOWN

Sistem müzik sesini bir kademe azaltır (v3.5).

**Yanıt:** `ACK_OK:MP_VOL_DOWN:id`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_MUTE

Sessize al/aç geçişi (v3.5).

> ⚠️ **v3.6 SINIRLAMASI:** Hâlâ sadece RADYO sesini toggle eder. MP3 modunda etkisizdir.

**Yanıt:** `ACK_OK:MP_MUTE:id:0|1` (0=sesli, 1=sessiz)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## MP_STATUS

MediaPlayer anlık durum bilgisi ister (v3.5).

**YANIT FORMATI:**
```
MP_STATUS:<id>:<mode>:<state>:<title>:<elapsed>:<duration>:<remaining>:<storage>
```

| Alan | Değer |
|------|-------|
| `mode` | MP3 / RADIO |
| `state` | PLAYING / PAUSED / STOPPED |
| `title` | Şarkı adı (virgül/iki nokta → boşluk) |
| `elapsed` | Geçen süre (saniye) |
| `duration` | Toplam süre (saniye) |
| `remaining` | Kalan süre (saniye) |
| `storage` | INTERNAL / SD / NETWORK / NONE |

**ÖRNEK YANIT:**
```
MP_STATUS:201:MP3:PLAYING:VIDA LOCA:35:236:201:SD
```

**NOT:** MP_STATUS bilgi yanıtı olduğu için ek olarak genel `ACK_OK` de gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 201 |

---

## SENSOR_LIST

Cihazda mevcut sensörleri listeler (v3.5).

**Yanıt:** `SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps`

**NOT:** Cihazda olmayan sensörler listede görünmez.

---

## SENSOR_INFO

Her sensörün detayını satır satır döner (v3.5).

**SATIR FORMATI:** `SENSOR_INFO:<isim>,type=<n>,vendor=<str>,unit=<str>,range=<min>..<max>`

**BİTİŞ:** `SENSOR_INFO:DONE`

**ÖRNEK:**
```
SENSOR_INFO:light,type=5,vendor=...,unit=lux,range=0.0..3000.0
SENSOR_INFO:accel,type=1,vendor=...,unit=m/s²,range=-39.2..39.2
SENSOR_INFO:DONE
```

---

## SENSOR_START

Belirtilen sensörü başlatır (v3.5).

```
SENSOR_START,name,intervalMs
```

**PARAMETRELER:**
- `name` = sensör ismi (aşağıdaki tablodan)
- `interval` = gönderim periyodu (ms), 50-60000 arası, default 500

**KURAL:** Aynı anda SADECE BİR sensör aktif olabilir. Yeni SENSOR_START önceki sensörü otomatik kapatır.

**DESTEKLENEN SENSÖRLER:**

| İsim | Veri | Aralık | Birim |
|------|------|--------|-------|
| `light` | `SENSOR_DATA:light,<lux>` | 0 – 3000+ | lux |
| `accel` | `SENSOR_DATA:accel,<x>,<y>,<z>` | -39.2 – +39.2 | m/s² |
| `gyro` | `SENSOR_DATA:gyro,<x>,<y>,<z>` | -34.9 – +34.9 | rad/s |
| `mag` | `SENSOR_DATA:mag,<x>,<y>,<z>` | -200 – +200 | µT |
| `prox` | `SENSOR_DATA:prox,<cm>` | 0 – 5 | cm |
| `step` | `SENSOR_DATA:step,<adım>` | 0+ | adım |
| `pressure` | `SENSOR_DATA:pressure,<hPa>` | 300 – 1100 | hPa |
| `battery` | `SENSOR_DATA:battery,<yüzde>` | 0 – 100 | % |
| `gps` | `SENSOR_DATA:gps,<lat>,<lon>,<alt>,<acc>` | -90..90, -180..180 | °, m |

**Yanıt:** `ACK_OK:SENSOR_START:name:interval`
**Hata:** `ERR:SENSOR_NOT_FOUND:name` / `ERR:SENSOR_NOT_AVAILABLE:name` / `ERR:GPS_LOCATION_OFF`

**İlgili:** SENSOR_STOP, SENSOR_LIST, SENSOR_INFO

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `name` | `choice` (light / accel / gyro / mag / prox / step / pressure / battery / gps) | light |
| 2 | `interval` | `int` | 500 |

---

## SENSOR_STOP

Sensörü durdurur (v3.5).

```
SENSOR_STOP,name     (verilmezse TÜM aktif sensörü durdurur)
```

**Yanıt:** `ACK_OK:SENSOR_STOP:name` VEYA `ACK_OK:SENSOR_STOP:ALL`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `name` | `str` | *(opsiyonel)* |

---

## GPS_STATUS

Mevcut GPS durumunu döner (v3.5).

**YANIT:** `GPS_STATUS:<on|off>:<streaming|idle>`

**ÖRNEK:**
```
GPS_STATUS:on:idle       → konum açık, veri yok
GPS_STATUS:on:streaming  → konum açık, gps aktif
GPS_STATUS:off:idle      → konum kapalı
```

**NOT:** GPS veri akışı `SENSOR_START,gps,<ms>` ile başlatılır. Ayrı `GPS_START` komutu **YOKTUR**.

---

## GPS_ENABLE

Sistem konum ayarları ekranını açar (v3.5).

**KULLANIM:**
1. `GPS_STATUS` → `off` dönerse
2. `GPS_ENABLE` → ayarlar açılır
3. Kullanıcı konumu açar
4. `SENSOR_START,gps,<ms>` → veri akışı başlar

**İZİNLER:** `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`

**Yanıt:** `ACK_OK:GPS_ENABLE`

---

## VU_SOURCE

Ses kaynağını VU barlarına bağlar (internal Visualizer API).

```
VU_SOURCE,barRmsId,barPeakId
```

- `-1` = o bar kullanılmaz
- Bar1: hızlı RMS (vuruşlar)
- Bar2: yumuşak RMS (hacim)

**NOT:** `RECORD_AUDIO` izni istenir.
**NOT:** MP3 veya İnternet radyosu çalarken otomatik çalışır.
**NOT:** Bar'lar `SEGMENTBAR` olmalıdır.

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

```
VU_GAIN,değer     (0.05-2.0)
```

- Düşük (0.2) → sadece yüksek seste hareket
- Default (0.35) → dengeli
- Yüksek (0.7) → düşük seste bile hareket

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `gain` | `float` | 0.35 |

---

## VU_STATUS

VU durumunu döner.

**Yanıt:** `VU_STATUS:RUNNING:PLAYER=MP3:RMS=5:PEAK=6`

---

## GROUP_MOVE

Grubu taşır.

```
GROUP_MOVE,id,x,y
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 0 |
| 3 | `y` | `float` | 0 |

---

## GROUP_BGCOLOR

Grup arka plan rengini değiştirir.

```
GROUP_BGCOLOR,id,color,alpha
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `color` | `color` | #000000 |
| 3 | `alpha` | `float` | 1.0 |

---

## GROUP_ADD

Gruba child nesne ekler.

```
GROUP_ADD,groupId,childType,childParams...
```

`childType`: RECT, CIRC, TEXT, LINE vb.

**Örnek:**
```
GROUP_ADD,1,RECT,5,100,100,150,100,1,#FF0000
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `groupId` | `int` | 1 |
| 2 | `childType` | `str` | RECT |
| 3 | `childParams` | `str` | 1,0,0,50,50,1,#FF0000 |

---

## GROUP_REMOVE

Gruptan child nesneyi kaldırır.

```
GROUP_REMOVE,groupId,childId
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `groupId` | `int` | 1 |
| 2 | `childId` | `int` | 1 |

---

## LISTBOX_SET_ITEMS

ListBox öğelerini günceller.

```
LISTBOX_SET_ITEMS,id,item1|item2|item3
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `items` | `list` | Elma|Armut|Muz |

---

## LISTBOX_SET_INDEX

ListBox seçili indeksini günceller.

```
LISTBOX_SET_INDEX,id,index
```

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `index` | `int` | 0 |

---

## MATRIX_ROW *(3.6 YENİ)*

Matrix'in tek bir satırına veri yazar (bit maskesi).

```
MATRIX_ROW,id,rowIndex,data
```

- `rowIndex`: 0 .. rows-1
- `data`: Binary string (`"11110000"`), hex (`"0xF0"`) veya decimal (`"240"`)

**Örnek:**
```
MATRIX_ROW,1,0,1111000011110000
```

**Yanıt:** `ACK_OK:MATRIX_ROW:id:rowIndex`
**Hata:** `ERR:MATRIX_ROW:OBJ_NOT_FOUND` (hedef id matrix değilse)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `rowIndex` | `int` | 0 |
| 3 | `data` | `str` | 11110000 |

---

## MATRIX_CLEAR *(3.6 YENİ)*

Matrix'i temizler (tüm pikseller kapatılır).

```
MATRIX_CLEAR,id
```

**Yanıt:** `ACK_OK:MATRIX_CLEAR:id`
**Hata:** `ERR:MATRIX_CLEAR:OBJ_NOT_FOUND`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |

---

## FP_VERIFY *(3.6 YENİ)*

Parmak izi doğrulama başlatır (BiometricPrompt).

```
FP_VERIFY,id
```

**PARAMETRE:**
- `id`: İstek kimliği (yanıtta aynen döner)

**Yanıt (başarılı):** `FP_VERIFY_OK:id`
**Yanıt (başarısız):** `FP_VERIFY_FAIL:id:reason`

**Reason değerleri:**
- `USER_CANCEL` — kullanıcı iptal etti
- `LOCKOUT` — geçici kilit
- `LOCKOUT_PERMANENT` — kalıcı kilit
- `TIMEOUT` — zaman aşımı
- `CANCELED` — iptal edildi
- `NO_HARDWARE` — biyometrik donanım yok
- `NO_ENROLLED` — kayıtlı parmak izi yok
- `HW_UNAVAILABLE` — donanım meşgul
- `BUSY` — başka bir istek aktif
- `FORCE_CANCEL` — `FP_CANCEL` ile iptal
- `ERROR_<n>` — diğer BiometricPrompt hataları

**NOT:** İzin: `USE_BIOMETRIC`. Android 6.0+ (API 23+) desteklenir; BiometricPrompt AndroidX kütüphanesi ile uyumludur.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |

---

## FP_STATUS *(3.6 YENİ)*

Parmak izi sensörünün kullanılabilirliğini döner.

```
FP_STATUS
```

**Yanıt (kullanılabilir):** `FP_STATUS:AVAILABLE:ENROLLED`
**Yanıt (kullanılamaz):** `FP_STATUS:UNAVAILABLE:reason`

**Reason değerleri:** `NO_HARDWARE`, `HW_UNAVAILABLE`, `NO_ENROLLED`, `UNKNOWN`

---

## FP_CANCEL *(3.6 YENİ)*

Aktif parmak izi isteğini iptal eder.

```
FP_CANCEL,id
```

**Yanıt:** `FP_VERIFY_FAIL:id:FORCE_CANCEL`

**NOT:** BiometricPrompt API'sinde doğrudan iptal metodu yoktur; bu komut aktiflik bayrağını sıfırlar ve bir sonraki isteğe hazır hale getirir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |

---

## BT_STATUS *(3.6 YENİ)*

Bluetooth adaptörünün açık olup olmadığını döner.

```
BT_STATUS
```

**Yanıt:** `BT_STATUS:ON` veya `BT_STATUS:OFF`

**NOT:** `OFF` dönerse Toast ile kullanıcıya "Bluetooth Kapalı! Lütfen açın." mesajı gösterilir.

---

## BT_SEND *(3.6 YENİ)*

Belirtilen MAC adresine tek seferlik mesaj gönderir (SPP üzerinden).

```
BT_SEND,mac,message
```

**PARAMETRELER:**
- `mac`: Hedef cihaz MAC adresi (`AA:BB:CC:DD:EE:FF` formatında)
- `message`: Gönderilecek metin (virgül içerebilir — parser sonrası hepsi birleştirilir)

**Yanıt (başarılı):** `ACK_OK:BT_SEND:mac`
**Yanıt (hata):** `ERR:BT_SEND:reason`

**NOT:** Arka planda thread'de çalışır (UI kilitlenmez). Bağlantı → gönder → kes akışı.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `macAddress` | `str` | AA:BB:CC:DD:EE:FF |
| 2 | `message` | `str` | HELLO |

---

## BL_READ_ALL *(3.6 YENİ)*

Bluetooth Gateway: `bt_devices.txt`'teki tüm cihazları sırayla okur.

```
BL_READ_ALL
```

**Akış:**
1. Her cihaz için: bağlan → `READ` komutu gönder → cevap oku → bağlantı kes
2. `BL_DATA` ve `BL_DONE` mesajları Arduino'ya döner

**Yanıt (veri):** `BL_DATA,<num1>,<val1>,<num2>,<val2>,...` (tek satırda birleşik)
**Yanıt (bitiş):** `BL_DONE,<ok_count>,<err_count>`
**Hata (cihaz başına):** `BL_ERR,<num>,<reason>` (CONNECT_FAIL / SEND_FAIL / TIMEOUT / PARSE_FAIL)

**NOT:** Kuyruk yönetimi — üst üste binme yok.

---

## BL_READ *(3.6 YENİ)*

Bluetooth Gateway: Belirli bir numaralı cihazı okur.

```
BL_READ,n
```

**Parametre:** `n` — 1-999 arası cihaz numarası

**Yanıt:** `BL_DATA,<n>,<val>` + `BL_DONE,1,0`

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `num` | `int` | 1 |

---

## BL_SEND *(3.6 YENİ)*

Bluetooth Gateway: Belirli cihaza özel komut gönderir.

```
BL_SEND,n,cmd
```

- `n`: Hedef cihaz numarası (1-999)
- `cmd`: Komut (virgül içerebilir — parser sonrası birleştirilir)

**Yanıt:** `BL_SENT,<n>,<ack>` (ack varsa) veya `BL_SENT,<n>` (ack boşsa)

**NOT:** Cihaz `;` yerine `,` kullanır — otomatik dönüşüm yapılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `num` | `int` | 1 |
| 2 | `cmd` | `str` | READ |

---

## BL_TIMER *(3.6 YENİ)*

Bluetooth Gateway: Periyodik okuma timer'ı başlatır.

```
BL_TIMER,sec     (0=durdur, 1-3600)
```

**Yanıt:** `BL_TIMER_ACK,<sec>` (başlatıldı) veya `BL_TIMER_ACK,STOPPED` (durduruldu)

**NOT:** Timer tick'te kuyruk meşgulse o tick **atlanır**, timer durmaz.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `seconds` | `int` | 60 |

---

## BL_TIMER_STOP *(3.6 YENİ)*

Bluetooth Gateway: Timer'ı durdurur.

```
BL_TIMER_STOP
```

**Yanıt:** `BL_TIMER_ACK,STOPPED`

---

## BL_LIST *(3.6 YENİ)*

Bluetooth Gateway: Kayıtlı cihazları Arduino'ya listeler.

```
BL_LIST
```

**Yanıt (çok satırlı):**
```
BL_LIST_START,<count>
BL_LIST_ITEM,<num>,<mac>,<name>,<displayId>
BL_LIST_ITEM,...
BL_LIST_END
```

**NOT:** Handler ile ACK_OK'tan sonra asenkron gönderilir.

---

## BL_RELOAD *(3.6 YENİ)*

Bluetooth Gateway: `bt_devices.txt`'i yeniden yükler.

```
BL_RELOAD
```

**Yanıt:** `BL_RELOAD_ACK,<count>`

**NOT:** Cache temizlenir, dosya yeniden parse edilir.

---

## BL_STATUS *(3.6 YENİ)*

Bluetooth Gateway: Durum raporu.

```
BL_STATUS
```

**Yanıt:** `BL_STATUS_OK,TIMER=<sec>,DEVICES=<n>,QUEUE=<n>,STATE=<IDLE|BUSY>`

**Alanlar:**
- `TIMER`: aktif timer periyodu (0 = kapalı)
- `DEVICES`: kayıtlı cihaz sayısı
- `QUEUE`: kuyrukta bekleyen görev sayısı
- `STATE`: `BUSY` (işlem sürüyor) veya `IDLE`

---

## HIDE_MENU

Sağ üstteki ☰ menüyü gizler.

```
HIDE_MENU,mode     (mode=2 default)
```

**Yanıt:** `ACK_OK:HIDE_MENU:mode`

**Not:** Menüyü geri getirmek için ekranın boş bir yerine çift tıklayın veya `SHOW_MENU` komutunu gönderin.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `mode` | `int` | 2 |

---

## SHOW_MENU

Gizlenmiş ☰ menüyü tekrar gösterir.

```
SHOW_MENU
```

**Yanıt:** `ACK_OK:SHOW_MENU`

---

*Son güncelleme: 2026 — EasyOLED v3.6.1*