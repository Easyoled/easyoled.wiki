# Sıkça Sorulan Sorular (SSS)

Easy OLED projesiyle ilgili en çok karşılaşılan soruların yanıtlarını ve yaygın donanım/yazılım sorunlarının çözümlerini bu sayfada bulabilirsiniz.

---

### ❓ 1. Modüle güç verdiğimde ekran neden hiç açılmıyor?
* **Cevap:** Öncelikle **VCC** ve **GND** bağlantılarının doğru yapıldığından emin olun. I2C hatlarındaki (SDA/SCL) bağlantıların ters yapılması veya mikrodenetleyicinin ekran adresini (Örn: `0x3C`) yanlış taraması ekranın uyanmasını engelleyebilir.

### ❓ 2. Bu modül 5V mikrodenetleyicilerle (Örn: Arduino Uno) doğrudan çalışır mı?
* **Cevap:** Evet, modül üzerinde entegre voltaj regülatörü bulunmaktadır. Hem **3.3V** hem de **5V** sistemlerle güvenle kullanabilirsiniz.

### ❓ 3. Ekrandaki yazılar çok yavaş yenileniyor veya takılıyor, ne yapmalıyım?
* **Cevap:** I2C haberleşme hızını artırmayı deneyebilirsiniz. Yazılımınızda I2C hızını standart `100kHz` yerine `400kHz` (Fast Mode) olarak ayarlamak ekran performansını ciddi oranda artıracaktır.

### ❓ 4. Ticari projemde bu şemaları veya kodları kullanabilir miyim?
* **Cevap:** Hayır. Bu proje **Creative Commons BY-NC 4.0 (Ticari Olmayan)** lisansı ile korunmaktadır. Kodları ve donanım tasarımlarını inceleyebilir, geliştirebilir ve kişisel/eğitim amaçlı projelerinizde kullanabilirsiniz; ancak ticari bir üründe kullanamaz ve satışını yapamazsınız.

---

> 💡 **Aradığınız cevabı bulamadınız mı?**  
> Yaşadığınız teknik bir sorunu bildirmek veya test sonuçlarınızı paylaşmak için projenin ana sayfasındaki **Issues (Sorunlar)** bölümünden yeni bir başlık açabilirsiniz.
