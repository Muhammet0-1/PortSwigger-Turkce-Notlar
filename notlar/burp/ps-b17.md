---
id: ps-b17
title: HTTP ayarları streaming ve bağlantı ömrü
tur: ders
seviye: orta
on_kosullar:
- B07
- B08
- B13
- PF08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/network/http
- https://portswigger.net/burp/documentation/desktop/settings/tools/proxy
- https://portswigger.net/burp/documentation/desktop/settings/tools/repeater
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B07](ps-b07.md), [B08](ps-b08.md), [B13](ps-b13.md), [PF08](../temeller/ps-pf08.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTTP ayarları streaming ve bağlantı ömrü

## Hedef

[B07 - Repeater gruplarında sıra bağlantı ve paralellik](ps-b07.md) ve [B08 - Message editor ve Inspector ile temsil bayt ayrımı](ps-b08.md) sonrasında yanıtın tamamlanma anını, protocol seçimini ve redirect'i araç ayarı bağlamında yorumla. Kaynak Community/Professional etiketlidir. Bu ders SSE sunucusu veya tarama çalıştırmaz.

## Streaming normal yanıt gibi bitmeyebilir

Bir yanıt sürekli veri aktarıyorsa store-and-forward yaklaşımı tamamlanmasını bekleyerek browser'ı bekletebilir. Burp'ün streaming işlemesi Proxy'de akışı iletir, Repeater'da geldikçe görünümü yeniler; diğer araçların davranışı aynı değildir. Streaming'i saklama ve chunk metadata dönüşümü ayrıca seçilir. [HTTP settings](https://portswigger.net/burp/documentation/desktop/settings/network/http).

Özgün yerel örnek: `Content-Type: text/event-stream` yanıtı iki ayrı `data:` olayı gönderip açık kalıyor. Browser'da ikinci olayın beklenmesi bağlantı arızası olmayabilir. Test oracle'ı “TCP kapanınca başarı” olursa geçerli SSE yanlış başarısız sayılır. Bunun yerine belirli olayın geldiği süre, olay sırası ve bilinçli iptal koşulu tasarlanır.

Temsilî gövde:

```text
data: {"adim":1}

data: {"adim":2}

```

Bu görünümün HTTP chunk çerçevelerini göstermediğini unutma. İçerik metni ile HTTP framing ayrı katmanlardır. Akışı tamamen saklamak büyük veri üretebilir; hiç saklamamaksa sonradan içerik incelemesini sınırlar. Öğretim örneği birkaç sentetik olayla sınırlıdır.

## Araç override ve protokol

HTTP/1 keep-alive ve HTTP/2 tercihi proje düzeyinde tanımlanabilir, bazı araçlarda override vardır. Proxy'nin outbound connection davranışı da kendi ayarına sahip olabilir. Bu nedenle “Burp daima yeni bağlantı açar” gibi tek genel cümle, seçilen aracı ve etkin ayarı belirtmeden yeterli değildir. Repeater bağlantı davranışı için [B07 - Repeater gruplarında sıra bağlantı ve paralellik](ps-b07.md) temel alınır.

Sunucu HTTP/2 duyuruyorsa seçilen protokolün ne olduğunu kaydet; HTTP/1 benzeri editör görünümünü gönderilen sürüm sanma. Bir sorunun yalnız ikinci istekte çıkması bağlantı yeniden kullanımı veya state ile ilişkili olabilir. Pozitif kontrol aynı protokolde tekrar; negatif kontrol kontrollü yeni bağlantıdır. İki değişkeni aynı anda değiştirmek çıkarımı zayıflatır.

## Redirect ve ara yanıt

İzin verilen redirect türleri genel HTTP ayarıdır, takip kararı ayrıca araçtan gelir. `100 Continue` bir ara yanıttır; onu uygulamanın son başarılı yanıtı gibi kaydetme. Burp'ün ara header'ları işleme/gösterme seçimi bu görünümü etkileyebilir.

Örnek: POST için önce 100, sonra 401 geldiğini varsay. Sonuç “100 başarı” değildir; istek gövdesini gönderme aşaması ile uygulamanın kimlik kararı ayrıdır. Aynı şekilde son 200 görülen redirect zinciri ilk 302 ve oturum değişimini gizleyebilir.

<details><summary>Alıştırmalar ve çözümler</summary>

1. SSE bağlantısı açık; yanıt başarısız mı? Olay ve süre sözleşmesi olmadan söylenemez; açık kalması tasarım olabilir.
2. Repeater protocol HTTP/2 fakat editör `GET ... HTTP/1` benzeri görünüyor. Hangisi incelenir? Inspector/request attributes ve gerçek protokol bağlamı.
3. İki olaylı akış için oracle yaz: ilk/ikinci olayın değeri ve sırası doğru, üçüncü olay beklenmiyor, belirli sürede iptal. TCP kapanmasını tek başarı şartı yapma.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [HTTP settings](https://portswigger.net/burp/documentation/desktop/settings/network/http)
- [Proxy settings](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy)
- [Repeater settings](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/network/http)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)
