# 🛠️ Geliştirici ve Katkı Rehberi

Bu rehber, minOs çekirdeğine kod katkısında bulunmak, yeni donanım sürücüleri eklemek veya masaüstü uygulamaları geliştirmek isteyen geliştiriciler için hazırlanmıştır.

---

## 📂 Kaynak Kod Dizin Yapısı

```
minos/
├── src/
│   ├── arch/x86_64/         # IDT, kesmeler, SMP, Ring 3 kullanıcı kipi
│   ├── boot/                # Limine istekleri, metin konsolu, zaman tabanı
│   ├── drivers/             # Donanım sürücüleri
│   │   ├── usb.rs           # xHCI PCI MMIO kontrolcüsü ve port yönetimi
│   │   ├── usb_hid.rs       # Yerel USB HID protokol ayrıştırıcısı
│   │   ├── usb_keyboard.rs  # Standart USB Boot klavye sürücüsü
│   │   ├── usb_mouse.rs     # USB fare ve mutlak tablet sürücüsü
│   │   ├── mouse.rs         # Fare durumu ve Tap-to-click jest motoru
│   │   ├── camera.rs        # UVC web kamera sürücüsü ve YUY2 dönüştürücü
│   │   ├── wifi.rs          # IEEE 802.11 Wi-Fi ve WPA2-PSK anahtar türetimi
│   │   ├── e1000.rs         # Intel Gigabit Ethernet kart sürücüsü
│   │   ├── netstack.rs      # ARP, IPv4, ICMP, UDP, TCP, DNS soket yığını
│   │   ├── tls.rs           # TLS 1.3 / TLS 1.2 istemcisi ve el sıkışma motoru
│   │   ├── crypto/          # SHA, HMAC, AES-GCM, ECC/ECDSA, RSA, X.509, kök CA deposu
│   │   ├── hda.rs & audio.rs# Intel HDA ve PC Speaker ses alt sistemi
│   │   └── ata.rs           # IDE/ATA disk okuyucu ve yazıcı
│   ├── gui/                 # MinGUI pencere yöneticisi, font ve tema motoru
│   ├── apps/                # 17 yerleşik masaüstü uygulaması
│   ├── fs/                  # Sanal dosya sistemi (VFS, TarFS, FAT32, Ext4/exFAT, Ext2)
│   ├── mm/                  # Fiziksel bellek (PMM) ve ELF yükleyici
│   └── main.rs              # Çekirdek giriş noktası (_start) ve olay döngüsü
├── tests/                   # Host tarafında çalışan birim testleri (`test_host.ps1`)
├── boot/                    # Limine önyükleyici yapılandırması (limine.conf)
├── build_iso.ps1            # Hibrit bootable ISO oluşturucu betik
├── run.ps1                  # Derle + ISO oluştur + QEMU başlat betiği
└── x86_64-minos.json        # Hedef mimari tanımlama dosyası
```

---

## 🧪 Birim Testleri (`test_host.ps1`)

minOs, donanımdan bağımsız çalışan saf mantık bileşenlerini (kriptografi, TLS el sıkışma hesaplamaları, JavaScript motoru, dosya sistemi algoritmaları, veri tipleri) host makinede test etmek için özel bir test harness'ına sahiptir:

```powershell
powershell -ExecutionPolicy Bypass -File .\test_host.ps1
```

Bu komut, host üzerindeki `cargo test` ile **575 kapsamlı birim testini** çalıştırıp doğrular (son doğrulama: 575 geçti, 0 başarısız).

Kod biçimini ve Clippy uyarılarını denetlemek için:

```powershell
cargo fmt -- --check
cargo clippy -- -D warnings
```

---

## 🏗️ Çekirdeği Derleme Komutları

### Geliştirme Kontrolü (Hızlı Sözdizimi Testi):
```powershell
cargo check --target x86_64-minos.json "-Zbuild-std=core,alloc" "-Zbuild-std-features=compiler-builtins-mem"
```

### Optimize Sürüm Derlemesi:
```powershell
powershell -ExecutionPolicy Bypass -File .\run.ps1 -BuildOnly
```

### Bootable ISO İmajı Üretimi:
```powershell
powershell -ExecutionPolicy Bypass -File .\build_iso.ps1
```
Üretilen dosya: `minos.iso` (~5.8 MB).

---

## 📝 Kodlama Standartları ve İlkeler
1. **Güvenli `no_std`:** Çekirdek kodunda standart kütüphane (`std`) kullanılamaz; sadece `core` ve `alloc` geçerlidir.
2. **Panik Güvenliği:** Donanım hatalarında paniklemek yerine zarif geri düşüş (fallback) stratejileri uygulanmalıdır (Örn: HDA yoksa PC Speaker, e1000 yoksa yerel mod).
3. **Bellek Sızıntısı Yok:** Tahsis edilen tüm tamponlar ve sayfa tabloları işlem bitiminde temizlenmelidir.
