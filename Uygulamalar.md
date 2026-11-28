# 📦 Yerleşik Uygulamalar ve Araçlar

minOs (Sarman Edition), tam teşekküllü bir masaüstü deneyimi sunan **17 yerleşik uygulama** ile birlikte gelir:

---

## 🌐 1. Web Tarayıcısı (Browser)
- **Sık Kullanılanlar / Yer İmleri Çubuğu:** Araç çubuğunun hemen altında yer alan tek tıkla gezinme şeridi.
  - ⭐ **`HttpForever`** (`http://httpforever.com/`): Saf HTTP/1.1 test sitesi.
  - 🐱 **`KediWiki`** (`minos://cats`): Yerel ansiklopedi.
  - 🐧 **`Demo`** (`minos://demo`): HTML/CSS motoru örnek sayfası (metin, resim, video demoları: `minos://demo-img`, `minos://demo-video`).
  - 🌐 **`Ağ Durumu`** (`minos://net`): e1000 bağlantı durumu ve Gateway ARP/Ping tanılama.
  - 📜 **`Geçmiş`** (`minos://history`): Ziyaret edilen web sayfaları listesi ve silme.
  - ❓ **`Yardım`** (`minos://help`): Tarayıcı rehberi.
- **Yer İmleri Sayfası (`minos://bookmarks`):** Tüm favorileri etiketleri ve açıklamalarıyla listeleyen özel sayfa.
- **Protokol Desteği:** HTTP/1.1 (`Connection: close`, `Host`, `User-Agent: minOs/1.5`, `Transfer-Encoding: chunked`, 3xx Yönlendirme, Çerezler/Cookies).
- **İndirme:** İndirilen sayfalar `/root/Downloads/*.html` olarak kaydedilir; Dosya Yöneticisinde `.html` dosyasına çift tıklanınca sayfa tarayıcıda açılır.
- **HTTPS & Güvenlik:** 443 portu üzerinden yerleşik **TLS 1.3** el sıkışması (ECDHE + HKDF, AES-128-GCM) ve aygıt üzerindeki kök CA deposuyla X.509 zincir doğrulama; TLS 1.2 yedek yol olarak desteklenir.
- **HTML DOM & CSS Motoru:** Başlıklar (`h1-h3`), paragraflar, butonlar, bağlantılar (`<a href>`), listeler, metin hizalama ve CSS stilleri.

---

## 📁 2. Dosya Yöneticisi (File Manager)
- Sanal dosya sistemi (VFS) üzerinde gezinme, dizin ağacı ve dosya boyutları.
- Dosya türü rozetleri: `[TXT]`, `[LOG]`, `[IMG]`, `[SND]`, `[VID]`, `[DIR]`.
- **Çoklu Seçim:** `Ctrl` veya `Shift` tuşlarıyla birden fazla dosya/klasör seçebilme.
- **Toplu İşlemler:** Kopyalama (`Ctrl+C`), Kesme (`Ctrl+X`), Yapıştırma (`Ctrl+V`), Silme (`Delete`).
- **Sürükle-Bırak (Drag & Drop):** Masaüstü ile Dosya Yöneticisi arasında iki yönlü sürükleyip bırakarak taşıma ve kopyalama.
- USB sürücüsü bağlandığında `/media/usb0` içeriğini dinamik görüntüleme.

---

## 📝 3. Not Defteri (Notepad)
- Menü çubuğu: **Dosya** (Yeni, Aç, Kaydet, Temizle) ve **Düzen** (Kes, Kopyala, Yapıştır, Tümünü Seç).
- Kapsamlı düzenleme: **Geri Al / İleri Al** (`Ctrl+Z` / `Ctrl+Y`), `Backspace`, `Delete`, `Home` / `End`.
- `Shift + Ok Tuşları` ile metin seçimi ve pano entegrasyonu.
- Satır numaraları, imleç konumu (satır/sütun) ve UTF-8 Türkçe karakter desteği.

---

## 📦 4. Paket Yöneticisi (`minPak`)
- Grafiksel arayüz ve terminal komutu desteği.
- Paket kataloğunu listeleme, arama ve filtreleme.
- Dahili repodan veya HTTP üzerinden paket kurma (`minPak install <paket>`) ve kaldırma (`minPak remove <paket>`).

---

## 📊 5. Görev Yöneticisi (Task Manager)
- Gerçek zamanlı CPU kullanım grafiği (dalgalanma monitörü).
- Çok çekirdekli (SMP) per-core CPU kullanım çubukları.
- Fiziksel bellek (PMM) doluluk çubuğu, kullanılan/boş RAM miktarı.
- Aktif süreçler tablosu, PID listesi ve seçili süreci sonlandırma (`Kill`).
- Hızlı "Program Aç" başlatma menüsü.

---

## ⌨️ 6. Komut İstemi (MinShell)
- Etkileşimli kabuk deneyimi: akıllı sekme tamamlama (`Tab`), komut geçmişi (Yukarı/Aşağı oklar).
- Dosya yönetimi: `ls`, `cd`, `cat`, `touch`, `write`, `mkdir`, `rm`, `pwd`.
- Sistem araçları: `mem`, `ps`, `uptime`, `date`, `uname`, `whoami`, `neofetch`.
- Ağ komutları: `ipconfig`, `ping`, `dns`, `curl`.
- Disk biçimlendirme: `format <fat32|ext4|exfat|ext2> <disk_no>`.

---

## 🧮 7. Hesap Makinesi (Calculator)
- Klavyeyle veya grafik düğmelerle giriş yapılabilen matematiksel ifade hesaplayıcı.
- Dört işlem (`+`, `-`, `*`, `/`) ve 128-bit sabit nokta aritmetiği.
- Altı basamağa kadar ondalık hassasiyet, `Backspace` ve `Esc` ile temizleme.

---

## 🎨 8. Çizim Tahtası (Paint)
- Piksel tabanlı serbest çizim tuvali.
- 16 renkli palet ve dairesel silgi aracı.
- Fare basılı tutuldukça kesintisiz akıcı çizim ve 4096 adımlık geri alma geçmişi.
- Çizimleri doğrudan 24-bit BMP dosyası olarak `/root/Documents/cizim.bmp` konumuna kaydetme ve açma.

---

## 🖼️ 9. Resim Gösterici (Image Viewer)
- 24-bit `.bmp` formatındaki resimleri görüntüleme.
- `+` / `-` tuşları ve fare tekerleği ile yakınlaştırma / uzaklaştırma.
- Boyut, renk derinliği ve piksel çözünürlüğü gibi meta veri paneli.
- Resim yüklü değilken sevimli ASCII Sarman kedi maskotu önizlemesi.

---

## 🎵 10. Müzik Çalar (Music Player)
- Çalma listesi yönetimi ve parça seçimi.
- Intel HDA veya PC Speaker üzerinden 48 kHz stereo ses üretimi.
- Animasyonlu spektrum ekolayzerı ve ilerleme çubuğu.

---

## 🎬 11. Video Oynatıcı (Video Player)
- Canlı synthwave ufuk sahnesi, neon güneş tarama çizgileri.
- 3D perspektif grid yol ve siber araç simülasyonu.
- Donanım hızlandırmalı YUV/RGB çizim motoru.

---

## 🧊 12. 3D Gösterici (3D Viewer)
- Küp, silindir, küre ve piramit mesh modellerini tel kafes (wireframe) veya dolgulu gölgelendirme ile çizme.
- Fareyle sürükleyerek döndürme, yakınlaştırma ve otomatik döndürme modu.
- Arka yüz eleme (Back-face culling) ve derinlik sıralaması (Painter's algorithm).

---

## 💽 13. Kurulum Sihirbazı (Installer)
- Adım adım sabit diske minOs kurulum arayüzü.
- Disk bölme, FAT32 biçimlendirme ve VFS anlık görüntüsünü diske kopyalama.

---

## ⚙️ 14. Sistem Ayarları (Settings)
- 5 sekme: **Temel**, **Ekran**, **Ağ**, **Aygıtlar**, **Testler**.
- 5 masaüstü teması (Sarman, Gece, Daylight, Matrix, Deniz).
- Duvar kağıdı seçimi (Karbon doku, tema rengi, resimler).
- Ses düzeyi, klavye düzeni (TR-Q / EN-US), yazı tipi yakınlaştırma ve kalıcı `settings.cfg` kaydı.

---

## 🎛️ 15. Kontrol Paneli (Control Panel)
- CPU, bellek, çekirdek sürümü, çözünürlük ve çalışma süresi gibi canlı sistem bilgileri.
- Ağ, grafik, ses ve depolama sürücülerinin durum ve tanılama bilgileri.

---

## 🎲 16. Oyunlar (Games)
- Tek pencerede dama, Mayın Tarlası, satranç ve 8-top bilardo.
- Bilardoda gölgeli 3D toplar, nişan çizgisi, güç çubuğu ve basit AI.

---

## 🎯 17. FPS 3D Oyunu
- Fareyle bakış, WASD hareket, düşmanlar, radar ve silah HUD'ı.
- Sağlık, zırh ve cephane eşyaları toplanabilir; sağlık ve mermi göstergeleri oyun sırasında görünür.
- Son bölüm tamamlanınca zafer, can sıfırlanınca yenilgi paneli ve puan gösterilir; sonuç ekranından yeniden başlanabilir.
- Render bütçesi katmanlara bölünür; eksik karelerde duvar, düşman ve HUD çizimi korunur.
