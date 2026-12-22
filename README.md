# DM Okul Yönetim Sistemi (`v26.12.22`)

**DM Okul Yönetim Sistemi**; Mesleki ve Teknik Anadolu Liseleri (AMP / ATP / MESEM) başta olmak üzere ortaöğretim kurumları için geliştirilmiş, **yerel ağda (LAN) güvenli ve çevrimdışı çalışan** kurumsal okul planlama ve yönetim platformudur.

Google OR-Tools CP-SAT kısıt programlama motoruyla **haftalık ders programı, şeflik & koordinatörlük, MEB atölye grup bölünmesi, nöbet rotasyonu, ortak sınavlar ve OKY md.58 sorumluluk / beceri sınavları, ek ders puantajı ve resmi e-Okul / PDF / Excel çıktılarını** tek bir modern web arayüzünde birleştirir.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Pardus%2FLinux%20%7C%20macOS-1e3a8a)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v26.12.22-047857)
![Çalışma Modu](https://img.shields.io/badge/Yerel%20A%C4%9F%20(LAN)-%C3%87evrimd%C4%B1%C5%9F%C4%B1%20%7C%20Katmanl%C4%B1%20Yetki-161d2d)
![Dil](https://img.shields.io/badge/Aray%C3%BCz-T%C3%BCrk%C3%A7e-b91c1c)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-Okul-Yonetim-Sistemi/releases/latest)** sayfasından indirin. Tüm paketler gerekli çalışma ortamını (gömülü Python) içinde taşır; **kurulum sırasında ek yazılım veya internet gerekmez**.

| İşletim Sistemi | İndirilecek Dosya | Kurulum ve Kaldırma |
| :--- | :--- | :--- |
| **Windows 10 / 11** | `DM-Okul-Yonetim-Sistemi-v26.12.22-Windows-Setup.exe` | Çift tıklayın → **İleri → Kur**. `UNINSTALL.bat` veya Denetim Masası ile tek tıkla kaldırılır. |
| **Linux (Pardus / Debian / Ubuntu)** | `DM-Okul-Yonetim-Sistemi-v26.12.22-Linux-Pardus-amd64.deb` | Çift tıklayın → **Kur** *(terminal gerekmez)*. Başlat Menüsü kaldırıcısı ile tek tıkla kaldırılır. |
| **macOS (Apple Silicon M1–M4)** | `DM-Okul-Yonetim-Sistemi-v26.12.22-macOS-arm64.dmg` | Açın → **Applications** klasörüne sürükleyin. Paket içindeki kaldırıcı uygulamayla tek tıkla kaldırılır. |

> **Görselli Kullanım Kılavuzu (PDF — 13 Sayfa):** Programın özetini ve adım adım ideal veri girişi sırasını içeren **[DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf](DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf)** dosyasını inceleyebilirsiniz.

---

## Program Modülleri ve İdeal Kullanım Sırası

Program 9 ana modülden oluşur. Hatasız ve hızlı sonuç almak için verilerin aşağıdaki sırayla girilmesi önerilir:

| Sıra | Modül | Görevi |
| :---: | :--- | :--- |
| **1** | **Kontrol Paneli** | Okul kimliği, 5 günlük zil çizelgesi (16 saate kadar), görsel okul yerleşkesi/binalar, yerel ağ (LAN) paylaşımı ve sürüm uyumluluk korumalı `.mtaldb` yedekleme. |
| **2** | **Veri Girişleri** | Soldan sağa 6 sekme sırasıyla: *Programlar → Alanlar → Atölye & Derslik → Ders Havuzu → Öğretmenler* (çift yönlü şeflik/koordinatörlük senkronu) → *Şubeler* (MEB grup/BEP hesabı ve 12. sınıf staj günleri). |
| **3** | **Ders Atamaları** | 4 sütunlu kompakt ders kartları (yeşil/sarı tamamlanma göstergesi), Standart / Grup Bölünmesi / Birleştirilmiş Şube, Şubeden Kopyala, kriter bazlı **Atamaları İptal Et** ve aramalı seçim kutuları. |
| **4** | **Görevler & İlişkiler** | Alan Şefliği (`10 sa`), Atölye Şefliği (`6 sa`), Koordinatörlük (`0–24 sa`) görevleri (Öğretmenler sekmesiyle çift yönlü senkron) ve 9 gelişmiş planlama kuralı. |
| **5** | **Dağıtım & Program** | Google OR-Tools CP-SAT ile 3 aşamalı otomatik dağıtım (*Dersler → Şeflik → Koordinatörlük*), sürükle-bırak düzenleme ve versiyon yönetimi. |
| **6** | **Nöbet Dağıtımı** | Ders programına bağlı **Orijinal Dağıtım** ve tur bazlı seçmeli rotasyon (geçerlilik tarihli), *Nöbetçi Raporlu/İzinli Yerine Derse Girsin* WhatsApp görev kartı ve yedek nöbetçi önerisi. |
| **7** | **Sınav Planlayıcı** | **Ortak Sınavlar** (1–2 haftalık sürükle-bırak takvim, staj göstergesi) ve **Sorumluluk Sınavları (OKY md.58)** — 4 adımlı planlama (*Ayarlar, Öğrenci & e-Okul / Beceri Excel, Başvuru Kapısı, Takvim & Plan*) ve 11 resmî PDF + 5 sayfalı Excel. |
| **8** | **Büyük Özet Sayfası** | Öğretmen ders yükü özeti, okul genel çarşaf programı ve MEB esaslarına göre Ek Ders / Puantaj ön hesaplayıcı. |
| **9** | **PDF & Excel Merkezi** | 7 kategoride (*Ders Programı, e-Okul Aktarım, Ek Ders Puantaj, Nöbet Çizelgeleri, Ortak Sınav, Sorumluluk Sınavları, Öğretmen Listesi*) 6 mm delgeç kılavuzlu, imzalı ve Siyah-Beyaz destekli resmi çıktılar. |

---

## Ekran Görüntüleri

### Karşılama & Güvenli Oturum Açma
![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png)

### Kontrol Paneli (Yerleşke, Zil Çizelgesi ve Yerel Ağ Paylaşımı)
![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png)

| Veri Girişleri (6 Sekmeli Sıralı Yapı) | Ders Atamaları (Standart, Grup & Birleştirilmiş) |
| :---: | :---: |
| ![Veri Girişleri](docs/screenshots/03_veri_girisleri.png) | ![Ders Atamaları](docs/screenshots/04_ders_atamalari.png) |

| Otomatik Dağıtım & İnteraktif Program (CP-SAT) | Nöbet Dağıtımı & Seçmeli Rotasyon |
| :---: | :---: |
| ![Otomatik Dağıtım](docs/screenshots/06_otomatik_dagitim.png) | ![Nöbet Dağıtımı](docs/screenshots/07_nobet_dagitimi.png) |

| Ortak Sınavlar Takvimi Planlayıcı | Sorumluluk & Beceri Sınavları (OKY md.58) |
| :---: | :---: |
| ![Ortak Sınav Planlayıcı](docs/screenshots/08_sinav_planlayici.png) | ![Sorumluluk Sınavları](docs/screenshots/08b_sorumluluk_sinavlari.png) |

| Görevler & Planlama İlişkileri | Büyük Özet, Çarşaf & Ek Ders Puantaj |
| :---: | :---: |
| ![Görevler ve İlişkiler](docs/screenshots/05_gorevler_iliskiler.png) | ![Büyük Özet](docs/screenshots/09_buyuk_ozet.png) |

### Resmi PDF, Excel, e-Okul & Sorumluluk Evrak Merkezi
![PDF ve Excel Merkezi](docs/screenshots/10_pdf_merkezi.png)

---

## İlk Giriş ve Yerel Ağ (LAN) Kullanımı

- Program başlatıldığında tarayıcıda otomatik olarak `http://127.0.0.1:8000` adresi açılır.
- **Varsayılan Yönetici:** Kullanıcı adı `admin` • Şifre `admin123` *(ilk girişten sonra sol alttaki **Hesap** menüsünden değiştirmeniz önerilir)*.
- **Okul İçi Çoklu Bilgisayar Erişimi (Tek Veritabanı):**
  1. Programı okul içindeki **yalnızca 1 ana bilgisayara** kurun.
  2. **Kontrol Paneli → Yerel Ağ (LAN) Paylaşımı** bölümünden yerel ağ erişimini açın.
  3. **Hesap** menüsünden diğer idareciler için **İzleyici / Personel (`staff` — Salt-Okunur)** hesapları oluşturun.
  4. Diğer bilgisayarlar hiçbir kurulum yapmadan tarayıcıdan ana bilgisayarın IP adresiyle (`http://192.168.x.x:8000`) veya **QR kod** ile canlı bağlanabilir.

---

## Lisans ve İletişim

- **Lisans:** Kurumlar bu resmi sürümleri ücretsiz indirip kullanabilir; kaynak kod ve fikri mülkiyet hakları geliştiriciye aittir. Ayrıntılar için [LICENSE](LICENSE) dosyasını inceleyin.
- **Geliştirici:** Orhan Uzan
- **Telefon / WhatsApp:** +90 544 828 7064
- **E-posta:** orhanuzan@gmail.com
