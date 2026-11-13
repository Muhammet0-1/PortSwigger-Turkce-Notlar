---
id: ps-e02
title: Bambda BCheck Java check ve extension arasında seçim yapmak
tur: ders
seviye: orta
on_kosullar:
- B01
- B29
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp
- https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Community / Professional; özelliğe göre kısıtlar metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B01](../burp/ps-b01.md), [B29](../burp/ps-b29.md)

**Seviye:** orta  
**Edition:** Community / Professional; özelliğe göre kısıtlar metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Bambda BCheck Java check ve extension arasında seçim yapmak

## Hedef ve ön koşullar

[B01 - Ürün edition ve çalışma bağlamını seçmek](../burp/ps-b01.md) ve [B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](../burp/ps-b29.md) sonrasında aynı “küçük kod” ifadesinin farklı yürütme bağlamlarını gizlediğini açıkla. Amaç en çok API çağrısını kullanmak değil, yapılacak işin sınırını doğru seçmektir. Java temeli için değişken, koşul, fonksiyon ve exception kavramları gerekir.

## Dört bağlamı ayır

Bambdas arayüz içindeki Java parçalarıyla filtre, kolon, match/replace ve custom action gibi işleri özelleştirir. Custom scan checks Scanner'a Java veya BCheck ile kontrol ekler. Tam extension ise UI ve araçlarla daha kapsamlı bütünleşir. [Extending Burp](https://portswigger.net/burp/documentation/desktop/extend-burp). Seçenekler bir gelişmişlik sıralaması değil, farklı çalışma bağlamlarıdır.

| Özgün ihtiyaç | Uygun başlangıç | Sonucun niteliği |
|---|---|---|
| Var olan tabloda belirli satırları görmek | View filter Bambda | Görüntüleme kararı |
| Elle seçili değeri bir kez decode etmek | Custom action veya yerel panel | Veri dönüşümü |
| Yanıtta beklenen işareti kontrol etmek | Pasif custom check | Bağlamı sınırlı gözlem |
| Kendi arayüzünü ve yaşam döngüsünü yönetmek | Montoya extension | Uzun ömürlü uygulama bileşeni |

Bu tablo bir izin listesi değildir. Örneğin “filtre” olarak adlandırılmış kod başka işlem de yapabilir; kod gövdesi incelenmeden adına güvenilmez. Dönüşüm sonucunun editöre yazılması ile hedefe gönderilmesi ayrı eylemlerdir.

## Edition etiketi nerede değişiyor

Bambda genel sayfası Community/Professional etiketli olsa da custom columns, custom actions, match/replace scriptleri ve custom scan checks bölümleri Professional olarak işaretlidir. [Bambdas](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas). Bir sayfanın üst başlığını bütün alt özelliklere taşımak yanlış lisans beklentisi yaratır.

Özgün öğrenci senaryosunda Community kullanan kişi yalnız tablo filtresi arıyor; Professional custom action öğreticisini izleyip ilgili düğmeyi bulamıyor. İlk teşhis “kurulum bozuk” değildir: kullanılan özellik, edition ve sürüm kaydedilir. DAST'ta BCheck yönetimi de masaüstü Bambda ekranıyla aynı arayüz varsayılmaz.

## Kodun yetkisi dosya boyutundan çıkmaz

Bambdas arbitrary code çalıştırabilir. Küçük bir script veri kaydedebilir, dış çağrı veya başka işlem içerebilir; kaynağı inceleme gereksinimi tam extension'a özgü değildir. Bu ders herhangi bir script import etmez. [Bambda güven notu](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas).

AP07 tasarımında bağımsız çekirdek yalnız metin alıp metin veya özet döndürür; Burp adaptörü UI kaydını yapar. Bu ayrım, her birim testinde Burp başlatmadan dönüşümün doğruluğunu sınamayı sağlar. Eklentinin çalışması için API yetkisinin bulunması, her yetkiyi kullanması gerektiği anlamına gelmez.

## Modern ve legacy yolu karıştırma

Güncel extension belgeleri Java/Montoya'yı önerir; Jython/JRuby yolu legacy Extender API'ye bağlıdır ve aktif bakımda değildir. [Creating extensions](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating#choosing-a-language). Python dersindeki Python 3 kodunu Jython alanına doğrudan taşımak bu nedenle dil/runtime varsayım hatasıdır.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Tabloyu gizlemek için Scanner check gerekir mi? Hayır; view filter ihtiyacı ile bulgu üretme ihtiyacı farklıdır.
2. On satırlık Bambda güvenilir mi? Uzunluk yetki veya güven ölçüsü değildir; veri akışı ve yan etkiler incelenir.
3. Tablodaki dört işe giriş, çıktı, yan etki ve edition sütunları ekle. Bu sütunlar aynı dönüşümü gereksiz network veya scanner yetkisiyle bağlamayı önler.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Extending Burp](https://portswigger.net/burp/documentation/desktop/extend-burp)
- [Bambdas](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas)
- [Creating Burp extensions](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating)
