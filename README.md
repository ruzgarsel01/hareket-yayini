# Hareket Yayını

Kameranla vücudunu takip eder, hareketlerini 3D mankende gösterir ve arkadaşların başka bir evden canlı izler.

- `index.html`: yayıncı sayfası (sen açarsın)
- `izle.html`: izleyici sayfası (arkadaşın açar)
- `oyunlar.html`: kamera oyun alanı (Jarvis, tenis, meyve kes…)

## Güvenlik
- Kamera görüntün hiçbir yere gitmez. Sadece 33 eklemin konumu paylaşılır.
- Bütün veri **AES-256-GCM ile uçtan uca şifrelenir** (WebCrypto). Tanıştırma ve aktarma sunucuları dahil aradaki hiç kimse okuyamaz ya da değiştiremez.
- Anahtar, 256 bitlik rastgele bir sırla PIN'in birleşiminden PBKDF2-SHA256 (250 000 tur) ile türetilir. Sır davet linkinin `#` kısmında durur; tarayıcı bu kısmı hiçbir sunucuya göndermez. Link açıldıktan sonra sır adres çubuğundan silinir.
- **PIN ağdan hiç geçmez.** Her bağlantıda rastgele bir soru sorulur; sadece anahtarı bilen doğru cevap verebilir, eski mesajlar tekrar kullanılamaz.
- Her izleyiciyi tek tek onaylama, odayı kilitleme, izleyici çıkarma ve IP adresini gizleme (yalnızca aktarma sunucusu üzerinden bağlanma) seçenekleri var. Çok sayıda hatalı deneme engellenir.
- Her yayın yeni bir anahtarla başlar; yayın bitince eski link işe yaramaz.

## Yayınlama (GitHub Pages, ücretsiz)
1. github.com'da giriş yap. Sağ üstteki **+** → **New repository**. Adı `hareket-yayini` olsun, **Public** seç, **Create repository**'ye bas.
2. Açılan sayfada **uploading an existing file** linkine tıkla. `index.html`, `izle.html`, `oyunlar.html` ve `README.md` dosyalarını sürükleyip bırak, **Commit changes**'e bas.
3. **Settings** → soldan **Pages** → *Branch* olarak `main` ve `/ (root)` seç → **Save**.
4. 1–2 dakika sonra siten açılır: `https://KULLANICI-ADIN.github.io/hareket-yayini/`

## Kullanım
1. Siteyi aç, **Kamerayı başlat**'a bas. Kameradan 2–3 m uzaklaş ve bir kere **T-pozuyla kalibre et**.
2. Adını yaz ve **Yayını başlat**'a bas. **Davet linkini** mesajla gönder, **PIN'i** başka bir yoldan (ör. sesli) söyle.
3. Arkadaşın linki açar ve PIN'i girer. Sen onaylayınca seni canlı izlemeye başlar. 👏 gibi tepki emojileri senin ekranına düşer.
