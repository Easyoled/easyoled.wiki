# Olay Mesajları

Uygulamanın Arduino'ya gönderdiği tüm mesajlar. Her mesajın 
sonuna `\n` eklenir.

---

## fromApp_to_Arduino

Uygulamadan Arduino'ya gönderilen mesajlar (her birinin sonuna \n eklenir).

| Format | Açıklama |
|--------|----------|
| `BTN_CLICK:page,id,label` | Butona tıklandı |
| `OBJ_INFO:PAGE=x,ID=y,TYPE=z` | Uzun basma (2sn) ile nesne bilgisi |
| `POT_CHANGE:id:değer` | Potansiyometre döndürüldü |
| `ENCODER:id:+N veya ENCODER:id:-N` | Encoder döndürüldü (N=adım sayısı) |
| `SLIDER_CHANGE:id:değer` | Slider kaydırıldı |
| `SWITCH_CHANGE:id:state` | Switch değiştirildi |
| `RADIO_CHANGE:id:state` | Radio butonu değişti |
| `RADIO_CHANGE:id:index:isim:url` | İnternet radyosu istasyonu seçildi |
| `TRISTATE_CHANGE:id:state` | TriState değişti |
| `LISTBOX_CHANGE:id:index:metin` | ListBox öğe seçildi |
| `COMBOBOX_CHANGE:id:index:metin` | ComboBox öğe seçildi |
| `GROUP_CLICK:id` | Gruba tıklandı |
| `RECTRND_CLICK:id:değer` | RectRnd dokunuldu (yeni random değer) |
| `CLOCK_CLICK:HH:MM` | Analog saate tıklandı |
| `CIRCLE_LABEL:id:yeniLabel` | Circle label güncellendi |
| `TRIANGLE_LABEL:id:yeniLabel` | Triangle label güncellendi |
| `IMAGE_ROTATE:id:açı` | Image rotation güncellendi |
| `GAUGE_CHANGE:id:değer` | Gauge değeri değişti |
| `RULER_CHANGE:id:değer` | Ruler değeri değişti |
| `THERMOMETER_CHANGE:id:değer` | Termometre değeri değişti |
| `BATTERY_CHANGE:id:seviye` | Batarya seviyesi değişti |
| `PROGRESS_CHANGE:id:değer` | Progress değeri değişti |
| `SEGMENTBAR_CHANGE:id:değer` | SegmentedBar değeri değişti |
| `HIT:imageMapId:label` | ImageMap hit bölgesine dokunuldu (örn HIT:1:H1) |
| `R30G50B150W0` | RGBPicker renk seçimi (throttle'lı, parmak kalkınca kesin) |
| `SLIDER_HATA:id:mevcutDeğer` | Slider aralık dışı UPDATE reddedildi |
| `PROGRESS_HATA:id:mevcutDeğer` | Progress aralık dışı UPDATE reddedildi |
| `MSG_CLICK:id:buton` | Message butonuna tıklandı |
| `MSG_TIMEOUT:id` | Message timeout ile kapandı |
| `MEDIA_PLAY / MEDIA_PAUSE` | Medya oynat/duraklat |
| `MEDIA_NEXT / MEDIA_PREV` | Sonraki/Önceki şarkı |
| `MEDIA_VOL_UP / MEDIA_VOL_DOWN` | Ses aç/kıs |
| `QR_DATA:metin` | QR kod okundu |
| `WEATHER_DATA:...` | Hava durumu verisi |
| `RADIO_STATE:PLAYING:isim` | Radyo oynatılıyor |
| `RADIO_STATE:ENDED:isim` | Radyo bitti |
| `FONT_LIST:...` | Font listesi |
| `ID_INFO:PAGE=x,MAX=y` | Sayfa ID bilgisi |
| `PONG` | PING cevabı |
| `ACK_OK:komut` | İşlem başarılı |
| `ERR:komut:hata` | İşlem hatası |
| `LREQ,id,STARTED` | LINKS isteği başladı |
| `LRESP,id,statusCode,body` | LINKS başarılı yanıt (body ile, max LENGTH kadar) |
| `LRESP,id,statusCode` | LINKS başarılı yanıt (body yok veya boş) |
| `LRESP,id,statusCode,NOTFOUND` | LINKS: KEYWORD cevapta bulunamadı |
| `LRESP,id,-1,NET_ERR` | LINKS: DNS/bağlantı hatası |
| `LRESP,id,0,TIMEOUT` | LINKS: 15sn zaman aşımı |
| `LRESP,id,-4,SSL_ERR` | LINKS: SSL hatası |
| `LRESP,id,4xx veya 5xx` | LINKS: HTTP hata kodu (body gönderilmez) |
| `NEEDLE_CHANGE:id:açı` | İbre (NEEDLE) UPDATE sonrası yeni açıyı bildirir |
| `ICON_STATE:id:state` | Çok durumlu ikon (ICON) UPDATE sonrası yeni state'i bildirir |
| `BTN_LABEL:id:yeniLabel` | Buton (BTN) UPDATE sonrası yeni etiketi bildirir |
| `TIMER_DONE:id` | Timer repeat sayısı tamamlandığında (sadece repeat>0 ise) |
| `RADIO_PLAY / RADIO_PAUSE` | Radyo modundaki MediaPlayerObj (mode=1) oynat/duraklat |
| `RADIO_NEXT / RADIO_PREV` | Radyo modundaki MediaPlayerObj (mode=1) sonraki/önceki |
| `MP_STATUS:id:mode:state:title:elapsed:duration:remaining:storage` | MP_STATUS komutunun bilgi yanıtı (bkz. Controls — MP_STATUS). Ek olarak genel `ACK_OK` de gönderilir. |
| `ACK_OK:MP_MODE:id:mode` | MP_MODE onayı (mode=0 MP3 / mode=1 RADYO) |
| `ACK_OK:MP_PLAY:id` | MP_PLAY onayı |
| `ACK_OK:MP_PAUSE:id` | MP_PAUSE onayı |
| `ACK_OK:MP_STOP:id` | MP_STOP onayı |
| `ACK_OK:MP_NEXT:id` | MP_NEXT onayı |
| `ACK_OK:MP_PREV:id` | MP_PREV onayı |
| `ACK_OK:MP_VOL_UP:id` | MP_VOL_UP onayı |
| `ACK_OK:MP_VOL_DOWN:id` | MP_VOL_DOWN onayı |
| `ACK_OK:MP_MUTE:id:isMuted` | MP_MUTE onayı (isMuted=0 sesli / 1 sessiz) |
| `ERR:MP:OBJ_NOT_FOUND:id` | MP_* komutunda MediaPlayerObj bulunamadı |
| `ERR:MP:UNKNOWN_ACTION:action` | Bilinmeyen MP_* alt komutu |
| `ERR:MP:NO_RADIO_APP` | MP_PLAY (radyo modu) — FM uygulaması tanımlı değil |
| `ERR:MP_STATUS:OBJ_NOT_FOUND:id` | MP_STATUS — MediaPlayerObj bulunamadı |
| `SENSOR_LIST:sensör1,sensör2,...` | Mevcut sensör listesi (SENSOR_LIST komutuna yanıt). Örn: `SENSOR_LIST:light,accel,gyro,mag,prox,step,pressure,battery,gps` |
| `SENSOR_DATA:name,values` | Sensör verisi (periyodik, SENSOR_START ile başlatılır). `values` sensöre göre değişir — ayrıntı için aşağıdaki Sensör Veri Formatları bölümüne bakın. |
| `SENSOR_INFO:name,type=N,vendor=X,unit=Y,range=min..max` | Sensör detay satırı (SENSOR_INFO komutuna yanıt). Her satır bir sensör. |
| `SENSOR_INFO:DONE` | Sensör bilgisi listesi bitti işareti |
| `ACK_OK:SENSOR_START:name:intervalMs` | Sensör başlatma onayı |
| `ACK_OK:SENSOR_STOP:name` | Sensör durdurma onayı (belirli sensör) |
| `ACK_OK:SENSOR_STOP:ALL` | Sensör durdurma onayı (tümü) |
| `ERR:SENSOR_NOT_FOUND:name` | Geçersiz sensör ismi |
| `ERR:SENSOR_NOT_AVAILABLE:name` | Sensör cihazda mevcut değil |
| `ERR:SENSOR_REGISTER_FAILED:name` | Sensör dinleyici kayıt hatası |
| `ERR:SENSOR:MANAGER_NULL` | Sensör yöneticisi başlatılamadı (nadir) |
| `GPS_STATUS:on/off:streaming/idle` | GPS durum yanıtı (bkz. Controls — GPS_STATUS). Örn: `GPS_STATUS:on:idle` |
| `ACK_OK:GPS_ENABLE` | Konum ayarları ekranı açıldı onayı |
| `ERR:GPS_LOCATION_OFF` | Konum servisi kapalı — SENSOR_START,gps başarısız |
| `ERR:GPS_PERMISSION_DENIED` | Konum izni verilmedi — SENSOR_START,gps başarısız |
| `ERR:GPS_START_FAILED:hata` | GPS başlatma sırasında beklenmeyen hata |
| `ERR:GPS_ENABLE:hata` | GPS_ENABLE sırasında hata (nadir) |

---

## Sensör Veri Formatları (SENSOR_DATA)

`SENSOR_START,<name>,<interval>` komutundan sonra her interval'da bir kez gönderilir.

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
| `gps` | `SENSOR_DATA:gps,<lat>,<lon>,<alt>,<acc>` | °, °, metre, metre |

> 💡 **Not:** Değer aralıkları ve hassasiyet sensöre göre değişir. Örn. `light` 0-3000 lux arası, `pressure` 300-1100 hPa arası. Ayrıntılı aralık bilgisi için **Controls — SENSOR_START** tablosuna bakın.

---

## MP_STATUS Yanıt Formatı

`MP_STATUS,<id>` komutunun cevabı:

```
MP_STATUS:<id>:<mode>:<state>:<title>:<elapsed>:<duration>:<remaining>:<storage>
```

| Alan | Değerler | Açıklama |
|------|----------|----------|
| `id` | int | MediaPlayerObj id |
| `mode` | `MP3` / `RADIO` | Aktif mod |
| `state` | `PLAYING` / `PAUSED` / `STOPPED` | Çalma durumu |
| `title` | str | Şarkı adı (virgül ve iki nokta → boşluk) |
| `elapsed` | int (saniye) | Geçen süre |
| `duration` | int (saniye) | Toplam süre |
| `remaining` | int (saniye) | Kalan süre |
| `storage` | `INTERNAL` / `SD` / `NETWORK` / `NONE` | Kaynak konumu |

**Örnek:**
```
MP_STATUS:201:MP3:PLAYING:VIDA LOCA:35:236:201:SD
```

> 💡 MP_STATUS bir **bilgi yanıtı** olduğu için ek olarak genel `ACK_OK` de gönderilir.

---

*Son güncelleme: 2026-10-17*