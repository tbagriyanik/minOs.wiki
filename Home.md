# 🐱 minOs Wiki - Sarman Edition 

**minOs (Sarman Edition)**, modern x86_64 mimarisinde bare-metal çalışan, bağımsız ve sıfırdan Rust (`no_std`) ile geliştirilmiş 64-bit bir grafiksel işletim sistemidir. Yalnızca **4 MB RAM** ile tam fonksiyonel bir pencere yöneticisi, zengin uygulama paketi, TCP/IP ağ yığını, USB donanım desteği ve dosya sistemleri sunar.

Bu wiki, minOs'un mimarisi, kurulum adımları, donanım uyumluluğu, masaüstü uygulamaları ve geliştirici araçları hakkında kapsamlı başvuru kaynağıdır.

---

## ⚡ Hızlı Erişim ve Wiki Rehberi

| Bölüm | Açıklama |
| :--- | :--- |
| ℹ️ **[Hakkında & Mimari](Hakkinda)** | minOs tasarım felsefesi, bellek modeli, çekirdek yapısı ve masaüstü kompozitörü. |
| 🚀 **[Kurulum ve Çalıştırma](Kurulum-ve-Calistirma)** | QEMU emülatöründe çalıştırma, USB boot ortamı oluşturma ve diske kurulum. |
| 💻 **[Desteklenen Donanımlar](Desteklenen-Donanimlar)** | xHCI USB klavye/fare, PS/2 dokunmatik yüzey (tap-to-click), UVC kamera, e1000 Ethernet, Wi-Fi ve HDA ses. |
| 📦 **[Uygulamalar ve Araçlar](Uygulamalar)** | 17 yerleşik masaüstü uygulaması: Web Tarayıcısı, Dosya Yöneticisi, Oyunlar, FPS 3D ve diğerleri. |
| 🌐 **[Ağ ve İnternet](Ag-ve-Internet)** | TCP/IP yığını, DNS, HTTP/1.1, TLS 1.3 (HTTPS), soket API ve curl indirme aracı. |
| 💾 **[Dosya Sistemleri](Dosya-Sistemleri)** | VFS mimarisi, FAT32 okuma/yazma, Ext4/exFAT, Ext2 desteği, disk biçimlendirme ve ISO9660. |
| ⌨️ **[Kullanıcı Rehberi](Kullanici-Rehberi)** | Masaüstü kısayolları, pencereleri yönetme, temalar ve MinShell komut referansı. |
| 🛠️ **[Geliştirici Rehberi](Gelistirici-Rehberi)** | Kaynak koddan derleme, testleri çalıştırma (`test_host.ps1`) ve ISO üretimi. |
| 🗺️ **[Sürüm Geçmişi ve Yol Haritası](Surum-Gecmisi)** | v1.0'dan güncel v2.7.0'a sürüm notları ve gelecek planları. |
| ✨ **[v2.7.0 Yenilikleri](Yenilikler-v2.7.0)** | FPS oyunu, 8-top bilardo, Şehir Sürüş, tarayıcı olayları ve doğrulama durumu. |

---

## 🌟 Öne Çıkan Özellikler

1. **İnanılmaz Düşük Sistem Gereksinimi:**
   - Sadece **4 MB RAM** ve 64-bit CPU ile grafik masaüstü ortamı açılır.
   - ISO imaj boyutu ~5.8 MB, çekirdek ikilisi ~1.8 MB'tır.

2. **Tam Donanım Sürücüleri:**
   - **USB HID:** Yerel xHCI denetleyicisi üzerinden tak-çalıştır USB klavye ve fare/tablet desteği.
   - **Laptop Touchpad:** Mikrosaniye paket framing ve donanımsal dokunarak tıklama (Tap-to-Click) jestleri.
   - **Ağ:** Intel e1000 Gigabit NIC sürücüsü, tam IPv4/TCP/UDP soket yığını, DNS çözümleyici ve TLS 1.3 istemcisi.
   - **Ses & Multimedya:** Intel HDA (High Definition Audio) 48 kHz stereo ses ve UVC web kamerası desteği.

3. **Zengin Grafik Arayüzü (MinGUI):**
   - VESA / UEFI GOP 32-bit renkli doğrusal grafik arayüzü.
   - Çoklu pencereleme, pencereleri kenara/tepeye yaslama (Snap), `Alt+Tab` pencere geçişi.
   - 5 farklı masaüstü teması, gece ışığı modu, Türkçe/İngilizce dil seçeneği.

4. **17 Yerleşik Masaüstü Uygulaması:**
   - **Web Tarayıcısı:** Sık kullanılanlar (Bookmarks) çubuğu, `http://httpforever.com/` testi, HTML/DOM ayrıştırıcı, çerezler, yönlendirmeler ve TLS 1.3 HTTPS desteği.
   - **Dosya Yöneticisi:** Sürükle-bırak (Drag & Drop), çoklu dosya seçimi, kopyalama, kesme ve bağlama noktaları.
   - **Not Defteri:** Geri al/İleri al (`Ctrl+Z`/`Ctrl+Y`), metin seçimi, arama ve UTF-8 Türkçe desteği.
   - **Paket Yöneticisi (`minPak`):** Depodan paket arama, yerel/ağ üzerinden paket kurma.
   - **Terminal (MinShell):** Sekme tamamlama (`Tab`), komut geçmişi, dosya işlemleri ve ağ araçları (`ping`, `curl`, `dns`).
   - Ayrıca Oyunlar (dama, mayın tarlası, satranç ve 8-top bilardo), FPS 3D, Kontrol Paneli, Hesap Makinesi, Çizim Tahtası, Resim Gösterici, Müzik Çalar, Video Oynatıcı, 3D Gösterici, Görev Yöneticisi, Sistem Ayarları ve Kurulum Sihirbazı.

## 📊 Güncel doğrulama

- Host testleri: **575 geçti / 0 başarısız**.
- Rust kaynak toplamı: **214.823 fiziksel satır** (`target/` hariç).
- `cargo clippy -- -D warnings` uyarısız tamamlanır.

---

## 🚀 Hızlı Başlangıç (Tek Komutla Çalıştırma)

Sistemi Windows üzerinde derleyip QEMU ile başlatmak için:

```powershell
# Depoyu klonlayın
git clone https://github.com/tbagriyanik/minOs.git
cd minOs

# Tek komutla derleyin ve başlatın
powershell -ExecutionPolicy Bypass -File .\run.ps1
```

Ayrıntılı adımlar için **[Kurulum ve Çalıştırma Rehberi](Kurulum-ve-Calistirma)** sayfasına göz atabilirsiniz.
