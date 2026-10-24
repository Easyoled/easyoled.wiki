# Sürüm Politikası

EasyOLED sürüm yönetimi için **kalıcı kurallar**. Bundan sonra bu kurallara uyulur.

---

## 🔒 Kilitli — Asla Değişmez

| Alan | Değer |
|------|-------|
| **`applicationId`** | `com.mikrobotik.easyoled_ver_3_5` |
| **`namespace`** | `com.mikrobotik.easyoled_ver_3_5` |
| **Kotlin `package`** | `com.mikrobotik.easyoled_ver_3_5` |
| **Klasör yapısı** | `main/java/com/mikrobotik/easyoled_ver_3_5/` |

**Neden?** Android, bir uygulamayı `applicationId` ile tanır. Değiştirirsen → yeni uygulama olarak algılanır → kullanıcı güncellemesi **çalışmaz**. Sahneler, izinler, ayarlar kaybolur.

> ⚠️ **v3.5.0 itibarıyla kilitlenmiştir.** Bu andan önce serbestti (v3.0 yayınlanmamıştı), sonra değil.

---

## ✅ Her Sürümde Değişen

### `versionCode` — Teknik Sürüm

**Semantik formül:** `major × 10000 + minor × 100 + patch`

| Sürüm | versionCode |
|-------|:-----------:|
| v3.5.1 | 30501 |
| v3.5.2 | 30502 |
| v3.6.0 | 30600 |
| v4.0.0 | 40000 |

**Kural:** Her yayın **benzersiz** versionCode alır. Aynı değeri 2 kere kullanamazsın.

### `versionName` — Görünen Sürüm

İnsan okur format: `"3.5.1"`, `"3.6.0"`, `"4.0.0"`

**Kural:** Semantic versioning (MAJOR.MINOR.PATCH)

---

## 📋 Sürüm Yayın Kontrol Listesi

Yeni sürüm çıkarırken **sırayla** kontrol:

- [ ] **`applicationId`** aynı mı? (`com.mikrobotik.easyoled_ver_3_5`) ✅
- [ ] **`namespace`** aynı mı? ✅
- [ ] **Kotlin `package`** declarations aynı mı? ✅
- [ ] **Klasör yapısı** aynı mı? ✅
- [ ] **`versionCode`** önceki sürümden **büyük** mü? ✅
- [ ] **`versionName`** semantic versiyon formatında mı? ✅
- [ ] **Keystore** aynı mı? (v3.0'dan gelen `easyoled-release.jks`) ✅
- [ ] **İmza SHA256** aynı mı? (`74:B2:64:EC:...`) ✅

**Herhangi biri yanlışsa:** Yayınlama. Düzelt.

---

## ⚠️ Sık Yapılan Hatalar

| Hata | Sonuç |
|------|-------|
| `applicationId` değiştirme | Kullanıcı güncellemesi çalışmaz |
| `versionCode` artırmama | Android "zaten kurulu" der, güncellemez |
| Farklı keystore | İmza uyuşmaz, güncelleme reddedilir |
| `namespace` değiştirme | Derleme hatası (`R` bulunamaz) |

---

## 🎯 Tek İstisna — v4.0 (Opsiyonel)

v4.0'da **bilinçli olarak** yeni paket açmak isterseniz (`com.mikrobotik.easyoled` gibi):

1. **Migration aracı** gerekir (sahneleri dışa aktarma)
2. **Kullanıcıya duyuru** (eski app kaldırılacak)
3. **2-3 ay** geçiş dönemi
4. Kullanıcı kaybı riski var

**Öneri:** Gerekmez. `_ver_3_5` kalsın.

---

*Son güncelleme: 2026-10-24*