---
id: ps-rafed36f2d405
title: Oturum tokenı saklamada okuma gönderim ve iptal yetkilerini ayırmak
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF03
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/web-storage-the-lesser-evil-for-session-tokens
- https://www.rfc-editor.org/rfc/rfc6265.html
- https://html.spec.whatwg.org/multipage/webstorage.html
- https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF03](../temeller/ps-pf03.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Oturum tokenı saklamada okuma gönderim ve iptal yetkilerini ayırmak

## Araştırma sorusu ve tarihsel görüş

James Kettle'ın 31 Mayıs 2016'da yayımlanan, 1 Şubat 2021'de güncellenen [yazısı](https://portswigger.net/research/web-storage-the-lesser-evil-for-session-tokens), Web Storage'ın oturum tokenları için peşinen dışlanmasına itiraz eder. Güvenlik özelliklerini tek bir “en güvenli depo” sıralaması yerine uygulamanın saldırı modeliyle karşılaştırmayı öneren tarihsel bir görüş yazısıdır. SPA ve klasik gezinme akışlarının maliyeti de değerlendirmeyi etkiler. Bizim dersimiz bu görüşü koşulsuz ürün tavsiyesine çevirmeden dört yetkiyi ayırır: değeri okumak, istekte göndermek, başka istemcide tekrar kullanmak ve oturumu sona erdirmek.

HTML gövdesi tamamen okundu; makaleye gömülü teknik görsel yok. Bağlı video, Black Hat PDF'si, kitap, araç ve diğer makaleler okunmuş sayılmadı. Hiçbir token oluşturulmadı, cookie veya browser depolama deneyi yapılmadı. Aşağıdaki tablolar özgün tasarım muhakemesidir; doğrulanmış bir uygulamanın konfigürasyonu değildir. Ön bilgi: [oturum ile yetki ayrımı](../temeller/ps-pf03.md).

## Dört yetkiyi ayrı düşünmek

Özgün örnekte iki istemci aynı sahte rapor servisini kullanıyor olsun. C istemcisi browserın uygun isteklere eklediği HttpOnly cookie ile, T istemcisi JavaScript'in okuyup uygun isteğe açıkça eklediği token ile çalışıyor. Tokenların sunucudaki yetkisi ve süresi aynı kabul edilsin; başka fark eklemeden saklama/taşıma kararını karşılaştırabiliriz.

| Soru | C: HttpOnly cookie | T: JavaScript erişimli token |
|---|---|---|
| Sayfa scripti değeri doğrudan okuyabilir mi? | Cookie API'sinden okuma engellenir | Depoya erişebilen script okuyabilir |
| Browser kendiliğinden HTTP isteğine ekler mi? | Cookie eşleşme ve gönderim kuralları sağlanırsa | Storage kaydı kendi başına eklenmez; uygulama kodu gerekir |
| Origin'de çalışan zararlı script işlem yapabilir mi? | Uygun isteklerle mevcut oturumdan yararlanabilir | Eriştiği tokenla işlem yapabilir |
| Kopya token başka istemcide kullanılabilir mi? | Değer başka yoldan ele geçerse sunucunun kontrolüne bağlı | Değer okunursa sunucunun kontrolüne bağlı |
| Tarayıcıdaki kaydı silmek sunucu oturumunu iptal eder mi? | Kendiliğinden etmez | Kendiliğinden etmez |

Bu tablo her cookie'nin HttpOnly olduğu veya her tokenın bearer olduğu iddiası değildir. Örneğin sunucu ayrı istek kanıtı ya da yeniden doğrulama istiyorsa tekrar kullanım koşulları değişir. Varsayımları belirtmeden tablonun son sütunundan mutlak risk puanı çıkarılamaz. Amaç eksik soruyu görünür kılmaktır: “XSS varken işlem yapılabiliyor” bulgusu ile “uzun ömürlü sırrın kopyası dışarı taşınabiliyor” bulgusu aynı kalıcı etkiyi göstermeyebilir.

## Secure ve origin sınırı

Kaynağın Secure tartışması, ağda gönderim sınırı ile depolama izolasyonunun farklılığını öne çıkarır. HTTP(S) için origin; şema, host ve port bileşimidir. Cookie'nin Domain, Path ve Secure kararları bu üçlünün birebir yerine geçmez. [RFC 6265 §4.1.2.5–6](https://www.rfc-editor.org/rfc/rfc6265.html#section-4.1.2.5), Secure ve HttpOnly'nin farklı görevlerini tanımlar. Güncel [Set-Cookie açıklaması](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#secure) da Secure'un tek başına script okumasını engellemediğini belirtir.

Özgün karşı örnekte `https://panel.example.test` ile aynı hostun farklı porttaki uygulaması aynı origin değildir. Buna karşılık iki farklı dizindeki sayfalar, şema/host/port değişmediyse aynı origin'de kalır. Bir dağıtım planı farklı güven düzeyindeki kullanıcı uygulamalarını yalnız dizinlere ayırıyorsa JavaScript erişimli depolama açısından izolasyon sağlamış sayılmaz. Örnek alan adlarına istek gönderilmedi.

## Path bir yetkilendirme duvarı değildir

Cookie Path, gönderim kapsamına ilişkin kuraldır; tek hosttaki uygulamaları genel bir güvenlik duvarıyla birbirinden ayırmaz. Web Storage için de dizin bazlı erişim ayrımı yoktur. [HTML Storage güvenlik bölümü](https://html.spec.whatwg.org/multipage/webstorage.html#cross-directory-attacks) bu ortak-host riskini açıklar.

Bu sonuçtan “Path gereksizdir” çıkmaz. Gereksiz cookie gönderimini azaltmak ve uygulama davranışını belirlemek için hâlâ işe yarar. Fakat doğru beklenti yazılmalıdır: bir gönderim filtresi, aynı origin'de yürüyen scriptin tüm yetkilerini sınırlandıran izolasyon mekanizması değildir. Kullanıcıya ait içerik ile yönetim uygulaması arasında gerçek ayrım gerekiyorsa tasarımın origin ve oturum kapsamları birlikte düşünülür.

## HttpOnly değer okuması ile oturum eylemini ayırır

Yazar HttpOnly'nin değerini oldukça sert eleştirir; bu görüşü “HttpOnly faydasızdır” normuna dönüştürmüyoruz. HttpOnly, JavaScript'in cookie değerine doğrudan erişmesini sınırlar; browser uygun isteklerde cookie'yi yine gönderebilir. Böylece mevcut sayfa bağlamında işlem yapabilen scriptin yetkileri bütünüyle bitmez, fakat sırrı doğrudan kopyalayıp başka istemciye taşıma yolu daralır. Bu fark [güncel API açıklamasında](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#httponly) da korunur.

Özgün değerlendirmede iki başarısızlığı ayrı kaydet: yetkisiz işlemin gerçekleşmesi ve sırrın açığa çıkması. Birincisi gözlendiyse ikincisi otomatik kanıtlanmış değildir; ikincisi görülmediyse birincinin etkisi yok sayılamaz. Sunucunun tokenı başka bir yanıtta yansıtması gibi ek yollar ise ayrı veri akışı gerektirir. [Cookie yansıtma araştırması](ps-rf392532bd3a1.md) bu özel ek koşulu inceler; normal HttpOnly sözleşmesiyle karıştırılmamalıdır.

## Gönderim, süre ve tarayıcı politikası

Web Storage kaydı HTTP'ye kendiliğinden eklenmez. Uygulamanın bir tokenı açıkça taşıması, otomatik cookie gönderimine dayanan bazı CSRF varsayımlarını değiştirir. Ancak uygulama aynı işlemi cookie ile de kabul ediyorsa, tokenı URL'ye koyuyorsa veya güvenilmeyen bir isteği yetkili işleme dönüştürüyorsa “Storage kullanıyoruz, CSRF olamaz” sonucu geçersizdir. SameSite ise güncel cookie özelliğidir; araştırmanın 2016'da gelişmekte olan öneri olarak söz ettiği durum bugün için aynen alınamaz. Origin-bound cookie taslağı da mevcut bütün browserlara uygulanmış kural diye sunulmaz.

[HTML Storage arayüzleri](https://html.spec.whatwg.org/multipage/webstorage.html#the-sessionstorage-getter) origin ve depolama alanı ilişkisini; [MDN sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) ise sekme bağlamını, reload/restore devamlılığını ve opener'dan başlangıç kopyasını açıklar. Bu nedenle “sekme bazlı” olmak bütün kopyaların yok olduğu veya sunucunun tokenı iptal ettiği anlamına gelmez. Erişim tarayıcı politikası nedeniyle reddedilebilir; kalıcılık ürünün başarı koşulu olarak varsayılmamalıdır.

Sunucu süresi ve iptali ayrı tasarlanır. Özgün güvenlik özelliği, istemci eski kaydı korusa bile süresi dolmuş veya iptal edilmiş oturumun kabul edilmemesidir. Çıkış yalnız ekrandaki değeri temizliyorsa başka kopyalar üzerinde kontrol sağlamaz. Kaynağın Safari private browsing ve IE8 değerlendirmeleri tarihsel uyumluluk notlarıdır; güncel Safari matrisi bu derste test edilmedi.

## Karar ve kontrol planı

Seçim yapmadan önce uygulamanın tam sayfa gezinmesi, JavaScript gereksinimi, aynı origin'deki üçüncü taraf kodu, tokenın yaşam süresi ve iptal mekanizmasını yaz. Ardından küçük bir karar kaydı hazırla: hangi yetkiyi kim kullanacak, hangi başarısızlıkta oturum kapatılacak, destek yoksa hangi güvenli hata davranışı görülecek? İstemcide kalıcı token tutmayı azaltmak bir seçenek; bunun gezinme ve yenileme maliyeti ayrıca değerlendirilmelidir. Bu ders belirli bir ürün için mimari seçim yapmaz.

Özgün regresyon beklentileri; süresi geçmiş tokenın reddi, logout sonrası eski kopyanın reddi, depolama hatasının sessizce güvensiz taşıma yoluna dönmemesi ve farklı origin'in verisinin karışmamasıdır. Bunlar tarayıcıda çalıştırılmadı. [AP09](../uygulamalar/ps-ap09.md) ile bağlantı kanıt tasarımındadır; mevcut modeller Storage'ın browser politikasını uygulamaz.

## Çözümlü alıştırmalar

1. **Tahmin:** HttpOnly cookie okunamıyor fakat oturumlu istek gönderilebiliyor. Bu çelişki mi?
2. **Hata bulma:** “sessionStorage temizlendi, bütün eski tokenlar geçersizdir” iddiasında hangi güven sınırı atlanıyor?
3. **Tasarım:** Bir SPA ve klasik çok sayfalı uygulama için aynı saklama kararını gerekçesiz kopyalamak yerine üç gereksinim, bir negatif kontrol ve bir başarısızlık politikası yaz.

<details><summary>Gerekçeli çözümler</summary>

1. Çelişki değildir. Değere script erişimi ile HTTP taşıma farklı yetkilerdir. HttpOnly ilkini sınırlar; ikinciyi iptal eden bir anahtar değildir.
2. Sunucu kabul kararı atlanır. Başka kopya veya bağımsız sekme bulunabilir. İstemci temizliği sunucu iptalinin yerini tutmaz; kabul ölçütü eski tokenın sunucu tarafından reddedilmesidir.
3. Gezinme biçimi, JavaScript erişimi gereksinimi ve iptal süresi ayrı yazılabilir. Negatif kontrol süresi dolmuş kaydın yeniden kullanılmamasıdır. Depolama erişimi reddedildiğinde açık oturum hatası/yeniden giriş yolu düşünülebilir; tokenı URL'ye taşıyan sessiz fallback uygun çözüm değildir. Cevap tek bir depoyu evrensel kazanan ilan etmemelidir.

</details>

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/web-storage-the-lesser-evil-for-session-tokens)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc6265.html)
- [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/webstorage.html)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
