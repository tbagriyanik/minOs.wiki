# 💾 Dosya Sistemleri ve Depolama Mimarisi

minOs, hem sanal bellek tabanlı dosya sistemlerini hem de fiziksel/sanal blok depolama cihazlarını (ATA, USB, CD-ROM) destekleyen modüler bir **Sanal Dosya Sistemi (VFS)** katmanına sahiptir.

---

## 📂 Dosya Sistemi Desteği

| Dosya Sistemi | Destek Durumu | Açıklama |
| :--- | :--- | :--- |
| **VFS (Sanal Dosya Sistemi)** | Tam (r/w) | Tüm dizin ağacının, izinlerin ve dosya düğümlerinin yönetildiği soyutlama katmanı. |
| **TarFS** | Salt Okunur (r/o) | ISO içindeki gömülü sistem arşivini açılışta belleğe yükleyen arşiv dosya sistemi. |
| **FAT32** | Tam (r/w/format) | USB bellekler ve sabit disk bölümleri için okuma, yazma, dosya silme ve biçimlendirme (`mkfs.fat32`). |
| **Ext2 (Linux)** | Tam (r/w) | Standart Linux Ext2 bölümlerini okuma, yeni dosya/dizin oluşturma ve yazma. |
| **Ext4** | Biçimlendirme (mkfs) | Diski Ext4 uyumlu blok ve inode yapısıyla sıfırdan biçimlendirme desteği. |
| **exFAT** | Biçimlendirme (mkfs) | Büyük boyutlu diskler için exFAT dosya sistemi yapısı oluşturma. |
| **ISO9660** | Salt Okunur (r/o) | Standart ATAPI ve sanal CD-ROM imajı okuyucusu. |

---

## 🗄️ Dizin Yapısı ve Hiyerarşi

minOs, UNIX benzeri kök tabanlı (`/`) bir dosya hiyerarşisi kullanır:

```
/
├── bin/          # Çalıştırılabilir ELF ikilileri ve minPak paketleri
├── root/         # Sistem yöneticisi (sarman) ev dizini
│   ├── Documents/# Kullanıcı belgeleri, cizim.bmp ve notlar
│   ├── Desktop/  # Masaüstünde görüntülenen simgeler ve kısayollar
│   └── Trash/    # Geri Dönüşüm Kutusu (silinen dosyalar)
├── media/        # Harici depolama aygıtları
│   ├── cdrom/    # Bağlanan CD/ISO içeriği
│   └── usb0/     # Bağlanan FAT32 USB bellek içeriği
├── etc/          # Yapılandırma dosyaları (settings.cfg)
└── var/          # Sistem günlükleri ve geçici dosyalar
```

---

## 🔄 Oturum Kalıcılığı (`VFS.DAT`)

Live CD veya sanal disk üzerinde çalışırken yapılan dosya/klasör değişiklikleri, ayarlar ve masaüstü düzenlemeleri anlık görüntü (snapshot) motoru ile `VFS.DAT` formatında serileştirilebilir. Sistem bir sonraki açılışta bu anlık görüntüyü okuyarak oturumu kaldığı yerden devam ettirir.

---

## 💽 Bölümleme Tabloları (MBR & GPT)

minOs, hem klasik **Master Boot Record (MBR)** hem de modern **GUID Partition Table (GPT)** bölümleme şemalarını ayrıştırabilir:
- MBR 64 baytlık bölüm tablosu, aktif boot bayrağı ve LBA sektör aralıkları.
- GPT 512 baytlık başlık (header) doğrulaması, CRC32 sağlama toplamı ve 128 girdilik bölüm dizisi.
