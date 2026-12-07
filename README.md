# Modern Zeybek Optik – Web Sitesi

Pamukkale/Denizli'deki Modern Zeybek Optik için tek sayfalık, statik (HTML + CSS) tanıtım sitesi. Ödeme veya veritabanı yok.

## Dosyalar
- `index.html` – sayfa (Ana Sayfa, Hizmetler, Hakkımızda, İletişim + canlı Google Haritası) ve SEO etiketleri
- `style.css` – stiller (renkler en üstteki `:root` içinde)
- `favicon.svg` – sekme ikonu
- `robots.txt`, `sitemap.xml` – arama motorları için
- `images/hero.jpg` + `.webp` – üst bölümün arka plan görseli (**geçici**)
- `images/dukkan.jpg` + `.webp` – hakkımızda görseli (**geçici**)
- `images/og-image.jpg` – WhatsApp/Facebook paylaşım önizlemesi (1200×630)

## Yayından önce yapılacaklar
1. **SITE-ADRESI'ni değiştirin.** `index.html`, `robots.txt` ve `sitemap.xml` içindeki her `SITE-ADRESI` ifadesini sitenin gerçek adresiyle değiştirin (sonunda `/` olmadan alan adı + yol), ör. `kullanici.github.io/optik-site`.
2. Gerçek fotoğrafları koyun: `images/hero.jpg` ve `images/dukkan.jpg` (aynı adla). WebP sürümlerini de yenileyin ya da silip `index.html`/`style.css` içindeki `.webp` satırlarını kaldırın.
3. Hakkımızda bölümündeki `[DÜKKANINIZI ANLATAN 1–2 CÜMLE]` alanını doldurun.

## SEO – sitede yapılanlar
- Başlık ve açıklama "Pamukkale / Denizli gözlükçü" aramalarına göre yazıldı.
- `Optician` tipinde Schema.org yerel işletme verisi: adres, telefon, konum, çalışma saatleri, hizmetler.
- Canonical, Open Graph ve Twitter paylaşım etiketleri, paylaşım görseli.
- Tek H1 (dükkan adı + konum içeriyor), sıralı başlık yapısı, açıklayıcı alt metinler.
- Hız: WebP görseller, üst görselin ön yüklenmesi, alttaki görselde lazy-load.

## SEO – sitenin dışında yapılacaklar (en etkilileri)
1. **Google Search Console**: siteyi ekleyin, doğrulayın ve `sitemap.xml`'i gönderin.
2. **Google İşletme Profili**: işletme profilinde "Web sitesi" alanına bu sitenin adresini yazın. Yerel aramalarda en büyük etkiyi bu yapar.
3. Profildeki ad, adres ve telefonun sitedekiyle birebir aynı kalmasına dikkat edin.
4. Mümkünse kendi alan adını alın (ör. modernzeybekoptik.com); GitHub Pages'e bağlanabilir.

## Yayınlama (GitHub Pages)
Repo → Settings → Pages → Branch: `main`, klasör: `/ (root)` → Save.
