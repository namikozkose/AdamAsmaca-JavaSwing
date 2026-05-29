- Adam Asmaca (Java Swing Dönem Ödevi)

Süleyman Demirel Üniversitesi Bilgisayar Mühendisliği bölümü dönem ödevi kapsamında, Java ve Swing (GUI) kütüphanesi kullanılarak geliştirilmiş masaüstü Adam Asmaca oyunudur.

- Proje Hakkında
Bu proje, görsel arayüz programlama, algoritma mantığı kurma ve dosya okuma/yazma (File I/O) işlemlerinin bir arada kullanıldığı kapsamlı bir uygulamadır. Klasik adam asmaca kurallarıyla işler ancak arkaplanda kullanıcı yetkilendirmesi ve loglama gibi sistemlere sahiptir.

- Temel Özellikler
* **Şifreli Giriş Sistemi:** Oyuna ilk girişte bir yönetici şifresi belirlenir. Sonraki girişlerde şifre 3 kez yanlış girilirse güvenlik gereği program sonlanır.
* **Sekmeli Tasarım (JTabbedPane):** Oyun Ekranı, Eski Skorlar ve Loglar sekmeleri tek bir pencerede toplanmıştır.
* **Dinamik Dosya İşlemleri:** Oyuncunun tahmin süresi, kazanma/kaybetme durumu `oyunlar.txt` dosyasına; sisteme giriş hareketleri ise saniyesi saniyesine `log.txt` dosyasına kaydedilir.
* **Görsel Takip:** Yapılan her hatalı harf veya kelime tahmininde, adam asmaca resmi adım adım (11 aşama) ekrana çizilir.
* **Güvenli Veri Temizliği:** Skorları veya logları temizlemek isteyen kullanıcıdan, oyuna girerken kullandığı şifreyi doğrulaması istenir.

---

- Kurulum ve Dosya Yapısı

Proje, dosya yolları `C:` dizinine sabitlenmiş (hard-coded) olarak çalışmaktadır. Kodu kendi bilgisayarınızda denemek isterseniz şu dosya yapısına sahip olmalısınız:

- **C:\P2Oyun\TXTDosyalar\\** -> (kelimeler.txt, log.txt, oyunlar.txt, sifre.txt dosyaları burada saklanır. Kod ilk çalıştığında otomatik oluşturulur.)
- **C:\P2Oyun\Resimler\\** -> (1.jpg'den 11.jpg'ye kadar olan adam asmaca çizimleri bu klasörde bulunmalıdır.)

---


-- Oyun Oynama Ekranı
<img width="978" height="732" alt="Ekran görüntüsü 2026-05-29 214447" src="https://github.com/user-attachments/assets/b33bd41a-238a-4253-9426-d84c9d9d7012" />

-- Eski Skorlar Tablosu
<img width="970" height="731" alt="Ekran görüntüsü 2026-05-29 214916" src="https://github.com/user-attachments/assets/32ecb1bb-1152-4456-b7d7-60695f9b8096" />


-- Loglar Tablosu
<img width="969" height="731" alt="Ekran görüntüsü 2026-05-29 214929" src="https://github.com/user-attachments/assets/0c4ebe68-fa46-4865-85f5-b634f473d14d" />

---

- Kullanılan Teknolojiler
* Java (JDK)
* Java Swing (JFrame, JPanel, JTabbedPane, JTable vb.)
* Java File I/O API (FileReader, FileWriter vb.)
