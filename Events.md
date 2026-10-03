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


---

*Son güncelleme: 2026-10-03 10:40*
