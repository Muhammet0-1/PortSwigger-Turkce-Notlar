---
id: ps-b47
title: Target analyzer ve manual simulator çıktısını doğru kapsamda yorumlamak
tur: ders
seviye: orta
on_kosullar:
- B03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/target-analyzer
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/manual-simulator
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Target analyzer ve manual simulator çıktısını doğru kapsamda yorumlamak

## Hedef ve ön koşul

[B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) sonrasında planlama istatistiği, ağ trafiği ve zafiyet analizi arasındaki ayrımı açıklayabil. Target analyzer ve Manual simulator Professional engagement araçlarıdır. Bu notta ikisi de çalıştırılmadı; aşağıdaki küçük envanter tamamen sentetiktir.

## Analyzer elindeki haritayı sayar

Target analyzer mevcut site map içeriğindeki URL ve parametreleri değerlendirir. Parametre kabul etmeyen URL'leri static sınıfına ayırması, response'un sunucuda dinamik üretilmediği anlamına gelmez. [Target analyzer](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/target-analyzer). Araç, henüz keşfedilmemiş ekranların sayısını bilmez.

Özgün örnek haritada `/profil` parametresiz, `/arama?q=...` query'li, `/ayar` ise body alanlı olsun. Profil yanıtı cookie'ye göre farklı kullanıcı verisi gösterebilir; buna rağmen sınıflandırmanın parametre ölçütünde static olarak yer alabilir. “Static” kelimesini “her kullanıcı için değişmeyen dosya” diye çevirmek bu nedenle yanlış bir öğretim olur.

## Sayıdan iş yüküne geçiş ek varsayım ister

Haritada on URL görmek on eşit inceleme birimi olduğu anlamına gelmez. Bir endpoint çok adımlı ödeme durumunu, başka biri değişmeyen ikon dosyasını temsil edebilir. Parametre adı da semantik yetki modelini söylemez: iki farklı yerdeki `id`, farklı nesne ve tenant sınırlarına ait olabilir. Analyzer sayımı önceliklendirme için giriş sağlar; risk sonucunu otomatik üretmez.

Sentetik planlama tablosunda URL, kimlik bağlamı, durum değiştirme, hassas veri ve bilinen test açığı sütunları bulunsun. İlk iki endpoint aynı parametre sayısına sahip olsa bile bu sütunlar farklı emek gerektirebilir. Rapor, sayımların hangi tarihte ve hangi site map kapsamından alındığını yazarsa daha sonra yeni içerik eklendiğinde fark açıklanabilir.

## Simulator inceleme sonucu üretmez

Manual simulator seçili site map öğelerine düzensiz aralıklarla test benzeri trafik yollar; yanıtları zafiyet bulmak için analiz etmez. [Manual simulator](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/manual-simulator). Adındaki simulator sözcüğü ağsız olduğu anlamına gelmez. Çalışan süreç, tamamlanmış güvenlik incelemesi veya doğrulanmış bulgu yerine kullanılamaz.

Özgün karşıörnekte 300 istek üreten bir simulator kaydı ve 3 kontrollü karşılaştırma içeren bir inceleme notu olsun. İstek sayısı büyük olanın daha fazla güvenlik kanıtı taşıdığı sonucu çıkmaz. İkinci kayıtta hipotez, değişken ve kontrol varsa daha dar ama açıklanabilir bir sonuç vardır. Trafik hacmi ile bilgi kazanımı farklı ölçülerdir.

## Engagement menüsü tek eylem sınıfı değildir

Find references mevcut yanıt ilişkilerini araştırır; Schedule task ileride otomatik işler kurabilir; content discovery ve simulator trafik üretir. [Engagement araçları](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools). Aynı menüde bulunmaları aynı izin veya etkide olduklarını göstermez. Planlama sırasında her aracı “mevcut veriyi inceleme / yeni trafik / gelecekteki otomasyon” açısından ayırmak gerekir.

İyi kapanış cümlesi “eldeki haritada 10 URL sayıldı; yeni keşif yapılmadı; simulator çalıştırılmadı” gibi işlemin sınırını taşır. “Hedef analiz edildi” tek başına hangi işin bittiğini söylemez. Mevcut haritanın eksik olabileceği açık kaldığında sonraki kapsam kararı da daha doğru verilir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Parametresiz `/profil` static sınıfında. Kullanıcıya göre değişmez mi? Değişebilir; etiket burada parametre varlığına dayanır.
2. Simulator 300 istek üretti. 300 zafiyet kontrolü tamamlandı mı? Hayır; yanıtlar bulgu için analiz edilmez, trafik kanıtı başka şeydir.
3. Üç endpoint için kimlik, hassas veri ve state sütunları ekle. Aynı URL/parametre sayısının farklı iş yükleri yaratabildiğini açıklayan bir öncelik notu yaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Target analyzer](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/target-analyzer)
- [Manual testing simulator](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/manual-simulator)
- [Engagement tools](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/target-analyzer)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/manual-simulator)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools)
