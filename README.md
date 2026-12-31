# DM Okul Yönetim Sistemi (`v27.01.01`)

**DM Okul Yönetim Sistemi**; Türkiye'deki tüm ortaöğretim kurumları (**MTAL, ÇPAL, Anadolu / Fen / Sosyal Bilimler Liseleri ve Anadolu İmam Hatip Liseleri**) için geliştirilmiş, **yerel ağda (LAN) güvenli ve çevrimdışı çalışan** kurumsal okul planlama ve yönetim platformudur.

Google OR-Tools CP-SAT kısıt programlama motoruyla **haftalık ders programı, yönetim/şeflik/PDR ve koordinatörlük, MEB atölye grup bölünmesi, haftalık Egzersiz/DYK/Pansiyon görevleri, sosyal kulüpler, nöbet rotasyonu, ortak sınavlar, OKY md.58 sorumluluk & beceri sınavları, tarih aralıklı ek ders puantajı ve PDF / PNG / Excel / e-Okul çıktılarını** tek bir modern web arayüzünde birleştirir.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Pardus%2FLinux%20%7C%20macOS-1e3a8a)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v27.01.01-047857)
![Okul Türleri](https://img.shields.io/badge/Okul%20T%C3%BCrleri-MTAL%20%7C%20%C3%87PAL%20%7C%20Anadolu%2FFen%2FSBL%20%7C%20A%C4%B0HL-0f766e)
![Çalışma Modu](https://img.shields.io/badge/Yerel%20A%C4%9F%20(LAN)-%C3%87evrimd%C4%B1%C5%9F%C4%B1%20%7C%20Katmanl%C4%B1%20Yetki-161d2d)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-Okul-Yonetim-Sistemi/releases/latest)** sayfasından indirin. Tüm paketler gerekli çalışma ortamını (gömülü Python) içinde taşır; **kurulum sırasında ek yazılım veya internet gerekmez**.

| İşletim Sistemi | İndirilecek Dosya | Kurulum ve Kaldırma |
| :--- | :--- | :--- |
| **Windows 10 / 11** | `DM-Okul-Yonetim-Sistemi-v27.01.01-Windows-Setup.exe` | Çift tıklayın → **İleri → Kur**. `UNINSTALL.bat` veya Denetim Masası ile tek tıkla kaldırılır. |
| **Linux (Pardus / Debian / Ubuntu)** | `DM-Okul-Yonetim-Sistemi-v27.01.01-Linux-Pardus-amd64.deb` | Çift tıklayın → **Kur** *(terminal gerekmez)*. Başlat Menüsü kaldırıcısı ile tek tıkla kaldırılır. |
| **macOS (Apple Silicon M1–M4)** | `DM-Okul-Yonetim-Sistemi-v27.01.01-macOS-arm64.dmg` | Açın → **Applications** klasörüne sürükleyin. Paket içindeki kaldırıcı uygulamayla tek tıkla kaldırılır. |

> **Uygulamalı Kullanım Kılavuzu (PDF — 16 Sayfa, 16 Ekran Görüntülü):** Kontrol Paneli'nden Çıktı Merkezi'ne kadar hangi verinin hangi sırayla girileceğini, hangi kuralın ne zaman kullanılacağını ve her çıktının hangi işlemden sonra alınacağını anlatan **[DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf](DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf)** rehberini inceleyebilirsiniz.

---

## Tüm Lise Türleri İçin Uyarlanabilir Yapı

**Kontrol Paneli → Kurum Kimliği** bölümünden okul türünüzü seçtiğinizde programın arayüzü, sınav program kodları ve ek ders hesaplama kuralları otomatik olarak uyum sağlar:

- **MTAL & ÇPAL:** `AMP / ATP / MESEM / MAOL` programları, Alan/Atölye Şefliği, Koordinatörlük (İBE), 12. sınıf Staj Günleri, BEP atölye grup bölünme hesabı ve 20 saat / 15 saat maaş karşılığı.
- **Genel Lise (Anadolu / Fen / Sosyal Bilimler) & AİHL:** `AL / SAY / EA / SÖZ / DİL` veya `AİHL / FEN-SOS / DİL / HAFIZ` programları, tüm branş öğretmenleri için 15 saat maaş karşılığı, sadeleştirilmiş ekranlar (meslek lisesine özgü alanlar gizlenir) ve tek tıkla denenebilir **Anadolu Lisesi (24 Şube)** hazır örnek veri seti.

---

## İdeal Kullanım ve Veri Girişi Sırası (9 Adım)

Hatasız ve hızlı sonuç almak için verilerin aşağıdaki sırayla girilmesi önerilir:

| Sıra | Modül | Ne Yapılır? |
| :---: | :--- | :--- |
| **1** | **Kontrol Paneli** | Okul türü profili, kurum kimliği & **özel okul logosu** (yoksa MEB logosu), gün bazlı zil çizelgesi, okul yerleşkesi/binaları, Yerel Ağ (LAN) paylaşımı ve `.mtaldb` yedekleme. |
| **2** | **Veri Girişleri** | Zorunlu sırayla 6 sekme: **Alanlar → Programlar → Atölye & Derslik → Ders Havuzu → Öğretmenler → Şubeler** (MEB grup/BEP hesabı, 12. sınıf staj günleri, sınıf rehberliği ve 3 durumlu zaman tablosu). |
| **3** | **Ders Atamaları** | 4 sütunlu şube ders kartları, `Ctrl/Cmd` çoklu seçimle Normal / Grup Bölünmesi / Birleştirilmiş Şube / Atölye Havuzu, hizalı `X/Y` kırmızı-yeşil öğretmen ders yükü göstergesi, 3 saniyelik seri atama ve Şubeden Kopyala. |
| **4** | **Görevler & İlişkiler** | **Görevler:** Yönetim/Şeflik/**PDR (18 sa)**, Koordinatörlük (blok parçalamalı), **Egzersiz (≤6 sa/hf)**, **DYK (Kurs)** ve **Pansiyon Nöbeti** ayrı sekmelerle • **Planlama İlişkileri:** *Arka Arkaya Dersler* dahil 10 kural • **Sosyal Kulüpler:** Türkiye Yüzyılı Maarif Modeli 8 Zorunlu + 40 Tematik kulüp. |
| **5** | **Dağıtım & Program** | Ön Doğrulama → OR-Tools CP-SAT Otomatik Dağıtım → Şeflik/Koord./Yönetim/PDR yerleştirme → Öğretmen/Şube/Derslik hızlı butonları, sürükle-bırak, blok üstü `✏️` kısayol düzenleme, Kural Karnesi ve Versiyon yönetimi. |
| **6** | **Nöbet Dağıtımı** | Ders programına bağlı **Orijinal Dağıtım**, tur bazlı seçmeli rotasyon, geçerlilik tarihleri, nöbetçi idareciler ve yedek nöbetçi önerisi. |
| **7** | **Sınav Planlayıcı** | **Ortak Sınavlar** (AMP→ATP→MESEM→MAOL sıralı, kaydırmasız ders havuzu, sürükle-bırak takvim) ve **Sorumluluk / Beceri Sınavları (OKY md.58)** (e-Okul `OOK12001R010` & Beceri Excel, Tek Ders, otomatik komisyon/gözcü). |
| **8** | **Özetler & Ek Ders** | Öğretmen Ders Yükü (şeflik+koord. dahil), **Okul Geneli Ders Yükü & Norm Analizi** (çoklu ders seçimi) ve **Başlangıç–Bitiş Tarih Aralıklı Ek Ders / Puantaj Hesaplayıcı** (R/İ/S/G/T, PDR 18 sa, Egzersiz, DYK, Pansiyon Nöbeti otomatik dolum ve kesinti). |
| **9** | **Çıktı Merkezi** | 7 sekmede her rapor kartında doğrudan **PDF / PNG / XLS** seçenekleri: Ders Programları, **Okul Zaman Tablosu**, açılır **e-Okul Aktarım**, Ek Ders Puantaj, Nöbet (+ açılır **Raporlu/İzinli Yerine Derse Girsin** kartı), Ortak Sınav, 11 PDF + 5 sayfalı Excel Sorumluluk Sınavı, Sosyal Kulüpler ve Öğretmen Listesi. |

---

## Ekran Görüntüleri (`v27.01.01`)

### Karşılama & Kontrol Paneli
| Güvenli Giriş Ekranı | Kontrol Paneli (Yerleşke, Ayarlar & 6 Özet Kartı) |
| :---: | :---: |
| ![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png) | ![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png) |

### Veri Girişleri & Ders Atamaları
| Veri Girişleri (Alanlar → Programlar → ...) | Yeni Ders Ataması (X/Y Yük & Çoklu Seçim) |
| :---: | :---: |
| ![Veri Girişleri](docs/screenshots/03_veri_girisleri_alanlar.png) | ![Yeni Ders Ataması](docs/screenshots/04b_yeni_atama_penceresi.png) |

### Görevler, Planlama İlişkileri & Sosyal Kulüpler
| Görevler (Yönetim/Şeflik/PDR, Egzersiz, DYK, Pansiyon) | Planlama İlişkileri & Kurallar |
| :---: | :---: |
| ![Görevler](docs/screenshots/05_gorevler.png) | ![Planlama İlişkileri](docs/screenshots/05b_planlama_iliskileri.png) |

### Otomatik Dağıtım & Nöbet Dağıtımı
| Otomatik Dağıtım & İnteraktif Program (CP-SAT) | Nöbet Dağıtımı & Seçmeli Rotasyon |
| :---: | :---: |
| ![Otomatik Dağıtım](docs/screenshots/06_otomatik_dagitim.png) | ![Nöbet Dağıtımı](docs/screenshots/07_nobet_dagitimi.png) |

### Sınav Planlayıcı (Ortak & Sorumluluk Sınavları)
| Ortak Sınavlar Takvimi | Sorumluluk & Beceri Sınavları (OKY md.58) |
| :---: | :---: |
| ![Ortak Sınavlar](docs/screenshots/08_sinav_planlayici.png) | ![Sorumluluk Sınavları](docs/screenshots/08b_sorumluluk_sinavlari.png) |

### Özetler, Ek Ders Puantajı & Çıktı Merkezi
| Ek Ders / Puantaj Hesaplayıcı | Çıktı Merkezi (PDF / PNG / XLS Birleşik Kartlar) |
| :---: | :---: |
| ![Ek Ders Puantaj](docs/screenshots/09b_ek_ders_puantaj.png) | ![Çıktı Merkezi](docs/screenshots/10_cikti_merkezi.png) |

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
