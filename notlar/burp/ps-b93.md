---
id: ps-b93
title: ServiceNow action şemasında zorunlu alan ve mapping kopyası
tur: ders
seviye: orta
on_kosullar:
- B92
- B50
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B92](ps-b92.md), [B50](ps-b50.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# ServiceNow action şemasında zorunlu alan ve mapping kopyası

## Hedef ve ön koşul

[B92 - ServiceNow bağlantısında yeşil kontrol ile etkili yetkiyi ayırmak](ps-b92.md) ve [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) sonrasında action'ın hedef tablosunu, ticket alanlarını ve bağlantıdan aldığı değerleri ayır. Cloud/Self-hosted kaynaklarına dayalı ders; hiçbir action kaydedilmedi. Özgün örnekler yalnız alan sözleşmesini düşünmek içindir.

## Hedef tablo veri şeklinin parçasıdır

Action Task'tan türeyen tabloyu ve isteğe bağlı assignment group'u seçer; boş grup ServiceNow yönlendirmesine bırakılır. Reporter/impact/urgency bağlantıdan gelir; DAST'ta ayrı ServiceNow Priority girdisi yoktur. [Destination ve defaults](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go#choosing-the-destination).

Özgün tasarımda “Olay” ve “Değişiklik” iki ayrı iş nesnesi olsun. Aynı açıklama metnini kabul etmeleri aynı alan, yönlendirme ve yaşam döngüsü sözleşmesini paylaştıklarını göstermez. Birini seçmek yalnız listede farklı etiket göstermek değildir. Hedef sistemin veri modeli ticket'ın nasıl yorumlanacağını belirler.

Assignment group boşken belirli bir takımın seçilmiş olduğunu varsaymak da yanlış modeldir. Bunu deftere “ürünün/hizmetin atama kuralına bırakıldı” diye yaz. Böylece bir iş beklenmeyen ekibe düştüğünde DAST'ın açık seçimiyle dış sistemin kararını ayırabilirsin. Bu örnekte gerçek atama kuralı incelenmedi.

## Varsayılan ile özelleştirilmiş kopya farklı bağdır

Action mapping'i özelleştirilince bağlantının tüm mapping'inin yerini alır. Editörde Done, hiçbir hücre değişmese de customized durumunu korur; Use connection default yeniden mirasa döndürür. [Mapping davranışı](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go#overriding-the-mapping-for-an-action).

Özgün modelde bağlantının matrisi M olsun. A action'ı M'yi kullanıyor; B ise M'nin o anki kopyasını özelleştirilmiş olarak saklıyor. Başlangıçta A ile B aynı değerleri gösterir. Sonra bağlantı M2'ye geçince A'nın bağlılığı ile B'nin kopyası farklı beklenti üretir. Değer eşitliği, aynı kaynaktan güncel miras alındığının kanıtı değildir.

Bu konu B50'nin config birleşimiyle benzer bir soruyu sorar, fakat aynı merge kuralı değildir. Burada action mapping'inin bütün olarak değiştirilmesi anlatılır. Tek hücreyi düzenledim diye yalnız o hücrenin üstteki bütün gelecek değişiklikleri ezdiği varsayılmaz; diğer hücreler de aynı özelleştirilmiş matrisin parçasıdır.

## Alanı göstermemek alanın isteğe bağlı olduğunu kanıtlamaz

Action tip, seçim, uzunluk, tarih ve bağımlılık kontrolü yapar; date desteklenir, zorunlu date-time kolonunda action kaydedilemez. Bazı dictionary override/data policy gerekliliklerini okuyabilmek admin ister; bu rol yoksa zorunlu alan isteğe bağlı görünüp ticket daha sonra reddedilebilir. [Alanlar](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go#required-and-optional-fields), [metadata sınırı](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow#granting-the-admin-role-optional).

Özgün karşıörnekte editör üç zorunlu satır gösteriyor, dış sistem dördüncü alanı API politikasıyla zorunlu tutuyor olsun. Üç satırın dolması tam sözleşmenin karşılandığını kanıtlamaz. Burada sorun yalnız form doldurmak değil, hangi gerekliliklerin görülebildiğidir. Uygun teşhis, dış ret nedenini ve metadata okuma yetkisini karşılaştırır.

Admin erişimi geniştir; onu otomatik çözüm kabul etmiyoruz. Eğitimde iki ayrı karar vardır: gerekli alan değerinin nasıl sağlanacağı ve metadata'yı okuyacak kimliğin ne kadar yetki taşıyacağı. Bu kararlar kullanıcı ortamında değerlendirilmelidir. Bu not hiçbir hesaba rol eklemedi.

## Kaydedilme ile liste yenileme farklı olaylardır

Kaynak action kaydedilip listenin yenilenemediği ayrı durum mesajını açıklar. [Editör](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go#the-action-editor). Arayüzün eski liste göstermesi sunucuda hiç kayıt oluşmadığı anlamına gelmez.

Özgün olay sırası: kaydetme kabul edilir, liste okuması kesilir, kişi aynı action'ı tekrar kurmayı düşünür. İlk sorumuz yazmanın durumudur; bütün formu yeniden göndermek otomatik doğru sonraki adım sayılmaz. Bağlantı adı, action kimliği/adı, kaydetme sonucu ve son liste okuması ayrı tutulursa belirsizlik azalır.

Belge alan okuma hatalarının her nedenini tek başarı/başarısızlık sınıfına indirgemez. Kullanıcı rol eksikliği, tablo erişim reddi ve geçici lookup sorunu farklı koşullardır. “Eksik alan kontrolü varsa her durumda kaydedilir” veya “hiç kaydedilemez” gibi koşulsuz kural üretmiyoruz. Kaynağın anlattığı belirli aşama ve hata mesajı korunur.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. A/B mapping değerleri aynı. Bağlantı değişince ikisi de güncellenir mi? B kopyası customized ise aynı miras ilişkisi yoktur; durum da incelenir.
2. Formda bir alan required görünmüyor. Dış API'de isteğe bağlı mı? Metadata/policy görünürlüğü eksik olabilir; görünüm tek başına sözleşme kanıtı değildir.
3. M→M2 değişimi için iki sütunlu tablo yaz. A'ya connection default, B'ye customized kopya kaynağını ekle; sayısal eşitlik ile bağ eşitliğini ayrı göster.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Choosing where tickets go](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go)
- [Preparing ServiceNow for Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/choosing-where-tickets-go)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow)
