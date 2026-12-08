# Olay Mesajları

Uygulamanın Arduino / ESP32'ye gönderdiği tüm mesajlar. Her mesajın sonuna `\n` eklenir.

**Kullanım amacı:** Arduino geliştiricisi, EasyOLED design programıyla hazırladığı arayüzü çalıştırırken seri porttan hangi verileri alacağını bu sayfadan öğrenir.

**Sürüm:** 3.6.1

---

## İçindekiler

1. [Dokunma & Etkileşim Event'leri](#1-dokunma--etkileşim-eventleri)
2. [Obje Güncelleme Event'leri](#2-obje-güncelleme-eventleri)
3. [Durum & Bilgi Yanıtları](#3-durum--bilgi-yanıtları)
4. [Medya & Radyo Event'leri](#4-medya--radyo-eventleri)
5. [Sensör Verileri](#5-sensör-verileri)
6. [Hava Durumu](#6-hava-durumu)
7. [LINKS HTTP Yanıtları](#7-links-http-yanıtları)
8. [Parmak İzi Event'leri (v3.6)](#8-parmak-izi-eventleri-v36)
9. [Zaman & Bluetooth (v3.6)](#9-zaman--bluetooth-v36)
10. [Bluetooth Gateway (v3.6)](#10-bluetooth-gateway-v36)
11. [Matrix Event'leri (v3.6)](#11-matrix-eventleri-v36)
12. [Timer Event'leri](#12-timer-eventleri)
13. [Hata Mesajları](#13-hata-mesajları)
14. [Veri Format Referansları](#14-veri-format-referansları)
15. [BEEP Event'leri (v3.6.1)](#15-beep-eventleri-v361)
16. [PROVIDER Event'leri (v3.6.1)](#16-provider-eventleri-v361)

---

## 1. Dokunma & Etkileşim Event'leri

Kullanıcı ekranda bir nesneye dokunduğunda otomatik gönderilir.

| Format | Açıklama |
|--------|----------|
| `BTN_CLICK:page,id,label` | Buton tıklandı (BTN, CIRC buton, TRIANGLE buton, ENCODER buton) |
| `OBJ_INFO:PAGE=x,ID=y,TYPE=z` | Uzun basma (2 sn) ile nesne bilgisi |
| `POT_CHANGE:id:değer` | Potansiyometre döndürüldü (throttle: 500ms) |
| `ENCODER:id:+N` / `ENCODER:id:-N` | Encoder döndürüldü (N=adım sayısı) |
| `SLIDER_CHANGE:id:değer` | Slider kaydırıldı (throttle: 500ms) |
| `SWITCH_CHANGE:id:state` | Switch toggle edildi (0/1) |
| `RADIO_CHANGE:id:state` | Radyo butonu değişti (0/1) |
| `TRISTATE_CHANGE:id:state` | TriState değişti (0/1/2) |
| `LISTBOX_CHANGE:id:index:metin` | ListBox öğe seçildi |
| `LISTBOXR_SEL:id:index:label` | ListBoxR satırı seçildi (v3.6) |
| `COMBOBOX_CHANGE:id:index:metin` | ComboBox öğe seçildi |
| `GROUP_CLICK:id` | Gruba tıklandı |
| `RECTRND_CLICK:id:değer` | RectRnd dokunuldu → yeni random değer |
| `CLOCK_CLICK:HH:MM` | Analog saate tıklandı |
| `CIRCLE_LABEL:id:yeniLabel` | Circle label UPDATE sonrası |
| `TRIANGLE_LABEL:id:yeniLabel` | Triangle label UPDATE sonrası |
| `IMAGE_ROTATE:id:açı` | Image rotation UPDATE sonrası |
| `NEEDLE_CHANGE:id:açı` | NEEDLE UPDATE sonrası yeni açı |
| `LINE_ANGLE:id:açı` | LINE UPDATE sonrası yeni açı (v3.6) |
| `LIQUID_CHANGE:id:değer` | LIQUID seviye değişti (v3.6) |
| `MATRIX_SPEED:id:speed` | MATRIX kaydırma hızı değişti (v3.6) |
| `GAUGE_CHANGE:id:değer` | Gauge değeri değişti |
| `RULER_CHANGE:id:değer` | Ruler değeri değişti |
| `THERMOMETER_CHANGE:id:değer` | Termometre değeri değişti |
| `BATTERY_CHANGE:id:seviye` | Batarya seviyesi değişti |
| `PROGRESS_CHANGE:id:değer` | Progress değeri değişti |
| `SEGMENTBAR_CHANGE:id:değer` | SegmentedBar değeri değişti |
| `ICON_STATE:id:state` | Çok durumlu ikon yeni state |
| `BTN_LABEL:id:yeniLabel` | Buton UPDATE sonrası yeni etiket |
| `HIT:imageMapId:label` | ImageMap hit bölgesine dokunuldu (örn `HIT:1:H1`) |
| `R30G50B150W0` | RGBPicker renk seçimi (throttle; parmak kalkınca kesin) |
| `SLIDER_HATA:id:mevcutDeğer` | Slider aralık dışı UPDATE reddedildi |
| `PROGRESS_HATA:id:mevcutDeğer` | Progress aralık dışı UPDATE reddedildi |
| `MSG_CLICK:id:buton` | Message butonuna tıklandı |
| `MSG_TIMEOUT:id` | Message timeout ile kapandı |

> 💡 **Throttle:** `SLIDER`, `POT`, `RGBPICKER` drag sırasında **500 ms** throttle uygular; parmak kalkınca son değer kesin gönderilir.

> 💡 **Long Press:** 2000 ms basılı tutma → `OBJ_INFO`. Hareket eşiği 20 px.

---

## 2. Obje Güncelleme Event'leri

`UPDATE,id,değer` komutundan sonra ilgili nesne türüne göre otomatik onay yanıtı.

| Format | Kaynak |
|--------|--------|
| `POT_CHANGE:id:değer` | UPDATE → RoundSlider/POT |
| `SLIDER_CHANGE:id:değer` | UPDATE → Slider |
| `PROGRESS_CHANGE:id:değer` | UPDATE → ProgressBar |
| `GAUGE_CHANGE:id:değer` | UPDATE → Gauge |
| `RULER_CHANGE:id:değer` | UPDATE → Ruler |
| `THERMOMETER_CHANGE:id:değer` | UPDATE → Thermometer |
| `BATTERY_CHANGE:id:seviye` | UPDATE → Battery |
| `SEGMENTBAR_CHANGE:id:değer` | UPDATE → SegmentedBar |
| `SWITCH_CHANGE:id:state` | UPDATE → Switch |
| `RADIO_CHANGE:id:state` | UPDATE → Radio |
| `TRISTATE_CHANGE:id:state` | UPDATE → TriState |
| `ICON_STATE:id:state` | UPDATE → MultiStateIcon |
| `RECTRND_CLICK:id:değer` | UPDATE,id,0 → yeni random üretildi |
| `COMBOBOX_CHANGE:id:index` | UPDATE → ComboBox |
| `NEEDLE_CHANGE:id:açı` | UPDATE → Needle (3.6) |
| `LINE_ANGLE:id:açı` | UPDATE → Line (3.6) |
| `LIQUID_CHANGE:id:değer` | UPDATE → Liquid (3.6) |
| `MATRIX_SPEED:id:speed` | UPDATE → Matrix scrollSpeed (3.6) |
| `BTN_LABEL:id:label` | UPDATE → Button label |
| `CIRCLE_LABEL:id:label` | UPDATE → Circle label |
| `TRIANGLE_LABEL:id:label` | UPDATE → Triangle label |
| `IMAGE_ROTATE:id:açı` | UPDATE → Image rotation |

> ⚠️ **Aralık dışı:** Slider ve Progress için `_HATA` mesajı döner, değer güncellenmez.

---

## 3. Durum & Bilgi Yanıtları

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `PONG` | `PING` |
| `ID_INFO:PAGE=x,MAX=y` | `GET_ID_INFO` |
| `FONT_LIST:1,SystemSans;2,SystemSerif;3,SystemMono;...` | `FONTLIST` |
| `TIME:yyyy-MM-dd HH:mm:ss` | `GET_TIME` (v3.6) |
| `BT_STATUS:ON` / `BT_STATUS:OFF` | `BT_STATUS` (v3.6) |
| `VU_STATUS:RUNNING:PLAYER=MP3:RMS=5:PEAK=6` | `VU_STATUS` |
| `GPS_STATUS:on:idle` / `GPS_STATUS:off:idle` | `GPS_STATUS` |
| `ACK_OK:komut` | Genel başarı onayı |
| `ERR:komut:hata` | Genel hata |

---

## 4. Medya & Radyo Event'leri

### 4.1 UI Kaynaklı (buton tıklama)

| Format | Açıklama |
|--------|----------|
| `MEDIA_PLAY` / `MEDIA_PAUSE` | MediaPlayerObj → play/pause |
| `MEDIA_NEXT` / `MEDIA_PREV` | Sonraki/önceki şarkı |
| `MEDIA_VOL_UP` / `MEDIA_VOL_DOWN` | Ses aç/kıs |
| `RADIO_PLAY` / `RADIO_PAUSE` | Radyo modundaki MediaPlayerObj (mode=1) |
| `RADIO_NEXT` / `RADIO_PREV` | Radyo modundaki MediaPlayerObj |

> 💡 UI kaynaklı tetiklemeler **ACK beklemez**. Arduino'dan gelen `MP_*` komutları ise kendi `ACK_OK:MP_*` yanıtlarını gönderir.

### 4.2 Arduino Kaynaklı (`MP_*` komutları → yanıtlar)

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `ACK_OK:MP_MODE:id:mode` | `MP_MODE` (mode: 0=MP3 / 1=RADYO) |
| `ACK_OK:MP_PLAY:id` | `MP_PLAY` |
| `ACK_OK:MP_PAUSE:id` | `MP_PAUSE` |
| `ACK_OK:MP_STOP:id` | `MP_STOP` |
| `ACK_OK:MP_NEXT:id` | `MP_NEXT` |
| `ACK_OK:MP_PREV:id` | `MP_PREV` |
| `ACK_OK:MP_VOL_UP:id` | `MP_VOL_UP` |
| `ACK_OK:MP_VOL_DOWN:id` | `MP_VOL_DOWN` |
| `ACK_OK:MP_MUTE:id:isMuted` | `MP_MUTE` (isMuted: 0=sesli / 1=sessiz) |
| `MP_STATUS:id:mode:state:title:elapsed:duration:remaining:storage` | `MP_STATUS` (+ ek `ACK_OK`) |

### 4.3 Radyo (İnternet Radyosu) Event'leri

| Format | Açıklama |
|--------|----------|
| `RADIO_CHANGE:id:index:isim:url` | Radyo listesinde istasyon seçildi |
| `RADIO_STATE:PLAYING:isim` | Radyo çalmaya başladı |
| `RADIO_STATE:ENDED:isim` | Radyo yayını bitti |
| `ACK_OK:RADIO_PLAY:isim` | RADIO_PLAY onayı |
| `ACK_OK:RADIO_PAUSE` | RADIO_PAUSE onayı |
| `ACK_OK:RADIO_STOP` | RADIO_STOP onayı |
| `ACK_OK:RADIO_RESUME` | RADIO_PLAY (resume) onayı |
| `ACK_OK:MUTE:isMuted` | RADIO_MUTE onayı |
| `ACK_OK:RADIO_LOAD:id:count:QRSIZE=n` | RADIO_LOAD onayı |
| `RADIO_STATUS:status:muteStr:isim:url` | RADIO_STATUS yanıtı |

### 4.4 Diğer

| Format | Açıklama |
|--------|----------|
| `QR_DATA:metin` | QR kod okundu |

---

## 5. Sensör Verileri

### 5.1 Sensör Listesi / Bilgisi

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps` | `SENSOR_LIST` |
| `SENSOR_INFO:name,type=N,vendor=X,unit=Y,range=min..max` | `SENSOR_INFO` (her satır bir sensör) |
| `SENSOR_INFO:DONE` | Sensör listesi bitti |

### 5.2 Sensör Başlatma / Durdurma

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `ACK_OK:SENSOR_START:name:intervalMs` | `SENSOR_START` başarılı |
| `ACK_OK:SENSOR_STOP:name` | Belirli sensör durduruldu |
| `ACK_OK:SENSOR_STOP:ALL` | Tüm sensörler durduruldu |

### 5.3 Periyodik Sensör Verisi

`SENSOR_START,<name>,<interval>` sonrası her interval'da bir kez gönderilir:

| Sensör | Format | Birim |
|--------|--------|-------|
| `light` | `SENSOR_DATA:light,<lux>` | lux |
| `accel` | `SENSOR_DATA:accel,<x>,<y>,<z>` | m/s² |
| `gyro` | `SENSOR_DATA:gyro,<x>,<y>,<z>` | rad/s |
| `mag` | `SENSOR_DATA:mag,<x>,<y>,<z>` | µT |
| `prox` | `SENSOR_DATA:prox,<cm>` | cm |
| `step` | `SENSOR_DATA:step,<adım>` | adım |
| `pressure` | `SENSOR_DATA:pressure,<hPa>` | hPa |
| `battery` | `SENSOR_DATA:battery,<yüzde>` | % |
| `gps` | `SENSOR_DATA:gps,<lat>,<lon>,<alt>,<acc>` | °, °, m, m |

> 💡 **Kural:** Aynı anda SADECE BİR sensör aktif. Yeni `SENSOR_START` önceki sensörü otomatik kapatır.

### 5.4 GPS / Konum

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `GPS_STATUS:on:idle` | Konum açık, veri yok |
| `GPS_STATUS:on:streaming` | Konum açık, GPS aktif |
| `GPS_STATUS:off:idle` | Konum kapalı |
| `ACK_OK:GPS_ENABLE` | Konum ayarları açıldı |

---

## 6. Hava Durumu

| Format | Kaynak |
|--------|--------|
| `WEATHER_DATA:temp,feels,min,max,humidity,pressure,windSpeed,windDeg,main,desc,icon,sunrise,sunset` | `WEATHER` (periyodik) |
| `ACK_OK:WEATHER_START:city` | `WEATHER` başlatıldı |
| `ACK_OK:WEATHER_API_SET` | `SET_WEATHER_API` onayı |
| `ACK_OK:WEATHER_STOP` | `WEATHER_STOP` onayı |

**Örnek:**
```
WEATHER_DATA:24.62,24.13,24.62,24.73,38,1015,9.26,10,Clouds,broken clouds,04d,07:07,18:55
```

- `icon`: `01d` (gündüz açık), `01n` (gece açık), `04d` (bulutlu) → ICON nesnesiyle eşleştirilir.
- `sunrise` / `sunset`: `HH:mm` formatında.

---

## 7. LINKS HTTP Yanıtları

`LINKS,id,url[,KEYWORD][,LENGTH]` komutuna asenkron yanıt.

| Format | Açıklama |
|--------|----------|
| `LREQ,id,STARTED` | İstek başladı |
| `LRESP,id,statusCode,body` | Başarılı yanıt (body ile, max `LENGTH` kadar) |
| `LRESP,id,statusCode` | Başarılı yanıt (body boş veya filtrelendi) |
| `LRESP,id,statusCode,NOTFOUND` | KEYWORD cevapta bulunamadı |
| `LRESP,id,-1,NET_ERR` | DNS/bağlantı hatası |
| `LRESP,id,0,TIMEOUT` | 15 sn zaman aşımı |
| `LRESP,id,-4,SSL_ERR` | SSL hatası |
| `LRESP,id,4xx` veya `5xx` | HTTP hata kodu (body gönderilmez) |

> 💡 Body içindeki `\n` / `\r` boşluğa çevrilir (Arduino tek satırda okusun diye).

---

## 8. Parmak İzi Event'leri (v3.6)

`FP_VERIFY,id` komutu ve `BiometricPrompt` sonucu.

| Format | Açıklama |
|--------|----------|
| `FP_VERIFY_OK:id` | Doğrulama başarılı |
| `FP_VERIFY_FAIL:id:reason` | Doğrulama başarısız |
| `FP_STATUS:AVAILABLE:ENROLLED` | Sensör hazır, kayıtlı parmak izi var |
| `FP_STATUS:UNAVAILABLE:reason` | Sensör kullanılamıyor |

**`reason` değerleri:**

| Değer | Anlam |
|-------|-------|
| `USER_CANCEL` | Kullanıcı iptal etti |
| `LOCKOUT` | Geçici kilit (çok deneme) |
| `LOCKOUT_PERMANENT` | Kalıcı kilit (sistem ayarlarından açılmalı) |
| `TIMEOUT` | Zaman aşımı |
| `CANCELED` | İptal edildi |
| `NO_HARDWARE` | Biyometrik donanım yok |
| `NO_ENROLLED` | Kayıtlı parmak izi yok |
| `HW_UNAVAILABLE` | Donanım meşgul |
| `BUSY` | Başka bir istek aktif |
| `FORCE_CANCEL` | `FP_CANCEL` komutuyla iptal edildi |
| `ERROR_<n>` | Diğer BiometricPrompt hataları |

---

## 9. Zaman & Bluetooth (v3.6)

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `TIME:yyyy-MM-dd HH:mm:ss` | `GET_TIME` |
| `BT_STATUS:ON` | `BT_STATUS` — adaptör açık |
| `BT_STATUS:OFF` | `BT_STATUS` — adaptör kapalı |
| `ACK_OK:BT_SEND:mac` | `BT_SEND` başarılı |
| `ERR:BT_SEND:reason` | `BT_SEND` hata |

---

## 10. Bluetooth Gateway (v3.6)

`bt_devices.txt` ile kayıtlı cihazlarla konuşan Gateway.

### 10.1 Toplu Okuma (`BL_READ_ALL`)

| Format | Açıklama |
|--------|----------|
| `BL_DATA,num1,val1,num2,val2,...` | Başarılı okumalar (tek satırda birleşik) |
| `BL_DONE,ok,err` | Okuma bitti (ok=başarılı sayısı, err=hata sayısı) |
| `BL_ERR,num,reason` | Cihaz bazında hata |

**`reason` değerleri:** `CONNECT_FAIL`, `SEND_FAIL`, `TIMEOUT`, `PARSE_FAIL`, `NOT_FOUND`, `EXCEPTION`

### 10.2 Tek Cihaz Okuma (`BL_READ,n`)

| Format | Açıklama |
|--------|----------|
| `BL_DATA,n,val` | Tek cihaz okundu |
| `BL_DONE,1,0` | Okuma bitti |
| `BL_ERR,n,reason` | Hata |

### 10.3 Komut Gönderme (`BL_SEND,n,cmd`)

| Format | Açıklama |
|--------|----------|
| `BL_SENT,n,ack` | Komut gönderildi + ACK alındı |
| `BL_SENT,n` | Komut gönderildi, ACK boş |
| `BL_ERR,n,reason` | Hata |

### 10.4 Timer (`BL_TIMER`, `BL_TIMER_STOP`)

| Format | Açıklama |
|--------|----------|
| `BL_TIMER_ACK,sec` | Timer başlatıldı |
| `BL_TIMER_ACK,STOPPED` | Timer durduruldu |

### 10.5 Cihaz Listesi (`BL_LIST`)

Çok satırlı yanıt:
```
BL_LIST_START,<count>
BL_LIST_ITEM,<num>,<mac>,<name>,<displayId>
BL_LIST_ITEM,...
BL_LIST_END
```

### 10.6 Reload (`BL_RELOAD`)

| Format | Açıklama |
|--------|----------|
| `BL_RELOAD_ACK,count` | bt_devices.txt yeniden yüklendi |

### 10.7 Durum (`BL_STATUS`)

| Format | Açıklama |
|--------|----------|
| `BL_STATUS_OK,TIMER=<sec>,DEVICES=<n>,QUEUE=<n>,STATE=<IDLE\|BUSY>` | Gateway durum raporu |

**Alanlar:**
- `TIMER`: aktif timer periyodu (0 = kapalı)
- `DEVICES`: kayıtlı cihaz sayısı
- `QUEUE`: kuyrukta bekleyen görev
- `STATE`: `BUSY` = işlem sürüyor, `IDLE` = boşta

---

## 11. Matrix Event'leri (v3.6)

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `ACK_OK:MATRIX_SETUP:id` | `MATRIX_SETUP` onayı |
| `ACK_OK:MATRIX_ROW:id:rowIndex` | `MATRIX_ROW` onayı |
| `ACK_OK:MATRIX_CLEAR:id` | `MATRIX_CLEAR` onayı |
| `ACK_OK:MATRIX_TEXT:id` | `MATRIX_TEXT` onayı |
| `ACK_OK:MATRIX_STRING:id` | `MATRIX_STRING` onayı |
| `MATRIX_SPEED:id:speed` | `UPDATE → scrollSpeed` sonrası |
| `ERR:MATRIX_ROW:OBJ_NOT_FOUND` | Hedef matrix yok |
| `ERR:MATRIX_CLEAR:OBJ_NOT_FOUND` | Hedef matrix yok |
| `ERR:MATRIX_STRING:OBJ_NOT_FOUND` | Hedef matrix yok |

---

## 12. Timer Event'leri

| Format | Kaynak |
|--------|--------|
| `ACK_OK:TIMER_START:id` | `TIMER_START` onayı |
| `ACK_OK:TIMER_STOP:id` | `TIMER_STOP,id` onayı |
| `ACK_OK:TIMER_STOP:ALL` | `TIMER_STOP` (id'siz) onayı |
| `TIMER_DONE:id` | repeat>0 ve tamamlandığında |

**Örnek:**
```
TIMER_START,1,500,10,UPDATE,5,$+1
→ 500ms aralıkla 10 kez çalışır
→ bittiğinde: TIMER_DONE:1
```

---

## 13. Hata Mesajları

Tüm olası hata mesajları. `ERR:` öneki ile başlar.

### 13.1 Genel

| Format | Anlamı |
|--------|--------|
| `ERR:PARSE_EXCEPTION:msg` | Command parser hatası |
| `ERR:komut:hata` | Genel komut hatası |

### 13.2 Dosya / Resim

| Format | Anlamı |
|--------|--------|
| `ERR:IMAGE:id:FILE_NOT_FOUND:filename` | Resim dosyası yok |
| `ERR:IMAGE:id:DECODE_FAILED:filename` | Resim çözülemedi |
| `ERR:IMAGEMAP:id:filename` | ImageMap resim hatası |
| `ERR:GIF:id:FILE_NOT_FOUND:filename` | GIF dosyası yok |
| `ERR:CLOCK:id:FILE_NOT_FOUND:filename` | Clock arka plan resmi yok |
| `ERR:TEXT:id:filename` | Text arka plan resmi hatası |
| `ERR:BTN:FILE_NOT_FOUND:filename` | BTN resmi yok |
| `ERR:ACTION_BTN:FILE_NOT_FOUND:filename` | ActionButton resmi yok |
| `ERR:BG_IMAGE:FILE_NOT_FOUND:filename` | Sayfa arka planı yok |
| `ERR:BG_IMAGE:DECODE_FAILED` | Sayfa arka planı çözülemedi |
| `ERR:FONT_LOAD:FILE_NOT_FOUND` | Font dosyası yok |

### 13.3 MediaPlayer

| Format | Anlamı |
|--------|--------|
| `ERR:MP:OBJ_NOT_FOUND:id` | MediaPlayerObj bulunamadı |
| `ERR:MP:UNKNOWN_ACTION:action` | Bilinmeyen MP_* alt komutu |
| `ERR:MP_STATUS:OBJ_NOT_FOUND:id` | MP_STATUS — obje yok |
| `ERR:MP:NO_RADIO_APP` | MP_PLAY (radyo modu) — FM uygulaması tanımlı değil |
| `ERR:RADIO:EMPTY_URL` | Radyo URL boş |
| `ERR:RADIO:NO_STATION_SELECTED` | İstasyon seçilmemiş |
| `ERR:RADIO:msg` | Radyo genel hata |

### 13.4 Sensör

| Format | Anlamı |
|--------|--------|
| `ERR:SENSOR_NOT_FOUND:name` | Geçersiz sensör ismi |
| `ERR:SENSOR_NOT_AVAILABLE:name` | Sensör cihazda yok |
| `ERR:SENSOR_REGISTER_FAILED:name` | Sensör dinleyici kayıt hatası |
| `ERR:SENSOR:MANAGER_NULL` | Sensör yöneticisi başlatılamadı |
| `ERR:GPS_LOCATION_OFF` | Konum servisi kapalı |
| `ERR:GPS_PERMISSION_DENIED` | Konum izni verilmedi |
| `ERR:GPS_START_FAILED:msg` | GPS başlatma hatası |
| `ERR:GPS_ENABLE:msg` | GPS_ENABLE hatası |

### 13.5 Hava Durumu

| Format | Anlamı |
|--------|--------|
| `ERR:WEATHER:API_KEY_NOT_SET` | API anahtarı ayarlanmamış |
| `ERR:WEATHER:NETWORK_ERROR` | Ağ hatası |
| `ERR:WEATHER:PARSE_ERROR` | JSON parse hatası |
| `ERR:WEATHER:HTTP_<code>` | HTTP hata (401, 500 vb.) |

### 13.6 Sayfa / Sahne

| Format | Anlamı |
|--------|--------|
| `ERR:PAGE_NEXT_FAILED` | PAGE,+1 başarısız |
| `ERR:INVALID_PAGE_<n>` | Geçersiz sayfa index |
| `ERR:SAVE_SCENE:WRITE_ERROR` | Sahne yazma hatası |
| `ERR:SAVE_SCENE:INVALID_ID` | Geçersiz slot |
| `ERR:SAVE_SCENE:MISSING_PARAMS` | Parametre eksik |
| `ERR:RESTORE_SCENE:FILE_NOT_FOUND` | Sahne dosyası yok |
| `ERR:RESTORE_SCENE:INVALID_ID` | Geçersiz slot |
| `ERR:RESTORE_SCENE:MISSING_PARAMS` | Parametre eksik |

### 13.7 Diğer

| Format | Anlamı |
|--------|--------|
| `ERR:VU:NO_ACTIVE_PLAYER` | VU_START — çalan yok |
| `ERR:VU:msg` | VU genel hata |
| `ERR:WEATHER:...` | (yukarıda) |
| `ERR:BT_SEND:reason` | BT_SEND hatası |
| `ERR:BT_SEND:BT_OFF` | Bluetooth kapalı |
| `ERR:BL:NOT_INIT` | Gateway başlatılamadı |
| `ERR:BL:NO_DEVICES` | Kayıtlı cihaz yok |
| `ERR:TIMER_STOP:id:NOT_FOUND` | Durdurulacak timer yok |
| `ERR:PROVIDER_START:MISSING_PARAMS` | Zorunlu parametre eksik |
| `ERR:PROVIDER_START:INVALID_URI` | URI geçersiz |
| `ERR:PROVIDER_STOP:NOT_FOUND` | Belirtilen provider id yok |
| `ERR:PROVIDER:PERMISSION_DENIED` | URI erişim izni yok |


---

## 14. Veri Format Referansları

### 14.1 MP_STATUS Yanıt Formatı

`MP_STATUS,<id>` cevabı:

```
MP_STATUS:<id>:<mode>:<state>:<title>:<elapsed>:<duration>:<remaining>:<storage>
```

| Alan | Değerler |
|------|----------|
| `id` | MediaPlayerObj id |
| `mode` | `MP3` / `RADIO` |
| `state` | `PLAYING` / `PAUSED` / `STOPPED` |
| `title` | Şarkı adı (virgül/iki nokta → boşluk) |
| `elapsed` | Geçen süre (saniye) |
| `duration` | Toplam süre (saniye) |
| `remaining` | Kalan süre (saniye) |
| `storage` | `INTERNAL` / `SD` / `NETWORK` / `NONE` |

**Örnek:**
```
MP_STATUS:201:MP3:PLAYING:VIDA LOCA:35:236:201:SD
```

> 💡 MP_STATUS ek olarak genel `ACK_OK` de gönderilir.

### 14.2 WEATHER_DATA Formatı

```
WEATHER_DATA:temp,feels,min,max,humidity,pressure,windSpeed,windDeg,main,desc,icon,sunrise,sunset
```

| # | Alan | Örnek |
|---|------|-------|
| 1 | temp | 24.62 |
| 2 | feels_like | 24.13 |
| 3 | temp_min | 24.62 |
| 4 | temp_max | 24.73 |
| 5 | humidity | 38 |
| 6 | pressure | 1015 |
| 7 | wind_speed | 9.26 |
| 8 | wind_deg | 10 |
| 9 | main | Clouds |
| 10 | description | broken clouds |
| 11 | icon | 04d |
| 12 | sunrise | 07:07 |
| 13 | sunset | 18:55 |

### 14.3 SENSOR_DATA Formatları

Tabloda detaylı. Kısa özet:

| Sensor | Örnek |
|--------|-------|
| light | `SENSOR_DATA:light,450.5` |
| accel | `SENSOR_DATA:accel,0.12,-0.05,9.81` |
| gyro | `SENSOR_DATA:gyro,0.01,0.02,-0.01` |
| mag | `SENSOR_DATA:mag,45.2,-12.5,30.1` |
| prox | `SENSOR_DATA:prox,3.0` |
| step | `SENSOR_DATA:step,5432` |
| pressure | `SENSOR_DATA:pressure,1013.25` |
| battery | `SENSOR_DATA:battery,85` |
| gps | `SENSOR_DATA:gps,41.0082,28.9784,45.5,3.2` |

### 14.4 BL_DATA Formatı

`BL_READ_ALL` cevabı (tek satırda birleşik):
```
BL_DATA,12,23.5,13,45.2,15,ON,16,OFF
```
→ Cihaz 12 = 23.5, cihaz 13 = 45.2, cihaz 15 = ON, cihaz 16 = OFF

### 14.5 LRESP Formatı

`LRESP,<id>,<statusCode>,<body>`

- `statusCode` = 200-299 → başarı
- `statusCode` = 4xx/5xx → HTTP hata
- `statusCode` = -1 → NET_ERR
- `statusCode` = 0 → TIMEOUT
- `statusCode` = -4 → SSL_ERR

---

## 15. BEEP Event'leri (v3.6.1)

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `ACK_OK:BEEP` | `BEEP` onayı |
| `ACK_OK:BEEP_STOP` | `BEEP_STOP` onayı |

> ⚠️ BEEP komutu **asenkron** çalışır — bip süresi boyunca Arduino bloklanmaz. Yeni `BEEP` veya `BEEP_STOP` geldiğinde önceki bip kesilir.

---

## 16. PROVIDER Event'leri (v3.6.1)

`PROVIDER_START`, `PROVIDER_STOP`, `PROVIDER_STATUS` komutları ve runtime veri akışı.

### 16.1 Başlatma / Durdurma

| Format | Yanıt Verdiği Komut |
|--------|---------------------|
| `ACK_OK:PROVIDER_START:id:pollMs` | `PROVIDER_START` — gerçek poll aralığı döner |
| `ACK_OK:PROVIDER_STOP:id` | Tek provider durduruldu |
| `ACK_OK:PROVIDER_STOP:ALL` | Tüm provider'lar durduruldu |
| `PROVIDER_STATUS:id:RUNNING:uri=...:lastSeq=N:lastMs=...` | Çalışıyor |
| `PROVIDER_STATUS:id:TIMEOUT:...` | Timeout durumunda |
| `PROVIDER_STATUS:DONE` | Rapor bitti |

### 16.2 Periyodik Veri

| Format | Açıklama |
|--------|----------|
| `PROVIDER_DATA:id,frame[,name]` | Yeni veri okundu — `frame` = dataCol değeri, `name` = nameCol değeri (opsiyonel) |
| `PROVIDER_TIMEOUT:id` | Belirtilen `timeoutMs` boyunca yeni veri gelmedi |
| `PROVIDER_RECOVERED:id` | Timeout sonrası veri akışı geri geldi |

**Örnek akış (cameracolor1):**
```
→ PROVIDER_START,1,content://com.mikrobotik.cameracolor1.colorprovider/color,1500,sequence,frame,,1,15000,0
← ACK_OK:PROVIDER_START:1:500
← PROVIDER_DATA:1,#FF8800
← PROVIDER_DATA:1,#FF8800        (DEDUP modunda tekrar gönderilmez)
← PROVIDER_DATA:1,#FFCC00        (değişti → gönderildi)
… (15 sn veri yok)
← PROVIDER_TIMEOUT:1
… (veri geri geldi)
← PROVIDER_RECOVERED:1
← PROVIDER_DATA:1,#00CCFF
```

### 16.3 Hata Mesajları

| Format | Anlamı |
|--------|--------|
| `ERR:PROVIDER_START:MISSING_PARAMS` | Zorunlu parametre eksik |
| `ERR:PROVIDER_START:INVALID_URI` | URI geçersiz |
| `ERR:PROVIDER_START:MAX_REACHED` | Aynı anda çalışan provider limiti aşıldı |
| `ERR:PROVIDER_STOP:NOT_FOUND` | Belirtilen id aktif değil |
| `ERR:PROVIDER:PERMISSION_DENIED` | Provider URI erişim izni yok |
| `ERR:PROVIDER:QUERY_FAILED:id:msg` | ContentResolver.query hatası |


---

## Pratik Arduino Örneği

En sık kullanılan akış — bir Buton tıklaması:

```cpp
// EasyOLED design programından:
// BTN,5,LED_ON,100,100,200,80,#FFFF00,,24,#000000,1,1

void setup() {
  Serial.begin(9600);
}

void loop() {
  if (Serial.available()) {
    String msg = Serial.readStringUntil('\n');
    msg.trim();

    // Örnek: "BTN_CLICK:0,5,LED_ON"
    if (msg.startsWith("BTN_CLICK:")) {
      int firstComma = msg.indexOf(',');
      int secondComma = msg.indexOf(',', firstComma + 1);
      int page = msg.substring(firstComma + 1, secondComma).toInt();
      int id = msg.substring(secondComma + 1, msg.indexOf(',', secondComma + 1)).toInt();
      String label = msg.substring(msg.lastIndexOf(',') + 1);

      if (label == "LED_ON") {
        digitalWrite(LED_PIN, HIGH);
        // Geri bildirim için TEXT güncelle
        Serial.println("UPDATE,10,LED AÇIK");
      }
    }
  }
}
```

---

*Son güncelleme: 2026 — EasyOLED v3.6.1*