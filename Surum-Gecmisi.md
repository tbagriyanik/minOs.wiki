# 🗺️ Sürüm Geçmişi ve Yol Haritası

Bu sayfa, minOs'un başlangıcından günümüze kadarki sürüm notlarını ve geleceğe yönelik geliştirme planlarını içerir.

---

## 📌 Sürüm Notları

### 🐱 v2.7.0 (Kasım 2026 - Güncel)
- **FPS oyunu:** Yenilenmiş başlangıç/sonuç paneli, can-cephane HUD'ı, sağlık/zırh/cephane toplayıcıları ve zafer/yenilgi akışı; sonuç ekranı puan gösterir ve yeniden başlatır.
- **Oyunlar:** Dama, Mayın Tarlası ve satranca 8-top bilardo eklendi; gölgeli 3D top çizimi, nişan çizgisi, güç çubuğu ve basit AI.
- **Şehir Sürüş:** 72×72 şehir haritası, geri kamera, iyileştirilmiş sürüş kontrolleri ve derinlik testli ağaçlar.
- **Web Tarayıcısı:** Temel fare/dokunma DOM olayları, olay verileri ve olay dinleyicilerini kaldırma desteği.
- **Doğrulama:** 575 host testi geçti; `cargo clippy -- -D warnings` uyarısız.

### 🐱 v2.1.0 (Ekim 2026)
- **🔐 TLS 1.3 HTTPS El Sıkışması Tamamlandı:** Tarayıcının `https://` bağlantıları TLS 1.3 el sıkışmasını uçtan uca tamamlayıp şifreli HTTP yanıtını işleyebilir. RFC 8446'ya uygun üç kritik düzeltme yapıldı:
  - **AAD uzunluğu (§5.2):** Şifreli kayıtların Ek Kimlik Doğrulama Verisi tam olarak 5 bayt olarak hesaplanır.
  - **Finished anahtar türetimi (§4.4.4):** `finished_key`, `server/client_hs_traffic_secret` üzerinden doğrudan türetilir.
  - **`close_notify` zarif kapanış (§6.1):** Alert 0 artık fatal hata değildir; `peer_closed` durumu ile aynı kayıttaki uygulama verisi korunur.
- **🌐 Tarayıcı Sayfa İndirme ve HTML Entegrasyonu:** İndirilen sayfalar `/root/Downloads/*.html` olarak kaydedilir; Dosya Yöneticisinde `.html`/`.htm`/`.xhtml`/`.url` dosyalarına çift tıklanınca tarayıcıda açılır.
- **🐾 Tarayıcı Demo Sayfaları:** `minos://demo`, `minos://demo-img` ve `minos://demo-video` çevrimdışı HTML/CSS/video örnek sayfaları.
- **Genişletilmiş Kripto & Sertifika Güveni:** SHA-384/SHA-512 ve ECDSA (secp256r1) ilkelleri; X.509 zincir doğrulama (RFC 5280) ve Let's Encrypt ISRG Root X1/X2, Google Trust Services ve SSL.com kök CA deposu.
- **Genişletilmiş Ağ Desteği:** Realtek RTL8168/8169/8125, Broadcom BCM57xx, Intel I219-V ve VMware VMXNET3 sürücüleri; IPv6 çift yığın ve ICMPv6 (`ping6`).
- **Genişletilmiş Depolama & Donanım:** AHCI/SATA, NVMe, VirtIO-blk, SD/MMC; VirtIO-gpu, AMD Radeon ve NVIDIA GeForce 2D framebuffer desteği.
- **575 host testi** ile tüm mantık bileşenleri doğrulanır (son doğrulamada 575 geçti / 0 hata).

### 🐱 v1.7.0 (Ekim 2026)
- **Gelişmiş Donanım Desteği:**
  - Yerel xHCI USB HID Boot Protocol klavye ve fare/tablet sürücüleri.
  - Laptop dokunmatik yüzeylerinde dokunarak tıklama (**Tap-to-Click**) jest motoru.
  - UVC 1.1/1.5 Web Kamera sürücüsü ve YUY2 -> ARGB32 renk dönüştürücü.
  - IEEE 802.11 Wi-Fi çerçeveleme ve WPA2-PSK anahtar türetimi.
- **Web Tarayıcısı İyileştirmeleri:**
  - Sık Kullanılanlar / Yer İmleri Çubuğu (Bookmarks Bar).
  - `http://httpforever.com/` saf HTTP test sitesi birincil yer imi olarak eklendi.
  - `minos://bookmarks` ve zenginleştirilmiş `minos://cats` (KediWiki) sayfaları.
- **Bootloader & Tanılama:**
  - Canlı boot metin konsolunda okunabilir 45 ms satır gecikmesi.
  - Panik durumunda ekranda kalma (otomatik resetin engellenmesi).

### 🐱 v1.6.0 (Eylül 2026)
- **Kriptografi & TLS 1.2:**
  - Bağımsız RSA, AES-128-GCM, SHA-256, HMAC ve minimal X.509 ayrıştırıcı.
  - Tarayıcıda `https://` (port 443) şifreli web sayfalarını açabilme yeteneği.
- **UEFI Açılış Konsolu:** Erken tanılama logları ve hata yakalama.

### 🐱 v1.5.0 (Ağustos 2026)
- **Paket Yöneticisi (`minPak`):**
  - Depodan ikili ELF paketleri arama, indirme ve `/bin` altına kurma.
- **Gelişmiş Web Tarayıcısı:**
  - HTTP/1.1 chunked transfer decoding, 3xx yönlendirme takibi ve çerez yönetimi.
  - Çoklu dosya seçimi ve masaüstü çift yönlü sürükle-bırak.

### 🐱 v1.4.0 (Temmuz 2026)
- **Ring 3 Kullanıcı Kipi:** `int 0x80` sistem çağrıları ve kullanıcı alanı süreç izolasyonu.
- **Ext2 Dosya Sistemi:** Linux Ext2 bölümlerine okuma ve yazma desteği.

### 🐱 v1.0.0 (Ocak 2026)
- İlk kararlı sürüm: x86_64 Long Mode, Limine bootloader, MinGUI pencere yöneticisi ve temel uygulamalar.

---

## 🗺️ Gelecek Planları (Roadmap)

- [ ] **SATA AHCI Sürücüsü:** IDE PIO yerine modern SATA diskler için AHCI MMIO ve DMA aktarım desteği.
- [ ] **NVMe SSD Desteği:** PCIe tabanlı yüksek hızlı depolama aygıtları için temel NVMe kuyruk motoru.
- [ ] **I2C-HID Dokunmatik Yüzeyler:** Yeni nesil ultrabook'lardaki I2C veri yolu üzerinden bağlanan touchpad'ler.
- [ ] **TLS 1.3 ECDHE Genişletmesi:** X25519 anahtar değişimi ve ChaCha20-Poly1305 şifreleme süitlerinin eklenmesi.
- [ ] **Ses Karıştırıcı (Audio Mixer):** Birden fazla uygulamanın eşzamanlı ses çalabilmesi için yazılımsal PCM mikseri.
