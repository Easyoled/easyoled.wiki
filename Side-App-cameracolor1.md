# 🎨 cameracolor1 — Renk Analiz Yan Uygulaması

[**⬇️ İndir (v1.0.0)**](https://github.com/Easyoled/easyoled/releases/tag/sideapp-cameracolor1-v1.0.0)

---

## Ne Yapar?

Kamera görüntüsünden renk analiz eder. Ekran ortasındaki tanıma karesindeki 
baskın rengi tespit eder ve **0-99 arası kod** olarak yayınlar.

**Neden 0-99?** Arduino'da renk karşılaştırma için `#FF00FF` gibi 7 karakterli 
hex kodlar yerine 2 dijitli (`#XX`) kod kullanmak çok daha hızlı. cameracolor1 
birbirine yakın tonları gruplar → Arduino `for` döngüsüyle karşılaştırabilir.

---

## 📋 Gereksinimler

| | |
|---|---|
| Android | 6.0 (Marshmallow) ve üzeri |
| EasyOLED | v3.6.1 veya üzeri |
| Kamera | Zorunlu |

---

## 🎯 Kurulum

1. `CAMERACOLOR1_v1_0_0.apk` indir
2. Telefona yükle (bilinmeyen kaynak izni gerekir)
3. Aç → kamera izni ver
4. Kamera açılır, ekran ortasında tanıma karesi görünür
5. Hedef renk nesnesini kareye getir

---

## 🔌 EasyOLED ile Kullanım

### Arduino'dan Komut Gönder
