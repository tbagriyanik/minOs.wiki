# 🗺️ Sürüm Geçmişi ve Yol Haritası

Bu sayfa, minOs'un başlangıcından günümüze kadarki sürüm notlarını ve geleceğe yönelik geliştirme planlarını içerir.

---

## 📌 Sürüm Notları

### 🐱 v1.7.0 (Ekim 2026 - Mevcut Sürüm)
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
- [ ] **TLS 1.3 ve ECDHE:** Modern şifreleme süitleri (X25519, ChaCha20-Poly1305) entegrasyonu.
- [ ] **Ses Karıştırıcı (Audio Mixer):** Birden fazla uygulamanın eşzamanlı ses çalabilmesi için yazılımsal PCM mikseri.
