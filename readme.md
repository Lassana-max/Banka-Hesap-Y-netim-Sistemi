# 🏦 Banka Hesap Yönetim Sistemi

Java ile geliştirilmiş nesneye yönelik programlama tabanlı banka hesabı simülasyon uygulaması.  
Bursa Teknik Üniversitesi — BLM0121 Nesneye Yönelik Programlama Dersi Projesi.

---

## 📋 Proje Hakkında

Bu proje, temel bankacılık işlemlerini simüle eden bir Java uygulamasıdır. Müşteri kaydı, hesap açma, para transferi ve kredi kartı yönetimi gibi işlemler kalıtım, kapsülleme ve soyutlama prensipleri kullanılarak modellenmiştir.

---

## 🗂️ Proje Yapısı

```
src/
└── com/
    └── bank/
        └── app/
            ├── •	com.bank.app.people/
            │   ├── Kisi.java              # Temel kişi sınıfı
            │   ├── BankaPersoneli.java    # Kisi'den miras alır
            │   └── Musteri.java           # Kisi'den miras alır
            ├── accounts/
            │   ├── com.bank.app.Hesap.java             # Abstract temel hesap sınıfı
            │   ├── VadesizHesap.java      # Hesap'tan miras alır
            │   └── YatirimHesabi.java     # Hesap'tan miras alır
            ├── com.bank.app.cards/
            │   └── KrediKarti.java        # Kredi kartı yönetimi
            ├── service/
            │   └── com.bank.app.BankaService.java      # İş mantığı servisi
            └── main/
                └── Main.java              # Giriş noktası & test senaryosu
```

---

## 🧬 Sınıf Hiyerarşisi

```
Kisi
├── BankaPersoneli
└── Musteri

Hesap (abstract)
├── VadesizHesap
└── YatirimHesabi

KrediKarti
BankaService
```

---

## ⚙️ Özellikler

- ✅ Müşteri ve banka personeli oluşturma
- ✅ Vadesiz ve yatırım hesabı açma / silme
- ✅ Hesaplara para yatırma ve çekme
- ✅ İki hesap arasında para transferi
- ✅ Kredi kartı tanımlama ve silme
- ✅ Kredi kartı harcaması ve borç ödeme
- ✅ Otomatik IBAN, müşteri numarası ve kart numarası üretimi
- ✅ Bakiye ve limit kontrolleri (hata yönetimi)

---

## 🚀 Nasıl Çalıştırılır?

### Gereksinimler
- Java JDK 11 veya üzeri
- Herhangi bir Java IDE (IntelliJ IDEA, Eclipse, VS Code)

### Adımlar

**1. Projeyi klonla:**
```bash
git clone https://github.com/kullanici-adi/banka-projesi.git
cd banka-projesi
```

**2. Klasör yapısını oluştur ve dosyaları yerleştir:**

IntelliJ IDEA kullanıyorsan:
- `src` klasörüne sağ tıkla → **Mark Directory as → Sources Root**
- Paketleri sırasıyla oluşturup `.java` dosyalarını ilgili paketlere ekle

**3. Derle ve çalıştır:**
```bash
# Terminal ile
javac -d out/ $(find src -name "*.java")
java -cp out com.bank.app.main.Main
```
Ya da IDE üzerinden `Main.java` dosyasını çalıştır.

---

## 🧪 Test Senaryosu (Main.java)

`Main.java` içinde aşağıdaki senaryo adım adım çalıştırılmaktadır:

| Adım | İşlem |
|------|-------|
| 1 | Banka personeli oluşturma ve kaydetme |
| 2 | Müşteri oluşturma ve personele atama |
| 3 | Vadesiz + yatırım hesabı açma |
| 4 | Hesaplara para yatırma |
| 5 | İki hesap arasında para transferi |
| 6 | Kredi kartı tanımlama |
| 7 | Kredi kartı harcaması |
| 8 | Kredi kartı borcu ödeme |
| 9 | Bakiyesi dolu hesabı silme denemesi (hata senaryosu) |
| 10 | Yatırım hesabını sıfırlayıp silme |
| 11 | Borcu sıfırlanan kredi kartını silme |

---

## 🛠️ Kullanılan Teknolojiler

- **Dil:** Java
- **OOP Kavramları:** Kalıtım, Kapsülleme, Soyutlama, Polimorfizm
- **Veri Yapıları:** `ArrayList`
- **ID Üretimi:** `Random` sınıfı

---

## 👨‍💻 Geliştirici

**[Adı Soyadı]**  
Bursa Teknik Üniversitesi — Bilgisayar Mühendisliği  
📧 [E-posta]  
🔗 [LinkedIn / GitHub profili]

---

## 📝 Notlar

> Bu proje akademik amaçlıdır ve gerçek bir bankacılık uygulaması değildir.  
> Yapay zeka desteğiyle birlikte geliştirilmiştir.
