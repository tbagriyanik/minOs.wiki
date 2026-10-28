# 💻 Desteklenen Donanım Listesi (Hardware Support)

minOs, hem sanal makinelerde (QEMU, VirtualBox, VMware) hem de x86_64 mimarili gerçek bilgisayarlarda (PC / Laptop) bağımsız olarak çalışabilen geniş bir donanım sürücüsü yelpazesine sahiptir.

---

## 📋 Donanım Uyumluluk Matrisi

| Donanım Kategorisi | Desteklenen Standartlar ve Aygıtlar | Çekirdek Sürücü Modülü | Durum & Yetenekler |
| :--- | :--- | :--- | :--- |
| **İşlemci (CPU)** | x86_64 (Intel 64 / AMD64), SSE, SSE2, TSC, Local APIC | `src/arch/x86_64/` | 64-bit Long Mode, APIC timer altyapısı, tek/çok çekirdek desteği. |
| **Ekran & Grafik** | VESA / UEFI GOP Linear Framebuffer (32-bpp BGRA/ARGB), Bochs BGA | `src/drivers/video.rs`<br>`src/drivers/gpu.rs` | Donanımsal 64-bit hızlandırma (`rect_fill`, `bit_blit`), 800x600'den 1080p'ye dinamik çözünürlük desteği. |
| **USB Host Denetleyicileri** | xHCI (USB 3.0 / 3.1 / 3.2), EHCI (USB 2.0), UHCI (USB 1.1) | `src/drivers/usb.rs`<br>`src/drivers/usb_hid.rs` | PCI MMIO sürücüsü, DMA ring yönetimi, port sıfırlama/numaralandırma ve BIOS legacy handoff. |
| **USB Klavye** | Standart USB HID Boot Keyboard (6KRO) | `src/drivers/usb_keyboard.rs` | F1-F12, tüm harf/sayı tuşları, Numpad, modifier tuşları (Shift, Ctrl, Alt, AltGr, Win), TR-Q/EN-US layout ve medya tuşları. |
| **USB Fare & Tablet** | 3/5 Butonlu USB Fare, Kaydırma Tekerleği, USB Grafik Tablet | `src/drivers/usb_mouse.rs` | Göreceli hareket (dX/dY), dikey tekerlek ve QEMU `usb-tablet` mutlak koordinat (`0..32767`) doğrudan ekran eşlemesi. |
| **Laptop Dokunmatik Yüzey** | PS/2 AUX Touchpad, Synaptics uyumlu dokunmatik yüzeyler | `src/drivers/ps2.rs`<br>`src/drivers/mouse.rs` | 8 count/mm yüksek çözünürlük, 100 sample/sec örnekleme, mikrosaniye paket framing ve **Dokunarak Tıklama (Tap-to-Click)** jesti. |
| **USB Depolama** | USB Flash Bellek, Harici Diskler (Bulk-Only Transport - BOT) | `src/drivers/usb.rs`<br>`src/fs/diskfs.rs` | SCSI komut seti (`INQUIRY`, `READ 10`, `WRITE 10`), `/media/usb0` otomatik bağlama ve FAT32/Ext2 dosya sistemleri. |
| **Kamera (Webcam)** | UVC (USB Video Class 1.1 / 1.5, USB Class 0x0E) | `src/drivers/camera.rs` | VideoControl ve VideoStreaming arayüzleri, YUY2 (4:2:2) -> 32-bit ARGB renk dönüştürücü, sentetik test önizleme deseni. |
| **Kablolu Ağ (Ethernet)** | Intel 82540EM Gigabit Ethernet (e1000) PCIe/PCI | `src/drivers/e1000.rs`<br>`src/drivers/netstack.rs` | TX/RX ring tamponları, DMA aktarımı, ARP, IPv4, ICMP Ping, UDP, DHCP, DNS, TCP soket yığını, HTTP ve HTTPS (TLS 1.3 / TLS 1.2). |
| **Kablosuz Ağ (Wi-Fi)** | IEEE 802.11 b/g/n, WPA2-PSK (AES-CCMP) | `src/drivers/wifi.rs` | 802.11 MAC çerçeveleme (Beacon/Probe/Data), PBKDF2-HMAC-SHA256 ile PMK/PTK anahtar türetimi, kablosuz ağ tarama ve bağlanma. |
| **Ses Alt Sistemi** | Intel HDA (High Definition Audio), PC Speaker PWM | `src/drivers/hda.rs`<br>`src/drivers/audio.rs` | 64-bit BAR0 MMIO, DMA Position Buffer, 48 kHz stereo 16-bit PCM çalma ve otomatik PC Speaker frekans yedeği. |
| **Depolama (Disk/Sürücü)** | IDE / ATA PIO (Master & Slave), ATAPI CD-ROM | `src/drivers/ata.rs`<br>`src/fs/vfs.rs` | LBA28/LBA48 sektör okuma/yazma; VFS, FAT32 (r/w/format), Ext2 (r/w/format), Ext4 (format), exFAT (format) ve ISO9660 desteği. |
| **Sistem Saati (RTC)** | Motorola MC146818 uyumlu CMOS RTC | `src/drivers/rtc.rs` | Yıl, ay, gün, saat, dakika, saniye gerçek zaman saati, BCD/ikili format otomatik dönüşümü. |

---

## 🔍 Öne Çıkan Sürücü Yetenekleri

### 1. Yerel xHCI USB HID Yığını
minOs, BIOS/UEFI öykünmesine ihtiyaç duymadan xHCI denetleyicisi ile doğrudan MMIO üzerinden haberleşir. Klavye ve fare takıldığında olay döngüsünde anında algılanır ve PS/2 ile birleşik şekilde masaüstüne aktarılır.

### 2. Dokunmatik Yüzey (Touchpad) ve Tap-to-Click
Dizüstü bilgisayarlarda fiziksel tıklama tuşlarının yanı sıra yüzeye hafifçe dokunarak tıklama (**Tap-to-Click**) jesti yazılımsal durum makinesiyle desteklenir. Parmağın yüzeye temas süresi ve hareket mesafesi analiz edilerek sol tık üretilir.

### 3. Intel HDA Ses & PWM Speaker
Intel High Definition Audio denetleyicisi bulunursa 48 kHz 16-bit stereo ses DMA tamponları üzerinden aktarılır. HDA kartı bulunmayan eski sistemlerde veya sanal makinelerde anakart üzerindeki PC Speaker PWM yongası otomatik devreye girer.
