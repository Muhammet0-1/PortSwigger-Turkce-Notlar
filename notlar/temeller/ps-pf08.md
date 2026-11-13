---
id: ps-pf08
title: HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF01
- PF02
- PF04
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc9112.html
- https://www.rfc-editor.org/rfc/rfc9113.html
- https://datatracker.ietf.org/doc/html/rfc9931
- https://www.rfc-editor.org/rfc/rfc7301
- https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users
- https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: HTTP/1.1 RFC 9112 + RFC 9931; HTTP/2 RFC 9113; Burp docs 2026-10-29
edition: Community ve Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md), [PF04](ps-pf04.md)

**Seviye:** orta  
**Edition:** Community ve Professional  
**Ürün sürümü:** HTTP/1.1 RFC 9112 + RFC 9931; HTTP/2 RFC 9113; Burp docs 2026-10-29  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak

## Amaç ve ön koşul

Bir alıcının “bu mesaj bitti, sonraki mesaj başlayabilir” kararını açıklayabilmek hedefimizdir. İçerik doğru görünse bile yanlış sınır hesabı sonraki işleme farklı baytlar bırakabilir. Burada normal, sentetik mesajları okuyacağız; dış sisteme trafik veya exploit gönderilmeyecek.

Ön koşullar PF01, PF02 ve [PF04](ps-pf04.md). Örnekler öğretim modelidir; HTTP/2 metin tabloları paket dökümü değildir.

## HTTP/1.1 mesaj sınırının kısa sözleşmesi

Başlangıç satırı ve alanlardan sonra boş satır gelir. Gövde sınırını yalnız yöntem adından veya ekranda görünen karakterlerden çıkarma. Aşağıdaki özet tam parser algoritmasının yerine geçmez:

| Durum | Sınır kararı |
|---|---|
| HEAD yanıtı; 1xx, 204 veya 304 yanıtı | Gövde yok |
| CONNECT için başarılı 2xx | Başlık sonrasında tünel |
| Son transfer coding `chunked` | Chunk dizisinin bitişi |
| Transfer-Encoding yok, geçerli Content-Length var | Belirtilen bayt sayısı |
| İstekte framing alanları yok | Gövde sıfır bayt |
| Uygun uzunluğu bildirilmemiş diğer yanıt | Bağlantı kapanışıyla sınırlama |

Gönderici Content-Length ve Transfer-Encoding’i birlikte üretmemelidir. Geçersiz/çelişkili framing normal veri gibi iletilmez. Bildirilen uzunluk tamamlanmadan kapanış, eksik mesajdır. Chunk sayıları onaltılıdır; chunked çerçeve baytları içerik baytlarından ayrıdır. HTTP/1.1 bağlantıları varsayılan olarak yeniden kullanılabilir; yeniden kullanım öncesi gövdenin tamamının tüketilmesi veya bağlantının kapatılması gerekir. [RFC 9112 §6–7 ve §9.3](https://www.rfc-editor.org/rfc/rfc9112.html).

## Sentetik bayt defteri

Bu iki örnek aynı üç ASCII karakterini taşır. `\r\n` gerçek iki baytı gösterir; Markdown satır sonlarını doğrudan paket sanma.

```text
Uzunlukla sınırlı gövde:
  Content-Length: 3
  body = b"KLM"
  içerik uzunluğu = 3

Chunked gövde:
  Transfer-Encoding: chunked
  wire_body = b"3\r\nKLM\r\n0\r\n\r\n"
  decoded_content = b"KLM"
  çerçeveli gövde = 13 bayt; içerik = 3 bayt
```

Kendi muhasebemiz: ilk boyut satırı 3 bayt, veri 3, veri sonrası ayırıcı 2, son chunk ve boş trailer sonu 5 bayt; toplam 13. Bu hesabı “Content-Length her zaman toplam gönderilen bayt sayısıdır” gibi bütün başlıkları da kapsayan bir kurala dönüştürme.

Başka bir sentetik içerik `İZ` olsun: iki Unicode karakteri, UTF-8’de üç bayttır. Yerel AP01 modeli bu karakter/bayt ayrımını öğretir; modeli yalnız kendi belgelenmiş altkümesinde kullan. [AP01](../uygulamalar/ps-ap01.md) chunked veya HTTP/2 parser’ı değildir.

Bir TCP okuma çağrısının 13 baytı bir kerede verdiğini varsayma. Ders modelinde aynı byte dizisini `[2, 4, 7]` veya `[13]` uzunluklu parçalara ayırmak içeriği değiştirmemelidir. Bu bir parser tasarım invariantıdır; burada socket veya gerçek TCP uygulaması çalıştırılmadı.

## Bağlantı ömrü ve geçiş durumu

Bir bağlantıda birden çok HTTP/1.1 alışverişi bulunabilir; mesaj sınırı ile bağlantının ömrünü ayrı modelle. Ders defterinde `bağlantı-id`, `istek-sırası`, `mesaj-bitiş-gerekçesi` ve `yeniden-kullanılabilir` sütunları tut. “200 geldi” bilgisi bu sütunların hepsini kendiliğinden doldurmaz.

Protokol değişimi başka bir durum geçişidir. RFC 9931, HTTP/1.1 üzerinde iyimser geçişin sınırlarını günceller. Güvenilmeyen TCP istemcileri adına CONNECT gönderen proxy istemcisi, 2xx’i beklemeli ve/veya `Connection: close` göndermelidir. Reddedilen CONNECT sonrası proxy sunucu bağlantıyı kapatır; belgelenmiş uyumlu istemciler için tanımlı istisna vardır. Bu kuralı bütün HTTP sürümlerine aynı şekilde genelleme. [RFC 9931 §3 ve §8](https://datatracker.ietf.org/doc/html/rfc9931#section-8).

```mermaid
stateDiagram-v2
    [*] --> HTTP_mesaji
    HTTP_mesaji --> Gecis_yaniti_bekleniyor: CONNECT istegi
    Gecis_yaniti_bekleniyor --> Tunel: Basarili 2xx
    Gecis_yaniti_bekleniyor --> Kapat: Red yaniti ve temel politika
    Tunel --> Kapat: Akis sonu
    Kapat --> [*]
```

Çizim normal ders politikasını gösterir; bütün hata, retry ve ürün istisnalarının durum makinesi değildir. Henüz doğrulanmamış geçişe ait veriyi, geçiş kesinleşmiş gibi sonraki duruma yerleştirmemek ana fikirdir.

## HTTP/2 mesajı ve stream sınırı

HTTP/2 aynı bağlantıda stream’ler kullanır. Mesaj HEADERS, gerekirse CONTINUATION, DATA ve isteğe bağlı trailer alanlarından oluşabilir; END_HEADERS alan bloğunu, END_STREAM ilgili yönün bitişini belirtir. `content-length` bulunabilir ama framing’in yerine geçmez; içerik uzunluğuyla tutarlı olmalıdır. Chunked kullanılmaz. Normal alan adları küçük harflidir; pseudo-header’lar normal alanlardan önce gelir. [RFC 9113 §5 ve §8](https://www.rfc-editor.org/rfc/rfc9113.html#section-8).

Burp için pratik kontrol verileri: `:method` yöntem, `:path` yol ve query, `:authority` hedef authority, `:scheme` scheme, yanıtta `:status` durum bilgisini taşır. Burp tek mesaj görünümünde frame’leri birleştirerek sunar. Bu görünüm gerçek frame yerleşimini kanıtlamaz. [Burp HTTP/2 temelleri](https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users).

Bu tablo özgün, çözümlenmiş bir mesaj modelidir; HPACK bayt kodlaması değildir:

| Stream | Olay | Model verisi |
|---:|---|---|
| 1 | HEADERS | `:method=POST`, `:scheme=https`, `:authority=ornek.example.test`, `:path=/etiket`, `content-length=3`; alan bloğu bitti |
| 3 | HEADERS | Bağımsız bir GET; alan bloğu ve istek yönü bitti |
| 1 | DATA | `KLM`; istek yönü bitti |

Stream 3’ün araya girmesi stream 1’in içeriğine `GET` eklemez. İstek yönünün bitmesi, aynı stream’deki yanıtın tamamlandığını da söylemez. Bu tabloyu okurken her satırı önce stream’e, sonra mesaj yönüne bağla. Pseudo-header adındaki `:` semantik adın parçasıdır; HTTP/1 satırında alan ile değeri ayıran kolonla aynı iş değildir. Normatif ad/alan kuralları için RFC 9113 esas alınır.

## HTTP/2 ile HTTP/1.1 arasındaki çeviri sınırı

Çevirici iki ayrı protokol sözleşmesini uygular. H2 `:authority` değerinden gerekli H1 Host üretilir; connection-specific alanlar H2’ye taşınmaz. H2’de `Connection`, `Keep-Alive`, `Transfer-Encoding` gibi alanlar geçerli değildir; `TE: trailers` sınırlı istisnadır. Alanlarda NUL/CR/LF yasaklarını denetlemek de gereklidir. [RFC 9113 §8.2–8.3 ve §10.3](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2.2).

Sentetik çeviri kontrolümüzde uygulama içeriği `KLM` kalsın. Çeviri defteri için şu eşitlikleri seç:

- Hedef kaynak ve yöntem anlamı korunuyor.
- Çözümlenmiş içerik baytları aynı kalıyor.
- Her tarafta mesajın bitişi kendi protokolüne göre belirleniyor.
- Çeviri sırasında atılan veya yeniden üretilen alanlar açıklanabiliyor.

İki taraftaki ham iletim baytlarının eşit olması beklenmez. Bu yüzden yalnız metinsel diff veya toplam paket boyutunu “aynı istek” kanıtı sayma. İki ayrı hop için protokol, bağlantı ve stream/mesaj kimliği gerekir. TLS A’da ALPN ile `h2` seçilmiş olması, TLS B’nin sonucunu belirlemez. [ALPN bağlantı seçimi, RFC 7301 §3.2](https://www.rfc-editor.org/rfc/rfc7301#section-3.2).

## Burp görünümü ile RFC kuralını ayırmak

Burp’un HTTP/1 biçimli mesaj editörü HTTP/2 bileşenlerini okunabilir alanlara eşler. Editörde yapılan değişikliklerde alan adlarını küçültme, Connection alanını kaldırma ve Host konumunu düzenleme gibi normalizasyonlar belgelenmiştir. Inspector farklı bir düzenleme yüzeyidir; araç yüzeylerinin aynı girdiye aynı dönüşümü uyguladığını varsayma. Bu not kasada Burp çalıştırıldığı veya gerçek giden frame’lerin yakalandığı iddiası taşımaz. [Burp normalizasyon belgesi](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor).

Öğrenme defterinde dört sütun kullan: **editöre yazdığım**, **aracın gösterdiği**, **gönderildiğini gözlediğim**, **karşı uçta gözlediğim**. Son iki sütun için veri yoksa boş bırak. Ekranda HTTP/1 benzeri bir satır görmeyi protokolün HTTP/1.1 olduğunun kanıtı sayma; araç sürümü, protokol seçimi ve ilgili bağlantı kaydını birlikte değerlendir.

## Çözümlü alıştırmalar

1. `Content-Length: 3` olan sentetik isteğin gövdesi `İZ`. Karakter sayısını kullanırsan neyi yanlış hesaplamış olursun?
2. Yukarıdaki chunked gösterimde 13 yerine 3 baytı framing gövdesinin toplamı sayan ölçüm neyi atlıyor?
3. H2 tabloda stream 3 bittiğinde stream 1 hakkında hangi iki sonuç çıkarılamaz?
4. Editör alan adını küçülttü ve Connection satırını kaldırdı. “Origin bu dönüşümü yaptı” sonucunu yazmak için hangi kanıt eksik?

> **Success:** Gerekçeli çözümler
> 1. Kod noktası sayısını kodlanmış byte uzunluğu yerine koyarsın. `İ` iki, `Z` bir UTF-8 baytıdır; içerik 3 bayt eder. Metni yeniden kodlama veya sondaki ek satır sonu bu hesabı değiştirebilir; gerçek body baytlarını temel al.
> 2. Boyut satırları ile ayırıcıları atlar. İki sayı farklı katmanları ölçer. Defterde framing boyutu ve çözümlenmiş içerik boyutunu ayrı adlandır.
> 3. Stream 1’in istek yönünün bittiği ve yanıtının tamamlandığı sonuçları çıkmaz. Her stream’in olay dizisi ayrı tutulur.
> 4. Dönüşümün araçta mı, ara proxy’de mi, origin’de mi gerçekleştiğini ayıran hop kanıtı eksik. Belgelenmiş araç normalizasyonu olası açıklamadır; karşı uç davranışı kanıtı değildir.

## Doğrulama ve devam sınırı

Kaynak kontrol tarihi 2026-10-30. H1 için RFC 9112 ve ilgili RFC 9931 güncellemesi; H2 için RFC 9113 esas alındı. Burp belgeleri 2026-10-29 güncelleme tarihini gösterdi, Community ve Professional etiketleri taşıyor. Tam HPACK kodlayıcı, flow-control uygulaması, HTTP/3, bütün CONNECT/Upgrade varyantları ve gerçek ara sunucu uyumluluk testi bu derste tamamlanan kapsam değildir. Kaynakların yalnız belirtilen bölümleri okundu. Byte örneği aritmetiği yerelde kontrol edildi; canlı protokol/araç uygulaması doğrulanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9113.html)
- [datatracker.ietf.org](https://datatracker.ietf.org/doc/html/rfc9931)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7301)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor)
