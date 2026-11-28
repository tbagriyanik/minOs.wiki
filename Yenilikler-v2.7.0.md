# ✨ minOs v2.7.0 — Son Yenilikler

## FPS 3D Oyunu

- Başlangıç ve sonuç ekranları görev kartı düzeniyle yenilendi.
- Oyun sırasında can ve cephane HUD'ı görünür; sağlık, zırh ve cephane eşyaları toplanabilir.
- Son bölüm tamamlandığında zafer, can sıfırlandığında yenilgi durumu gösterilir. Sonuç paneli puanı gösterir ve yeniden başlatmaya izin verir.
- Render katmanları için ayrı zaman bütçeleri, yarım karelerde duvarların, düşmanların ve HUD'ın çizilmesini korur.

## Oyunlar ve Şehir Sürüş

- Oyunlar uygulamasına dama, Mayın Tarlası ve satrancın yanında 8-top bilardo eklendi. Bilardoda gölgeli 3D toplar, nişan çizgisi, güç çubuğu ve basit AI bulunur.
- Şehir Sürüş dünyası 72×72 hücreye genişletildi; sürüş ve geri vites ayarları, geri kamera görünümü ve derinlik testli ağaçlar eklendi.

## Web Tarayıcısı

- Temel fare ve dokunma girdileri DOM olaylarına dönüştürülür.
- Olay bağlamı temel alan/veri değerlerini taşır ve olay dinleyicileri kaldırılabilir.

## Doğrulama

- Host testleri: **575 geçti / 0 başarısız**.
- Kaynak sayımı: `target/` hariç **214.823 Rust satırı**.
- `cargo clippy -- -D warnings` ve `cargo fmt -- --check` başarılı.
