---
title: "Web Sitesi Hızı Neden Önemli? Core Web Vitals'ı Basitçe Anlamak"
sayfaBasligi: "Web Sitesi Hızı ve Core Web Vitals: Basit Anlatım"
description: "LCP, INP ve CLS ne demek, iyi değerler nedir, sitenizin hızını nasıl ölçer ve iyileştirirsiniz? Teknik terimler olmadan anlatıyorum."
pubDate: 2026-12-29
tags: ["Web performansı", "Core Web Vitals", "SEO"]
dil: tr
kapak: "/yazi-gorselleri/web-sitesi-hizi-core-web-vitals/kapak.jpg"
kapakAlt: "İbresi yeşil bölgede duran hız göstergesi ve üç ölçüm çubuğu çizimi"
---

Bir web sitesine girdiğinizde sayfa birkaç saniye boş kalıyorsa ne yaparsınız? Büyük ihtimalle geri tuşuna basar ve bir sonraki sonuca geçersiniz. Müşterileriniz de aynısını yapıyor. Site hızı yalnızca bir teknik ayrıntı değil; ziyaretçinin kalıp kalmayacağını, formu doldurup doldurmayacağını ve arama sonuçlarında nerede duracağınızı etkileyen bir konu.

Google, bir sayfanın kullanıcıya nasıl bir deneyim sunduğunu **Core Web Vitals** (Önemli Web Verileri) adını verdiği üç ölçütle değerlendiriyor. Bu yazıda bu ölçütleri teknik terimlere boğmadan anlatıyorum.

## Üç ölçüt, üç soru

### LCP: Sayfanın ana içeriği ne kadar sürede göründü?

**Largest Contentful Paint**, sayfadaki en büyük görsel ya da metin bloğunun ekranda belirdiği süredir. Ziyaretçinin "sayfa açıldı" dediği an gibi düşünebilirsiniz.

- İyi: **2,5 saniye** ya da daha az
- Geliştirilmeli: 2,5 ile 4 saniye arası
- Kötü: 4 saniyeden fazla

En sık nedeni, sıkıştırılmamış büyük görseller ve yavaş sunucudur.

### INP: Sayfa dokunuşlara ne kadar hızlı yanıt veriyor?

**Interaction to Next Paint**, ziyaretçi bir butona bastığında, menüyü açtığında ya da bir alana yazdığında sayfanın ne kadar sürede tepki verdiğini ölçer. Google, 2024'te eski ölçüt FID'nin yerine bunu getirdi.

- İyi: **200 milisaniye** ya da daha az
- Geliştirilmeli: 200 ile 500 milisaniye arası
- Kötü: 500 milisaniyeden fazla

Butona bastığınızda bir an hiçbir şey olmuyorsa sorun genellikle sayfaya yüklenen fazla JavaScript'tir: reklam betikleri, sohbet eklentileri, gereksiz kütüphaneler.

### CLS: Sayfa açılırken içerik yerinden oynuyor mu?

**Cumulative Layout Shift**, sayfa yüklenirken öğelerin beklenmedik biçimde kaymasını ölçer. Bir bağlantıya tam basacakken yukarıdan bir görsel yüklenip içeriği aşağı ittiğini ve yanlış yere bastığınızı hatırlayın.

- İyi: **0,1** ya da daha az
- Geliştirilmeli: 0,1 ile 0,25 arası
- Kötü: 0,25'ten fazla

Genellikle boyutu belirtilmemiş görseller, sonradan yüklenen reklam alanları ve yazı tiplerinin geç yüklenmesinden kaynaklanır.

## Hız neden bu kadar önemli?

- **Ziyaretçi sabırsız.** Özellikle telefonda, mobil veriyle gezinen biri yavaş bir sayfada uzun süre beklemez.
- **Dönüşümü etkiler.** Sayfa ne kadar akıcı çalışırsa ziyaretçinin aramaya, form doldurmaya ya da satın almaya ulaşması o kadar kolaylaşır.
- **Sıralamada rol oynar.** Google sayfa deneyimini sıralamada dikkate aldığını belirtiyor. Hız tek başına birinci sırayı getirmez, ama benzer içerikteki iki site arasında fark yaratabilir.
- **Güven verir.** Hızlı ve düzgün çalışan bir site, işletmenin de işini düzgün yaptığı izlenimini verir.

## Sitenizin hızını nasıl ölçersiniz?

İki ücretsiz araç yeterli:

- **PageSpeed Insights:** Sayfa adresinizi yazın; hem gerçek kullanıcılardan toplanan verileri (yeterli ziyaretçiniz varsa) hem de anlık test sonuçlarını, iyileştirme önerileriyle birlikte gösterir.
- **Google Search Console:** "Önemli Web Verileri" raporu, sitenizdeki hangi sayfaların iyi, hangilerinin geliştirilmesi gereken durumda olduğunu zaman içinde gösterir.

Testleri telefon sonuçlarına bakarak yorumlayın; masaüstü sonucu genellikle daha iyimserdir ve ziyaretçilerinizin çoğu muhtemelen telefondan geliyor.

## Sitenizi hızlandırmak için yapılabilecekler

### Görseller

- Fotoğrafları sitede göründükleri boyuta küçültün; ekranda 800 piksel genişliğinde görünen bir görsel için 4000 piksellik dosya yüklemeyin.
- WebP ya da AVIF gibi modern biçimleri kullanın. Aynı kalitede çok daha küçük dosya demektir.
- Sayfanın altında kalan görselleri "tembel yükleme" (lazy loading) ile ziyaretçi o bölüme gelince yükleyin.
- Görsellerin genişlik ve yükseklik değerlerini belirtin; bu, içeriğin kaymasını (CLS) önler.

### Betikler ve eklentiler

- Kullanmadığınız eklentileri ve takip kodlarını kaldırın. Her biri sayfayı biraz daha ağırlaştırır.
- Sohbet balonu ve harita gibi ağır öğeleri, ziyaretçi onlara ihtiyaç duyduğunda yükleyin.

### Sunucu ve önbellek

- Kaliteli bir barındırma hizmeti kullanın. Çok ucuz paylaşımlı sunucular sitenin ilk yanıtını geciktirebilir.
- İçerik dağıtım ağı (CDN) kullanarak dosyaların ziyaretçiye yakın bir sunucudan gelmesini sağlayın.
- Tarayıcı önbelleğini etkinleştirin; tekrar gelen ziyaretçi aynı dosyaları baştan indirmesin.

### Yazı tipleri

- Az sayıda yazı tipi ve kalınlık kullanın.
- Yazı tipi yüklenene kadar metnin sistem yazı tipiyle görünmesine izin verin; ziyaretçi boş ekran yerine okumaya başlasın.

## Mükemmel puan şart mı?

Hayır. PageSpeed Insights'ta 100 puan almak hedef değil; gerçek ziyaretçilerin sayfayı hızlı ve sorunsuz kullanabilmesi hedef. Üç ölçütün de "iyi" aralığında olması çoğu işletme için yeterlidir. Puanı birkaç puan artırmak için sitenin işlevinden ödün vermeyin.

Hız, bir siteyi en baştan doğru kurarak en kolay elde edilen özelliktir. Sonradan yamalarla hızlandırmaya çalışmak hem daha zor hem de daha masraflıdır. Yeni bir site yaptırırken hızı, tasarım kadar önemli bir gereksinim olarak isteyin.
