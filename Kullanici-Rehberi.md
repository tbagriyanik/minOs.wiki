# ⌨️ Kullanıcı Rehberi ve Kısayollar

Bu sayfa, minOs grafiksel masaüstü ortamını (MinGUI) ve komut istemcisini (MinShell) en verimli şekilde kullanmanız için ipuçları, klavye kısayolları ve komut referansını içerir.

---

## 🎮 Masaüstü Kısayolları ve Pencere Yönetimi

| Kısayol | İşlev |
| :--- | :--- |
| **`Alt + Tab`** | Açık pencereler arasında hızlı geçiş yapar (küçültülmüş pencereler dahil). |
| **`Shift + Alt + Tab`** | Pencereler arasında ters yönde geçiş yapar. |
| **`Win + D`** / **`Super + D`** | Tüm pencereleri simge durumuna küçülterek masaüstünü gösterir (tekrar basınca geri yükler). |
| **`Win + E`** / **`Super + E`** | Dosya Yöneticisi'ni doğrudan açar. |
| **`Win + M`** / **`Super + M`** | Açık olan tüm pencereleri küçültür. |
| **Pencereyi Tepeye Sürükleme (Snap)** | Başlık çubuğunu ekranın üst kenarına sürükleyip bırakınca pencere tam ekran (maximize) olur. |
| **Başlık Çubuğuna Çift Tıklama** | Pencereyi maksimize eder veya önceki boyutuna döndürür. |
| **Kenarlardan Yeniden Boyutlandırma** | Pencerelerin 4 kenarından ve köşelerinden fareyle tutarak boyutlandırabilirsiniz. |

---

## 📝 Not Defteri ve Metin Düzenleme Kısayolları

| Kısayol | İşlev |
| :--- | :--- |
| **`Ctrl + C`** | Seçili metni panoya (clipboard) kopyalar. |
| **`Ctrl + X`** | Seçili metni keser. |
| **`Ctrl + V`** | Panodaki metni imlecin bulunduğu konuma yapıştırır. |
| **`Ctrl + A`** | Belgedeki tüm metni seçer. |
| **`Ctrl + Z`** | Son yapılan düzenleme işlemini geri alır (Undo). |
| **`Ctrl + Y`** | Geri alınan işlemi yeniden uygular (Redo). |
| **`Home` / `End`** | İmleci satırın başına veya sonuna taşır. |
| **`Shift + Ok Tuşları`** | İmleci hareket ettirirken metin bloğunu seçer. |
| **`Delete`** | İmlecin sağındaki karakteri siler. |

---

## 💻 Komut İstemi (MinShell) Temel Komutları

### 1. Dosya ve Dizin İşlemleri
- `pwd`: Geçerli çalışma dizinini görüntüler.
- `ls [dizin]`: Dosya ve klasörleri boyutlarıyla listeler.
- `cd <dizin>`: Çalışma dizinini değiştirir (`cd ..`, `cd /`, `cd ~`).
- `cat <dosya>`: Metin dosyasının içeriğini terminalde okur.
- `touch <dosya>`: Yeni boş bir dosya oluşturur.
- `write <dosya> <metin>`: Dosyaya metin yazar.
- `mkdir <klasor>`: Yeni klasör oluşturur.
- `rm <hedef>`: Dosya veya klasör siler.

### 2. Sistem ve Donanım Bilgisi
- `mem`: Toplam ve boş bellek (KB) miktarını gösterir.
- `ps`: Aktif sistem süreçlerini listeler.
- `uptime`: Sistemin açık kalma süresini raporlar.
- `date`: CMOS gerçek zaman saatini (tarih/saat) görüntüler.
- `uname`: Çekirdek sürümü ve mimari bilgisini yazar.
- `whoami`: Aktif kullanıcı adını gösterir (`sarman (root)`).
- `theme`: Masaüstü temasını sıradaki temaya geçirir.
- `neofetch` / `fetch`: Renkli ASCII Sarman maskotuyla sistem özetini gösterir.

### 3. Ağ Araçları
- `ipconfig`: Ağ kartı IP, maske, ağ geçidi, DNS ve MAC adreslerini listeler.
- `ping <hedef_ip>`: Hedefe ICMP Echo paketleri gönderir.
- `dns <alan_adi>`: Alan adının IP karşılığını sorgular.
- `curl http://...`: Web adresinden içerik çeker.

### 4. Disk & Paket Komutları
- `disks` / `df`: Bağlı ATA, USB ve CD-ROM sürücülerini listeler.
- `format <fat32|ext4|exfat|ext2> <disk_no>`: Sabit diski belirtilen dosya sisteminde biçimlendirir.
- `minPak list`: Kurulu ikili paketleri listeler.
- `minPak search <kelime>`: Paket kataloğunda arama yapar.
- `minPak install <paket>`: Yeni paket kurar.
