---
id: ps-b76
title: HTTP2 editör normalleştirmesi Inspector ve protokol kanıtı
tur: ders
seviye: orta
on_kosullar:
- PF08
- B08
- B17
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor
- https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users
- https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks
- https://portswigger.net/burp/documentation/desktop/http2
- https://www.rfc-editor.org/rfc/rfc9113.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; kurulu sürüm doğrulanmadı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [B08](ps-b08.md), [B17](ps-b17.md)

**Seviye:** orta  
**Edition:** Professional ve Community; kurulu sürüm doğrulanmadı  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTTP2 editör normalleştirmesi Inspector ve protokol kanıtı

## Hedef ve ön koşul

[PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md), [B08 - Message editor ve Inspector ile temsil bayt ayrımı](ps-b08.md) ve [B17 - HTTP ayarları streaming ve bağlantı ömrü](ps-b17.md) sonrasında ekrandaki HTTP/1 benzeri metinle HTTP/2 alanlarını ayır ve bir karşılaştırmada hangi katmanın değiştiğini kaydet. Temel framing/HPACK anlatımı PF08'dedir; bu ders Burp gösteriminin deney sonucunu nasıl etkilediğini işler. Professional ve Community dokümanları incelendi. Aşağıdaki karşılaştırmalar ağsız düşünce modelleridir.

## Editör alanları yeniden kuran bir görünüm sunar

Burp HTTP/2 mesajını HTTP/1 biçimine benzeyen editörde gösterir: request line yöntem/yola, Host ise authority'ye eşlenir. Değişiklikleri geri dönüştürürken header adlarını küçük harfe çevirir, Connection alanını kaldırır, Host konumunu geri alır; gönderimden sonra görünüm buna göre güncellenir. [Normalleştirme belgesi](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor).

Kendi modelimizde öğrenci `X-Egitim` ile `x-egitim` arasında iki ayrı koşul denediğini sansın. Eğer düzenleme yolu ikisini aynı alan adına dönüştürüyorsa iki farklı girdi taslağı aynı gönderim koşuluna ulaşır. Aynı yanıt artık “sunucu büyük/küçük harfi aynı işledi” sonucunu tek başına desteklemez: değişiklik sunucuya ulaşmadan silinmiş olabilir. Kontrolün ilk sorusu, amaçlanan değişkenin gözlem noktasına gerçekten taşınıp taşınmadığıdır.

Bu akıl yürütme sadece header adı için geçerli değildir. Bir kayıt yazılırken taslak, etkin araç ayarı ve gönderime ait görünüm ayrı tutulursa araç kaynaklı dönüşüm uygulama davranışıyla karışmaz. Ekrandaki düzenlenebilir satırı doğrudan paket yakalama çıktısı diye adlandırmayız.

## Host konumu neden sabit görünebilir

HTTP/2 pseudo-header'ları sıradan alanlardan önce gelir. Burp'un editöründeki Host konumu bu eşlemeyle ilişkilidir; Inspector ayrı alan görünümü sağlar. [Host açıklaması](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor#why-can-t-i-move-the-host-header).

Özgün bir ders defterinde öğrenci Host satırını en alta sürükler fakat araç tekrar eski yere taşır. “Sunucu sıralamayı düzeltti” diye yazmak için erken davranmıştır; değişiklik henüz yerel gösterim aşamasında geri alınmış olabilir. Kaynak defteri bu olguyu “editör eşlemesi” olarak kaydeder. Sıralama kuralını açıklamak, sıra dışı bir mesajın kabul edildiğini göstermek değildir.

## Inspector daha doğrudan alan görünümüdür paket görüntüsü değildir

Inspector Name/Value alanlarıyla çalışır; frame'lerin gerçek ikili gösterimi sunulmaz. [Inspector kapsamı](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks) ve [frame gösterimi](https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users#frames). Inspector üzerinden düzenleme editör normalleştirmesini atlayabilir; Connection alanı ise varsayılan olarak yine çıkarılır ve Repeater seçeneğiyle yönetilir. [İstisna](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor#sending-requests-without-any-normalization).

Kendi ölçüm planımızda “Inspector kullandım, her byte aynen gitti” cümlesi yerine hangi alanın hangi değerle temsil edildiğini yazarız. Bir uygulama değişkenini sabit tutmakla taşıma kodlamasını sabit tutmak farklıdır. Ayrıştırılmış alan listesi HPACK kodlama seçimini, frame sınırlarını veya TCP paket düzenini tek başına kanıtlamaz. Bu ders bir wire capture üretmedi.

## Temsil edilebilir alan standartça geçerli olmayabilir

Araç bir alanı oluşturmaya izin verebilir; bu, alıcıların onu geçerli sayması gerektiği anlamına gelmez. RFC 9113 §8.2 büyük harfli alan adlarını ve NUL/CR/LF içeren değerleri reddedilmesi gereken koşullar arasında tanımlar. §8.3'te pseudo-header adları `:` ile başlar. [Normatif sözleşme](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.2).

Burp basics sayfasının iki noktanın yalnız sunum olduğu ifadesi, alanın semantik adıyla sıkıştırılmış wire temsilini karıştırmaya elverişlidir. `:method` adındaki iki nokta anlamın parçasıdır; sıkıştırılmış gösterimde her kullanılışında bağımsız literal byte dizisi görülmesini beklemek başka bir iddiadır. PF08 bu iki düzeyi ayırır. Bir gösterimin okunabilir olması, standardın bütün kurallarını uyguladığı anlamına gelmez.

## Protokol kanıtını doğru bağlantıya bağla

Burp varsayılanı ALPN desteğine göre seçebilir; uygun düzenleme bağlamında Inspector isteğe özel seçim sunar. Proxy listener tarafındaki HTTP/2 ayarı Burp→sunucu hop'unu değiştirmez. History'deki protokol bilgisi ise düzenleme anahtarı değildir. [Protokol ve bağlantı ayarları](https://portswigger.net/burp/documentation/desktop/http2).

Özgün tabloda browser→Burp satırı HTTP/1.1, Burp→uygulama satırı HTTP/2 olsun. Tek sütunda “H2 kapalı” yazmak bu düzeni yanlış anlatır. İki hop için ayrı protokol, ayar kaynağı ve gözlem referansı yazmak sorunu çözer. Bir browser ayarıyla sunucu tarafındaki mesajın biçiminin değiştiği varsayılmamalıdır. Yanıt farkını yorumlamadan önce karşılaştırılan isteklerin aynı uygulama durumu ve doğru hop üzerinden geldiği açıklanır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Editördeki iki header yazımı tek küçük harfli ada dönüştü. Aynı yanıt hangi iddiayı kanıtlamaz? Sunucunun iki farklı adı kabul ettiğini; sunucu aynı alanı almış olabilir.
2. Inspector kullanıldı. Connection alanının kesin korunduğu söylenebilir mi? Hayır; belirtilen varsayılan istisna ve etkin Repeater ayarı kontrol edilmelidir.
3. İki hop'lu sentetik kanıt tablosu kur. Browser→Burp için H1, Burp→uygulama için H2 yaz; her satıra ayrı ayar/gözlem kaynağı ekle. Listener tercihini bütün yolun protokolü diye genelleme.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [HTTP/2 normalization in the message editor](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor)
- [HTTP/2 basics for Burp users](https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users)
- [Performing HTTP/2-exclusive attacks](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks)
- [Working with HTTP/2 in Burp Suite](https://portswigger.net/burp/documentation/desktop/http2)
- [RFC 9113 — HTTP/2 §8.2–8.3](https://www.rfc-editor.org/rfc/rfc9113.html)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/http2-normalization-in-the-message-editor)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/http2-basics-for-burp-users)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9113.html)
