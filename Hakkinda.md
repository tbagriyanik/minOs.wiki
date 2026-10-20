# ℹ️ Hakkında ve Çekirdek Mimarisi

**minOs (Sarman Edition)**, modern bilgisayar mimarilerini anlamak, güvenli ve hafif bir işletim sistemi geliştirmek amacıyla tasarlanmış bağımsız bir projedir. Linux veya BSD türevi değildir; çekirdek, bellek yönetimi, sürücüler ve grafiksel pencere yöneticisi sıfırdan Rust (`no_std`) ile yazılmıştır.

---

## 🏗️ Temel Mimari Prensipleri

```
+-----------------------------------------------------------------+
|                  14 Yerleşik Masaüstü Uygulaması                |
|  (Tarayıcı, Dosya Yöneticisi, Not Defteri, minPak, Terminal...) |
+-----------------------------------------------------------------+
|                    MinGUI Pencere Yöneticisi                    |
|   (Pencereler, Kompozitör, Olay Kuyruğu, Font Atlası, Pano)     |
+-----------------------------------------------------------------+
|               Sanal Dosya Sistemi (VFS) & Soket API             |
|          (TarFS, FAT32, Ext2, TCP/UDP Soketleri, DNS)           |
+-----------------------------------------------------------------+
|                    Donanım Sürücüleri (Drivers)                 |
| (xHCI USB HID, Touchpad, Framebuffer, e1000, Wi-Fi, HDA, ATA)   |
+-----------------------------------------------------------------+
|              Çekirdek Çekirdeği (Kernel Core / Arch)            |
|       (Limine Boot, PMM, IDT, Kesmeler, Ring 3, Sayfalama)      |
+-----------------------------------------------------------------+
```

### 1. `no_std` ve Bağımsızlık
minOs, Rust standart kütüphanesine (`std`) bağımlı değildir. Yalnızca `core` ve çekirdek seviyesindeki dinamik bellek yöneticisi (`alloc`) kullanılır. C kütüphanesi (libc) veya harici bir runtime bulunmaz.

### 2. Önyükleme (Boot) Süreci: Limine v8
minOs, modern ve açık kaynaklı **Limine v8** önyükleyicisini kullanır.
- UEFI ve BIOS (El Torito hibrit ISO) desteği sunar.
- Çekirdek, Limine tarafından 64-bit Long Mode'da ve sanal adresleme açık olarak başlatılır.
- Bootloader; bellek haritasını (Memory Map), VESA/GOP framebuffer adresini, ACPI tablolarını ve SMP çekirdek bilgilerini çekirdeğe aktarır.

### 3. Bellek Yönetimi (Memory Management)
- **Fiziksel Bellek Yöneticisi (PMM):** Limine bellek haritasını tarayarak kullanılabilir RAM bloklarını bitmap tabanlı bir ayırıcı ile yönetir. Sayfa boyutu 4096 bayttır (4 KiB).
- **Yığın Ayırıcı (Heap Allocator):** Çekirdek içi dinamik bellek gereksinimleri (`Vec`, `String`, `Box`) için `linked_list_allocator` kullanılır.
- **Düşük Bellek Tüketimi:** Çekirdek, veri yapıları ve grafik arayüzü yalnızca 4 MB RAM bulunan ortamlarda dahi akıcı şekilde çalışacak şekilde optimize edilmiştir.

### 4. Kesme ve İstisna Yönetimi (IDT & PIC)
- x86_64 Kesme Tanımlayıcı Tablosu (IDT) çekirdek tarafından kurulur.
- Çift hata (`#DF`), Genel Koruma Hatası (`#GP`) ve Sayfa Hatası (`#PF`) gibi kritik işlemci istisnaları özel hata yakalayıcılarla karşılanır.
- Donanımsal IRQ'lar (PS/2 klavye, fare, RTC, e1000, timer) IDT vektörlerine eşlenir.

### 5. Ring 3 Kullanıcı Kipi ve Sistem Çağrıları (Syscalls)
- İşlemci Ring 0 (Çekirdek) ve Ring 3 (Kullanıcı Kipi) segmentasyonuna sahiptir.
- Kullanıcı alanındaki süreçler `int 0x80` yazılımsal kesmesi üzerinden çekirdek servislerini (`SYS_WRITE`, `SYS_GETPID`, `SYS_YIELD`) çağırır.
- Kullanıcı alanı için statik ELF64 ikili yükleyicisi (`src/mm/loader.rs`) mevcuttur.

### 6. Grafik Kompozitörü ve Yazı Tipleri (MinGUI)
- Doğrusal Framebuffer (32-bit ARGB) üzerinde 60 FPS hedefli çift tamponlama (double buffering) ve dirty-rect optimizasyonları uygulanır.
- SSE2 yönergeleriyle hızlandırılmış blok doldurma (`hw_accel_fill_rect`) ve kopyalama (`hw_accel_bit_blit`).
- Derleme aşamasında `fontdue` kütüphanesi ile TTF yazı tiplerinden (Inria Sans ve Geist Mono) yüksek kaliteli bitmap glif atlasları üretilir.
