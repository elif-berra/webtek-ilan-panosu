# Staj ve İş İlanı Panosu

- **Ad Soyad:** Elif Berra Bozkurt
- **Canlı Site (GitHub Pages):** https://elif-berra.github.io/webtek-ilan-panosu/

## Adımlar

- **Adım 0 – Depo ve Yayın:** `webtek-ilan-panosu` adında herkese açık bir GitHub deposu oluşturdum, yerel bilgisayarıma çekip ilk `index.html` dosyasıyla GitHub Pages yayınını başlattım.
- **Adım 1 – Anlamsal İskelet:** `header`, `nav`, `main`, `section` ve `footer` etiketleriyle sayfanın anlamsal HTML5 yapısını, bölüm içi bağlantıları ve ilanlar için `#durum` ile `#ilanlar` alanlarını kurdum.
- **Adım 2 – Başvuru Formu:** HTML5 doğrulama öznitelikleri (`required`, `email`, `url`, `pattern`, `title`) ve `label` bağlarıyla `#basvuru` formunu oluşturdum; `form.js` ile sayfa yenilenmeden bildirim gösterip formu sıfırladım.
- **Adım 3 – Tema:** `stil.css` dosyasında `:root` altında kişisel renk tonum (`--ton`) ve CSS özel değişkenleriyle sayfa temasını tanımladım.
- **Adım 4 – Duyarlı İlan Izgarası:** CSS Grid (`repeat(auto-fit, minmax(280px, 1fr))`) kullanarak ilan kartlarının dar ekranda tek sütun, geniş ekranda çok sütun dizilmesini sağladım.
- **Adım 5 – İlanları Veriden Üretmek:** `ilanlar.json` dosyasına iki yeni hayali ilan (`id: 9` ve `10`) ekledim; `app.js` içinde `fetch` yanıt kontrolünü ve JSON okuma adımını tamamlayarak kartları dinamik olarak listeledim.
- **Adım 6 – Süzgeç ve Arama:** Alan seçimi (`#alan`) ve büyük/küçük harf duyarsız metin araması (`#arama`) ekleyerek iki filtrenin birlikte çalışmasını ve sonuç yoksa `#durum` alanının boş duruma geçmesini sağladım.
- **Adım 7 – Başvuracaklarım:** Her karta `.basvur` düğmesi ve başlık yanına `#liste-sayisi` sayacı ekledim; seçilen ilan ID'lerini olay delegasyonu ile yönetip `localStorage` üzerinde `basvuracaklarim` anahtarıyla kalıcı hâle getirdim.
- **Adım 8 – Modüllere Bölmek:** Veri çekme işlemini `veri.js` dosyasına taşıyıp `export`/`import` yapısına geçtim ve `index.html` üzerinde `app.js` dosyasını `type="module"` ile bağladım.

## Yapay Zekâ Kullanımı

Adımları sırayla takip ederken hata ayıklama, CSS düzeni, Git komutlarının kontrolü ve kod mantığının açıklanması konularında yapay zekâdan destek aldım; eklediğim her parçayı inceleyip Live Server ve GitHub Pages üzerinden test ederek projeye dâhil ettim.