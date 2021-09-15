# Title ve Description
* Title,Description ve Keyword tek bir sayfaya özgün olmalı, site içerisinde tekrar etmemelidir.

![](https://res.cloudinary.com/dh8vxifa0/image/upload/v1631368657/Screenshot_2_eywlmt.png)

_Örnek:_` <title> Çiçek Siparişi - Hemen Çiçek Gönder | Site İsmi </title>`

* Title 60 karakterden, Description ise 160 karakterden fazla olamamalıdır (Bununla ilgili Chrome Uzantıları mevcuttur)

`<head>`<br>
  `<title> Çikolata Sepeti Siparişi Ver - Hediye Gönder | Demo Site </title>` <br>
  `<meta name="description" content="Sevdiklerinizi mutlu etmek için en Güzel Hediye Çikolata Sepeti... Çikolata Sepeti Gönderin, Onu Özel Gününde Sevindirin. Aynı Gün Teslim Garantisi">` <br>
`<meta name="keyword" content="Çikolata Sepeti Siparişi"> `<br>
`</head>`

# SEO Dostu URL
* `https://www.domain.com/istanbul-cicek-siparisi` uygun bir URL örneğidir
* Title ve URL bütünlüğü olmalı
* Sade , temiz ve anlaşılır olmalı
* Hedef anahtar kelimeyi içermelidir
* Dinamik olmamalı (Urun Id vs... içermemeli)
* Sayfa içeriği ve Url uyumlu olmalı
* Anlamsız semboller içermemelidir
* Kelimeler `-` ile ayrılmalı ve  _Türkçe_ karakter kullanılmamalı
* `domain.com/kategori-adi/urun` veya `domain.com/kategori-adi/altkategori-adi/urun` şeklinde kullanılabilir (adidas-dragon-erkek-spor-ayakkabi ürün adı olarak kullanılabilir)

# SEO Uyumlu İçerik
* h1 etiketi 1 adet, h2 2 adet kullanılırsa iyi sonuçlar getirir.Diğer heading etiketleri 1 er adet kullanılabilir
* Önemli etiketler kalın itelik olarak belirtilmelidir
* Resimlerde alt ve title etiket kullanımı önemlidir
* Sayfa içerisinde video (iframe) kullanımı sayfaya değer kazandırır
* İçeriğin özgün olması en önemli kriterlerden biridir
* Link Tag'nın içeriği yönlendireceği sayfayla uyumlu olmalıdır (`<a href="sipariş linki">Sipariş Vermek İçin Tıklayınız</a>`)

# Resim Optimizasyonu
* Resmin boyutu 100 KB'ı geçmez ise sağlıklı olur
* Alt ve Title kullanımı önerilir
* Resim Optimizasyonu İçin [Kraken](https://kraken.io) ve [Tiny PNG](https://tinypng.com)  u kullanabiliriz
* WebP uzantılı resim kullanımı önerilir. [Webp Formatına Dönüştürmek İçin](https://ezgif.com/jpg-to-webp)
* Resim adının içeriğie uyumu da bizim için önemlidir

# Site İçi Linkleme
* Anasayfa içerisinden sitenin çoğu sayfasına ulaşılabilmek önemli bir kurgudur
* ScreamingFrog yazılımı sayesinde sitemizin linkleme kurgusunu görüntüleyebiliriz
* Site içerisinde en önemli sayfa ya da sayfalarımıza daha fazla backlink vermek bizleri iyi sonuçlara götürecektir (**_Link Juice_** adı verilir) 

# Keyword Density
* Belirlediğimiz keyword ü aşırı kullanmakta spam olarak algılanmaktadır.
* Anahtar kelime yoğunluğumz %2-%6 arasında kullanılmalıdır
* _**Seo Quake**_ (Chrome Extension) ile bu durumu test edebiliriz

# Code to Text
* Sayfada ne kadar içerik ne kadar kod var , bunun kontrolü de önemlidir
* İdeal **_Code to Text_** oranı %11-%25 arasında olmalıdır
* Code to Text oranını optimize etmek için site içerisinde gereksiz kod çağrımlarının önlenmesi gerekmektedir [Code To Text Control](https://smallseotools.com/code-to-text-ratio-checker)

# NoIndex & NoFollow
* Google Botlarının takip edip etmeyeceği sayfaları belirlememiz gerekir
* NoIndex ile işaretlediğimiz sayfaları _**sitemap.xml**_ den çıkartmamız gerekir
* `<meta name="robots" content="noindex,follow"/>` Bu içeriği index lemeyin ama içerisindeki linkleri takip edin anlamına gelir
* NoIndex yöntemini içeriği zayıf,kopya ve kalitesiz sayfalarımızda kullanabiliriz

# DoFollow & NoFollow
* Anchor tag larının default hali _**DoFollow**_ dur
* Kefil olmadığımız dışarıda ki web sitelerine NoFollow ibaresi eklememiz önemlidir
* `<a href="other url" rel="nofollow" >Link Description</a>` (**_DoFollow_** dersek kefil olmuş oluruz)

# Sitemap.xml & Robots.txt
* Sitemizin ana klasöründe bulunur (**_site.com/sitemap.xml_** ve **_site.com/robots.txt_** şeklinde)
* Sitemap sitemizinde hangi linklerin olduğunu Google botlarına bildirir. [Bu adresten sitemap oluşturabiliriz](xml-sitemap.com)
* Sitemap ın güncel tutulması önemlidir
* Google Search Console içerisinden sitemap.xml tanımlanması yapılmalıdır.
* Robots.txt ise Google Botlarının sitemizde taramasını istemediğimiz sayfaları belirtir
* `User-agent: *` bütün botlar sitemizi tarayabilir , `Disallow: url` bu url i tarama `Allow : url` bu adresi tarayabilirsiniz

# Canonical URL
* Google Botlarına orjinal sayfamızın hangisi olduğunu belirtmemizi sağlar. Google kopya içerikleri sevmez.
* `<link rel="canonocal" href="mysite.com" />` şeklinde kullanılır. Sayfanın orjinal halini temsil eden linki burada belirtmiş olduk

# Geçersiz URL Kaldırma
* `site:mysite.com` komutu ile indexlenmiş bütün sayfalarımızı görüntüleyebiliriz.
* Search Console içerisinden Coverage 'e tıklayarak ta indexlenen sayfaları görebiliriz
* Index in kalkmasını istediğimiz sayfayı **_noindex_** olarak belirlememiz gerekiyor
* Remove URLs Tool aracılığıyla indexlenmiş sayfanın index ini kaldırabiliriz (URL'i önbellekten temizle ve geçici olarak gizle seçeneğini seçmemiz gerekmektedir)

# Sosyal Medya İçin SEO
* Web sitemizin linkini sosyal mecralarda paylaştığımızda resim, açıklama gibi önizlemelerin çıkmasını istiyorsak bazı ayarları yapmamız gerekmektedir
* `og:title` içeriğin başlığı , `og:type` içeriğin tipi belirlenir , `og:image` resmin gözükmesi gibi etiketler kullanılır
* Whatsapp ta 300x200 lük resim kullanmak doğru olur
* Bu içerikler sayfaya özeldir
* `<meta property="og:title" content="Title Here"/>` şeklinde kullanılır. [Bu siteyi kullanabiliriz](https://webcode.tools/generators/open-graph)
* `<meta name="twitter:card" value="example"/>` şeklinde twitter özelinde kullanılabilir

# HTTP Durum Kodları
* `200 `Başarılı
* `301 `Taşındı
* `302 `Geçici Taşınma
* `404 `Bulunamadı
* `500 `Sunucu Hatası
* `503 `Kullanım Dışı

# Rich Snippets & Schema
## Google Sonuç Tipleri
### Zengin Cevapler
Örneğin Saat Kaç arama sonuçlarında direkt saati verir
### Bilgilendiri Grafikler
Sorduğumuz sorulara Google sayfaya yönlendirmeden cevap verebilir
### Zengin Sonuçlar
* Site içeriğiyle ilgili detaylı açıklama Google da gözükebilir (Ürünün Yıldızı gibi)
* Güncel Haberler,BreadCrumb lar, Kullanıcı yorumları ya da ürün rating'i, şirket bilgisi,etkinlik,SSS,arama çubuğu
* [Schema.org a uygun çalışmalar yapabilmek için](schema.org), sayfamıza ekleyeceğim script ile bunu gerçekleştirebiliriz.
* [Uygulama için bu sayfayı da kontrol edebiliriz](https://technicalseo.com/tools/schema-markup-generator)
### Featured Snippet
Siteye ait ekstra linklerin arama sonuçlarının altında çıkması (sitenin diğer sayfalarına giden URL olabilir)

# Featured Position
* Tablo,paragraf ve liste tipinde karşımıza çıkarlar
* Google arama sonuçlarında sitemizin linkinin yanında veya üstünde  içerik ile ilgili ekstra açıklamalar olur
* Bu konu Google nın insiyatifine kalmıştır yapabileceğimiz pek bir çalışma yoktur.

# AMP Uygulama
* Amaç mobil kullanıcılar için performans (açılış hızı) sağlamaktır
* Öncelikle [bu sayfada ki](https://www.ampproject.org/docs/get_started/create) yönergelerin yapılması gerekiyor
* Yapılan işlemlerin [bu sayfadan](https://search.google.com/search-console/amp) test edilmesi gerekiyor
* `<link rel="amphtml" href="amp url"/>` ile yönlendirme yapılması gerekiyor. (Eski versiyon linki **_Canonical_** ile belirtmemiz gerekiyor)
* Search Console a gidip URL denetim aracı fonsiyonunu kullanarak sayfamızı güncellememiz gerekiyor.Yeni url Sitemap a eklenmeli.
* Search Console dan AMP linkine giderek AMP olarak eklenmiş sayfalarımızı görüntüleyebiliriz

# Uluslararası SEO
* `<link rel="alternate" hreflang="tr" href="site.com"/>` sayfanın Türkçe versiyonu,`<link rel="alternate" hreflang="en" href="site.com/en/"/>` İngilizce versiyonu
* Birçok dile ait sayfalar mevcut ise örneğin Türkçe sayfanın head etiketi içerisinde diğer dillere yönlendiren link etiketleri olmalıdır (Yoksa kopya sayfa muamelesi görebilir)
* Önerilen URL yapısı _**site.com/de/**_ veya **_site.com/tr/_** gibi (Makale vs gibi seo uyumlu linklerde yine dile yönelik çevrim (translate) yapılmalıdır)
* Title-Descriptin-Keyword-Resim Alt ve title etikletler,menüler yerelleştirilmelidir
* Lokal IP adresleri kullanmak bir avantajdır (Nereye hizmet vereceksiniz ?)
* Backlink özelinde de yerel backlink eklenmesi gerekiyor