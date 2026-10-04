# Python Setup

EasyOLED ekosisteminde bazı araçlar **Python** ile geliştirilmiştir.
Bu sayfa, Python araçlarını çalıştırmak için gereken ortamı, bağımlılıkları
ve yapılandırmayı açıklar.

> 🎯 **Kim bu sayfayı okumalı?**
> - `.py` uzantılı dosya çalıştıracaklar
> - EasyOLED Designer'ı kaynak koddan kullanacaklar
> - Arduino ile Python üzerinden haberleşmek isteyenler
>
> **Kim bu sayfayı atlayabilir?**
> - Sadece `.exe` dosyası kullananlar (Releases sayfasından indirenler)

---

## 📋 İçindekiler

- [EasyOLED Python Araçları](#easyoled-python-araçları)
- [Python Kurulumu](#python-kurulumu)
- [Zorunlu Kütüphaneler](#zorunlu-kütüphaneler)
- [pyserial — Kritik Uyarı](#pyserial--kritik-uyarı)
- [COM Port Yapılandırması](#com-port-yapılandırması)
- [Python Dosyası Nasıl Çalıştırılır?](#python-dosyası-nasıl-çalıştırılır)
- [Exe Alternatifi](#exe-alternatifi)
- [Sorun Giderme](#sorun-giderme)

---

## EasyOLED Python Araçları

| Araç | Amaç | Format |
|---|---|---|
| **EasyOLED Designer** | Görsel panel tasarımı, Arduino kodu üretimi | `.py` veya `.exe` |
| **Spacebar Trigger** | Video kaydı için klavye tetikleyici | `.py` |
| **Mobile Simulator** | Arduino'yu telefon gibi simüle eder (geliştirme) | `.py` |

> 💡 Her araç kendi klasöründe bağımsız çalışır. Aynı Python ortamını
> paylaşırlar — yani `pyserial`'ı **bir kez** kurman yeter.

---

## Python Kurulumu

### 📥 Python İndir

Resmi site: [python.org/downloads](https://www.python.org/downloads/)

| Sürüm | Durum |
|---|---|
| Python 3.10 | ✅ **Önerilen** |
| Python 3.11 / 3.12 | ✅ Çalışır |
| Python 3.9 | ✅ Çalışır |
| Python 3.8 | ⚠️ Çalışabilir (test edilmedi) |
| Python 3.7 ve altı | ❌ Desteklenmez |
| Python 2.x | ❌ Desteklenmez |

### 🔧 Kurulum Adımları

1. **Python 3.10** indir (`.exe` installer)
2. Kurulum sihirbazını başlat
3. **⚠️ ÇOK ÖNEMLİ:** Alt kısımdaki **"Add Python to PATH"** kutusunu
   **işaretle** ✅
4. **Install Now** → bekle

> ⚠️ **"Add Python to PATH" işaretlenmezse** komut satırından
> `python` komutunu çalıştıramazsın. Kurulum sonrası manuel PATH ekleme
> gerekir — uğraşmamak için baştan işaretle.

### Kurulumu Doğrula

Komut İstemi'ni (CMD) aç:

```bash
python --version
```

**Beklenen çıktı:**
```
Python 3.10.x
```

Hata verirse Python PATH'te değil → yeniden kur, PATH seçeneğini işaretle.

---

## Zorunlu Kütüphaneler

Python ile birlikte **standart kütüphaneler** gelir — ama bunlar
EasyOLED araçları için **yeterli değildir.** İki harici kütüphane
gerekir:

| Kütüphane | Ne için? | Kurulmazsa? |
|---|---|---|
| **pyserial** | Arduino / HC-05 / USB seri port iletişimi | **Program sessizce başarısız olur** ⚠️ |
| **keyboard** | Klavye kısayolları (Spacebar vb.) | Program uyarı verir ✅ |

### 🚀 Toplu Kurulum (Tek Komut)

CMD'yi aç ve çalıştır:

```bash
pip install pyserial keyboard
```

**Beklenen çıktı:**
```
Successfully installed pyserial-x.x.x keyboard-x.x.x
```

---

## pyserial — Kritik Uyarı

> 🔴 **Bu bölümü atlama.** Yanlış `serial` kütüphanesi birçok kullanıcıyı
> saatlerce uğraştırdı.

### 🐛 Sorun: İki Farklı `serial` Var

Python dünyasında **iki farklı `serial` kütüphanesi** bulunur:

| Kütüphane | Kurulum Adı | Durum |
|---|---|---|
| **pyserial** (doğru) | `pip install pyserial` | ✅ Arduino ile çalışır |
| `serial` (eski/yanlış) | Python ile birlikte gelir | ❌ Arduino ile çalışmaz |

### ❗ Neden Fark Edilmiyor?

Kodda yazan **`import serial`**'dir — bu **her ikisinde de** çalışır.
Yani:

- Eski `serial` kurulu → `import serial` **başarılı** görünür
- Ama Arduino'ya bağlanmaya çalışınca **sessizce başarısız olur**
- Hata mesajı **çıkmaz** (çünkü import başarılı)

`keyboard` kütüphanesi eksikse program **uyarı verir** — ama `serial`
eksik/yanlış olduğunda **sessiz kalır.** İşte bu yüzden bu bölüm
wiki'de belirgin.

### ✅ Doğru Kurulum

```bash
pip install pyserial
```

### 🧪 Doğru Kurulduğunu Test Et

```bash
python -c "import serial; print(serial.__version__)"
```

**Beklenen çıktı:**
```
3.5
```

**Yanlış çıktılar:**

| Çıktı | Anlamı |
|---|---|
| `AttributeError: module 'serial' has no attribute '__version__'` | Eski `serial` kurulu → `pip install pyserial` çalıştır |
| `ModuleNotFoundError: No module named 'serial'` | Hiç `serial` yok → `pip install pyserial` |
| `3.5` gibi sürüm numarası | ✅ Doğru kurulmuş |

### 🔄 Eski `serial` Nasıl Kaldırılır?

Eğer eski `serial` kütüphanesi kuruluysa, önce kaldır:

```bash
pip uninstall serial
pip install pyserial
```

---

## COM Port Yapılandırması

Python araçları Arduino'ya **seri port** (COM port) üzerinden bağlanır.
Bu port **her bilgisayarda farklıdır** — bu yüzden araçlar genelde
**başlangıçta** port seçmeni ister veya config dosyasından okur.

### Port Numarasını Nasıl Bulurum?

**Yöntem 1 — Aygıt Yöneticisi (Windows):**

1. **Win + X** → **Aygıt Yöneticisi**
2. **Bağlantı Noktaları (COM ve LPT)** başlığını genişlet
3. Arduino / HC-05'in portunu gör: `COM3`, `COM5` gibi
4. Bu numarayı aracın config dosyasına yaz

**Yöntem 2 — Python ile (Otomatik):**

```python
import serial.tools.list_ports

ports = serial.tools.list_ports.comports()
for port in ports:
    print(f"{port.device} - {port.description}")
```

**Çıktı:**
```
COM3 - USB-SERIAL CH340
COM5 - HC-05
```

### Config Dosyası Örneği

Bazı Python araçları `config.ini` veya `settings.json` kullanır:

**Örnek `config.ini`:**
```ini
[serial]
port = COM3
baudrate = 9600
```

**`port` satırını** kendi bilgisayarına göre değiştir.

### Arduino IDE ile Karşılaştır

Arduino IDE'de **Araçlar → Port** menüsünde gördüğün port numarası
ile Python aracına vereceğin numara **aynı olmalı.**

> 💡 **Emin değilsen:** Arduino IDE'yi aç, **Araçlar → Port** → oradaki
> `COMx` numarasını kopyala, Python aracına yapıştır.

---

## Python Dosyası Nasıl Çalıştırılır?

### Yöntem 1 — Çift Tıklama (Kolay)

`.py` dosyasına **çift tıkla** → Python otomatik çalıştırır.

**Sorun:** Program hata verirse pencere **anında kapanır**, hatayı
göremezsin.

### Yöntem 2 — CMD'den Çalıştırma (Önerilen)

Hataları görmek için:

1. `.py` dosyasının bulunduğu klasörde **Shift + Sağ Tık** → **PowerShell burada aç** (veya CMD)
2. Şu komutu çalıştır:

```bash
python program_adi.py
```

**Örnek:**
```bash
python easyoled_designer.py
```

Program çalışır, hata verirse **ekranda kalır.**

### Yöntem 3 — Sürükle-Bırak

CMD'yi aç → `.py` dosyasını CMD penceresine **sürükle-bırak** → Enter.

---

## Exe Alternatifi

Python kurmak istemiyorsan veya `pyserial` ile uğraşmak istemiyorsan:

> 🎯 **`EasyOLED-Designer.exe`** dosyasını indir → **çift tıkla** → çalışır.

**Avantajları:**

- ✅ Python kurulumu gerekmez
- ✅ `pyserial` / `keyboard` gerekmez
- ✅ PATH ayarı gerekmez
- ✅ Her Windows bilgisayarda çalışır (Windows 7+)

**Releases sayfasından indir:**
[EasyOLED Releases](https://github.com/Easyoled/easyoled/releases/latest)

> ⚠️ **Antivirüs uyarısı:** Exe bazen "şüpheli" işaretlenebilir. Bu
> **yanlış alarmdır** — PyInstaller ile paketlenmiş tüm Python exe'lerinde
> görülür. Yoksayabilirsin.

**Kaynak koddan kullanmak istersen** (kendi değişikliklerini yapmak için)
`.py` dosyasını indir ve yukarıdaki Python kurulum adımlarını uygula.

---

## Sorun Giderme

### ❌ "python is not recognized as an internal or external command"

**Sebep:** Python PATH'e eklenmemiş.

**Çözüm:**
1. Python'u kaldır
2. Yeniden kur — **"Add Python to PATH"** ✅ işaretle
3. Yeni bir CMD penceresi aç → `python --version` ile doğrula

---

### ❌ "ModuleNotFoundError: No module named 'serial'"

**Sebep:** `pyserial` kurulu değil.

**Çözüm:**
```bash
pip install pyserial
```

---

### ❌ "AttributeError: module 'serial' has no attribute 'Serial'"

**Sebep:** Eski `serial` kütüphanesi kurulu (pyserial değil).

**Çözüm:**
```bash
pip uninstall serial
pip install pyserial
```

---

### ❌ Program açılıyor ama Arduino'ya bağlanmıyor

**Sebep 1:** Yanlış COM port.

**Çözüm 1:** Aygıt Yöneticisi'nden doğru portu bul → config'e yaz.

**Sebep 2:** `pyserial` yerine eski `serial`.

**Çözüm 2:** Yukarıdaki "pyserial — Kritik Uyarı" bölümüne bak.

**Sebep 3:** Port başka bir program tarafından kullanılıyor
(Arduino IDE Serial Monitor açık olabilir).

**Çözüm 3:** Arduino IDE'yi kapat, tekrar dene.

**Sebep 4:** HC-05 / USB kablosu bağlı değil.

**Çözüm 4:** Fiziksel bağlantıyı kontrol et. Aygıt Yöneticisi'nde port
görünüyor mu?

---

### ❌ "pip is not recognized"

**Sebep:** Python PATH'te değil (pip da aynı yerde).

**Çözüm:**
```bash
python -m pip install pyserial
```

`python -m pip` komutu, PATH sorununu atlar.

---

### ❌ Exe "VCRUNTIME140.dll bulunamadı" diyor

**Sebep:** Windows Visual C++ Redistributable eksik.

**Çözüm:** [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe)
indir ve kur. Bu, neredeyse her Windows bilgisayarda zaten kuruludur
ama nadiren eksik olabilir.

---

### ❌ Keyboard kütüphanesi yönetici izni istiyor

**Sebep:** `keyboard` kütüphanesi klavye olaylarını dinlemek için
yönetici hakkı ister (Windows güvenlik kuralı).

**Çözüm:** CMD'yi **yönetici olarak** aç:
1. **Başlat** → `cmd` yaz
2. **Komut İstemi**'ne **sağ tık** → **Yönetici olarak çalıştır**
3. `python program.py` komutunu bu pencerede çalıştır

---

## 🎯 Hızlı Kontrol Listesi

Python aracını ilk kez çalıştırmadan önce:

- [ ] Python 3.10+ kurulu (`python --version`)
- [ ] Python PATH'te (kurulumda "Add to PATH" işaretli)
- [ ] `pyserial` kurulu (`pip install pyserial`)
- [ ] `keyboard` kurulu (`pip install keyboard`)
- [ ] Arduino / HC-05 bağlı ve port numarası biliniyor
- [ ] Config dosyasında **doğru COM portu** yazılı
- [ ] Arduino IDE Serial Monitor **kapalı** (port çakışmasın)

Bu 7 maddeyi kontrol ediyorsan program çalışmalı.

---

## 📌 İlgili Sayfalar

- [Home](Home)
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

*Son güncelleme: 2026-10-04*