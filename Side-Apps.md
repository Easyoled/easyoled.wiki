# 📱 Yan Uygulamalar

EasyOLED ile birlikte çalışan **resmi yan uygulamalar**. Her uygulama bağımsız 
kurulur — ihtiyacınıza göre indirin.

Yan uygulamalar EasyOLED'in `PROVIDER_START`, `PROVIDER_STOP`, `PROVIDER_STATUS` 
komutlarıyla entegre olur. Veri akışı `PROVIDER_DATA` mesajıyla Arduino'ya 
aktarılır.

---

## 📦 Yayınlanmış Uygulamalar

### 🎨 cameracolor1 — Renk Analiz

Kamera görüntüsünden renk analiz eder ve `#XX` (0-99) kodu olarak yayınlar. 
EasyOLED köprü olarak Arduino'ya iletir.

| | |
|---|---|
| **Sürüm** | v1.0.0 |
| **Android** | 6.0+ |
| **Gereksinim** | EasyOLED v3.6.1+ (PROVIDER desteği) |
| **Kullanım** | Konveyör renk sıralama, robotik, ürün ayrıştırma |

[**📖 Detaylar ve Kullanım →**](Side-App-cameracolor1)

[**⬇️ İndir**](https://github.com/Easyoled/easyoled/releases/tag/sideapp-cameracolor1-v1.0.0)

---

## 🔮 Geliştiriliyor

| Uygulama | Amaç | Hedef |
|----------|------|-------|
| 📷 **qr_scanner** | QR + 1D Barkod + OCR | v3.8 |
| 🔐 **face_verify** | Yüz tanıma — tanıdık/yabancı | v3.9 |

---

## 🤝 Kendi Yan Uygulamanı Geliştir

EasyOLED ile entegre çalışan bir yan uygulama geliştirdiysen:

1. ContentProvider ile veri yayınla
2. EasyOLED `PROVIDER_START` ile okuyabilir
3. [GitHub Issues](https://github.com/Easyoled/easyoled/issues)'dan bildirin
4. Resmi listeye ekleyelim

**Kontrat:**
- ContentProvider URI: `content://<paket>.provider/<path>`
- Sütunlar: `sequence` (artırılan long), `frame` (string)
- Opsiyonel: `name` (ek açıklama sütunu)

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Controls — PROVIDER komutları](Controls#provider_start)
- [Examples](Examples)