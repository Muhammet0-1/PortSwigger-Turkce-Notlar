---
id: ps-pf04
title: DNS TLS Proxy ve Cache Sınırlarını İzlemek
tur: ders
seviye: temel
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc9499.html
- https://www.rfc-editor.org/info/rfc9846
- https://www.rfc-editor.org/rfc/rfc9525.html
- https://www.rfc-editor.org/rfc/rfc6066.html
- https://www.rfc-editor.org/rfc/rfc7301
- https://www.rfc-editor.org/rfc/rfc9110.html
- https://www.rfc-editor.org/rfc/rfc7239.html
- https://www.rfc-editor.org/rfc/rfc9111.html
- https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/
- https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: TLS 1.3 (RFC 9846); HTTP Semantics RFC 9110; HTTP Caching RFC 9111
edition: Protokoller bağımsız; Burp açıklaması Community ve Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md)

**Seviye:** temel  
**Edition:** Protokoller bağımsız; Burp açıklaması Community ve Professional  
**Ürün sürümü:** TLS 1.3 (RFC 9846); HTTP Semantics RFC 9110; HTTP Caching RFC 9111  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DNS TLS Proxy ve Cache Sınırlarını İzlemek

## Amaç ve ön koşul

Bir isteğin başarılı olmasını tek bir “sunucu çalışıyor” sonucuna indirgeme. İsim çözümü, taşıma bağlantısı, TLS kimliği, HTTP yönlendirmesi, önbellek seçimi ve uygulama yetkisi için ayrı kanıt gerekir. Bu notun hedefi, aynı gözlemden gereğinden geniş sonuç çıkarmadan bir isteğin hangi sınırdan geçtiğini çizebilmektir.

Ön koşullar: [PF01](ps-pf01.md) ve [PF02](ps-pf02.md). Aşağıdaki adlar, adresler ve zaman çizelgeleri bu ders için tasarlanmış sentetik veridir; DNS sorgusu veya HTTP isteği gönderilmedi.

## Bir isteğin yol haritası

Örnek hedefimiz `https://katalog.example.test/urun/42?dil=tr`. Çizimde bilerek birden çok rol ayrı kutuya kondu; gerçek kurulum bunların birkaçını aynı süreçte birleştirebilir.

```mermaid
flowchart LR
    B[Tarayıcı] -->|isim sorusu| D[Resolver]
    D -->|adres cevabı| B
    B -->|TLS A ve HTTP| E[CDN uç noktası]
    E --> C{Cache kararı}
    C -->|uygun kayıt| E
    C -->|origin gerekli| P[Reverse proxy]
    P -->|TLS B veya ayrı iç bağlantı| O[Origin uygulaması]
```

Bu çizimin iki ayrı izini tut: **mesaj izi** hangi içerik ve alanların ilerlediğini, **bağlantı izi** hangi iki uç arasında hangi protokolün kullanıldığını gösterir. Cache yanıtı ürettiyse uygulamaya ulaşan yeni bir mesaj olmayabilir. Bu, çizimde “origin gerekli” okunun koşullu olmasının nedenidir. Her isteğin bütün kutulardan geçtiğini varsayarak log aramak yanlış teşhise yol açar.

## DNS cevabı HTTP cevabı değildir

Stub resolver çözüm işinin tamamını üstlenmez; çoğunlukla recursive resolver’a başvurur. Recursive resolver cache’den cevaplayabilir veya diğer sunuculara başvurabilir. Authoritative sunucu ile recursive resolver farklı rollerdir. A/AAAA adres kayıtlarıdır; TTL, DNS kaydının cache ömrüyle ilgilidir. DNS TTL değeri bir HTTP yanıtının `max-age` değeri değildir. [RFC 9499 §5–6](https://www.rfc-editor.org/rfc/rfc9499.html#section-6).

Kendi gözlem defterimizi şöyle tasarlayalım:

| An | Sentetik gözlem | Çıkarılabilecek sonuç |
|---|---|---|
| t=0 | `katalog.example.test → 192.0.2.20`, TTL 120 | Bu resolver’ın o anda verdiği adres kaydı |
| t=30 | Aynı yerel kayıt kullanılıyor | Yeni authoritative sorgu yapıldığı gösterilmedi |
| t=40 | HTTP yanıtında `max-age=10` | Ayrı bir HTTP cache kararı; DNS ömrünü değiştirmez |

Adres elde edilmesi, o adreste beklenen HTTPS kimliğinin sunulduğunu veya `/urun/42` kaynağına erişim yetkisi bulunduğunu kanıtlamaz. Bu sentetik tabloda ikinci satır bir varsayımdır; gerçek teşhiste resolver günlüğü veya istemci cache kaydı olmadan “kesin cache hit” yazılmaz.

## TLS kimliği ve üç farklı isim

TLS, iki iletişim ucu arasındaki kanala kimlik doğrulama, gizlilik ve bütünlük sağlar; uygulamanın bütün yetki kararlarını tanımlamaz. Temmuz 2026 tarihli **RFC 9846**, RFC 8446’nın yerini alır; protokolün adı hâlâ TLS 1.3’tür. [RFC 9846 §1 ve §1.2](https://www.rfc-editor.org/info/rfc9846).

İstemcinin beklediği hizmet kimliği ile sunucunun sunduğu sertifika kimliği eşleştirilmelidir. Bir DNS sorgusundan dönen IP’yi, kullanıcının istediği DNS hizmet kimliğinin yerine kendiliğinden koyma. Modern hizmet kimliği kuralları Common Name alanını hizmet tanımlayıcısı olarak kullanmaz. [RFC 9525 §2 ve §4](https://www.rfc-editor.org/rfc/rfc9525.html#section-2).

SNI, ClientHello içindeki sunucu adı bildirimiyle aynı adreste barınan hizmetlerin seçimine yardımcı olur. **SNI bildirmek, sertifikayı doğrulamak değildir.** ALPN ise bu bağlantıda kullanılacak uygulama protokolünün seçilmesini sağlar. Seçilen `h2`, başka bir bağlantının da HTTP/2 kullandığını kanıtlamaz. [SNI, RFC 6066 §3](https://www.rfc-editor.org/rfc/rfc6066.html#section-3), [ALPN, RFC 7301 §3](https://www.rfc-editor.org/rfc/rfc7301#section-3).

| Soru | Sentetik değer | Kontrolün amacı |
|---|---|---|
| Hangi ağa bağlanıyorum? | `192.0.2.20:443` | Taşıma uç noktası |
| Hangi hizmeti istiyorum? | `katalog.example.test` | TLS hizmet kimliği ve SNI bağlamı |
| Hangi HTTP kaynağını istiyorum? | `/urun/42?dil=tr` | Yöntem, authority ve hedef kaynağın yorumu |

Bu üç satırı raporda ayrı tutmak, “IP doğruysa her şey doğrudur” kestirmesini önler. Cookie ile oturum kurulması ise [PF03](ps-pf03.md) konusudur.

## Proxy reverse proxy ve CDN

Forward proxy istemcinin seçtiği aracı rolüdür. Reverse proxy/gateway istemciye origin gibi görünürken isteği başka sunucuya iletir. Tünel kurulduğunda aracı, içteki uygulama mesajlarını aynı şekilde yorumlayan bir HTTP işleyici olmak zorunda değildir. Bir HTTP aracısı gelen ve giden tarafta farklı bağlantılar kullanabilir; protokol ve yönlendirme kararını her bağlantı için kaydet. [RFC 9110 §3.7](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.7).

CDN uç noktası için ders modelimiz: isteği karşıla, cache kuralını değerlendir, gerekiyorsa origin’e git. **Gerçek ürün örneği:** Cloudflare Full (strict), ziyaretçi↔Cloudflare ve Cloudflare↔origin yollarını ayrı gösterir; origin sertifikasına da doğrulama koşulları uygular. Tarayıcıda görülen sertifika, origin bağlantısının bütün koşullarını tek başına göstermez. Bu ürün modu bütün CDN’lerin varsayılan davranışı olarak genellenemez. [Cloudflare Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/).

Bir araçla HTTPS incelerken de bağlantı sınırı değişir. Burp kendi CA’sıyla hedef adına sertifika üretir; dış tarayıcının bunu güvenilir bulması ayrı yapılandırmadır. Burp’un tarayıcısı önceden yapılandırılmıştır. Dolayısıyla Burp üzerinden görülen sertifika ile aracısız bağlantıda görülen sertifika aynı kanıt değildir. Bu derste CA kurulumu yapılmadı. [Burp CA açıklaması](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate).

## İletilen alanların güven sınırı

`Forwarded` alanı aracı geçişinde kaybolabilen istemci/adres/protokol bilgisini taşıyabilir; alanın mevcut olması doğruluğunu kanıtlamaz. İstemci veya zincirdeki başka bir düğüm alanı değiştirebilir. Güvenilen proxy listesi kullanılsa bile o proxy’ye gelmeden önceki bütün iddialar kendiliğinden güvenilir olmaz; proxy ile alıcı arasındaki kanalın da korunması gerekir. [RFC 7239 §4 ve §8.1](https://www.rfc-editor.org/rfc/rfc7239.html#section-8.1).

Sentetik yapılandırma defterimizde üç sütun olsun: `transport_peer`, `bildirilen_istemci`, `bilgiyi_onaylayan_araci`. Bu üç sütunu tek bir `istemci_ip` değerinde eritme. Örneğin `transport_peer=192.0.2.7` ve iletilen `for=192.0.2.40` farklı iddialardır. Uygulama logu veya erişim kararı için hangisinin kullanılacağı, güvenilen hop ve giriş alanlarını yeniden kurma politikasına bağlıdır. Bu ders bir ürünün varsayılan güvenilir-proxy ayarını kabul edilmiş saymaz.

## Cache için üç karar

Önbelleği üç soruyla incele: **saklanabilir mi, bu isteğe uygun mu, şimdi tekrar kullanılabilir mi?** `Vary`, belirtilen istek alanlarının eşleşmesini gerektirir. Fresh kayıt yeniden kullanılabilir; stale kayıt için doğrulama veya izin veren başka bir koşul gerekir. Argümansız `no-cache` yeniden kullanım öncesi doğrulama ister; `no-store` saklamayı yasaklayan direktiftir. Argümansız `private`, shared cache’in saklamasını engeller. Bunlar şifreleme veya kullanıcı yetkilendirmesi değildir. [RFC 9111 §3–4 ve §5.2.2](https://www.rfc-editor.org/rfc/rfc9111.html).

Bu sentetik yanıt için yalnız normal cache davranışını düşün:

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Cache-Control: public, max-age=60
Vary: Accept-Language
ETag: "catalog-v4"
Content-Length: 2

OK
```

Deftere kayıt anahtarını, dil varyantını, alınma anını ve yeniden doğrulama sonucunu ayrı sütunlarla yaz. `Accept-Language: tr` için saklanan kaydı `en` isteğine aynı kayıt gibi seçmek, modelimizde “uygun kayıt” kontrolünü atlamaktır. Bu örneğin body’si iki ASCII bayttır; Markdown’daki satır sonları ağdan alınmış paket görüntüsü değildir.

## Teşhis defteri ve yanlış çıkarımlar

Aşağıdaki tablo bir test komut listesi değil, eldeki kayıtları yorumlama yöntemidir:

| Gözlem | Henüz kanıtlanmayan | Eksik kanıt |
|---|---|---|
| DNS adres döndürdü | HTTPS hizmet kimliği doğru | TLS doğrulama sonucu |
| TLS bağlantısı kuruldu | Kullanıcı kaynak için yetkili | Uygulama yetki kararı |
| CDN yanıt verdi | Origin aynı isteği gördü | Eşleşen origin kaydı |
| Yanıt hızlı geldi | Cache hit oldu | Cache kararı/yaş/varyant kanıtı |
| Burp editöründe alan var | Aynı alan aynı biçimde origin’e ulaştı | İlgili hop’un gönderilen mesajı |

Bir hata kaydında bağlantı yönü, saat, sentetik istek kimliği ve gözlenen katmanı belirt. “Sertifika hatası” yerine hangi ucun hangi kimliği doğrulayamadığını yazmak, yanlış bileşene müdahale edilmesini önler. Bir başlığa bakıp CDN sağlayıcısını veya güven politikasını kesinleştirme; gösterge ile yapılandırma kanıtını ayır.

## Çözümlü alıştırmalar

1. İstemci günlüğünde DNS cevabı ve başarılı TLS sonucu var; origin logunda kayıt yok. İki normal açıklama ve bunları ayıracak kanıt öner.
2. Çizimde TLS A `h2`, TLS B `http/1.1` kullanıyor. Bu bilgiyle “uçtan uca HTTP/2” yazılabilir mi?
3. Cache defterinde aynı hedef için Türkçe ve İngilizce kayıtlar var. Tek bir “son yanıt” sütunuyla çalışmanın kaybettirdiği bilgileri listele.
4. Burp tarayıcısında site açılıyor, dış tarayıcıda sertifika uyarısı çıkıyor. Uygulama kimlik doğrulama hatası teşhisi için bu yeterli mi?

> **Success:** Gerekçeli çözümler
> 1. Cache uygun kaydı döndürmüş olabilir; aracı isteği origin’e iletmeden kendi yanıtını üretmiş olabilir. Aynı istek kimliğine bağlı aracı karar kaydı gerekir. Origin’de kayıt olmaması tek başına iki açıklamadan birini seçtirmez.
> 2. Hayır. İki ayrı bağlantı ve bir çeviri sınırı vardır. Raporda yönlere göre sürümleri yaz; sonraki ders bu dönüşümün mesaj sınırlarını ele alır.
> 3. İstek varyantı, kaydın yaşı, ETag ve doğrulama sonucu kaybolur. Önce kimliğini belirleyemediğin kaydın tazeliğini değerlendirmek anlamlı değildir.
> 4. Hayır. Önce iki tarayıcının proxy ve trust-store bağlamını karşılaştır. Bu gözlem kullanıcı parolasının veya uygulama rolünün doğruluğu hakkında kanıt sağlamaz.

## Kaynak kapsamı ve doğrulama

Kaynakların belirtilen DNS terimleri, TLS kimliği, aracı rolleri ve cache bölümleri okundu; RFC’lerin tamamının öğretimi bitmiş sayılmadı. DNSSEC, DoH/DoT, ECH, sertifika yol doğrulama algoritmasının ayrıntıları, CDN sağlayıcılarının tüm cache kuralları ve HTTP/3 burada öğretilmiş kapsam değildir. Diyagram, tablolar ve alıştırmalar özgün açıklama modelidir; gerçek ağ veya Burp uygulama testi yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9499.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/info/rfc9846)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9525.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc6066.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7301)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7239.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html)
- [developers.cloudflare.com](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate)
