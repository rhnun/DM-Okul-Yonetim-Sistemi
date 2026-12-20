# DM Okul Yönetim Sistemi (`v26.12.18`)

**Mesleki ve Teknik Anadolu Liseleri (MTAL)** için geliştirilmiş; Türkçe arayüzlü, yapay zekâ / kısıt programlama tabanlı (Google OR-Tools CP-SAT) **Otomatik Haftalık Ders Programı, Şeflik & Koordinatörlük, Atölye/Grup Bölünmesi, Nöbet Rotasyonu, Ortak Sınav Planlayıcı, Ek Ders Puantaj, e-Okul Aktarım ve Yerel Ağ (LAN) Katmanlı Yetkili Okul Yönetim Sistemi**.

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(Pardus%2FDebian)%20%7C%20macOS-blue)
![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v26.12.18-green)
![Ağ](https://img.shields.io/badge/Yerel%20A%C4%9F%20(LAN)-Tek%20Veritaban%C4%B1%20%7C%20Katmanl%C4%B1%20Yetki-3a3f47)
![Dil](https://img.shields.io/badge/Aray%C3%BCz-T%C3%BCrk%C3%A7e-red)

---

## İndirme (Hazır Kurulum Paketleri)

İşletim sisteminize uygun paketi **[Releases (Sürümler)](https://github.com/rhnun/DM-Okul-Yonetim-Sistemi/releases/latest)** sayfasından indirin:

| İşletim Sistemi | İndirilecek Dosya | Hızlı Kurulum & Kaldırma |
| :--- | :--- | :--- |
| **Windows (10 / 11 — Kurulum Sihirbazı)** | `DM-Okul-Yonetim-Sistemi-v26.12.18-Windows-Setup.exe` | Çift tıklayın → **İleri → Kur** *(Gömülü Python dahildir, Python ve internet gerekmez; `UNINSTALL.bat` veya Denetim Masası ile tek tıkla kaldırılır)* |
| **Linux (Pardus / Debian / Ubuntu — `.deb`)** | `DM-Okul-Yonetim-Sistemi-v26.12.18-Linux-Pardus-amd64.deb` | Çift tıklayın → **Kur** *(Gömülü Python dahildir, terminal/pip/internet gerekmez; Başlat Menüsü Kaldırıcısı veya Paket Kurucu ile tek tıkla kaldırılır)* |
| **macOS (Apple Silicon M1–M4 — `.dmg`)** | `DM-Okul-Yonetim-Sistemi-v26.12.18-macOS-arm64.dmg` | Açın → **Applications** klasörüne sürükleyin *(Gömülü Python dahildir, Python ve internet gerekmez; içindeki Kaldırıcı uygulaması ile tek tıkla kaldırılır)* |

> **Görselli Kullanım Kılavuzu (PDF):** Her paketin içinde ve bu depoda bulunan **[DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf](DM_Okul_Yonetim_Sistemi_Kullanim_Kilavuzu.pdf)** dosyasını inceleyebilirsiniz.

---

## Ekran Görüntüleri

### Füme / Antrasit Arayüz, Görsel Okul Yerleşkesi & Yerel Ağ (LAN) Paylaşımı
![Kontrol Paneli](docs/screenshots/02_kontrol_paneli.png)

### Otomatik Ders Dağıtım Motoru (OR-Tools CP-SAT) & İnteraktif Haftalık Program
![Otomatik Dağıtım ve Haftalık Program](docs/screenshots/04_otomatik_dagitim.png)

| Veri Girişleri (Chrome Sekmeli) & Şube Düzenleme | Nöbet Dağıtımı (Nöbetçi İdareci & Seçmeli Rotasyon) |
| :---: | :---: |
| ![Veri Girişleri ve Şube Düzenleme](docs/screenshots/03_sube_duzenle.png) | ![Nöbet Dağıtımı](docs/screenshots/05_nobet_dagitimi.png) |

| Büyük Özet, Okul Genel Çarşaf & Ek Ders Puantaj | Füme / Antrasit 3B Partikül Logolu Giriş Ekranı |
| :---: | :---: |
| ![Büyük Özet](docs/screenshots/06_buyuk_ozet.png) | ![Giriş Ekranı](docs/screenshots/01_giris_ekrani.png) |

| Görevler (Şeflik & Koordinatörlük) & Planlama İlişkileri | Tek Merkezli Chrome Sekmeli PDF & Excel Merkezi |
| :---: | :---: |
| ![Görevler ve İlişkiler](docs/screenshots/07_iliskiler_gorevler.png) | ![PDF ve Excel Merkezi](docs/screenshots/08_pdf_merkezi.png) |

---

## Öne Çıkan Özellikler

### 1. Sade Füme / Antrasit Tasarım & Meslek Liselerine (MTAL) Özel Planlama Motoru
- **Kurumsal Füme / Antrasit Arayüz, Özel Vektör İkonlar & 5 Saniyelik "Geri Al" Koruması:** Göz yormayan nötr gri/füme palet, 9 ana başlıkta toplanmış daraltılabilir sol menü ve tüm modüllerde yekpare **Google Chrome tarzı sekmeli** ekran düzeni. Tüm kayıt silme işlemlerinde veritabanına dokunmadan önce sağ altta **5 saniye geri sayımlı "Geri Al"** uyarısı çıkar; yanlışlıkla silme riski sıfırlanır. Full HD, 2K (QHD) ve 4K (UHD) ekranlara otomatik ölçeklenir.
- **Görsel Okul Yerleşkesi & Kurum Ana Binası:** Kurum Ana Binası çağdaş mimari cephe çizimi ve önünde hafifçe dalgalanan Türk Bayrağı ile öne çıkar; diğer 4 bina tipi (*Yedek Bina, Pansiyon, Atölye, Diğer*) sade monokrom çizimlerle **Atölye/Derslikler** ve **Nöbet Dağılımı** ekranlarıyla tek merkezden tam senkronize çalışır.
- **Birleştirilmiş 6 Sekmeli Veri Girişleri Merkezi:** İdeal giriş sırasına göre dizilmiş *Programlar, Alanlar, Atölye & Derslik, Ders Havuzu, Öğretmenler* ve *Şubeler* tek sayfada yönetilir. Kültür dersleri için tek bir ortak derslik tanımlayıp eşzamanlı kullanım sınırını **50'ye kadar** (örn. 30) ayarlayabilirsiniz; derslik PDF'lerinde taşma otomatik özetlenir.
- **3 Aşamalı Otomatik Dağıtım (Dersler → Şeflik → Koordinatörlük):** Google OR-Tools CP-SAT motoru 100+ öğretmen ölçeğinde önce tüm dersleri çakışmasız dağıtır; ardından **Alan Şefliği (10 sa)** / **Atölye Şefliği (6 sa)** saatlerini aralara/bitişiğe ve **Koordinatörlük (0–24 sa, günde maks. 8 sa)** saatlerini öncelikle boş günlere ve boş yarım günlere otomatik yerleştirir.
- **9 Gelişmiş Planlama İlişkisi & Toplu/Esnek Görevler:** *Art arda olmasın, Aynı güne gelmesin, İlk/Son saat olmasın, Öğleden Önce / Öğleden Sonra önceliği, Önce A Dersi Sonra B Dersi (Sıralı İlişki), Bloklar Arasında En Az 1 Gün Boşluk* ve *Eş Zamanlı (Paralel) Ders* kuralları (Aktif/Pasif anahtarlı ve düzenlenebilir).
- **Şubeye Özel Okutulacak Dersler, Rehberlik Senkronu & MEB Grup / BEP Denetimi:** Her şubede okutulacak dersler işaretlenebilir; Sınıf Rehber Öğretmeni ile *Rehberlik ve Yönlendirme* dersi çift yönlü senkronize edilir. 9. ve 10–12. sınıf MEB atölye grup ölçeği ile kaynaştırma (`BEP ≥ 2`) zorunlu bölünme kuralı otomatik denetlenir.
- **5 Günlük Değişken Zil Çizelgesi & 12. Sınıf Staj Günleri:** Her gün için 16 saate kadar farklı ders/teneffüs/öğle arası tanımlanabilir; staj günlerine kesinlikle okul dersi konulmaz.

### 2. Yerel Ağ (LAN) Üzerinden Tek Veritabanı Paylaşımı & Katmanlı Yetki
- **Tek Kurulum, Tüm Okul İdaresine Kurulumsuz Erişim:** Program yalnızca okul içindeki **1 ana bilgisayara** kurulur. Kontrol Paneli'ndeki **Yerel Ağ (LAN) Paylaşımı** kartından tek tıkla yerel ağ erişimi açıldığında, aynı ağdaki diğer müdür yardımcıları ve personel kendi bilgisayarlarına **hiçbir kurulum yapmadan** tarayıcıdan (`http://<ana-bilgisayar-IP>:8000`) veya telefon/tabletten **QR kod** okutarak tek veritabanına canlı bağlanır.
- **Katmanlı Yetki Mimarisi (Yönetici / Salt-Okunur İzleyici):**
  - **Yönetici (`admin` — Tam Yetki):** Programı, ders atamalarını, nöbetleri, sınavları ve kullanıcı hesaplarını yönetir; veritabanında tüm yazma işlemlerini gerçekleştirir.
  - **İzleyici / Personel (`staff` — Salt-Okunur):** Sunucu tarafında tüm veritabanı değişikliklerine kapalıdır (`HTTP 403` korumalı). Sadeleştirilmiş menüsüyle **Haftalık Ders Programını** ve **Nöbet Çizelgesini** inceler, **Yedek Nöbetçi Önerisi** listesini salt-okunur görüntüler, **Raporlu-İzinli Derse Girsin** ekranında sürükle-bırak ile geçici ders görev kartı oluşturup WhatsApp PNG/JPG paylaşır, **Büyük Özet / Çarşaf / Ek Ders** tablolarını görür ve **PDF & Excel Merkezi**'nden tüm resmi çıktıları alır.
- **Otomatik Güvenlik Duvarı & Sıfır Bakım:** Windows `Setup.exe` kurulumu yerel ağ (`private,domain`) için `TCP 8000` kuralını otomatik yapılandırır; ayrıca Kontrol Paneli'ndeki kart güvenlik duvarı durumunu canlı denetler ve gerekirse tek tıkla izin penceresi açar. Yeni sürüme geçildiğinde yalnızca ana bilgisayarı güncellemek yeterlidir.

### 3. Kurumsal Rapor Sistemi, Ortak Sınav Planlayıcı, Gelişmiş Nöbet & Güvenli Yedekleme
- **Kurumsal PDF & Excel Rapor Sistemi (11 PDF + 7 Excel):** Tüm program, çarşaf, büyük özet, ek ders puantaj, e-Okul, nöbet, sınav ve imza listesi raporları **Füme / Antrasit** kurumsal başlık şeridi, dosyalama için **sol ve üst kenarda 6 mm delgeç kılavuz çizgisi**, öğretmen haftalık programlarında branş bilgisi ile resmi **Tebliğ Eden / Tebellüğ Eden** imza blokları ve dinamik satır yüksekliğiyle üretilir.
- **Ortak Sınav Planlayıcı (Füme Tema Uyumlu A3/A4 PDF & Excel):** 9–12. sınıflar için 1 veya 2 haftalık ortak sınav takvimi planlama; sade beyaz ders hücreleri, yumuşak pastel sınıf düzeyi vurguları, kelime bölünmesini önleyen akıllı PDF sığdırma ve alt köşede çevrimdışı gömülü Türkçe kaligrafi fontuyla (*Great Vibes*) düz yatay *"Başarılar Dileriz!"* dileği.
- **Sürükle-Bırak Program Düzenleyici:** Ders, şeflik ve koordinatörlük bloklarını çakışma kontrollü el ile yerleştirme, bölme, kilitleme ve çoklu versiyon (Kaydet / Farklı Kaydet / Geri Dön).
- **Öğretmen Nöbet Dağıtımı, Çoklu Görevlendirme, Renk Kodlu Seçici & Geçerlilik Tarihi:** Ders programına bağlı otomatik nöbet dağıtımı, günlük 1–2 sorumlu Müdür Yardımcısı satırı, **aynı görev yerine birden fazla öğretmen atama**, **renk kodlu aramalı nöbetçi seçici** (görev verilmemişler beyaz, 1 görevliler yeşil, 2+ görevliler sarı uyarı; muaf öğretmenler gizlenir), rapor alırken **geçerlilik başlangıç tarihi seçimi** (rotasyonda otomatik +7 gün), Yönetmelik Madde 90 alt notu ve WhatsApp PNG/JPG destekli *"Raporlu-İzinli Yerine Nöbetçi Derse Girsin"*.
- **Tek Merkezli PDF & Excel Merkezi (6 Chrome Sekmesi):** Tüm PDF, Excel ve CSV çıktıları tek merkezde sunulur (*Ders Programı, e-Okul Aktarım, Ek Ders Puantaj, Nöbet Çizelgeleri, Ortak Sınav, Öğretmen Listesi*). Tüm PDF raporları yeni tarayıcı sekmesinde doğrudan önizlenir ve **Sade / Siyah-Beyaz PDF** seçeneği desteklenir.
- **Tarih Tabanlı Sürümleme (`YY.A.G`) & Otomatik Veri Aktarımı:** Yeni sürüm kurulduğunda eski sürümdeki okul veritabanı (`.mtaldb`) otomatik tespit edilir ve tek tıkla yeni sürüme aktarılır.

---

## Kurulum ve Kaldırma Adımları

### Windows (10 / 11 — Tek Tık Kurulum Sihirbazı, Python Gerekmez)
1. `DM-Okul-Yonetim-Sistemi-v26.12.18-Windows-Setup.exe` dosyasını indirin ve çift tıklayın.
2. Türkçe kurulum sihirbazında **İleri → İleri → Kur** adımlarını izleyin *(yayın günündeki en güncel uyumlu gömülü Python ve tüm kütüphaneler `C:\DM-Okul-Yonetim-Sistemi` altına otomatik kurulur; kurulumda internet gerekmez)*.
3. Masaüstündeki **DM Okul Yönetim Sistemi** kısayoluna çift tıklayın — siyah konsol penceresi açılmadan doğrudan tarayıcıda açılır; tarayıcı kapatıldığında arka plandaki sunucu kendiliğinden kapanır.
4. **Kaldırmak için:** Kurulum klasöründeki **`UNINSTALL.bat`** dosyasına çift tıklayın (veya Windows Başlat Menüsü / Denetim Masası → Kaldır).

### Linux (Pardus / Debian / Ubuntu — Tek Tık `.deb` Paketi, Python Gerekmez)
1. `DM-Okul-Yonetim-Sistemi-v26.12.18-Linux-Pardus-amd64.deb` dosyasını indirin ve çift tıklayıp **Pardus Paket Kurucu / Yazılım Merkezi** üzerinden **Kur** butonuna basın *(veya terminalden: `sudo apt install ./DM-Okul-Yonetim-Sistemi-v26.12.18-Linux-Pardus-amd64.deb`)*.
2. Tüm Python ortamı ve kütüphaneler paketin içinde gömülü gelir; kurulum sırasında `pip` veya internet bağlantısı gerekmez.
3. Masaüstündeki veya Başlat Menüsü'ndeki **DM Okul Yönetim Sistemi** simgesine çift tıklayarak doğrudan tarayıcıda başlatın.
4. **Kaldırmak için:** Başlat Menüsü'ndeki **DM Okul Yönetim Sistemi'ni Kaldır** simgesine tıklayın (veya `sudo apt remove dm-okul-yonetim-sistemi`). Okul veritabanınız `~/.local/share/dm-okul-yonetim-sistemi/data` altında güvende tutulur.

### macOS (Apple Silicon M1–M4 — `.dmg` Paketi, Python Gerekmez)
1. `DM-Okul-Yonetim-Sistemi-v26.12.18-macOS-arm64.dmg` dosyasını indirip açın.
2. **DM Okul Yönetim Sistemi** uygulamasını açılan pencerede **Applications** klasörüne sürükleyin *(gömülü Python dahildir; Python veya internet kurulumu gerekmez)*.
3. İlk açılışta macOS güvenlik uyarısı çıkarsa **Applications** içinde simgeye **Sağ Tık → Aç** (veya *Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç*) ile bir kez onaylayın.
4. **Kaldırmak için:** `.dmg` içindeki **DM Okul Yönetim Sistemi'ni Kaldır** uygulamasına çift tıklayın (okul veritabanını koruma seçeneği sunulur).

---

## İlk Giriş ve Yerel Ağ (LAN) Çoklu Kullanıcı Kurulumu
- Program açıldığında tarayıcıda otomatik olarak `http://127.0.0.1:8000` adresi açılır.
- **Varsayılan Yönetici:** Kullanıcı adı `admin` • Şifre `admin123`
- İlk girişten sonra sol alttaki **Hesap** menüsünden şifrenizi değiştirmeniz önerilir.
- **Okul İçinde Birden Fazla Bilgisayardan Kullanım (Tek Veritabanı):**
  1. Ana bilgisayarda **Kontrol Paneli → Yerel Ağ (LAN) Paylaşımı ve Katmanlı Yetki** kartını açıp **Yerel Ağ Erişimini Aç** butonuna basın *(güvenlik duvarı durumunu aynı karttan tek tıkla kontrol edip izin verebilirsiniz)*.
  2. Sol alttaki **Hesap** menüsünden diğer idareciler için **İzleyici / Personel (Salt-Okunur)** hesapları oluşturun.
  3. Diğer bilgisayarlara hiçbir program kurmadan tarayıcıdan ana bilgisayarın adresine (`http://192.168.x.x:8000`) girerek oturum açmalarını sağlayın *(Chrome/Edge'de "Kısayol Oluştur → Pencere olarak aç" ile masaüstü simgesi de eklenebilir)*.

---

## Yeni Sürüme Güncelleme (Otomatik Veri Aktarımı)
Yeni bir sürüm yayınlandığında program size **10 gün önceden** bildirim gösterir:
1. Üstteki güncelleme bandındaki **Güncelleme İçin Yedekle** butonuna tıklayın (veya yeni sürüm kurulumunda sorulan yedekleme onayına **Evet** deyin).
2. **[Releases](https://github.com/rhnun/DM-Okul-Yonetim-Sistemi/releases/latest)** sayfasından yeni sürüm paketini indirip kurun ve başlatın.
3. Yeni sürüm ilk açılışta eski verilerinizi otomatik algılayarak **"Önceki sürümdeki verileri yeni sürüme aktarmak istiyor musunuz?"** diye soracaktır — **Evet** dediğinizde tüm okul verileriniz ve kullanıcı şifreleriniz tek tıkla aktarılır.

---

## İletişim ve Destek
- **Geliştirici:** Orhan Uzan
- **Telefon / WhatsApp:** +90 544 828 7064
- **E-posta:** orhanuzan@gmail.com
