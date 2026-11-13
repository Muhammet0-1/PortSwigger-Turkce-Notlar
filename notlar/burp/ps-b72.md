---
id: ps-b72
title: WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF03
- PF06
- B09
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-handshakes
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; özel kolonlar Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF06](../temeller/ps-pf06.md), [B09](ps-b09.md)

**Seviye:** orta  
**Edition:** Professional ve Community; özel kolonlar Professional  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak

## Hedef ve ön koşul

[PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md), [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) sonrasında WebSocket bağlantısı kurulmasıyla her uygulama işleminin yetkilendirilmesini ayrı koşullar olarak yaz. Logger HTTP trafiğinin kaydını öğretmişti; burada uzun ömürlü, iki yönlü iletişimin bağlamını ele alıyoruz. Araç belgeleri iki masaüstü edition'ı kapsar. Gerçek handshake veya mesaj gönderilmedi.

## Bağlantı kuran mesaj ile sonraki mesaj aynı katman değildir

WebSocket iki yönlü asenkron iletişim taşır; handshake bağlantıyı kuran HTTP aşamasıdır. Burp'un ilgili öğreticisi handshake'i ayrı bir bağlantı oluşturma girdisi olarak ele alır. [Genel akış](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets) ve [handshake](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-handshakes). Uygulama mesajlarıysa bağlantı kurulduktan sonra kendi veri sözleşmesine göre işlenir.

Özgün modelimiz bir ortak çizim odasıdır. A kullanıcısı C1 bağlantısını kurar; sonraki mesajlar `oda=mavi`, `eylem=renk-sec`, `renk=sari` alanlarını taşır. Handshake A'yı tanımış olsa bile her odanın erişim izni ayrı iş kuralıdır. C1'in kurulmuş olması A'nın bütün odalara yazabileceğini kanıtlamaz. Aynı şekilde mesajda `kullanici=A` yazması sunucunun doğruladığı kimliğin bu alanı esas alması gerektiği anlamına gelmez.

## Bağlantı kimliği kullanıcı kimliği değildir

Kendi kayıt şemamız bağlantı ID, handshake referansı, beklenen kullanıcı/rol, oda ve mesaj yönünü ayrı tutar. Tek kullanıcının iki açık bağlantısı olabilir; aynı URL'ye farklı kullanıcılar bağlanabilir. URL, port veya TLS bilgisi tek başına hangi hesabın hangi yetkiyle işlem yaptığını açıklamaz.

Sentetik örnekte C1 A adına, C2 B adına aynı `/cizim` URL'sine bağlansın. Yalnız URL'ye göre birleştirilen mesaj defteri, C2'nin oda değişikliğini C1'in devamı sanabilir. Mesaj kimliğiyle bağlantı kimliğini de birleştirmeyiz: bir bağlantıda birden fazla mesaj bulunur. Uzun ömürlü iletişimde doğru korelasyon anahtarı gözlemin hangi bağlama ait olduğunu korur.

## Clone ile attach aynı eylem değildir

Belge, mevcut bağlantıdan clone ile yeni handshake taslağı üretmeyi, Connect ile bağlantı kurmayı ve Attach ile Repeater sekmesini seçilen bağlantıya bağlamayı ayırır. Host, port ve TLS tercihi yeni bağlantının hedefini etkiler. [Bağlantı adımları](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-handshakes#steps).

Kendi düşünce deneyimizde analist C2'yi oluşturmuş fakat sekmeyi hâlâ C1'e bağlı bırakmış olsun. Sonraki mesajın B bağlamıyla gittiğini sanmak hatalıdır. Bağlantının listede görünmesi ile o sekmenin onu kullanması farklıdır. Aynı nedenle handshake şablonunda bir alanı değiştirmek, eski açık bağlantının kuruluş koşullarını geriye dönük değiştirmez. Yeni ve eski bağlantının kayıtları açıkça ayrılmalıdır.

## Origin ve uygulama yetkisi farklı sorulardır

Origin bilgisi tarayıcının başlattığı bağlantı bağlamını anlamaya yardım eder; sunucunun kullanıcı ve nesne yetkisi kararının yerine geçmez. Özgün modelde doğru origin'den gelen A yine yalnız izinli odaya yazabilmelidir. Yanlış origin'in reddi, A'nın başka odaya erişemediğini tek başına kanıtlamaz. Bu ders belirli bir CSWSH labını çözmüş sayılmaz; ilgili Academy ailesi ayrı öğretim alanıdır.

Çalışma defteri normal bağlantının kurulmasını, geçerli mesajın işlenmesini ve izinli nesne etkisini ayrı pozitif kontrollerle tanımlar. Bir bağlantı hatası uygulama mesajının reddiyle aynı değildir. Bir mesaj görünmesi de iş değişikliğinin tamamlandığı anlamına gelmez. Her sonuç, gözlenen katmanla sınırlı yazılır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. C1 bağlantısı kuruldu. A bütün odalara yazabilir mi? Bu sonuç çıkmaz; bağlantı kabulü ile oda/işlem yetkisi ayrıdır.
2. C2 clone edilip oluşturuldu, sekme C1'e bağlı. Sonraki mesaj hangi bağlamı kullanır? Sekmenin bağlı olduğu C1; C2'nin varlığı otomatik attach anlamına gelmez.
3. C1/A ve C2/B için iki satırlı kontrol tablosu kur. Aynı URL'ye rağmen ayrı handshake referansı, kullanıcı beklentisi, oda ve mesaj kimliği kullan; yalnız URL'ye göre birleştirme.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [Testing for WebSocket vulnerabilities with Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets)
- [Manipulating WebSocket handshakes with Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-handshakes)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-handshakes)
