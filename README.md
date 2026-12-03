# Hareket Yayını

Kameranla vücudunu takip eder, hareketlerini 3D mankende gösterir ve arkadaşların başka bir evden canlı izler.

- `index.html`: yayıncı sayfası (sen açarsın)
- `izle.html`: izleyici sayfası (arkadaşın açar)
- `oyunlar.html`: kamera oyun alanı (Jarvis, tenis, meyve kes…)

## Güvenlik
- Kamera görüntün hiçbir yere gitmez. Sadece 33 eklemin konumu paylaşılır.
- Bağlantı iki bilgisayar arasında doğrudan ve şifreli kurulur (WebRTC). PeerJS'in ücretsiz sunucusu sadece iki tarafı tanıştırır, hareket verisini görmez.
- İzlemek için oda kodu ve PIN gerekir. Çok sayıda yanlış PIN denemesi engellenir. Yayıncı istediği izleyiciyi çıkarabilir.

## Yayınlama (GitHub Pages, ücretsiz)
1. github.com'da giriş yap. Sağ üstteki **+** → **New repository**. Adı `hareket-yayini` olsun, **Public** seç, **Create repository**'ye bas.
2. Açılan sayfada **uploading an existing file** linkine tıkla. `index.html`, `izle.html`, `oyunlar.html` ve `README.md` dosyalarını sürükleyip bırak, **Commit changes**'e bas.
3. **Settings** → soldan **Pages** → *Branch* olarak `main` ve `/ (root)` seç → **Save**.
4. 1–2 dakika sonra siten açılır: `https://KULLANICI-ADIN.github.io/hareket-yayini/`

## Kullanım
1. Siteyi aç, **Kamerayı başlat**'a bas. Kameradan 2–3 m uzaklaş ve bir kere **T-pozuyla kalibre et**.
2. Adını yaz, **Yayını başlat**'a bas, ardından **Davet mesajını kopyala** ve arkadaşına gönder.
3. Arkadaşın linki açar, PIN'i girer ve seni canlı izler. 👏 gibi tepki emojileri senin ekranına düşer.
