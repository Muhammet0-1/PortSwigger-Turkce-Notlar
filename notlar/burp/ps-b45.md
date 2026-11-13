---
id: ps-b45
title: Content discovery kapsamını özyineleme ve görev kuyruğuyla okumak
tur: ders
seviye: orta
on_kosullar:
- B03
- B23
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [B23](ps-b23.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Content discovery kapsamını özyineleme ve görev kuyruğuyla okumak

## Hedef ve ön koşul

[B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [B23 - Scanner görevini crawl audit ve izin kapsamına ayırmak](ps-b23.md) sonrasında keşif aracının kapsamını başlangıç adresi, ad üretimi, özyineleme ve ağ bütçesi olarak ayır. Engagement tools içindeki Content discovery Professional özelliğidir. Bu not bir belge ve tasarım çalışmasıdır; ad tahmini, crawling veya istek üretimi yapılmadı.

## Keşif adı pasif işlem anlamına gelmez

Content discovery ad tahmini, gezinme ve bulunan isimlerden türetme kullanır; session başlatılınca istek üretir. Yeni dizin/dosya, ayarlara göre yeni görevler doğurabilir. [Keşif kuyruğu](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery#control-tab). Bir kez başlatılan işin maliyeti yalnız başlangıçtaki kelime listesi uzunluğu değildir.

Özgün masa başı modelde iki dizin, üç isim gövdesi ve iki uzantı seçilmiş olsun. Basit çarpım en fazla on iki ilk birleşim fikri verir; bulunan alt dizinlerin, uzantısız kontrollerin ve crawler'ın yeni işleri bu kaba hesabın dışındadır. Gerçek ürünün tam istek sayısını bu çarpımdan tahmin ettiğimizi iddia etmiyoruz. Model, kuyruk büyümesinin neden ayrıca izlenmesi gerektiğini gösterir.

## Başlangıç dizini teknik sınırı ifade eder

Target ayarı başlangıç dizinini, dosya/dizin aramasını ve alt dizin derinliğini belirler. [Target](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery#target). Yetki belgesinde izinli host ve path ayrıca bulunmalıdır; araçta dizin yazmak kullanıcı izninin yerine geçmez. Eğitim örneğinde `.invalid` adresler yalnız kâğıt üstü sınır tanımıdır.

`https://egitim.invalid/uygulama/` için izin taslağı ve `/uygulama/rapor/` için dar keşif profili düşün. Keşfin daha dar olması kapsam açığıdır ama izni aşmaz. Tersine, izin rapor ile sınırlıyken uygulama kökünü seçmek teknik profili genişletir. Ayar gözden geçirmesi bu ilişkiyi başlatmadan önce görünür kılar; bu derste başlatma yoktur.

## Ad kaynağı kapsamın neden büyüdüğünü açıklar

Yerleşik ve özel listeler, sitede gözlenen isimler, türetmeler ve uzantı seçenekleri farklı arama uzayları yaratır. Crawler ve discovery için paralellikler ayrı ayarlanır. [Filenames ve engine](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery#filenames). İki thread sayısını tek bir toplam hız sınırı gibi yorumlamak doğru değildir; paralellik, zaman başına istek kotasıyla aynı ölçü değildir.

Özgün tasarımda `rapor2024` gözlemi yeni yıl isimleri için hipotez üretebilir; o isimlerin gerçekten var olduğunu göstermez. Tahmin edilen URL'yi envanterde doğrulanmış içerik gibi kaydetmemek gerekir. 200 dönen genel hata sayfası da gerçek kaynak varlığına otomatik kanıt değildir. Beklenen içerik ve olumsuz kontrol olmadan status code tek başına sınırlıdır.

## Ayrı site map ayrı ağ izolasyonu değildir

Discovery session kendi site map'ini tutar; ana site map'ten içerik kopyalama veya yeni bulguları oraya ekleme seçenekleri vardır. [Haritalar](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery#site-map-tab). Bu görünüm ayrımı hedefe giden trafiği izole etmez. Haritaya kopyalamak da aynı içeriği ikinci kez ağdan gözlemek değildir.

Kapanış kaydında yapılan istek, hata, kalan görev ve seçili profil birlikte yer alır. Kuyruğu durdurmak “bütün içerik bulundu” demek değildir. Açıkta kalan görevler sonraki yetkili çalışmanın kapsam açığını anlatır; sırf haritada görünmüyor diye içerik yok hükmü verilmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İlk liste küçük, toplam trafik kesin küçük mü? Hayır; türetme, özyineleme ve crawling yeni görevler ekleyebilir.
2. Tahmin edilen yol 200 döndü. Kaynak varlığı kesin mi? Genel hata/karşılama yanıtı olabilir; içerik ve kontrol karşılaştırması gerekir.
3. İzinli path, teknik başlangıç, derinlik, ad kaynakları ve kalan görev sütunlarıyla profil çiz. Bunlar hem yetki sınırını hem tamamlanmamış keşfi görünür kılar.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Content discovery](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery)
- [Engagement tools](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/content-discovery)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools)
