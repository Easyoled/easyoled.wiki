# Nesne Referansı

EasyOLED'de kullanılabilecek tüm görsel nesneler. Her nesne, 
`CREATE` komutu ile eklenir ve kendine özel parametre setine sahiptir.

---

## İçindekiler

- [TEXT](#text)
- [RECT](#rect)
- [RECTRND](#rectrnd)
- [CIRC](#circ)
- [LINE](#line)
- [TRIANGLE](#triangle)
- [PIXEL](#pixel)
- [SWITCH](#switch)
- [SLIDER](#slider)
- [POT](#pot)
- [ENCODER](#encoder)
- [PROGRESS](#progress)
- [SEGMENTBAR](#segmentbar)
- [RGBPICKER](#rgbpicker)
- [RADIO](#radio)
- [TRISTATE](#tristate)
- [LISTBOX](#listbox)
- [COMBOBOX](#combobox)
- [IMAGE](#image)
- [IMAGEMAP](#imagemap)
- [GIF_LOAD](#gif-load)
- [SCROLL_TEXT](#scroll-text)
- [WAVE](#wave)
- [QRCODE](#qrcode)
- [MEDIAPLAYER](#mediaplayer)
- [RADIO_LOAD](#radio-load)
- [DCLOCK](#dclock)
- [CLOCK](#clock)
- [THERM](#therm)
- [BATT](#batt)
- [GAUGE](#gauge)
- [NEEDLE](#needle)
- [RULER](#ruler)
- [ICON](#icon)
- [BTN](#btn)
- [ACTION_BTN](#action-btn)
- [GROUP](#group)

---

## TEXT

Ekrana metin yazdırır.

id: Benzersiz nesne kimliği
 text: Gösterilecek metin (Türkçe/Unicode destekli, 
 ile satır atlanır)
 x,y: Sol üst köşe koordinatları (kutu varsa kutunun sol üstü)
 size: Yazı boyutu (piksel)
 color: Metin rengi (#RRGGBB veya #AARRGGBB)
 align: Hizalama (LEFT/CENTER/RIGHT)
 font: Font tipi (1=SystemSans, 2=SystemSerif, 3=SystemMono, 7=default; özel fontlar için FONTLIST kullanın)
 isBold: 1=Kalın, 0=Normal
 bgColor: Arka plan rengi (TRANSPARENT veya #RRGGBB)
 bgAlpha: Saydamlık (0.0=şeffaf, 1.0=opak)
 inputType: 0=metin, 1=sayı, 2=float (dokununca klavye açılır)
 decimalPlaces: Ondalık basamak (0-6; inputType=2 için)
 width: Kutu genişliği (0=metne göre otomatik)
 height: Kutu yüksekliği (0=metne göre otomatik)
 borderColor: Kenarlık rengi (TRANSPARENT veya #RRGGBB)
 borderWidth: Kenarlık kalınlığı (piksel)
 cornerRadius: Yuvarlak köşe yarıçapı (0=keskin)
 padding: Metin-kenar boşluğu (piksel)
 bgImageFile: Arka plan resmi dosya adı (images/ klasörü)
 bgImageAlpha: Arka plan resmi saydamlığı (0.0-1.0)
 direction: 0=LR, 1=RL (aynalı), 2=TB (90°), 3=BT (270°)
 angle: Serbest açı (-360..360)

SETSTATE ile değiştirilebilir: text, color, bgColor, borderColor, textSize, isBold, cornerRadius, angle, direction, align, fontType

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `text` | `str` | Merhaba |
| 3 | `x` | `float` | 100 |
| 4 | `y` | `float` | 100 |
| 5 | `size` | `float` | 30 |
| 6 | `color` | `color` | #FFFFFF |
| 7 | `align` | `choice` (LEFT / CENTER / RIGHT) | LEFT |
| 8 | `font` | `int` | 1 |
| 9 | `isBold` | `choice` (0 / 1) | 1 |
| 10 | `bgColor` | `color` | TRANSPARENT |
| 11 | `bgAlpha` | `float` | 1.0 |
| 12 | `inputType` | `choice` (0 / 1 / 2) | 0 |
| 13 | `decimalPlaces` | `int` | 0 |
| 14 | `width` | `float` | 0 |
| 15 | `height` | `float` | 0 |
| 16 | `borderColor` | `color` | TRANSPARENT |
| 17 | `borderWidth` | `float` | 2 |
| 18 | `cornerRadius` | `float` | 0 |
| 19 | `padding` | `float` | 8 |
| 20 | `bgImageFile` | `str` |  |
| 21 | `bgImageAlpha` | `float` | 1.0 |
| 22 | `direction` | `choice` (0 / 1 / 2 / 3) | 0 |
| 23 | `angle` | `float` | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,text
UPDATE,id,$+N
UPDATE,id,$-N
SETSTATE,id,color,#RRGGBB
SETSTATE,id,bgColor,#RRGGBB
SETSTATE,id,borderColor,#RRGGBB
SETSTATE,id,textSize,32
SETSTATE,id,isBold,1
SETSTATE,id,cornerRadius,10
SETSTATE,id,angle,45
SETSTATE,id,direction,1
SETSTATE,id,align,CENTER
SETSTATE,id,fontType,2
```

---

## RECT

Dikdörtgen çizer.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe koordinatları
 w,h: Genişlik ve yükseklik (piksel)
 isFilled: 1=Dolu, 0=Boş (sadece çerçeve)
 color: Renk (#RRGGBB veya #AARRGGBB)
 strokeWidth: Çerçeve kalınlığı (sadece isFilled=0 için)
 cornerRadius: Yuvarlak köşe yarıçapı (0=keskin)

SETSTATE ile değiştirilebilir: color, isFilled, strokeWidth, cornerRadius
MOVE ile taşınabilir (x,y kalıcı değişir)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `w` | `float` | 100 |
| 5 | `h` | `float` | 50 |
| 6 | `isFilled` | `choice` (0 / 1) | 1 |
| 7 | `color` | `color` | #FF0000 |
| 8 | `strokeWidth` | `float` | 2 |
| 9 | `cornerRadius` | `float` | 0 |

### Güncelleme Örnekleri

```
MOVE,id,x,y
SETSTATE,id,color,#RRGGBB
SETSTATE,id,isFilled,1
SETSTATE,id,strokeWidth,4
SETSTATE,id,cornerRadius,10
```

---

## RECTRND

Rastgele sayı üreten kutu. Dokununca yeni rastgele değer üretir ve seri porta RECTRND_CLICK:id:değer gönderir.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 minVal: Minimum değer
 maxVal: Maksimum değer
 isFilled: 1=Dolu, 0=Boş
 color: Çerçeve/dolgu rengi
 textColor: Yazı rengi
 textSize: Yazı boyutu
 fontType: Font tipi (1-7) 

TETİKLEME (Arduino): UPDATE,id,0 → yeni rastgele değer üretilir ve RECTRND_CLICK:id:yeni_deger geri döner. Dokunma ile aynı davranış. 

decimalPlaces: Ondalık basamak sayısı (0-6, default 2). 0=tam sayı (ör. 42), 1=tek ondalık (ör. 42.5), 2=çift ondalık (ör. 42.57).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 80 |
| 5 | `height` | `float` | 60 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `isFilled` | `choice` (0 / 1) | 1 |
| 9 | `color` | `color` | #FFFFFF |
| 10 | `textColor` | `color` | #FFFFFF |
| 11 | `textSize` | `float` | 32 |
| 12 | `fontType` | `int` | 7 |
| 13 | `decimalPlaces` | `int` | 2 |

### Güncelleme Örnekleri

```
UPDATE,id,0   (arduino trigger → yeni random üretir + RECTRND_CLICK geri döner)
SETSTATE,id,color,#FF0000
SETSTATE,id,textColor,#00FF00
SETSTATE,id,decimalPlaces,2
```

---

## CIRC

Daire veya elips çizer. Buton olabilir.

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 rx: X yarıçapı
 ry: Y yarıçapı (verilmezse rx ile aynı, daire olur)
 rotation: Döndürme açısı (derece)
 filled: 1=Dolu, 0=Boş (çerçeve)
 color: Renk
 strokeWidth: Çerçeve kalınlığı (boşken geçerli)
 isButton: 1=Buton olarak davranır (BTN_CLICK gönderir), 0=Normal
 label: Buton etiketi (isButton=1 ise gösterilir)
 textColor: Yazı rengi
 textSize: Yazı boyutu (0=rx/2 otomatik)
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `rx` | `float` | 50 |
| 5 | `ry` | `float` | 50 |
| 6 | `rotation` | `float` | 0 |
| 7 | `filled` | `choice` (0 / 1) | 1 |
| 8 | `color` | `color` | #00FF00 |
| 9 | `strokeWidth` | `float` | 2 |
| 10 | `isButton` | `choice` (0 / 1) | 0 |
| 11 | `label` | `str` |  |
| 12 | `textColor` | `color` | #FFFFFF |
| 13 | `textSize` | `float` | 0 |
| 14 | `fontType` | `int` | 1 |
| 15 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,label
SETSTATE,id,label,yeniEtiket
SETSTATE,id,color,#RRGGBB
SETSTATE,id,textColor,#RRGGBB
SETSTATE,id,rotation,45
SETSTATE,id,cx,250
SETSTATE,id,cy,250
SETSTATE,id,rx,80
SETSTATE,id,ry,60
```

---

## LINE

Çizgi çizer.

id: Benzersiz nesne kimliği
 startX,startY: Başlangıç noktası
 angle: Açı (derece; 0=sağa, 90=aşağı)
 length: Uzunluk (piksel)
 lineType: 0=Düz, 1=Kesikli, 2=Noktalı, 3=Tireli
 thickness: Kalınlık (piksel)
 color: Renk
 lineCount: 1=Tek çizgi, 2=Çift paralel çizgi

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `startX` | `float` | 100 |
| 3 | `startY` | `float` | 100 |
| 4 | `angle` | `float` | 0 |
| 5 | `length` | `float` | 100 |
| 6 | `lineType` | `choice` (0 / 1 / 2 / 3) | 0 |
| 7 | `thickness` | `float` | 2 |
| 8 | `color` | `color` | #FFFFFF |
| 9 | `lineCount` | `choice` (1 / 2) | 1 |

### Güncelleme Örnekleri

```
SETSTATE,id,color,#RRGGBB
SETSTATE,id,thickness,4
SETSTATE,id,angle,45
```

---

## TRIANGLE

Üçgen çizer. İkizkenar veya eşkenar. Buton olabilir.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width: Taban genişliği
 height: Yükseklik (shapeType=1'de görmezden gelinir)
 shapeType: 0=İkizkenar, 1=Eşkenar (height = width × √3/2)
 rotation: Döndürme açısı (derece)
 isFilled: 1=Dolu, 0=Boş
 color: Renk
 strokeWidth: Çerçeve kalınlığı (boşken geçerli)
 isButton: 1=Buton
 label: Buton etiketi
 textColor: Yazı rengi (rotation'dan bağımsız, düz okunur)
 textSize: Yazı boyutu (0=yüksekliğin %25'i)
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 100 |
| 5 | `height` | `float` | 100 |
| 6 | `shapeType` | `choice` (0 / 1) | 0 |
| 7 | `rotation` | `float` | 0 |
| 8 | `isFilled` | `choice` (0 / 1) | 1 |
| 9 | `color` | `color` | #FFFFFF |
| 10 | `strokeWidth` | `float` | 2 |
| 11 | `isButton` | `choice` (0 / 1) | 0 |
| 12 | `label` | `str` |  |
| 13 | `textColor` | `color` | #FFFFFF |
| 14 | `textSize` | `float` | 0 |
| 15 | `fontType` | `int` | 1 |
| 16 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,label
SETSTATE,id,label,Yeni
SETSTATE,id,rotation,180
SETSTATE,id,color,#FF0000
SETSTATE,id,isFilled,0
SETSTATE,id,shapeType,1
```

---

## PIXEL

İşaretçi nokta (küçük kare). Genellikle tasarım programlarında konum işaretleyici olarak kullanılır.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe (tam ortası: x+size/2, y+size/2)
 color: Renk
 size: Kare boyutu (piksel, örn 3 veya 10)

NOT: ImageObj'de pivot referansı olarak da kullanılabilir (IMAGE komutunda FROM,pixelId parametresi)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `color` | `color` | #FFFFFF |
| 5 | `size` | `float` | 3 |

### Güncelleme Örnekleri

```
MOVE,id,x,y
SETSTATE,id,color,#FF0000
SETSTATE,id,size,5
```

---

## SWITCH

Aç/Kapa (toggle) anahtarı.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 state: 0=Kapalı, 1=Açık
 leftColor: Kapalı renk (sol taraf)
 rightColor: Açık renk (sağ taraf)
 btnColor: Buton (yuvarlak) rengi
 isVertical: 1=Dikey, 0=Yatay

NOT: Dokununca SWITCH_CHANGE:id:state mesajı gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 80 |
| 5 | `height` | `float` | 40 |
| 6 | `state` | `choice` (0 / 1) | 0 |
| 7 | `leftColor` | `color` | #FF0000 |
| 8 | `rightColor` | `color` | #00FF00 |
| 9 | `btnColor` | `color` | #FFFFFF |
| 10 | `isVertical` | `choice` (0 / 1) | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,state
SETSTATE,id,state,1
SETSTATE,id,leftColor,#FF0000
SETSTATE,id,rightColor,#00FF00
SETSTATE,id,btnColor,#FFFFFF
SETSTATE,id,isVertical,1
```

---

## SLIDER

Kaydırıcı (değer seçici).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 minVal: Minimum değer
 maxVal: Maksimum değer
 currentValue: Başlangıç değeri
 trackColor: Ray rengi (dolu kısım)
 thumbColor: Sürgü (topuz) rengi
 bgColor: Arka plan (boş kısım)
 isVertical: 1=Dikey, 0=Yatay

NOT: Dokununca SLIDER_CHANGE:id:değer gönderilir (throttle=300ms, bırakınca kesin).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 200 |
| 5 | `height` | `float` | 40 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `currentValue` | `float` | 50 |
| 9 | `trackColor` | `color` | #0000FF |
| 10 | `thumbColor` | `color` | #FFFFFF |
| 11 | `bgColor` | `color` | #808080 |
| 12 | `isVertical` | `choice` (0 / 1) | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+10
UPDATE,id,$-10
SETSTATE,id,currentValue,75
SETSTATE,id,trackColor,#00FF00
SETSTATE,id,thumbColor,#FFFF00
SETSTATE,id,bgColor,#333333
SETSTATE,id,minVal,0
SETSTATE,id,maxVal,255
```

---

## POT

Potansiyometre (döner knob, round slider).

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 radius: Yarıçap
 minVal: Minimum değer
 maxVal: Maksimum değer
 currentValue: Başlangıç değeri
 startAngle: Başlangıç açısı (derece; 135=klasik)
 sweepAngle: Toplam yay açısı (derece; 270=klasik)
 isClockwise: 1=Saat yönü, 0=Ters yön
 trackColor: Aktif yay rengi
 thumbColor: Topuz rengi
 arcThickness: Yay kalınlığı (0=radius*0.15 otomatik)
 textColor: Ortadaki değer yazısı rengi
 textSize: Yazı boyutu (0=yazı gizli)

NOT: Dokunup döndürünce POT_CHANGE:id:değer gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `radius` | `float` | 50 |
| 5 | `minVal` | `float` | 0 |
| 6 | `maxVal` | `float` | 100 |
| 7 | `currentValue` | `float` | 0 |
| 8 | `startAngle` | `float` | 135 |
| 9 | `sweepAngle` | `float` | 270 |
| 10 | `isClockwise` | `choice` (0 / 1) | 1 |
| 11 | `trackColor` | `color` | #00FF00 |
| 12 | `thumbColor` | `color` | #FFFFFF |
| 13 | `arcThickness` | `float` | 0 |
| 14 | `textColor` | `color` | #FFFFFF |
| 15 | `textSize` | `float` | 24 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+5
UPDATE,id,$-5
SETSTATE,id,currentValue,75
SETSTATE,id,trackColor,#FF0000
SETSTATE,id,thumbColor,#00FF00
SETSTATE,id,arcThickness,8
SETSTATE,id,startAngle,180
SETSTATE,id,sweepAngle,180
SETSTATE,id,isClockwise,0
```

---

## ENCODER

Döner knob (encoder) + buton. Fiziksel encoder gibi çalışır.

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 radius: Yarıçap
 knobColor: Gövde rengi
 indicatorColor: Gösterge çizgisi rengi
 isButton: 1=Merkez buton aktif, 0=Normal
 label: Buton etiketi (isButton=1 ise knob altında gösterilir)
 textColor: Yazı rengi
 textSize: Yazı boyutu
 stepsPerTurn: Bir turdaki adım sayısı (1-360 arası, default 12). Hassasiyet kontrolü: 12=her adım 30°, 24=her adım 15°, 36=her adım 10°. Değer büyüdükçe daha hassas döner.

OTOMATİK: Çevirirken her adımda tık sesi çalar. Adım açısı = 360°/stepsPerTurn (default 12 → 30°).
NOT: Dokunup döndürünce ENCODER:id:+N veya ENCODER:id:-N gönderilir (N=birden fazla adım). Bırakılınca sayaç 0'a döner.
NOT: isButton=1 ve merkeze basılınca BTN_CLICK:sayfa,id,label gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `radius` | `float` | 40 |
| 5 | `knobColor` | `color` | #333333 |
| 6 | `indicatorColor` | `color` | #FFFFFF |
| 7 | `isButton` | `choice` (0 / 1) | 0 |
| 8 | `label` | `str` |  |
| 9 | `textColor` | `color` | #FFFFFF |
| 10 | `textSize` | `float` | 0 |
| 11 | `stepsPerTurn` | `int` | 12 |

### Güncelleme Örnekleri

```
SETSTATE,id,knobColor,#333333
SETSTATE,id,indicatorColor,#00FF00
SETSTATE,id,visualRotation,90
SETSTATE,id,label,Yeni
SETSTATE,id,textColor,#FF0000
SETSTATE,id,textSize,18
SETSTATE,id,stepsPerTurn,24
```

---

## PROGRESS

İlerleme çubuğu (progress bar).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 minVal: Minimum değer
 maxVal: Maksimum değer
 currentValue: Başlangıç değeri
 color: Dolu kısım rengi
 bgColor: Arka plan rengi
 isVertical: 1=Dikey, 0=Yatay
 textSize: Yazı boyutu (-1=otomatik height*0.4)
 textColor: Yazı rengi
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

NOT: Aralık dışı UPDATE olursa PROGRESS_HATA mesajı döner.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 200 |
| 5 | `height` | `float` | 30 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `currentValue` | `float` | 50 |
| 9 | `color` | `color` | #00FF00 |
| 10 | `bgColor` | `color` | #333333 |
| 11 | `isVertical` | `choice` (0 / 1) | 0 |
| 12 | `textSize` | `float` | -1 |
| 13 | `textColor` | `color` | #FFFFFF |
| 14 | `fontType` | `int` | 1 |
| 15 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+5
UPDATE,id,$-5
SETSTATE,id,currentValue,80
SETSTATE,id,color,#00FF00
SETSTATE,id,textColor,#FFFFFF
SETSTATE,id,textSize,24
SETSTATE,id,isBold,0
```

---

## SEGMENTBAR

Segmentli bar (VU metre / blok gösterge). Fiziksel VU metre gibi çalışır.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Toplam boyut
 segmentCount: Segment (LED/blok) sayısı (1-50)
 isVertical: 1=Dikey (alttan yukarı), 0=Yatay (soldan sağa)
 minVal: Minimum değer (örn 0)
 maxVal: Maksimum değer (örn 100 veya 255)
 currentValue: Başlangıç değeri
 segmentColor: Normal segment rengi (örn yeşil)
 warningColor: Uyarı bölgesi rengi (örn sarı)
 criticalColor: Kritik bölge rengi (örn kırmızı)
 warningVal: Uyarı eşiği (-1=kapalı). Bu değerin üstündeki segmentler warningColor olur
 criticalVal: Kritik eşiği (-1=kapalı). Bu değerin üstündeki segmentler criticalColor olur
 gap: Segmentler arası boşluk (piksel)
 bgColor: Boş segmentlerin rengi
 borderColor: Dış çerçeve rengi

NOT: Renk kararı segmentin DEĞERİNE göre verilir (konum değil). Böylece segment sayısı değişse bile eşikler otomatik doğru segmente düşer.
NOT: UPDATE,id,değer ile güncellenir. Hızlı VU metre için U komutu kullanılabilir.
NOT: Internal Visualizer (VU_SOURCE) veya ESP32 (U komutu) ile çalışabilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 40 |
| 5 | `height` | `float` | 300 |
| 6 | `segmentCount` | `int` | 10 |
| 7 | `isVertical` | `choice` (0 / 1) | 1 |
| 8 | `minVal` | `float` | 0 |
| 9 | `maxVal` | `float` | 100 |
| 10 | `currentValue` | `float` | 0 |
| 11 | `segmentColor` | `color` | #00FF00 |
| 12 | `warningColor` | `color` | #FFAA00 |
| 13 | `criticalColor` | `color` | #FF0000 |
| 14 | `warningVal` | `float` | 70 |
| 15 | `criticalVal` | `float` | 90 |
| 16 | `gap` | `float` | 3 |
| 17 | `bgColor` | `color` | #333333 |
| 18 | `borderColor` | `color` | #FFFFFF |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+10
UPDATE,id,$-10
U,id,değer   (fast-update)
SETSTATE,id,currentValue,75
SETSTATE,id,segmentCount,20
SETSTATE,id,segmentColor,#00FF00
SETSTATE,id,warningVal,180
SETSTATE,id,criticalVal,230
```

---

## RGBPICKER

RGBW renk seçici (renk halkası + merkez + W slider).

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 outerRadius: Dış halka yarıçapı
 ringThickness: Halka kalınlığı (piksel)
 hue: Başlangıç renk tonu (0-360)
 saturation: Başlangıç doygunluk (0-100)
 currentR,currentG,currentB: Başlangıç RGB (0-255)
 currentW: Başlangıç beyaz kanal (0-255)
 showW: 1=W slider görünür, 0=gizli
 sliderHeight: W slider yüksekliği (piksel)

KULLANIM:
- Halkayı sürükle → hue değişir (W otomatik 0'a iner)
- Merkeze doğru sürükle → saturation düşer (pastel renkler)
- W slider yükselt → RGB=0 olur, sadece beyaz (temiz beyaz için)
- W slider 0'a indir → son RGB cache'den geri gelir

ÇIKTI: R30G50B150W0 formatında seri porta (throttle=300ms; parmak kalkınca kesin son)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `outerRadius` | `float` | 100 |
| 5 | `ringThickness` | `float` | 25 |
| 6 | `hue` | `float` | 0 |
| 7 | `saturation` | `float` | 100 |
| 8 | `currentR` | `int` | 255 |
| 9 | `currentG` | `int` | 0 |
| 10 | `currentB` | `int` | 0 |
| 11 | `currentW` | `int` | 0 |
| 12 | `showW` | `choice` (0 / 1) | 1 |
| 13 | `sliderHeight` | `float` | 20 |

### Güncelleme Örnekleri

```
NOT: Arduino'dan veri gelmez, sadece gönderilir.
SETSTATE,id,currentR,128
SETSTATE,id,currentG,255
SETSTATE,id,currentB,64
SETSTATE,id,currentW,0
SETSTATE,id,showW,1
```

---

## RADIO

Radyo butonu (yuvarlak veya kare).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 style: 0=Yuvarlak, 1=Kare (✓ işaretli)
 state: 0=Off, 1=On
 borderColor: Çerçeve rengi
 fillColor: Dolgu rengi (state=1 iken)
 bgColor: Arka plan rengi

NOT: Dokununca RADIO_CHANGE:id:state gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 40 |
| 5 | `height` | `float` | 40 |
| 6 | `style` | `choice` (0 / 1) | 0 |
| 7 | `state` | `choice` (0 / 1) | 0 |
| 8 | `borderColor` | `color` | #FFFFFF |
| 9 | `fillColor` | `color` | #FF0000 |
| 10 | `bgColor` | `color` | TRANSPARENT |

### Güncelleme Örnekleri

```
UPDATE,id,state
SETSTATE,id,state,1
SETSTATE,id,borderColor,#FFFFFF
SETSTATE,id,fillColor,#00FF00
```

---

## TRISTATE

Üç konumlu anahtar (sol/orta/sağ).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 state: 0,1,2 (başlangıç konumu)
 color0,color1,color2: Her konum için renk
 label0,label1,label2: Her konum için etiket
 bgColor: Arka plan rengi
 alpha: Saydamlık (0.0-1.0)

NOT: Dokununca TRISTATE_CHANGE:id:state gönderilir (sol=0, orta=1, sağ=2).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 150 |
| 5 | `height` | `float` | 40 |
| 6 | `state` | `choice` (0 / 1 / 2) | 0 |
| 7 | `color0` | `color` | #FF0000 |
| 8 | `color1` | `color` | #FFFF00 |
| 9 | `color2` | `color` | #00FF00 |
| 10 | `label0` | `str` | Düşük |
| 11 | `label1` | `str` | Orta |
| 12 | `label2` | `str` | Yüksek |
| 13 | `bgColor` | `color` | TRANSPARENT |
| 14 | `alpha` | `float` | 1.0 |

### Güncelleme Örnekleri

```
UPDATE,id,state
SETSTATE,id,state,2
SETSTATE,id,color0,#FF0000
SETSTATE,id,color1,#FFFF00
SETSTATE,id,color2,#00FF00
```

---

## LISTBOX

Liste kutusu (kaydırılabilir).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 items: Öğeler (| veya virgülle ayrılır)
 selectedIndex: Seçili öğe indeksi (0'dan başlar)
 bgColor: Arka plan
 textColor: Yazı rengi
 selectColor: Seçili öğe vurgu rengi
 textSize: Yazı boyutu

NOT: Dokununca LISTBOX_CHANGE:id:index:metin gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 150 |
| 5 | `height` | `float` | 100 |
| 6 | `items` | `list` | Elma|Armut|Muz |
| 7 | `selectedIndex` | `int` | 0 |
| 8 | `bgColor` | `color` | #000000 |
| 9 | `textColor` | `color` | #FFFFFF |
| 10 | `selectColor` | `color` | #FF00FF |
| 11 | `textSize` | `float` | 16 |

### Güncelleme Örnekleri

```
LISTBOX_SET_ITEMS,id,item1|item2|item3
LISTBOX_SET_INDEX,id,index
SETSTATE,id,selectedIndex,2
SETSTATE,id,bgColor,#000000
SETSTATE,id,textColor,#FFFFFF
SETSTATE,id,selectColor,#FF00FF
```

---

## COMBOBOX

Açılır liste kutusu.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 items: Öğeler (| veya virgülle ayrılır)
 selectedIndex: Seçili indeks
 textColor: Yazı rengi
 bgColor: Arka plan
 textSize: Yazı boyutu

NOT: Dokununca geçici bir ListBox açılır. Seçim yapılınca COMBOBOX_CHANGE:id:index:metin gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 150 |
| 5 | `height` | `float` | 40 |
| 6 | `items` | `list` | Seçenek1|Seçenek2|Seçenek3 |
| 7 | `selectedIndex` | `int` | 0 |
| 8 | `textColor` | `color` | #FFFFFF |
| 9 | `bgColor` | `color` | #333333 |
| 10 | `textSize` | `float` | 16 |

### Güncelleme Örnekleri

```
UPDATE,id,selectedIndex
SETSTATE,id,selectedIndex,1
SETSTATE,id,textColor,#FFFFFF
SETSTATE,id,bgColor,#333333
```

---

## IMAGE

Resim penceresi (dosya yükleme).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Pencere boyutu
 fileName: Resim dosya adı (images/ klasöründen)
 scale: Ölçek (1-100, 100=orijinal boyut)
 alpha: Saydamlık (0.0-1.0)
 bgColor: Arka plan (resim şeffafsa)
 borderColor: Çerçeve rengi
 cornerRadius: Yuvarlak köşe
 rotation: Döndürme açısı (derece)
 pivot: Döndürme merkezi
  Format 1: pivotPx,pivotPy (örn 100,50 = resim içinde 100,50 noktası)
  Format 2: FROM,pixelId (örn FROM,5 = id=5 olan PIXEL nesnesinin konumu)
  Default: -1,-1 (resim merkezi)
 scaleType: 0=FIT (oranı koru, sığdır), 1=FILL (oranı koru, kapla), 2=STRETCH (boz, doldur)

NOT: Dosya bulunamazsa ERR:IMAGE:id:FILE_NOT_FOUND gönderilir. 

bgColorAlpha: Arka plan renginin ayrı saydamlık çarpanı (0.0-1.0, default 1.0). bgColor'ın kendi alpha değeriyle ÇARPILIR. Örnek: bgColor=#80FF0000 (%50 kırmızı) ve bgColorAlpha=0.5 → ekranda %25 kırmızı görünür.

shape: 0=Kare/dikdörtgen (varsayılan; x,y=sol üst köşe, width/height=pencere boyutu). 1=Dairesel pencere (x,y=MERKEZ, width=ÇAP, yarıçap=width/2). Yuvarlak modda height görmezden gelinir, dokunma algılama dairededir.

Örnek (yuvarlak): IMAGE,10,200,200,150,150,kadran.png,100,1.0,TRANSPARENT,GRAY,0,0,-1,-1,-1,0,1.0,1 → çap=150px daire, merkez=(200,200).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 200 |
| 5 | `height` | `float` | 150 |
| 6 | `fileName` | `str` | resim.png |
| 7 | `scale` | `int` | 100 |
| 8 | `alpha` | `float` | 1.0 |
| 9 | `bgColor` | `color` | TRANSPARENT |
| 10 | `borderColor` | `color` | #808080 |
| 11 | `cornerRadius` | `float` | 0 |
| 12 | `rotation` | `float` | 0 |
| 13 | `pivot` | `str` | -1,-1 |
| 14 | `scaleType` | `choice` (0 / 1 / 2) | 0 |
| 15 | `bgColorAlpha` | `float` | 1.0 |
| 16 | `shape` | `choice` (0 / 1) | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,rotation
UPDATE,id,$+10
SETSTATE,id,rotation,45
SETSTATE,id,scaleType,1
SETSTATE,id,scale,80
SETSTATE,id,alpha,0.5
SETSTATE,id,borderColor,#FF0000
SETSTATE,id,cornerRadius,20
SETSTATE,id,bgColorAlpha,0.5
```

> ⚠️ **Not:** `shape` parametresi `val` olduğu için **SETSTATE ile değiştirilemez**. Sadece CREATE aşamasında (IMAGE komutu ile) belirlenir. Runtime'da yuvarlak ↔ kare geçişi yapılamaz.

---

## IMAGEMAP

Resim + dokunma haritası (hit map). Resim üzerinde tanımlı bölgelere dokununca seri porta HIT:id:label gönderilir.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Pencere boyutu
 fileName: Resim dosya adı (images/ klasöründen)
 alpha: Saydamlık (0.0-1.0)
 borderColor: Çerçeve rengi (TRANSPARENT=çerçeve yok)
 borderWidth: Çerçeve kalınlığı
 hitCount: Toplam dokunma bölgesi sayısı (0-10)
 hit1_label: 1. bölge etiketi (seri porta gider, örn H1)
 hit1_x,hit1_y: 1. bölgenin SOL ÜST köşesi
 hit1_w,hit1_h: 1. bölgenin genişlik/yüksekliği
 ... (aynı pattern hit2, hit3, ..., hit10 için tekrarlanır)

NOT: Her hit label, sol üst köşe (x,y) ve boyut (w,h) alır.
NOT: TASARIM: Design programında piksel boyutu = hit boyutu yapın, pikseli butonun üzerine getirin → pikselin sol üst köşesi = hit sol üst köşesi.
NOT: Dokununca HIT:id:label mesajı gönderilir. Boş alana dokunulursa mesaj gitmez.
NOT: Resim FIT modda pencereye sığdırılır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 300 |
| 5 | `height` | `float` | 200 |
| 6 | `fileName` | `str` | araba.png |
| 7 | `alpha` | `float` | 1.0 |
| 8 | `borderColor` | `color` | TRANSPARENT |
| 9 | `borderWidth` | `float` | 0 |
| 10 | `hitCount` | `int` | 0 |
| 11 | `hitN_label` | `str` | H1 |
| 12 | `hitN_x` | `float` | 100 |
| 13 | `hitN_y` | `float` | 100 |
| 14 | `hitN_w` | `float` | 40 |
| 15 | `hitN_h` | `float` | 40 |

### Güncelleme Örnekleri

```
SETSTATE,id,alpha,0.5
SETSTATE,id,borderColor,#FF0000
SETSTATE,id,borderWidth,2
```

---

## GIF_LOAD

Animasyonlu GIF yükler.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Pencere boyutu
 fileName: GIF dosya adı (images/ klasöründen)
 autoPlay: 1=Otomatik oyna, 0=Manuel
 bgColor: Arka plan rengi
 cornerRadius: Yuvarlak köşe
 borderColor: Çerçeve rengi
 borderWidth: Çerçeve kalınlığı
 rotation: Döndürme açısı (derece)

NOT: Dokununca oynat/duraklat geçişi yapar.
NOT: Dosya bulunamazsa ERR:GIF:id:FILE_NOT_FOUND gönderilir.

speed: Oynatma hızı (0.25x - 4.0x arası, default 1.0).
  0.25 = çok yavaş
  0.5  = yavaş çekim
  1.0  = normal
  2.0  = hızlı
  4.0  = çok hızlı
GIF motoru seviyesinde uygulanır (GifDrawable.setSpeed) + timer interval = 50ms/speed, min 15ms CPU koruması.

Örnek: GIF_LOAD,5,100,100,200,200,anim.gif,1,TRANSPARENT,0,TRANSPARENT,2,0,2.0 → 2x hızda oynar.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 100 |
| 5 | `height` | `float` | 100 |
| 6 | `fileName` | `str` | animasyon.gif |
| 7 | `autoPlay` | `choice` (0 / 1) | 1 |
| 8 | `bgColor` | `color` | TRANSPARENT |
| 9 | `cornerRadius` | `float` | 0 |
| 10 | `borderColor` | `color` | TRANSPARENT |
| 11 | `borderWidth` | `float` | 2 |
| 12 | `rotation` | `float` | 0 |
| 13 | `speed` | `float` | 1.0 |

### Güncelleme Örnekleri

```
UPDATE,id,play
UPDATE,id,stop
UPDATE,id,pause
UPDATE,id,resume
SETSTATE,id,rotation,45
SETSTATE,id,cornerRadius,20
```

> ⚠️ **Not:** `speed` parametresi `val` olduğu için **SETSTATE ile değiştirilemez**. Sadece CREATE aşamasında (GIF_LOAD komutu ile) belirlenir. Runtime'da hız değiştirilemez.

---

## SCROLL_TEXT

Kayan metin (yatay/dikey salınım veya döngü).

id: Benzersiz nesne kimliği
 text: Kayacak metin
 x,y: Sol üst köşe
 width,height: Kutu boyutu
 direction: 0=Yatay salınım, 1=Dikey salınım, 2=Döngü (soldan çıkar sağdan girer)
 scrollAmount: Salınım miktarı (piksel)
 textSize: Yazı boyutu
 color: Yazı rengi
 bgColor: Arka plan
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `text` | `str` | Kayan metin... |
| 3 | `x` | `float` | 50 |
| 4 | `y` | `float` | 50 |
| 5 | `width` | `float` | 200 |
| 6 | `height` | `float` | 40 |
| 7 | `direction` | `choice` (0 / 1 / 2) | 0 |
| 8 | `scrollAmount` | `float` | 50 |
| 9 | `textSize` | `float` | 24 |
| 10 | `color` | `color` | #FFFFFF |
| 11 | `bgColor` | `color` | TRANSPARENT |
| 12 | `fontType` | `int` | 1 |
| 13 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,text
SETSTATE,id,text,Yeni metin
SETSTATE,id,color,#FF0000
SETSTATE,id,scrollAmount,80
SETSTATE,id,direction,2
```

---

## WAVE

Gerçek zamanlı veri grafiği (waveform/oscilloscope).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 minVal: Minimum Y değeri
 maxVal: Maksimum Y değeri
 color: Çizgi rengi
 bgColor: Arka plan
 dataCount: Gösterilecek örnek sayısı
 title: Grafik başlığı (üstte)
 yLabel: Y ekseni etiketi (solda dikey)
 xLabel: X ekseni etiketi (altta)
 textColor: Metin rengi
 textSize: Metin boyutu
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

NOT: WAVE_DATA,id,değer komutu ile yeni veri eklenir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 300 |
| 5 | `height` | `float` | 150 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `color` | `color` | #00FF00 |
| 9 | `bgColor` | `color` | #000000 |
| 10 | `dataCount` | `int` | 10 |
| 11 | `title` | `str` |  |
| 12 | `yLabel` | `str` |  |
| 13 | `xLabel` | `str` |  |
| 14 | `textColor` | `color` | #FFFFFF |
| 15 | `textSize` | `float` | 14 |
| 16 | `fontType` | `int` | 1 |
| 17 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
WAVE_DATA,id,değer
SETSTATE,id,color,#00FF00
SETSTATE,id,title,Yeni Başlık
```

---

## QRCODE

QR Kod okuyucu butonu (ML Kit + CameraX).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 label: Buton etiketi (kutu altında gösterilir)
 textColor: Yazı ve QR simge rengi
 bgColor: Arka plan rengi

NOT: Dokununca kamera açılır. QR okununca QR_DATA:metin gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 80 |
| 5 | `height` | `float` | 80 |
| 6 | `label` | `str` | QR Oku |
| 7 | `textColor` | `color` | #FFFFFF |
| 8 | `bgColor` | `color` | TRANSPARENT |

### Güncelleme Örnekleri

```
SETSTATE,id,label,Yeni Etiket
SETSTATE,id,textColor,#00FF00
SETSTATE,id,bgColor,#000000
```

---

## MEDIAPLAYER

Medya oynatıcı (MP3 veya FM Radyo kontrolü).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut (kare olmalı)
 color: Buton/ikon rengi
 bgColor: Arka plan
 playState: 0=Play simgesi göster, 1=Pause simgesi göster
 mode: 0=MP3 (yerel müzik), 1=RADYO (FM uygulaması açar)

OTOMATİK: Nesnenin altında MP3/RADYO etiketi gösterilir. Etiket boyutu v3.5'ten itibaren `width / 10` formülüyle ölçeklenir (min 14px, max 72px). Örn. width=400 → 40px, width=120 → 14px, width=800 → 72px.
NOT: Dokununca MEDIA_PLAY/MEDIA_PAUSE/MEDIA_NEXT/MEDIA_PREV/MEDIA_VOL_UP/MEDIA_VOL_DOWN gönderilir.
NOT: MP3 modunda müzik çalarken internal VU metre bağlanabilir (VU_SOURCE komutu ile).
NOT: Arduino'dan uzaktan kontrol için MP_* komut ailesini kullanın (bkz. Controls sayfası).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 120 |
| 5 | `height` | `float` | 120 |
| 6 | `color` | `color` | #FF0000 |
| 7 | `bgColor` | `color` | #333333 |
| 8 | `playState` | `choice` (0 / 1) | 0 |
| 9 | `mode` | `choice` (0 / 1) | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,playState
SETSTATE,id,playState,1
SETSTATE,id,color,#FF0000
```

---

## RADIO_LOAD

İnternet radyosu istasyon listesi (+ opsiyonel QR).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 m3uFileName: M3U dosya adı (kök klasörden)
 selectedIndex: Başlangıçta seçili istasyon (-1=yok)
 autoPlay: 1=Seçilince otomatik çal, 0=Manuel
 bgColor: Arka plan
 textColor: Yazı rengi
 selectColor: Seçili satır vurgu rengi
 textSize: Yazı boyutu
 qrSize: QR kod boyutu (0=QR yok, >0=sağ altta göster)

NOT: Seçim yapılınca RADIO_CHANGE:id:index:isim:url gönderilir + ExoPlayer çalar + QR güncellenir.
NOT: İnternet radyosu çalarken internal VU metre bağlanabilir (VU_SOURCE komutu ile).

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 200 |
| 5 | `height` | `float` | 200 |
| 6 | `m3uFileName` | `str` | radyo.m3u |
| 7 | `selectedIndex` | `int` | -1 |
| 8 | `autoPlay` | `choice` (0 / 1) | 0 |
| 9 | `bgColor` | `color` | #000000 |
| 10 | `textColor` | `color` | #FFFFFF |
| 11 | `selectColor` | `color` | #FF00FF |
| 12 | `textSize` | `float` | 16 |
| 13 | `qrSize` | `float` | 0 |

### Güncelleme Örnekleri

```
SETSTATE,id,selectedIndex,2
SETSTATE,id,qrSize,80
SETSTATE,id,bgColor,#222222
```

---

## DCLOCK

Dijital saat/tarih göstergesi.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 format: 0=Sadece saat, 1=Sadece tarih, 2=Saat+Tarih (alt alta), 3=Saat+Tarih (yan yana)
 textSize: Yazı boyutu
 color: Yazı rengi
 bgColor: Arka plan
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal
 dateFormat: 0=GG/AA/YYYY, 1=AA/GG/YYYY, 2=YYYY-AA-GG
 timeFormat: 0=24 saat, 1=12 saat (AM/PM)

 

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 200 |
| 5 | `height` | `float` | 60 |
| 6 | `format` | `choice` (0 / 1 / 2 / 3) | 2 |
| 7 | `textSize` | `float` | 32 |
| 8 | `color` | `color` | #FFFFFF |
| 9 | `bgColor` | `color` | TRANSPARENT |
| 10 | `fontType` | `int` | 1 |
| 11 | `isBold` | `choice` (0 / 1) | 1 |
| 12 | `dateFormat` | `choice` (0 / 1 / 2) | 0 |
| 13 | `timeFormat` | `choice` (0 / 1) | 0 |

### Güncelleme Örnekleri

```
SETSTATE,id,format,3
SETSTATE,id,textSize,40
SETSTATE,id,color,#FF0000
SETSTATE,id,timeFormat,1
```

---

## CLOCK

Analog saat (ibreli). Kendi timer'ı vardır, her saniye güncellenir.

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 diameter: Çap (piksel)
 hour: REZERVE (sistem saatinden otomatik alınır, değiştirilemez)
 minute: REZERVE (sistem saatinden otomatik alınır, değiştirilemez)
 color: İbre ve çerçeve rengi
 bgImageFile: Arka plan resmi (daireye clip'lenir, images/ klasöründen)
 bgImageAlpha: Arka plan resmi saydamlığı (0.0-1.0)

OTOMATİK: Merkezde 5x5 piksel saniyede bir yanıp söner (saatin çalıştığını gösterir).
NOT: Resim bulunamazsa ERR:CLOCK:id:FILE_NOT_FOUND gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `diameter` | `float` | 150 |
| 5 | `hour` | `int` | 0 |
| 6 | `minute` | `int` | 0 |
| 7 | `color` | `color` | #FFFFFF |
| 8 | `bgImageFile` | `str` |  |
| 9 | `bgImageAlpha` | `float` | 1.0 |

### Güncelleme Örnekleri

```
SETSTATE,id,color,#FFFFFF
SETSTATE,id,diameter,200
SETSTATE,id,bgImageAlpha,0.5
```

---

## THERM

Termometre göstergesi.

id: Benzersiz nesne kimliği
 cx: X merkez koordinatı
 topY: Üst Y koordinatı
 width: Boru genişliği
 height: Boru yüksekliği (bulb hariç)
 minVal: Minimum değer
 maxVal: Maksimum değer
 currentValue: Başlangıç değeri
 color: Dolgu rengi (kritik üstünde otomatik kırmızı)
 criticalVal: Kritik eşik (0=kapalı)
 textColor: Yazı rengi (bulb içinde)
 textSize: Yazı boyutu (-1=otomatik)
 isBold: 1=Kalın, 0=Normal

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 100 |
| 3 | `topY` | `float` | 50 |
| 4 | `width` | `float` | 40 |
| 5 | `height` | `float` | 150 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `currentValue` | `float` | 50 |
| 9 | `color` | `color` | #FF0000 |
| 10 | `criticalVal` | `float` | 0 |
| 11 | `textColor` | `color` | #FFFFFF |
| 12 | `textSize` | `float` | -1 |
| 13 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+1
UPDATE,id,$-1
SETSTATE,id,currentValue,80
SETSTATE,id,criticalVal,60
SETSTATE,id,color,#00FF00
```

---

## BATT

Pil göstergesi (segmentli).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut (dikey=yükseklik>büyük, yatay=genişlik>büyük)
 totalSegments: Toplam segment sayısı
 level: Dolu segment sayısı (0..totalSegments)
 color: Dolgu rengi

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 100 |
| 5 | `height` | `float` | 40 |
| 6 | `segments` | `int` | 5 |
| 7 | `currentLevel` | `int` | 3 |
| 8 | `color` | `color` | #00FF00 |

### Güncelleme Örnekleri

```
UPDATE,id,currentLevel
SETSTATE,id,currentLevel,4
SETSTATE,id,totalSegments,8
SETSTATE,id,color,#FFAA00
```

---

## GAUGE

Gösterge (ibreli gauge).

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 radius: Yarıçap
 minVal: Minimum değer
 maxVal: Maksimum değer
 warningVal: Uyarı eşiği
 currentValue: Başlangıç değeri
 color: Normal renk
 warningColor: Uyarı rengi
 textColor: Yazı rengi
 textSize: Yazı boyutu
 startAngle: Başlangıç açısı (derece; 135=klasik)
 sweepAngle: Toplam yay açısı (derece; 270=klasik)
 isClockwise: 1=Saat yönü, 0=Ters yön
 arcThickness: Yay kalınlığı (0=radius*0.18 otomatik)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `radius` | `float` | 80 |
| 5 | `minVal` | `float` | 0 |
| 6 | `maxVal` | `float` | 100 |
| 7 | `warningVal` | `float` | 80 |
| 8 | `currentValue` | `float` | 50 |
| 9 | `color` | `color` | #00FF00 |
| 10 | `warningColor` | `color` | #FF0000 |
| 11 | `textColor` | `color` | #FFFFFF |
| 12 | `textSize` | `float` | 32 |
| 13 | `startAngle` | `float` | 135 |
| 14 | `sweepAngle` | `float` | 270 |
| 15 | `isClockwise` | `choice` (0 / 1) | 1 |
| 16 | `arcThickness` | `float` | 0 |
| 17 | `stepSize` | `float` | 10 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
UPDATE,id,$+1
UPDATE,id,$-1
SETSTATE,id,currentValue,75
SETSTATE,id,startAngle,180
SETSTATE,id,sweepAngle,180
SETSTATE,id,arcThickness,10
```

---

## NEEDLE

Kadran üstünde dönen ibre.

id: Benzersiz nesne kimliği
 cx,cy: Merkez koordinatları
 length: İbre uzunluğu (piksel)
 thickness: İbre çizgi kalınlığı
 needleColor: İbre rengi
 centerColor: Merkez daire rengi
 centerFilled: 1=Dolu, 0=Boş
 centerRadius: Merkez daire yarıçapı
 angle: Döndürme açısı (0=sağa, 90=aşağı, 180=sola, 270=yukarı)

NOT: Text/Image rotation ile aynı açı konvansiyonu.
NOT: UPDATE,id,açı ile runtime'da döndürülür.
NOT: IMAGE ile kadran resmi koyup üstüne NEEDLE koyarak gauge oluşturulabilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `cx` | `float` | 200 |
| 3 | `cy` | `float` | 200 |
| 4 | `length` | `float` | 100 |
| 5 | `thickness` | `float` | 6 |
| 6 | `needleColor` | `color` | #FF0000 |
| 7 | `centerColor` | `color` | #FFFFFF |
| 8 | `centerFilled` | `choice` (0 / 1) | 1 |
| 9 | `centerRadius` | `float` | 12 |
| 10 | `angle` | `float` | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,angle
UPDATE,id,$+10
SETSTATE,id,needleColor,#00FF00
SETSTATE,id,centerColor,#000000
SETSTATE,id,centerFilled,0
SETSTATE,id,length,150
```

---

## RULER

Cetvel (bölmeli gösterge).

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 minVal: Minimum değer
 maxVal: Maksimum değer
 criticalVal: Kritik eşik
 currentValue: Başlangıç değeri
 isHighCritical: 1=Yüksek kritik (üstü), 0=Düşük kritik (altı)
 isVertical: 1=Dikey, 0=Yatay
 color: Normal renk
 criticalColor: Kritik renk
 textColor: Yazı rengi
 textSize: Yazı boyutu
 bgColor: Arka plan
 stepSize: Ana bölme adımı (0=otomatik range/10)

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 50 |
| 3 | `y` | `float` | 50 |
| 4 | `width` | `float` | 30 |
| 5 | `height` | `float` | 150 |
| 6 | `minVal` | `float` | 0 |
| 7 | `maxVal` | `float` | 100 |
| 8 | `criticalVal` | `float` | 20 |
| 9 | `currentValue` | `float` | 0 |
| 10 | `isHighCritical` | `choice` (0 / 1) | 1 |
| 11 | `isVertical` | `choice` (0 / 1) | 1 |
| 12 | `color` | `color` | #00FF00 |
| 13 | `criticalColor` | `color` | #FF0000 |
| 14 | `textColor` | `color` | #FFFFFF |
| 15 | `textSize` | `float` | 18 |
| 16 | `bgColor` | `color` | TRANSPARENT |
| 17 | `stepSize` | `float` | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,currentValue
SETSTATE,id,stepSize,5
SETSTATE,id,criticalVal,50
SETSTATE,id,color,#00FF00
```

---

## ICON

Çok durumlu ikon (resim listesi). UPDATE ile aktif resim değiştirilebilir.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 size: Kare boyutu
 imageNames: Resim dosya adları (virgülle ayrılır, icons/ klasöründen)
 currentState: Başlangıç aktif resim indeksi (0'dan başlar)

NOT: UPDATE,id,indeks ile resim değiştirilir. SETSTATE,id,currentState,N ile kalıcı değişir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `size` | `float` | 50 |
| 5 | `imageNames` | `list` | icon1.png,icon2.png |
| 6 | `currentState` | `int` | 0 |

### Güncelleme Örnekleri

```
UPDATE,id,currentState
SETSTATE,id,currentState,1
SETSTATE,id,size,60
```

---

## BTN

Normal buton (metin veya resimli).

id: Benzersiz nesne kimliği
 label: Buton etiketi
 x,y: Sol üst köşe
 w,h: Genişlik ve yükseklik
 color: Dolgu ve çerçeve rengi (TRANSPARENT=şeffaf, sadece kırmızı çerçeve)
 imageFile: Resim dosyası (images/ klasöründen, opsiyonel)
 textSize: Yazı boyutu (0=yükseklik*0.4)
 textColor: Yazı rengi
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal

NOT: Dokununca BTN_CLICK:sayfa,id,label gönderilir.
NOT: Basılıyken basma efekti gösterilir.
NOT: Resim bulunamazsa ERR:BTN:FILE_NOT_FOUND gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `label` | `str` | Buton |
| 3 | `x` | `float` | 100 |
| 4 | `y` | `float` | 100 |
| 5 | `w` | `float` | 100 |
| 6 | `h` | `float` | 40 |
| 7 | `color` | `color` | #FFFFFF |
| 8 | `imageFile` | `str` |  |
| 9 | `textSize` | `float` | 20 |
| 10 | `textColor` | `color` | #FF0000 |
| 11 | `fontType` | `int` | 1 |
| 12 | `isBold` | `choice` (0 / 1) | 1 |

### Güncelleme Örnekleri

```
UPDATE,id,label
SETSTATE,id,label,Yeni Etiket
SETSTATE,id,color,#FFFFFF
SETSTATE,id,textColor,#FF0000
```

---

## ACTION_BTN

Aksiyon butonu. Dokununca içindeki 'action' komutu çalıştırılır.

id: Benzersiz nesne kimliği
 x,y: Sol üst köşe
 width,height: Boyut
 label: Buton etiketi
 textColor: Yazı rengi
 bgColor: Arka plan
 imageFile: Resim dosyası (images/ klasöründen, opsiyonel)
 textSize: Yazı boyutu (opsiyonel)
 fontType: Font tipi
 isBold: 1=Kalın, 0=Normal
 action: Tıklanınca çalışacak komut (virgül içerebilir, örn PAGE,+1)

NOT: action boş olamaz.
NOT: Resim bulunamazsa ERR:ACTION_BTN:FILE_NOT_FOUND gönderilir.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `width` | `float` | 120 |
| 5 | `height` | `float` | 50 |
| 6 | `label` | `str` | Aksiyon |
| 7 | `textColor` | `color` | #FFFFFF |
| 8 | `bgColor` | `color` | #0000FF |
| 9 | `imageFile` | `str` |  |
| 10 | `textSize` | `float` | 0 |
| 11 | `fontType` | `int` | 1 |
| 12 | `isBold` | `choice` (0 / 1) | 1 |
| 13 | `action` | `str` | PAGE,+1 |

### Güncelleme Örnekleri

```
UPDATE,id,label
SETSTATE,id,label,Yeni
SETSTATE,id,bgColor,#008000
SETSTATE,id,action,PAGE,+1
```

---

## GROUP

Grup (nesne kabı). İçine child nesneler eklenir, birlikte taşınır.

id: Benzersiz nesne kimliği
 x,y: Grubun referans noktası (child'lar bu offset'e göre çizilir)
 bgColor: Grup arka planı
 alpha: Saydamlık (0.0-1.0)
 action: Gruba tıklanınca çalışacak komut (opsiyonel)

NOT: GROUP_ADD,groupId,childType,childParams... ile child eklenir.
NOT: Dokununca action çalışır + GROUP_CLICK:id gönderilir.
NOT: Child eklenince/çıkarılınca grup boyutu otomatik hesaplanır.

### Parametreler

| # | İsim | Tip | Varsayılan |
|---|------|-----|------------|
| 1 | `id` | `int` | 1 |
| 2 | `x` | `float` | 100 |
| 3 | `y` | `float` | 100 |
| 4 | `bgColor` | `color` | TRANSPARENT |
| 5 | `alpha` | `float` | 1.0 |
| 6 | `action` | `str` |  |

### Güncelleme Örnekleri

```
GROUP_MOVE,id,x,y
GROUP_BGCOLOR,id,color,alpha
SETSTATE,id,alpha,0.5
```

---


---

*Son güncelleme: 2026-10-17*