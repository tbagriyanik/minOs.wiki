# 🌐 Ağ ve İnternet Mimarisi

minOs, donanım seviyesinden uygulama katmanına kadar tamamen sıfırdan Rust (`no_std`) ile yazılmış bağımsız bir ağ yığınına (`netstack`) sahiptir.

---

## 🏛️ Ağ Yığını Katmanları

```
+-------------------------------------------------------------+
|    Uygulama Katmanı: Web Tarayıcısı, curl, ping, dns        |
+-------------------------------------------------------------+
|    Güvenlik: TLS 1.2 (RSA-AES-128-GCM-SHA256, PRF, X.509)  |
+-------------------------------------------------------------+
|    Soket API: TCP Durum Makinesi, UDP Soketleri, DNS Çözüm. |
+-------------------------------------------------------------+
|    Ağ Katmanı: IPv4, ICMP Echo (Ping), ARP Tablosu, DHCP    |
+-------------------------------------------------------------+
|    Bağlantı Katmanı: Ethernet II Çerçeveleme (MAC Adresleme)|
+-------------------------------------------------------------+
|    Fiziksel Sürücü: Intel 82540EM (e1000) PCIe/PCI & Wi-Fi  |
+-------------------------------------------------------------+
```

---

## 🔌 Desteklenen Protokoller

### 1. Donanım Arayüzü: Intel e1000 & Wi-Fi
- **Intel 82540EM (e1000):** PCI MMIO üzerinden doğrudan TX ve RX ring tanımlayıcılarıyla DMA tabanlı paket gönderimi ve alımı.
- **IEEE 802.11 Wi-Fi:** 802.11 MAC çerçeveleme ve WPA2-PSK (AES-CCMP) anahtar türetimi.

### 2. ARP (Address Resolution Protocol)
- IP adreslerini MAC adreslerine dönüştürmek için dinamik ARP tablosu ve ARP Request/Reply paketleri.
- Ağ geçidi (Gateway) için otomatik MAC çözümlemesi ve yerel ağ dışındaki paketler için yönlendirme.

### 3. IPv4 & ICMP
- IPv4 paketleme, başlık sağlama toplamı (checksum) hesaplama ve doğrulaması.
- ICMP Echo Request / Reply desteği (`ping <ip>` komutu ve tarayıcı ağ sınaması).

### 4. DHCP (Dynamic Host Configuration Protocol)
- Açılışta yerel ağdan otomatik IP, Ağ Geçidi (Gateway) ve DNS sunucusu adresi alma.

### 5. DNS (Domain Name System - RFC 1035)
- Alan adlarını (`example.com`, `httpforever.com`) IPv4 adreslerine çözümleme.
- UDP port 53 üzerinden A kaydı sorguları, etiket (label) ve sıkıştırılmış işaretçi (`0xC0`) desteği.

### 6. TCP (Transmission Control Protocol)
- 3 yönlü el sıkışma (SYN -> SYN-ACK -> ACK), sıra/onay numarası takibi.
- 64 KB dinamik TCP alma tamponu (`TCP_DATA`).
- Bağlantı sonlandırma (FIN/ACK ve RST paketleri).

### 7. HTTP/1.1 İstemcisi
- `GET` ve `POST` metodları.
- `Host:`, `User-Agent: minOs/1.5`, `Connection: close`, `Content-Length:` başlıkları.
- **Parçalı Gönderim Çözümleme:** `Transfer-Encoding: chunked` yanıtlarını yerinde çözerek temiz içeriğe dönüştürme.
- **HTTP 3xx Yönlendirme:** 301, 302, 303, 307, 308 durum kodları ve `Location:` başlığı takibi.
- **Çerez Yönetimi:** `Set-Cookie:` başlıklarının saklanması ve sonraki isteklerde `Cookie:` olarak gönderilmesi.

### 8. TLS 1.2 (HTTPS Şifreleme)
- Kripto ilkelleri (`src/drivers/crypto/`): SHA-256, HMAC-SHA256, AES-128-GCM, RSA + PKCS#1 v1.5.
- TLS 1.2 El Sıkışması:
  1. `ClientHello` (SNI sunucu adı uzantısıyla)
  2. `ServerHello` + `Certificate` (X.509 ayrıştırma) + `ServerHelloDone`
  3. `ClientKeyExchange` (RSA ile şifrelenmiş pre-master secret)
  4. `ChangeCipherSpec` + `Finished` (doğrulama)
  5. Şifreli `Application Data` (AES-128-GCM ile şifreleme/çözme).

---

## 🛠️ Ağ Komutları (MinShell)

| Komut | Örnek | Açıklama |
| :--- | :--- | :--- |
| `ipconfig` | `ipconfig` | IP, Maske, Gateway, DNS ve MAC adreslerini görüntüler. |
| `ping` | `ping 10.0.2.2` | Hedefe ICMP paketleri gönderir ve yanıt süresini ölçer. |
| `dns` | `dns httpforever.com` | Alan adının IP karşılığını sorgular. |
| `curl` | `curl http://httpforever.com/` | Belirtilen HTTP adresinden içerik indirip ekrana basar. |
