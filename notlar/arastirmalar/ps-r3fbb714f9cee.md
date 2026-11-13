---
id: ps-r3fbb714f9cee
title: HTTP çerçeveleme durumları V-H H-V 0.CL ve erken yanıt
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF04
- PF08
- PF10
kaynaklar:
- https://portswigger.net/research/http1-must-die
- https://www.rfc-editor.org/rfc/rfc9110.html
- https://www.rfc-editor.org/rfc/rfc9112.html
- https://www.rfc-editor.org/rfc/rfc9113.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF04](../temeller/ps-pf04.md), [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTTP çerçeveleme durumları V-H H-V 0.CL ve erken yanıt

## Araştırmanın sorusu ve tarihsel yeri

James Kettle'ın 6 Ağustos 2025 tarihli, 17 Ekim 2025 güncellemeli araştırması, proxy zincirindeki çerçeveleme farklılıklarını 0.CL ve Expect davranışıyla ilişkilendirir. V-H/H-V ayrımı, erken yanıtla deadlock'un aşılması ve iki aşamalı durum değişimi özgün öğretim katkılarıdır. Upstream HTTP/2 önerisi yazarın mimari sonucudur; HTTP/2'nin bütün güvenlik sorunlarını çözdüğü iddiası olarak okunmamalıdır. [Araştırma](https://portswigger.net/research/http1-must-die)

Bu ders, tarihsel vaka adlarından güncel şirket açığı çıkarmıyor. Bir hizmetin o tarihte etkilenmiş veya yamalanmış olması, bugünkü yapılandırmayı kanıtlamaz. Ürünlerin upstream HTTP/2 desteği hakkındaki tarihsel tabloyu burada güncel öneri listesi olarak çoğaltmıyoruz. Kontrol tarihi, uygulama sürümü ve her hop'ın gerçek protokolü dağıtımın kendi belgeleriyle yeniden doğrulanmalıdır.

## Mesaj uzunluğu ile mesaj anlamı

HTTP/1 mesajının satır ve header ayraçları vardır; “hiç delimiter yok” şeklinde ezberleme. Sorun, ortak byte akışında sonraki mesajın sınırının parserların semantik kararlarına bağlı olmasıdır. Gövdeyi Content-Length, transfer coding veya belirli bağlamlarda gövde yokluğu üzerinden yorumlamak, iki katmanda aynı kararı gerektirir. CL.0, ön katmanın uzunluk okurken arka katmanın gövdeyi sıfır kabul ettiği ayrışmayı adlandırır; 0.CL tersidir.

İstek gövdesi çerçevelemesi yalnız “GET'in gövdesi olmaz” varsayımıyla belirlenmez. Yanıtta HEAD, 1xx, 204, 304 ve başarılı CONNECT gibi bağlamlar özel rol oynar. Bu nedenle yanıt okuyucusu ilgili isteğin metodunu ve protokol durumunu korumalıdır. Bilgilendirici yanıt nihai yanıtla aynı şey değildir. [RFC 9112 §6 ve §6.3](https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3)

Öğrenme çizimi:

```text
istemci mesajı -> edge parser -> yeniden yazım -> upstream parser
                    |                                  |
              sınır kararı A                     sınır kararı B
                    +------ aynı byte kimliği --------+
```

Bu şema yalnız iki bileşeni gösterir; gerçek sistemde CDN içi hop, cache, WAF ve gateway de olabilir. Görünen dış protokolün HTTP/2 olması, tüm iç bağlantıların HTTP/2 olduğunu kanıtlamaz.

## V-H ve H-V bir güvenlik sonucu değildir

V, alanın parser tarafından görüldüğünü; H, alanın gizli kaldığını anlatır. V-H'de ön katman görüp arka katman görmeyebilir; H-V'de tersi. Dört kontrollü girdi düşün: normal alan, alanın yokluğu, değiştirilmiş alan, aynı değişikliğe uğramış ilgisiz alan. Yalnız üçüncü durumda tutarlı fark olması parser ayrışması hipotezini güçlendirir.

Fakat 400 ve 503 kodlarından tek başına “ön/arka” kararı verilemez. WAF, uygulama veya cache de bu durumları üretebilir. Server banner'ı veya gecikme yardımcı gözlemdir; katmanın kimliğini kesinleştirmez. Bir alan yorum farkı mesaj sınırına taşınmıyorsa header smuggling olarak kalabilir. Yetki etkisi için güvenilen alanın nasıl kullanıldığı ayrıca gerekir.

Araştırmadaki IIS/ALB örneği, hatalı alan görünürlüğünün ve transfer encoding mitigasyonunun ayrı sorunlar olduğunu öğretir. Bir tekniğin belirli varyantını engellemek tüm header güven sınırını onarmaz. Bu ders gerçek bulut ayarı değiştirmez; tarihsel ürün ayarlarını güncel mutlak reçete olarak vermez.

## 0.CL deadlock ve erken yanıt

Ön katman gövde yok sanıp yalnız başlıkları gönderirse, arka katman ilan edilmiş gövdeyi bekleyebilir. Ön katman yanıt beklerken arka katman veri bekler: iki bekleme birbirini besler. Timeout bu düzenle uyumludur ama yoğunluk, ağ kesintisi veya beklenen uygulama işlemi de timeout yaratabilir.

Erken yanıt veren bir endpoint, henüz bütün gövde gelmeden sonuca karar verebilir. Kritik soru sonucun verilmesi değil, **bekleyen byte'ların ve bağlantı durumunun ne olduğudur**. Kalan veri güvenle tüketiliyor mu, bağlantı kapanıyor mu, yoksa sonraki mesajın başı önceki gövdeye mi sayılıyor? Aynı erken yanıt davranışı güvenli kapatmayla zararsız kalabilir.

Sentetik zaman çizelgesi çiz: T0 başlık geldi; T1 erken yanıt; T2 istemci sonraki işi gönderdi; T3 arka okuyucu hâlâ eski uzunluğu tamamlıyor. Bu tablo, yanıt gelmesini “istek tamamen bitti” saymanın hatasını gösterir. Canlı ağ, özel dosya adı veya hassas işlem denemeden mekanizma anlaşılabilir.

## Double-desync ve ölçüm sınırı

İki aşamalı düzenek, önce bir bağlantı durumunu kaydırıp sonra bu kaymanın sonraki sentetik girdiye nasıl uygulanacağını kullanır. Bu, iki bağımsız zafiyet var demek değildir; bir durum geçişinin ikinci işlemi hazırlaması demektir. Proxy'nin eklediği header'lar uzunluğu değiştiriyorsa ilk okuyucuda ölçülen konum backend'deki konumla eşit olmayabilir.

Kendi analizinde her aşamanın beklenen başlangıç/bitiş konumunu ve bu konumun kaynağını yaz. İstemci IP'si, izleme alanı veya yönlendirme yeniden yazımı gibi değişkenleri sabit byte sayısı sanma. Bir PoC'nin yalnız yazarın bağlantısında çalışması bu gizli varsayımın işareti olabilir. Kullanıcılar arası etkiyle kendi bağlantısındaki parser şaşkınlığını aynı sonuca bağlama.

Kaynaktaki kontrollü ikinci girdi, mekanizmayı göstermek için yardımcı olabilir; gerçek bir kullanıcının zaten o özel girdiyi göndereceğini varsaymak etkiyi büyütür. Bir mekanizma kanıtının “gerçekçi koşulda etki”ye yükselmesi için ayrıca önkoşul analizi gerekir.

## Expect ile durum geçişlerini sınama

100-continue akışı, header ve gövde ilerleyişinin ayrı izlenmesini gerektirir. İstemci gövdeyi henüz yollamamışken sunucu bilgilendirici veya nihai yanıt verebilir. Nihai ret geldiğinde bağlantının tekrar kullanım kararı, okunmamış verinin varlığına bağlıdır. Expect'in varlığı tek başına açık değildir; aynı durumu her katmanın tutarlı yönetmesi gerekir.

Kaynak dört vaka grubunu 0.CL/CL.0 ile normal/değiştirilmiş Expect olarak ayırır. Bunu dört ezber payload yerine test matrisi yap: ön katman alanı gördü mü, arka katman gördü mü, ara yanıt var mı, gövde tamamen tüketildi mi, bağlantı kapandı mı? Her gözleme hangi katmanın kanıt sağladığını ekle.

Yanıt header'ı temizleyen politika yalnız ilk bloğa uygulanıyorsa 1xx sonrası nihai blok atlanabilir. Buna karşı kontrol, aynı son yanıtı ara yanıtlı ve ara yanıtsız akışta karşılaştırmaktır. Bir dahili banner'ın çıkması, oturum verisinin açığa çıkmasıyla aynı risk düzeyi değildir. Genel 100-continue semantiği için [RFC 9110 §10.1.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.1) okunmalıdır.

## Savunmayı hop bazında değerlendirme

HTTP/2, mesajları stream ve frame yapısıyla taşır; Content-Length varsa içerik boyutuyla tutarlılığı yine denetlenir. HTTP/1'e yeniden serileştirme, metin çerçeveleme sınırını tekrar oluşturur. Dolayısıyla “tarayıcıda h2 görüyorum” savunma doğrulaması değildir. İstemci-edge, edge-iç servis ve proxy-origin bağlantılarını ayrı kaydet. [RFC 9113 §8.1 ve §8.1.1](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.1.1)

Geçiş yapılamayan yerde katı giriş doğrulama, belirsiz uzunlukları reddetme, tutarlı normalizasyon, başarısızlıkta doğru kapatma ve havuz ayrımı birlikte değerlendirilir. Connection reuse'u kaldırmak bazı kullanıcılar arası yolları sınırlar; tünelleme veya hatalı güvenilen header kullanımını kendiliğinden çözmez. WAF'ın tek bir metni engellemesi, backend yorumunun düzeldiği kanıtı değildir.

Bir savunma planının kabul ölçütü görünür olmalı: normal istemciler çalışmaya devam ediyor; belirsiz mesaj kontrollü reddediliyor; sonraki sentetik mesaj etkilenmiyor; ara yanıt politikayı atlamıyor; downgrade yeniden açılmıyor. Bunlar bu ders için tasarlanmış doğrulama sorularıdır; gerçek ürün üzerinde geçirilmiş test sonucu değildir.

## Alıştırmalar ve gerekçeli çözümler

1. H2 edge ve H1 origin kullanan sistem için “HTTP/2 olduğundan smuggling imkânsız” cümlesini düzelt.
2. Erken 403 ardından aynı bağlantıda 400 gördün. Üç alternatif açıklama ve eksik kanıt nedir?
3. İki parser için CL.0/0.CL durumlarını bir tabloya yaz; her satırda hangi bileşenin neyi beklediğini belirt.

<details><summary>Çözümler</summary>

1. İstemci-edge H2; origin hop'ı H1 olduğundan dönüşüm ve ortak byte akışı incelenmelidir. H2 desteği bütün zincirin protokolü değildir.
2. Normal ikinci bozuk mesaj, kalan gövde/sonraki mesaj karışması, uygulama veya proxy reddi. İlk mesajın tam tüketildiği konum, ham gönderim ve aynı koşuldaki temiz negatif kontrol eksiktir. Sadece 400, etki oraklı olamaz.
3. CL.0: ön parser belirlenen gövdeyi iletir, arka parser sıfır varsayarsa artık byte kalabilir. 0.CL: ön parser gövde beklemez, arka parser bekler; erken yanıt yoksa deadlock olasıdır. Bunlar adlandırma; her uygulamanın gerçekten böyle davrandığı ayrı kanıt ister.

</details>

## Doğrulama ve ilişkiler

Bu ders kaynak temelli açıklamadır; ağ, sunucu, Burp veya tarayıcı üzerinde desync doğrulanmadı. HTML gövde bütünüyle okundu; PDF/video ayrı kalır. Tarihsel vaka ve ödül sayıları bizim test sonucumuz değildir.

[Rfe5b46e68876 - CRLF dönüşümlerinde header injection ve mesaj sınırı ayrımı](ps-rfe5b46e68876.md) · [R7883bfd16593 - AI araştırmasında hipotez değerlendirme ve kanıt oraklı](ps-r7883bfd16593.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/http1-must-die)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9113.html)
