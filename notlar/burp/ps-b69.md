---
id: ps-b69
title: Rol karşılaştırmasında oturum bağlamını ve Diff count yorumunu korumak
tur: ders
seviye: orta
on_kosullar:
- B68
- B19
- PF03
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparison-results
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; açıkça belirtilen alt işlevler Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B68](ps-b68.md), [B19](ps-b19.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** orta  
**Edition:** Professional ve Community; açıkça belirtilen alt işlevler Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Rol karşılaştırmasında oturum bağlamını ve Diff count yorumunu korumak

## Hedef ve ön koşul

[B68 - Site map karşılaştırmasında istek eşlemesini işlev sözleşmesine bağlamak](ps-b68.md), [B19 - Session rule sırası araç URL ve parametre kapsamı](ps-b19.md) ve [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) sonrasında harita karşılaştırmasının ne zaman yeni trafik ürettiğini ve sonuç farkının nasıl yetki modeliyle ilişkilendirildiğini açıkla. Bu ders yalnız sentetik A/B hesap etiketleri kullanır; gerçek hesap, cookie veya credential alınmadı. Genel karşılaştırma iki edition'da, kaydedilmiş proje dosyası kaynağı Professional koşuluyla ele alınır.

## Kaynak seçimi pasif inceleme ile yeniden istemeyi ayırır

Karşılaştırma mevcut haritaları kullanabilir veya farklı session bağlamında yeniden isteyebilir. Yeniden isteme için session handling rule'un **Target** aracına uygulanması gerekir; oturumu bozan login/logout/impersonation yolları dışlanmalıdır. [Karşılaştırma kaynakları](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing#site-map-sources). Sihirbazın adında compare yazması bütün seçeneklerin ağsız olduğu anlamına gelmez.

Kendi modelimizde harita A, düzenleyici rolüne ait üç sayfa; harita B, okuyucu rolünün daha önce kaydedilmiş üç sayfası olsun. Bu iki mevcut kümenin metinlerini karşılaştırmak yeni hedef isteği gerektirmez. A'nın yollarını B oturumuyla yeniden istemek ise başka bir deneydir. İkinci durumda B'nin gerçekten kullanılan kimlik olduğunu, sayfaların durum etkisini ve izin kapsamını ayrıca bilmek gerekir. Bu not bu yeniden istemeyi yürütmez.

## Aynı cookie alanı doğru rolün kanıtı değildir

Özgün hata senaryosunda session rule yalnız Repeater'a uygulanmış, Target kapsamına alınmamış olsun. Analist B hesabıyla karşılaştırma yaptığını düşünürken istekler A'nın özgün bağlamıyla gidebilir. İki haritada aynı yanıt görmek rol izolasyonu hatasını kanıtlamaz; önce testin gerçekten farklı kimlikle yapıldığı gösterilmelidir.

Kimlik kontrolü tek bir cookie değerini karşılaştırmaktan fazlasıdır. Bir uygulama farklı tokenları aynı hesaba bağlayabilir; token tazelenirken hesap değişmeyebilir. Tersine aynı tarayıcıda rol geçişi başka uygulama durumlarını da etkileyebilir. Bu yüzden kontrol tablosu beklenen hesap, rol, tenant, hedef nesne ve uygulamanın gösterdiği kimlik işaretini ayrı tutar. [B21 - Session validity ve güvenilir oturum yenileme](ps-b21.md) oturum geçerliliği ile beklenen kimlik arasındaki ayrımı tamamlar.

## Diff count güvenlik puanı değildir

Karşılaştırma sonucu eklenen, silinen veya değişen öğeleri ayırır. Diff count, bir yanıtı diğerine çevirmek için gereken en az metin düzenlemesi sayısını gösterir; güvenlik etkisinin büyüklüğü değildir. [Karşılaştırma sonucu](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparison-results#viewing-comparison-results).

Kendi iki örneğimizde herkese açık duyuru A ve B'ye aynı döner; fark sıfırdır ve bu beklenir. Özel A belgesi B'ye aynı hassas içerikle dönerse fark yine sıfır olabilir ama güvenlik sorusu tamamen farklıdır. Tersine iki hesap kendi adını gördüğü için yüzlerce sayfada fark bulunabilir; bu beklenen kişiselleştirmedir. Sayı, neyin karşılaştırıldığını bilmeden hüküm üretmez.

## Beklenti matrisi hem eşitliği hem farkı yorumlar

| Sentetik işlev | A rolü için beklenti | B rolü için beklenti | Yorum için gereken |
|---|---|---|---|
| Açık duyuru | Aynı içerik | Aynı içerik | Kamuya açık sözleşme |
| A özel notu | A verisi | Ret | Nesne sahipliği ve gerçek kimlik |
| Düzenleme ekranı | Düzenleme | Ret veya salt okunur | Rol yetkisi |
| Profil başlığı | A adı | B adı | Beklenen kişiselleştirme |

Bu tablo farkın iş kuralına göre yorumlanmasını sağlar. Yanıt gövdesinde aynı şablon bulunması bütün verinin aynı olduğu anlamına gelmez; bir alan farklı olabilir. 403 dönen yanıtta hassas veri varsa yalnız durum koduna bakmak da eksiktir. İddia, ilgili alan ve erişim kuralıyla ilişkilendirilir.

## Karşılaştırmayı düzeltmek yeni veri toplamayı gerektirmeyebilir

Belge, eşleme veya yanıt karşılaştırma ayarları değiştirilince mevcut haritaların yeniden istenmeden tekrar karşılaştırılabileceğini açıklar. [Sonuç yorumlama](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparison-results#interpreting-comparison-results). Bu, yanlış analizi düzeltmekle yeni deney yapmak arasındaki önemli sınırdır. Eski veri yanlış kimlikle toplanmışsa yalnız karşılaştırma ayarı bunu düzeltmez; verinin köken sorunu açık kalır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Diff count sıfır. Yetki açığı var mı? İşlev kamuya açık mı özel mi, kimlikler doğru mu ve ilgili veri ne, bilinmeden söylenemez.
2. B rule'u yalnız Repeater'a uygulanıyor. Target karşılaştırması B ile yapıldı sayılır mı? Hayır; araç kapsamı ve gerçek istek bağlamı doğrulanmalıdır.
3. Matrise “B oturumu süresi dolmuş” satırı ekle. Login yanıtı, B'nin özel nesneye yetkisinin doğru reddiyle aynı deney değildir; oturum geçerliliği eksik olarak işaretlenir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Comparing site maps](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing)
- [Site map comparison results](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparison-results)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparison-results)
