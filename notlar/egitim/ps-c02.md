---
id: ps-c02
title: BSCP sınav yapısı araç gereksinimleri ve kanıt sınırları
tur: ders
seviye: orta
on_kosullar:
- C01
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/certification/how-it-works
- https://portswigger.net/web-security/certification/frequently-asked-questions
- https://portswigger.net/web-security/certification/exam-hints-and-guidance
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [C01](ps-c01.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# BSCP sınav yapısı araç gereksinimleri ve kanıt sınırları

## Amaç ve hazırlık sınırı

Bu not kamuya açık sınav formatını anlamaya yarar. Etkin sınava yardım, hesap açma, kredi satın alma, kimlik belgesi yükleme veya sınav başlatma yapılmaz. Sürüm ve koşullar 30 Ekim 2026 tarihinde kaynakta kontrol edilmiştir; sınavı ileride alırken resmî sayfayı yeniden oku. Kullanıcının Professional lisansı veya hazır oluşu varsayılmaz.

## Aşamalar ve neyin kanıt sayıldığı

Kamu rehberindeki gerçek sınav dört saat içinde iki uygulama içerir. Her uygulamada önce bir kullanıcı hesabına erişim, ardından yönetici arayüzüne geçiş, son olarak yönetici işlevinden belirtilen sunucu dosyasının okunması hedeflenir. Aşamaların sıralı olması istenir. Bunlar yalnız tahsisli sınav uygulamasının kurallarıdır; başka bir hedef için yetki değildir. [Sınav yapısı](https://portswigger.net/web-security/certification/how-it-works#what-the-exam-involves)

Eğitim açısından bir **durum geçişi** çiz: anonim → kullanıcı → yönetici → hedeflenen lab sonucu. Her okun altında yetki bağlamını ve somut sonucu yaz. Bir endpointin 200 dönmesi yönetici olunduğunu göstermez; yanıt giriş formu veya genel hata olabilir. Aynı biçimde JavaScript çalışması, otomatik olarak başka kullanıcının hesabına erişildiği anlamına gelmez. Geçişin kanıtını rolü belirli bir eylem veya labın açık başarı koşuluyla bağla.

Örnek, bu not için tasarlanmış bir değerlendirme tablosudur:

| Gözlem | Desteklediği iddia | Henüz desteklemediği iddia |
|---|---|---|
| Kendi tarayıcında bir marker değişiyor | Kod yolu o bağlamda çalıştı | Diğer kullanıcının etkilendiği |
| Yöneticiye özgü sentetik eylem başarıyla tamamlandı | O eylemin yetki sınırı aşılmış olabilir | Bütün yönetim işlevlerinin açık olduğu |
| Labın istenen sentinel içeriği döndü | Belirtilen lab veri erişimi oldu | Başka sunuculara erişildiği |

## Araç ve oturum gereksinimleri

FAQ, etkin Professional lisansını ve proje dosyasını açıkça ister; Community aynı sınav işlevlerinin yerine geçmez. BApp kullanımı kamu FAQ'sında serbest olarak açıklanır, fakat bir eklentinin uygun olduğu veya otomatik sonucu doğru bulduğu bundan çıkmaz. Yeni Academy konuları için bir aylık geçiş süresi belirtilir. [FAQ](https://portswigger.net/web-security/certification/frequently-asked-questions)

Hazırlıkta üç kontrolü birbirinden ayır:

1. **Lisans/özellik:** Kullanmak istediğin özellik ilgili edition'da gerçekten mevcut mu?
2. **Oturum/mesaj:** Tarayıcı ve Repeater aynı kullanıcıyı, tokenı ve gerekli akış sırasını temsil ediyor mu?
3. **Kanıt:** Aracın raporu hangi isteği, hangi yanıtı ve hangi yorumu içeriyor?

Bir saldırı tekniğinin araçsız teorik olarak mümkün olması, sınavın araç gereksinimini kaldırmaz. Öte yandan bir düğmenin kullanılabilir olması o hedefe çalıştırma izni vermez. Kayıt tutarken token değerini notlara taşımak yerine oturum A/B gibi sentetik etiket kullan.

## Hedefli araç kullanımı ve teşhis

Resmî ipuçları tüm uygulamayı taramaya çalışmak yerine seçilmiş sayfa ve insertion point'lerde Scanner kullanımını önerir. Ayrıca beklenmeyen sonuçta kendi tarayıcındaki trafik sırasını incelemeyi ve labdan uyarlanan varsayımları sınamayı vurgular. Sınav uygulamalarının dış bağlantı sınırları vardır; public Collaborator ve entegre exploit server koşulları kamu rehberinde belirtilmiştir. [İpuçları](https://portswigger.net/web-security/certification/exam-hints-and-guidance)

Bu bilgilerden hareketle hazırlanmış teşhis yolu:

- Baseline yanıtı kararlı değilse önce cookie, yönlendirme ve token yenilenmesini incele.
- Bir canary beklenen yere ulaşmıyorsa decoding sırasını ve aracın otomatik mesaj değişikliklerini kontrol et.
- Beklenen callback yoksa “açık yok” sonucundan önce akışın çalışıp çalışmadığı, doğru korelasyon değeri ve izinli çıkış yolunu düşün.
- Yeni sinyal üretmeyen tekrarları durdur; farklı tekniğe geçmeden hangi varsayımın yanlışlandığını yaz.

OAST etkileşimi, hangi verinin okunduğunu veya hangi yetkinin kazanıldığını tek başına kanıtlamaz. Bu ayrım yalnız sınav için değil, daha sonra yetkili test bulgularının doğru ifade edilmesi için de gereklidir.

## Süreç ve veri ayrımı

Resmî süreç kimlik doğrulama/proctoring ve uygulama test trafiğini ayırır; proctoring başlangıcında proxy yapılandırılmamış tarayıcı ister. Sınavın kişisel olarak tamamlanması ve sınav adreslerinin paylaşılmaması kuralı da kamu sayfasındadır. Güncel sistem gereksinimleri ayrıca aynı sayfadan kontrol edilir. Bu not eski işletim sistemi minimumlarını yeni sistem önerisi olarak tekrar etmez. [Süreç ve koşullar](https://portswigger.net/web-security/certification/how-it-works)

Kalıcı kasaya taşınacak şey mekanizma, hata nedeni ve genel öğrenme dersidir. Geçici sınav adresi, kimlik belgesi, gerçek oturum ve proje trafik kaydı ders eki değildir. Bir sonraki hazırlık denemesi için “hangi hipotez neden elendi?” gibi anonim bir süreç özeti yeterlidir.

## Alıştırmalar ve çözümler

1. Scanner “muhtemel SQLi” dedi; yalnız bir 500 yanıtı var. Hangi iki kanıt eksik?
2. Practice ve gerçek sınav sürelerini aynı sanan bir çalışma planını düzelt.
3. Bir eklenti saldırının başarılı olduğunu yazıyor; lab durumu değişmiyor. Araç hatası dışında üç açıklama üret.

<details><summary>Gerekçeli çözümler</summary>

1. Kararlı baseline/negatif kontrol ve iddia edilen güvenlik etkisinin ayrı doğrulaması eksik. 500 başka bir ayrıştırma ya da uygulama hatası olabilir. Bulgu durumu yükseltilmez.
2. Practice için iki saat/bir uygulama; gerçek sınav için dört saat/iki uygulama bilgisi kaynak tarihine bağlanır. Çalışma rotasında önce süre baskısı olmadan yöntemi kurmak, sonra ölçümlü tekrar yapmak mümkündür; bu bir sınav garantisi değildir.
3. Yanlış kullanıcı oturumu, başka parametrenin değiştirilmesi, CSRF tokenının süresinin dolması veya yalnız ön koşulun kanıtlanması düşünülebilir. Her açıklamayı tek değişkenli kontrolle ayır; rastgele daha fazla istek çözüm değildir.

</details>

## Doğrulama

Bu içerik kaynak temelli açıklamadır. Burp açılmadı, ücretli özellik veya proctoring çalıştırılmadı, canlı sınav sonucu görülmedi. Kullanıcı ilerlemesi bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/certification/how-it-works)
- [portswigger.net](https://portswigger.net/web-security/certification/frequently-asked-questions)
- [portswigger.net](https://portswigger.net/web-security/certification/exam-hints-and-guidance)
