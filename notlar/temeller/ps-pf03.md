---
id: ps-pf03
title: Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak
tur: ders
seviye: başlangıç
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://portswigger.net/web-security/authentication
- https://portswigger.net/web-security/access-control
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak

**Öğrenme hedefi:** Bir isteği kullanıcıya bağlayan veriyi, kimlik kanıtını ve nesne üzerindeki işlem iznini ayrı açıklamak. Ön koşullar PF01 ve PF02. Genel başvuru: Cookie Session ve CSRF Güvenliği (bu derleme dışında) ve Kimlik Doğrulama Hesap Kurtarma ve MFA (bu derleme dışında).

## Üç farklı karar

Authentication, iddia edilen kimliği doğrular. Session management, sonraki isteği bu güvenlik bağlamına bağlar. Authorization ise o bağlamın belirli işlemi belirli nesne üzerinde yapmasına izin verilip verilmediğine karar verir. Dikey yetki işlev/rol ayrımını, yatay yetki aynı rolün farklı nesnelerini, bağlama bağlı kontrol ise işlemin mevcut durumunu değerlendirir. Bunlar [Academy access control](https://portswigger.net/web-security/access-control#what-is-access-control) dersinin temel ayrımlarıdır. Parola, sahip olunan doğrulayıcı ve biyometrik özellik farklı faktör aileleridir; iki parola alanı iki bağımsız faktör oluşturmaz. [Authentication](https://portswigger.net/web-security/authentication#what-is-authentication) tanımı bu ayrımı destekler.

Kendi eğitim senaryomuzda iki kurumsal alan vardır: Mavi ve Yeşil. Ece, Mavi'de üyedir; Can da Mavi'de üyedir; Ada, Yeşil yöneticisidir. Her kullanıcı sisteme başarıyla girebilir. Bu, Ece'nin Can'ın taslak raporunu değiştirebildiği veya Ada'nın Mavi raporlarını okuyabildiği anlamına gelmez. “Yönetici” sözcüğü hangi tenant içindeki hangi izinleri kapsadığını söylemedikçe eksik bir politikadır.

## İsteğin güven zinciri

~~~mermaid
flowchart LR
    R["İstek ve cookie"] --> S["Oturum kaydını bul"]
    S --> V["Geçerlilik ve kimlik seviyesi"]
    V --> O["Nesne ve tenant ilişkisi"]
    O --> P["Eylem ve alan politikası"]
    P --> E["İzinli iş etkisi"]
~~~

Sentetik akış: girişten önce `FAKE_ANON` kaydı anonimdir. Kimlik doğrulama sonrasında sunucu farklı `FAKE_ECE` referansını üretir ve eski anonim referansı yetkili kimlik olarak kabul etmez. Tarayıcı sonraki istekte referansı taşır; sunucu o isteğin güncel kaydını inceler. Bu örnek değerler credential değildir ve gerçek bir serviste kullanılmaz.

~~~http
GET /reports/own-draft HTTP/1.1
Host: example.test
Cookie: session=FAKE_ECE
Accept: application/json
~~~

Bu bir temsilî istek parçasıdır, gözlenen trafik değildir. Çözülen oturum Ece'yi gösterse bile sunucu raporun sahibini, tenant'ını, düzenlenebilir durumunu ve istenen alanı denetlemelidir. Kimliği yalnız URL'deki kullanıcı adına veya body'deki role değerine bağlamak, istemcinin beyanını sunucunun kararının yerine koyar.

## Cookie taşıyıcıdır

`Set-Cookie` yanıtla tarayıcıya saklama talimatı verir; `Cookie` sonraki istekte değer taşır. `Secure` güvenli taşıma, `HttpOnly` script erişimi için bir kısıttır. `Domain` ve `Path` gönderim kapsamını belirler; Path bir yetkilendirme sınırı değildir. `SameSite` siteler arası gönderimi etkiler; sunucudaki nesne iznini hesaplamaz. Tarayıcı cookie ömrü ile sunucu oturumunun geçerliliği ayrı değerlendirilmelidir. Ayrıntı: [MDN cookie rehberi](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#security). Bu not browser sürümleri arasında bütün cookie istisnalarının doğrulandığını iddia etmez.

Örneğin tarayıcıdaki cookie silindikten sonra sunucuda `FAKE_ECE` kaydı hâlâ aktif bırakılırsa, yalnız arayüzden çıkış gözlenmiştir. Tasarladığımız ürünün logout sözleşmesi “bu oturum artık kabul edilmeyecek” ise bir sonraki yerel model kontrolü aynı referansın reddini ölçmelidir. Bu, cookie silme animasyonu veya ekrandaki giriş düğmesi ile ispatlanamaz.

## İzin matrisi kur

Aşağıdaki tablo bu ders için tanımlanan politika örneğidir; PortSwigger labının beklenen cevabı değildir.

| Aktör | Nesne | Eylem | Beklenen | Gerekçe |
|---|---|---|---|---|
| Ece/Mavi/üye | Ece'nin Mavi taslağı | Başlığı değiştir | İzin | Aynı tenant, sahip, taslak |
| Ece/Mavi/üye | Can'ın Mavi taslağı | Başlığı değiştir | Ret | Sahip değil |
| Ada/Yeşil/yönetici | Ece'nin Mavi taslağı | Oku | Ret | Tenant farklı |
| Ece/Mavi/üye | Ece'nin yayımlanmış raporu | Başlığı değiştir | Ret | Durum kilitli |
| Ece/Mavi/üye | Ece'nin Mavi taslağı | owner alanını değiştir | Ret | Alan ayrıcalıklı |
| Anonim | Ece'nin Mavi taslağı | Oku | Ret | Oturum yok |

Bu tabloda tek değişkenli karşılaştırma yapılabilir: Ece'nin iki farklı nesnesini karşılaştırırken tenant sabit kalır; yayımlanmış/taslak durumunu karşılaştırırken aktör ve sahiplik sabit kalır. İki isteğin aynı anda hem aktörü hem nesnesi hem yöntemi değişirse, sonuç farkını tek bir nedene bağlamak güçleşir.

## Gözlem neyi kanıtlar

200 yanıtı ortak bir uygulama kabuğu olabilir. 403 yanıtından önce yanlışlıkla veri değişmiş olabilir. Bu nedenle yalnız status değil, yanıttaki sentetik işaret, nesnenin son durumu ve değişiklik kaydı birlikte değerlendirilir. Burp Repeater karşılaştırmalarında cookie jar veya session rule hesabı otomatik değiştirebilir; gönderilen son mesaj ve oturum tracer'ı incelenmeden “Ece olarak denendi” denmemelidir.

Düzeltme örneğimizde merkezi politika fonksiyonu aktör, nesne, eylem, alan ve durum bilgisini alır. Her veri erişim yolu bu politikaya bağlanır. İstemcide düğmenin gizlenmesi ergonomik bir seçimdir; sunucu kontrolünün testinin yerine geçmez. Regresyon tablosunda izinli işlemler de korunur: her şeyi reddeden bir servis güvenlik testini yüzeysel olarak geçebilir, fakat ürün sözleşmesini karşılamaz.

## Durum geçişi ve yeniden doğrulama

Oturum “var/yok” ikilisinden daha zengin olabilir: anonim, yalnız ilk faktörü tamamlamış, MFA tamamlanmış, hassas işlem için kısa süre önce yeniden doğrulanmış, iptal edilmiş. Eğitim ürününde hesap kurtarmayla giriş yapan kullanıcıya hemen yönetici işlemi vermek yerine istenen güven düzeyi ayrıca karşılaştırılır. Hangi olayda eski oturumların iptal edileceği ürünün açık kararı olmalıdır; belirsiz bırakılırsa istemci ve sunucu farklı sonuç bekler.

## Alıştırmalar ve açıklamalı cevaplar

1. Ada yönetici olduğu halde Mavi raporu neden okuyamıyor?
2. Cookie'de `HttpOnly` var; Ece başka kullanıcı raporunu değiştirebiliyorsa hangi sorun çözülmemiştir?
3. Logout sonrası önceki oturumla 200 alınması tek başına neyi gösterir?
4. Ece'nin kendi taslağı da reddediliyorsa güvenli sürüm başarılı sayılır mı?

> **Success:** Cevaplar
> 1. Bu örneğin yönetici rolü tenant içinde tanımlıdır; rol ile tenant birlikte değerlendirilir.
> 2. Nesne/tenant yetkilendirmesi. Scriptin cookie'yi okuyamaması, sunucunun iş izni kararı değildir.
> 3. Sunucu bir yanıt vermiştir. Yanıt login kabuğu mu, korumalı veri mi, eski oturum gerçekten çözümlendi mi araştırılır.
> 4. Hayır. Negatif kontroller kadar izinli baseline'ın çalışması da gereklidir.

**Doğrulama durumu:** Bu dersteki HTTP ve matris açıklama amaçlıdır. Canlı hesap, browser cookie davranışı ve Academy labı denenmedi. Yerel matris kanıtı [AP02](../uygulamalar/ps-ap02.md) içinde; MFA ve onay geçişleri [AP03](../uygulamalar/ps-ap03.md) içinde doğrulandı. Bu yerel sonuçlar tarayıcı cookie davranışı veya canlı Academy sonucu değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication)
- [portswigger.net](https://portswigger.net/web-security/access-control)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
