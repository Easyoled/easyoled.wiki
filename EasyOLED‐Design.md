# EasyOLED Design

**EasyOLED Design**, PC üzerinden EasyOLED uygulamasıyla doğrudan haberleşerek ekran tasarımınızı **telefon ekranı üzerinde gerçek zamanlı (WYSIWYG — canlı)** oluşturmanızı sağlayan masaüstü yardımcı programıdır.

📥 **[Tüm Sürümler ve İndirme (GitHub Releases)](https://github.com/Easyoled/easyoled/releases)**

---

## 🎯 Neden Design Kullanmalıyım?

Klasik HMI ekran editörlerinde (örneğin Nextion) tasarım PC'de offline hazırlanır, derlenir ve SD kart/kablo ile ekrana yüklenip sonucu ancak o zaman görürsünüz. **EasyOLED Design** ise **gerçek zamanlı canlı tasarım (WYSIWYG)** mantığıyla çalışır: gönderdiğiniz her nesne, koordinat, renk ve güncelleme anında doğrudan telefon ekranında oluşur.

| Görev | Kim Yapar? | Nerede Gerçekleşir? |
|-------|-----------|---------------------|
| **Canlı Tasarım ve Komut Gönderimi** | Sen | **EasyOLED Design** (PC → Telefon) |
| **Gerçek Zamanlı Görüntüleme** | EasyOLED | Telefon Ekranı (Anlık WYSIWYG) |
| **Veri ve Kontrol** (sensör, tetikleme) | Arduino / ESP32 | Mikrodenetleyici kodu |

Bu yaklaşım sayesinde:
* Tasarımı SD kartla taşıma veya tekrar tekrar derleyip yükleme derdi olmadan **doğrudan gerçek ekran üzerinde görerek** şekillendirirsiniz.
* Ekran çizimi ve sahne yönetimi telefon tarafında yapıldığı için mikrodenetleyici yalnızca gerekli veri ve komutları (`UPDATE`, `SETSTATE` vb.) gönderir; **Arduino UNO gibi düşük RAM'li kartlar bile rahatlıkla yeterlidir.**

---

## 📦 Sürüm Geçmişi ve v1.5.0 Yenilikleri

* **JSON Yapısının İkiye Bölünmesi (`commands_1_5_0.json` & `help.json`):** Önceki sürümlerde tek parça kullanılan `commands.json` yapısı **v1.5.0** ile birlikte **`commands_1_5_0.json`** ve **`help.json`** olmak üzere iki ayrı dosyaya ayrıldı. Eski sürümlerle `commands.json`, v1.5.0 ile ise `commands_1_5_0.json` ve `help.json` birlikte kullanılmalıdır.
* **Türkçe ve İngilizce Yardım Ekranları:** Menülere Türkçe (TR) ve İngilizce (EN) yardım ekranları eklendi. Program kullanımı, olaylar ve notlarla ilgili bilgilere doğrudan uygulama içindeki yardım ekranlarından ulaşabilirsiniz.
* **Kontrol Komutlarında Otomatik ID (`auto_id`):** Sağ penceredeki kontrol komutlarında `id` parametresi bulunması ve çakışma riski nedeniyle, `auto_id` tanımlı komutlar ekrana gelirken mevcut son ID'nin 1 fazlası otomatik yazılır. Kullanıcı ID değerini kontrol ederek gerekirse elle değiştirebilir.
* **Seçim (`choice`) Alanlarında Elle Giriş ve Görsel Uyarı:** Seçim kutularında klavyeden manuel giriş yapılabilir ve değer anlık kontrol edilir. Listede olmayan geçersiz bir değer girildiğinde kutu belirgin kırmızı (`#FF0000`) ve beyaz yazılı uyarı verir; geçerli değer girildiğinde veya listeden seçildiğinde normal rengine döner.
* **Seri Port Karakter Kodlama Notları (UTF-8 / `SS_` / `UU_` / Unicode):** EasyOLED Design metinleri seri port üzerinden **UTF-8** olarak gönderir. Doğrudan Türkçe karakter gönderemeyen seri kaynaklarda (örneğin Arduino) `SS_` / `UU_` veya Unicode karşılıkları kullanılabilir; UTF-8 gönderen kaynaklardan gelen metinler de desteklenir.
* **Sade `.exe` Yapısı:** `EasyOLED_Designer_v1.5.0.exe`, `commands_1_5_0.json` ve `help.json` dosyalarını dışarıdan okuyacak şekilde paketlenmiştir.

---

## 📥 Kurulum

### Gereksinimler

| | |
|---|---|
| **İşletim Sistemi** | Windows (64-bit) |
| **Bağlantı** | Seri port / USB / Bluetooth bağlantısı (kullanım senaryosuna göre) |
| **Yardımcı Dosyalar** | `commands_1_5_0.json` ve `help.json` (v1.5.0 için) |

### Adımlar

1. **[GitHub Releases sayfasına git](https://github.com/Easyoled/easyoled/releases)** ve ihtiyacınız olan sürümü (örneğin **v1.5.0**) seçin.
2. İndirdiğiniz `.exe` dosyasını (ve varsa ilgili `.json` dosyalarını) aynı klasöre koyun.
3. Çalıştırılabilir dosyaya (örneğin `EasyOLED_Designer_v1.5.0.exe`) çift tıklayın.
4. Windows SmartScreen uyarısı görünürse **"Ek bilgi" → "Yine de çalıştır"** seçeneğini kullanın.

---

## 🚀 Hızlı Başlangıç

1. **Bağlantıyı Kurun:** Telefonda/cihazda EasyOLED'i açın, Bluetooth/seri bağlantıyı hazırlayın ve Design üzerinden bağlantıyı kurun.
2. **Nesne veya Komut Seçin:** Sol listeden nesne komutlarını, sağ listeden kontrol komutlarını seçin ve parametrelerini (`id`, koordinat, metin, renk, seçenekler vb.) düzenleyin.
3. **Canlı Gönderin ve Test Edin:** Üretilen komutu **"Gönder"** ile anında gönderip ekrandaki sonucu görün; parametreleri değiştirerek hızlıca test edin.
4. **Sahne / Komut Kaydı:** İhtiyacınıza göre komutları kopyalayın veya sahne kaydetme/geri yükleme (`SAVE_SCENE` / `RESTORE_SCENE`) akışını kullanın.

---

## ⚠️ Sık Karşılaşılan Sorunlar

| Sorun | Kontrol / Çözüm |
|-------|-----------------|
| Nesne veya kontrol eklenince ekranda görünmüyor | Sayfa ve `id` çakışması olup olmadığını kontrol edin; `auto_id` destekli komutlarda atanan ID'yi inceleyin. |
| Seçim kutusu kırmızı görünüyor | Girilen değer parametrenin geçerli seçenek listesinde yok demektir; geçerli bir değer girin veya listeden seçin. |
| Türkçe karakterler bozuk görünüyor | Design üzerinden UTF-8 gönderim yapılır; Arduino gibi kaynaklardan gönderirken karakter kodlama kurallarını ve `help.json` notlarını kontrol edin. |
| v1.5.0 açılırken dosya hatası veriyor | `commands_1_5_0.json` ve `help.json` dosyalarının `.exe` ile aynı dizinde bulunduğunu doğrulayın. |

---

## 🔗 Bağlantılar

* **[Tüm Sürümler (GitHub Releases)](https://github.com/Easyoled/easyoled/releases)**
* **[Wiki Ana Sayfa](Home)**