# 🚀 Kurulum ve Çalıştırma Rehberi

minOs, hem sanal makinelerde (QEMU, VirtualBox, VMware) hem de gerçek bilgisayarlarda (PC / Laptop) doğrudan USB bellek üzerinden çalıştırılabilir.

---

## 🛠️ Ön Gereksinimler

Kaynak koddan derleme yapmak için geliştirme ortamınızda aşağıdaki bileşenlerin bulunması önerilir:

1. **Rust Nightly:**
   ```powershell
   rustup default nightly
   rustup component add rust-src
   ```
2. **QEMU Emülatörü:**
   - [QEMU Resmi İndirme](https://www.qemu.org/download/)
   - Windows için varsayılan yol: `C:\Program Files\qemu\qemu-system-x86_64.exe`
3. **ISO Oluşturma Aracı:**
   - Windows için: `oscdimg.exe` veya `xorriso`
   - Linux / macOS için: `xorriso`

---

## ⚡ 1. Tek Komutla Derleme ve Çalıştırma (`run.ps1`)

minOs, derleme (`cargo build`), ISO paketleme (`build_iso.ps1`) ve QEMU başlatma adımlarını otomatikleştiren güçlü bir PowerShell betiğine sahiptir:

```powershell
# Depoyu klonlayın
git clone https://github.com/tbagriyanik/minOs.git
cd minOs

# Derleyin ve QEMU ile başlatın
powershell -ExecutionPolicy Bypass -File .\run.ps1
```

### `run.ps1` Parametreleri ve Seçenekleri

| Parametre | Açıklama |
| :--- | :--- |
| *(varsayılan)* | Sürüm (release) profiliyle derler, ISO üretir ve varsayılan QEMU ayarlarıyla başlatır. |
| `-BuildOnly` | Yalnızca derleme yapar ve ISO oluşturur; QEMU'yu başlatmaz. |
| `-Debug` | Hata ayıklama sembolleriyle (debug profili) derler. |
| `-Memory <Boyut>` | Sanal makineye ayrılacak RAM miktarı (Örn: `-Memory 64M` veya `-Memory 4M`). |
| `-CpuCount <N>` | QEMU sanal çekirdek sayısı (Varsayılan: 2). |
| `-UsbDisks` | Test amaçlı FAT32 ve ISO9660 sanal USB sürücülerini ekler. |
| `-DiskImage <Yol>` | Harici sabit disk imajı bağlar (Örn: kurulum testi için qcow2 diski). |

---

## 💾 2. Fiziksel Bilgisayarda / Laptopta Çalıştırma (Live USB)

Üretilen `minos.iso` dosyası bir **hibrit ISO**'dur. Hem UEFI hem de Legacy BIOS sistemlerde doğrudan açılabilir:

1. `build_iso.ps1` betiğini çalıştırarak `minos.iso` dosyasını oluşturun:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\build_iso.ps1
   ```
2. ISO dosyasını bir USB belleğe yazdırın:
   - **Rufus (Windows):** USB belleğinizi seçin, `minos.iso` dosyasını yükleyin ve **DD İmajı** modunda yazdırın.
   - **Ventoy:** `minos.iso` dosyasını Ventoy yüklü USB belleğinizin içine kopyalayın.
   - **dd (Linux / macOS):**
     ```bash
     sudo dd if=minos.iso of=/dev/sdX bs=4M status=progress && sync
     ```
3. Bilgisayarınızı yeniden başlatıp Boot Menüsünden (`F12`, `F11`, `F8` veya `Esc`) USB belleğinizi seçin.
4. Limine önyükleme menüsünden ekran çözünürlüğünüzü seçerek minOs Masaüstüne giriş yapın.

---

## 💽 3. Sabit Diske Kalıcı Kurulum ("Tek Tıkla Kur")

minOs, işletim sistemini ATA sabit diskine veya sanal diske kalıcı olarak yükleyebilen yerleşik bir **Kurulum Sihirbazı** içerir:

1. Masaüstünde bulunan **Kurulum Sihirbazı** uygulamasını açın.
2. Hedef diski seçin (Örn: `Sürücü 0: ATA Sabit Disk`).
3. **Biçimlendir (FAT32)** düğmesine basarak diski biçimlendirin.
4. **Tek Tıkla Kur** düğmesine tıklayın:
   - Sistem işaret dosyaları (`MINOS.SYS`, `BENIOKU.TXT`), kullanıcı ayarları (`settings.cfg`) ve VFS sistem ağacı (`VFS.DAT`) diske yazılır.
   - Kurulum tamamlandıktan sonra minOs sabit diskten bağımsız olarak başlatılabilir.
