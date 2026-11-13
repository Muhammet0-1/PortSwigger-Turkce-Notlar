---
id: ps-pf01
title: HTTP Mesajını Bayt ve Anlam Katmanlarında Okumak
tur: ders
seviye: başlangıç
on_kosullar: []
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc9112.html#section-2
- https://www.rfc-editor.org/rfc/rfc9112.html#section-6
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# HTTP Mesajını Bayt ve Anlam Katmanlarında Okumak

**Hedef:** Bir isteğin nereye gittiğini, gövdenin nerede başladığını ve yanıtın hangi iddiayı desteklediğini ayrı açıklamak. Ön koşul: terminal ve metin dosyası kullanımı. Genel giriş için mevcut HTTP Web İletişimi ve İstek Yaşam Döngüsü (bu derleme dışında) notu korunmuştur; burada Academy/Burp çalışmasına hazırlayan somut okuma alıştırması yapılır.

## Önce normal alışverişi kur

HTTP, istemci ile sunucu arasındaki istek/yanıt alışverişidir. HTTP/1.1'in okunabilir düzeninde başlangıç satırını başlıklar, boş satır ve varsa gövde izler. İstekte yöntem/hedef/sürüm; yanıtta sürüm/durum kodu bulunur. Başlık adının harf büyüklüğü anlam değiştirmez; başlık değerleri için tek bir genel kural yoktur. Bu kısa protokol özeti [RFC 9112 bölüm 2](https://www.rfc-editor.org/rfc/rfc9112.html#section-2) ve tamamlayıcı [MDN mesaj rehberi](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages) ile ilişkilidir.

Aşağıdaki mesaj **bizim tasarladığımız sentetik örnektir**, bir Academy instance'ından gözlenen çıktı değildir. `example.test` çözümlenmez ve istek gönderilmez.

~~~http
POST /notes?tag=a&tag=b HTTP/1.1
Host: example.test
Content-Type: text/plain; charset=utf-8
Content-Length: 6

not=İ
~~~

Görsel blok satır sonlarını gizler. Gerçek fixture üreticisi her başlık satırını CRLF ile, başlık/gövde ayrımını CRLFCRLF ile kurar; son gövdeye fazladan newline eklemez. `not=İ` beş karakter, UTF-8 ile altı bayttır. Altı değeri tahmin edilmemiş, yerel testte hesaplanmıştır.

| Alan | Bu örnekte soru | Tek başına kanıtlamadığı |
|---|---|---|
| POST | Hangi işlemi amaçlıyor? | Sunucunun bu yönteme izin verdiği |
| /notes | Hangi işlev/nesne adresleniyor? | Yetki kontrolünün varlığı |
| tag=a&tag=b | İki değer korunuyor mu? | Uygulamanın ilk/son/tüm değerleri seçimi |
| Host | Hangi sanal sunucu adı taşınıyor? | DNS/TLS/gerçek route'un aynı olduğu |
| Content-Type | Gövde hangi yorumlayıcıya verilecek? | İçeriğin gerçekten o biçimde güvenli olduğu |
| Content-Length | Gövde kaç bayt? | İş kuralının veya girdi tipinin doğru olduğu |

## Tel üzerindeki biçim ile uygulama anlamı

Request framing yöntem anlamından bağımsızdır; parser'ın GET yanında gövde okuyabilmesi, uygulamaya GET gövdesi tasarlamanın iyi veya taşınabilir olduğu anlamına gelmez. Yanıtta gövde bulunma kuralları ayrıca yöntem ve durum koduyla ilişkilidir. HTTP/2'nin frame ve stream yapısı HTTP/1.1 metin bloğuyla aynı tel biçimi değildir. Bunlar [RFC 9112 bölüm 6](https://www.rfc-editor.org/rfc/rfc9112.html#section-6) ayrımlarıdır.

Burp'un Raw görünümündeki metin, TCP paketlerinin birebir dökümü kabul edilmez. HTTP sürümü, otomatik Content-Length güncellemesi ve yeniden kullanılan bağlantı, gönderilen deneyin bir parçasıdır. Başlangıçta Proxy history'de yöntemi, hedefi, gövde tipini ve hangi kullanıcı bağlamının amaçlandığını yaz; sonra Repeater denemesinde neyi değiştirdiğini kaydet. Bu derste Burp çalıştırılmadı; burada önerilen manuel iş akışı, yerelde çalıştırılan Python fixture'ından ayrı tutulur.

## Yanıtı bir karar olarak yorumla

Kurgusal bir not uygulamasında üç olasılık düşün:

1. `200` ve kişisel not listesi: içerik gerçekten beklenen kullanıcıya mı ait?
2. `200` ve `{"error":"login required"}`: HTTP başarı sınıfı, iş başarısını göstermiyor.
3. `302` ve login konumu: yönlendirmeyi takip eden aracı kullanıyorsan ilk yanıtı kaçırmış olabilirsin.

Öğrenci deneyi: aynı sentetik sonuç metnine önce “yetki açığı”, sonra “oturum sona ermiş” hipotezini uygula. İlkini kanıtlamak için nesne sahipliği ve izin sözleşmesi; ikincisini sınamak için aynı oturumla geçerli kontrol gerekir. Durum kodunu tek başına oracle seçmek bu iki açıklamayı ayıramaz.

## Yerelde ölçülen davranış

Uygulama AP01'de mesaj biçimi, encoding ve parametre çokluğu ayrı saf fonksiyonlardır. 14 unittest; bayt/karakter farkını, yanlış uzunluğu, tekrarlanan alanları, CRLF hatalarını ve üreticiye satır sonu eklemeyi kontrol eder. Kaynak ve çalışma komutu proje notundadır. Bu dar inceleyici chunked, HTTP/2, response parser veya genel sunucu değildir; desteklemediğini reddeder. İsteği yorumlamak ile güvenlik politikasını uygulamak farklı görevlerdir.

## Alıştırmalar ve gerekçeli çözümler

1. Gövdeyi `not=A` yapınca hangi alan değişir?
2. `tag=a&tag=b` listesini erken sözlüğe çevirirsen hangi kanıt kaybolur?
3. Yanıt uzunluğu değişti diye SQL injection kararı verebilir misin?
4. Başlık değerine CRLF eklenmesine üretici niçin izin vermiyor?

> **Success:** Çözüm ve değerlendirme
> 1. Gövde beş ASCII baytı olur; Content-Length yeniden hesaplanır. “Türkçe karakter her zaman iki bayt” genellemesi yapma, gerçek encoding'i say.
> 2. İlk/son/tüm değer yorumunu karşılaştırmak için gereken çokluk ve sıra kaybolabilir.
> 3. Hayır. Oturum, rastgele içerik, hata sayfası, cache veya yansıyan girdi de fark yaratabilir. Aynı koşullarda başlangıç ve negatif kontrol gerekir.
> 4. Alan değeri yeni başlık veya mesaj sınırı oluşturmamalıdır. Fixture üreticisinin bu girdiyi reddetmesi kendi sözleşmesidir; bütün HTTP sunucularının aynı ayrıştırmayı yaptığı iddia edilmez.

## Kaynak ayrımı

RFC normatif protokol kaynağı; MDN tamamlayıcı açıklamadır. Yukarıdaki örnek mesaj, karar alıştırması ve Python fixture'ı bu kasa için özgün tasarımdır. Kaynaklar okunmuş, yerel fixture çalışmıştır; canlı Academy labı çözülmemiştir.

Gövde biçimlerini aynı veriyle karşılaştırmak için [PF01A](ps-pf01a.md).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html#section-2)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html#section-6)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
