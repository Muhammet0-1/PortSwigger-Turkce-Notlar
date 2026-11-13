---
id: ps-r1b92c5df3d57
title: E-posta kimliğinde parser farkı teslim adresi ve yetki bağı
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF03
- PF09A
- PF10
kaynaklar:
- https://portswigger.net/research/splitting-the-email-atom
- https://www.rfc-editor.org/rfc/rfc5321.html
- https://www.rfc-editor.org/rfc/rfc2047.html
- https://www.rfc-editor.org/rfc/rfc5890.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md), [PF09A](../temeller/ps-pf09a.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# E-posta kimliğinde parser farkı teslim adresi ve yetki bağı

## Kaynak katkısı ve okuma kapsamı

Gareth Heyes'in **Splitting the email atom** araştırması 7 Ağustos 2024, 21:32 UTC'de yayımlandı; güncelleme 27 Haziran 2025, 13:49 UTC. Yazı, uygulamanın izin verdiği e-posta kimliğiyle posta zincirinin teslim ettiği kimliğin ayrılabileceğini inceler; ikinci hat olarak hatalı IDN dönüşümünün sunum bağlamını bozmasını işler. [Birincil araştırma](https://portswigger.net/research/splitting-the-email-atom)

HTML gövdesinin bütün bölümleri okundu. Bazı payload/kanıt ayrıntıları görsellerde olduğu için bu hücreler ve ekran görüntüleri okunmuş sayılmadı; kaynak **kısmen okundu**. PDF, Black Hat slaytları, video, GitHub deposu ve CTF ayrıca okunmadı/çalıştırılmadı. Bu ders **açıklama amaçlıdır**; SMTP mesajı, hesap kaydı veya dış callback üretmez.

## Dört farklı e-posta temsili

Özgün düşünce modelimizde aynı işlem dört veri taşır: kullanıcının yazdığı adres, uygulamanın yetki kararına kattığı adres, mailer'ın SMTP zarfında kullandığı alıcı ve ekranda gösterilen adres. Bunların benzer görünmesi aynı kimlik olduklarını kanıtlamaz. Mesajın `To` başlığı da SMTP teslim alıcısıyla aynı alan değildir; RCPT komutu zarf alıcısını belirler. [RFC 5321 §4.1.1.3](https://www.rfc-editor.org/rfc/rfc5321.html#section-4.1.1.3)

Bir kurum üyelik uygulaması düşün: `ogrenci@okul.test` kaydını kabul ediyor ve doğrulama bağlantısı gönderiyor. Beklenen özellik, onaylanan hesabın aynı seçilmiş posta kimliğine bağlı olmasıdır. Bağlantı başka bir alıcıya gidip tıklandığında ilk metnin domain'ini otomatik doğrulanmış saymak bu bağı koparır. Bu yalnız özgün örnektir; `.test` adreslerine posta gönderilmedi.

Yerel inceleme tasarımında dört temsil ayrı sütunlara yazılır. UI ekran görüntüsü teslim yolunun kanıtı değildir; mailer logundaki alıcı da tek başına uygulamanın hangi yetkiyi verdiğini göstermez. Domain kontrolü, posta kutusuna ulaşabilme ve kurum üyeliği üç farklı iddiadır.

## Quoted local-part yorum ve eski yönlendirme

Creating email domain confusion bölümü eski UUCP ve percent-hack yorumlarının bazı mailer sürümlerinde beklenmedik yönlendirme oluşturduğunu anlatır. [İlgili bölüm](https://portswigger.net/research/splitting-the-email-atom#creating-email-domain-confusion) Buradaki kalıcı ders, son `@` karakterinden bölmenin tam bir e-posta parser'ı olmamasıdır. Tırnak, escape ve yorumun hangi dilde yorumlandığı önemlidir.

Başlık adresi sözdizimi ile SMTP envelope sözleşmesini tek regex'e sıkıştırma. Tarihsel route biçiminin bir kütüphanede kabul edilmesi, modern bir web kayıt formunun onu desteklemek zorunda olduğu anlamına gelmez. RFC 5321, çağdaş istemcilerin source route üretmesini önermiyor. [SMTP RCPT kuralları](https://www.rfc-editor.org/rfc/rfc5321.html#section-4.1.1.3)

Düzeltme tasarımında ürünün desteklediği posta adresi alt kümesi açık seçilir ve mailer'a yapılandırılmış alıcı olarak aktarılır. “Bütün RFC biçimleri kabul edilsin” ile “kurum üyeliği bu string'in sonundan çıkarılsın” birlikte güvenilir bir yetki modeli oluşturmaz. Geçerli ama desteklenmeyen girdi kontrollü reddedilebilir; bunun kullanıcıya açıklanan bir ürün tercihi olduğu kaydedilir.

## Unicode daraltması normal kodlama değildir

Unicode overflows bölümünde belirli dönüşümlerin yüksek code point değerlerini tek byte aralığına daraltması incelenir. Kaynak, bu gözlemin tek başına başarılı e-posta bölme sağlamadığı bir örneği de korur. [Unicode overflows](https://portswigger.net/research/splitting-the-email-atom#unicode-overflows)

Özgün kâğıt modelimiz `n mod 256` işleminin bilgi kaybını gösterir: farklı tamsayılar aynı alt byte'a iner. Bu, UTF-8'in normal çalışma biçimi değildir. JavaScript'te bir code point oluşturmak da tek başına ASCII ayırıcıya dönüştürmez; arada daraltan belirli işlem bulunmalıdır. Araştırma hipotezi “Unicode var” değil, “hangi dönüştürücü hangi bilgi kaybını yapıyor?” olmalıdır.

Karşı kontrol, aynı görünümlü metinden çok dönüşüm öncesi/sonrası code point ve baytları karşılaştırır. Bir ayırıcı üretildi diye mailer'ın onu yapısal ayırıcı kabul ettiği sonucuna atlanmaz. Girdi doğrulamasının ardından yeni yapısal karakter oluşması ise sonraki parser sınırı için inceleme nedenidir.

## Encoded-word ile addr-spec sınırı

Encoded-word, Q/Base64 aktarımı ile charset yorumunu birleştirebilir. Araştırma belirli kütüphanelerin bunu beklenmedik adres konumlarında çözdüğünü gösterir. Ancak **RFC 2047 §5 encoded-word'ün addr-spec içinde bulunmasını yasaklar**; izin verilen başlık metni/phrase/comment bağlamları posta kutusu adresine genellenmez. Dolayısıyla kütüphane kabulünü “RFC bunu bütün adres içinde istiyor” diye öğretmemek gerekir. [Araştırma](https://portswigger.net/research/splitting-the-email-atom#encoded-word), [RFC 2047 §5](https://www.rfc-editor.org/rfc/rfc2047.html#section-5)

Özgün işlem çizelgesinde önce aktarım kodlaması çözülür, sonra elde edilen byte'lar seçilen charset ile metne dönüşür. Sonrasında bu metin yeniden adres veya SMTP komutu gibi yorumlanıyorsa yeni sınır oluşur. Bilinmeyen charset için sessiz tahmin yapmak ile açık ret farklı davranışlardır. Kontrol, dönüşümden önce kabul edilen kimliğin son alıcıyla eşleşmesini ister.

Ekranda görünen kişi adını çözen bir fonksiyon, envelope adresine uygulanmamalıdır. Bu ayrım PHPMailer karşı örneğini de anlamlı kılar: görüntü adı alanında çözme görmek, local-part veya domain alanında aynı zafiyetin bulunduğunu kanıtlamaz. Araştırmadaki başarısız istismar yolu başarısız kalır; olasılık doğrulanmış sonuca yükseltilmez.

## Vaka karşılaştırması neyi ayırır

Kaynak GitHub, Zendesk ve GitLab örneklerinde farklı doğrulama/mailer zincirleri; PHPMailer örneğinde ise sonuç alınmayan ayrı bağlam bildirir. Bu sistemlerin güncel durumu burada test edilmedi. [Encoded-word case studies](https://portswigger.net/research/splitting-the-email-atom#encoded-word-case-studies)

| Vaka ailesi | Öğretim sorusu | Kanıtı sınırlayan koşul |
|---|---|---|
| IdP e-posta iddiası | Doğrulama sonucu sonraki uygulamada hangi kuruma bağlanıyor? | IdP ve relying-party politikasının ikisi de gerekli |
| Domain sınırlı destek merkezi | Kayıt kabulü ile gerçek alıcı aynı mı? | Kayıt ve domain kısıtının etkin olması |
| Enterprise ve hosted ürün | Aynı isimli ürünler aynı mailer'ı mı kullanıyor? | Dağıtım ve yapılandırma farkı |
| Yalnız display-name çözümü | Adresin kendisi değişiyor mu? | Görüntü adı işlemek adres yetkisi değildir |

Bu tablo kaynak hedefleri için yeni bulgu değildir. Bir mail teslim gözlemini erişim kontrolü etkisine bağlamak için önce izin verilmemesi gereken işlemin hangi sözleşmeye göre reddedileceği gösterilir. Test hesabında yalnız doğrulama işaretinin değişmesiyle bütün bağlı kurum sistemlerine erişim iddiası kurulmaz.

## Punycode algoritması ve IDNA etiketi

Punycode ile IDNA aynı kavram değildir. Punycode bir kodlama algoritmasıdır; geçerli IDNA A-label belirli doğrulama kurallarını sağlayıp `xn--` öneki taşır. Bu önekle başlayan her metin geçerli A-label değildir. [RFC 5890 §2.3.2.1](https://www.rfc-editor.org/rfc/rfc5890.html#section-2.3.2.1)

Araştırmanın malformed Punycode hattı, hatalı bir decoder'ın beklenmeyen karakter üretmesini sunum sırasıyla birleştirir. [Punycode bölümü](https://portswigger.net/research/splitting-the-email-atom#punycode) Öğretim modelimizde uygulama metni HTML için encode ediyor, sonra başka dönüşüm çalıştırıyor olsun. İkinci dönüşüm yapısal karakter üretebiliyorsa ilk encoding artık son tüketim bağlamını korumaz. Çözüm son anlam değişiminden sonra uygun output encoding yapmak ve geçersiz IDNA biçimini kabul etmemektir.

Sadece bir decoder'ın string döndürmesi geçerli hostname oluştuğunu göstermez. Decode sonucu, yeniden encode eşdeğerliği, kabul edilen karakterler ve kullanım bağlamı ayrı denetlenir. URL dersindeki IDNA/Unicode ayrımı burada mailer ve UI arasında tekrar ortaya çıkar; mekanizma artık hedef erişiminden çok kimlik ve render zinciridir.

## Joomla zinciri ve etki basamakları

Trying to exploit Joomla bölümündeki ilk engel ile sonraki CSS zinciri aynı başarı değildir. Kaynak, ilk yaklaşımın kısıtlarla durduğunu; sonraki zincirde sunum hatasının birden fazla kullanıcı kaydı ve ayrı yönetici etkileşimiyle birleştiğini anlatır. [Joomla bölümleri](https://portswigger.net/research/splitting-the-email-atom#trying-to-exploit-joomla)

Öğretim için basamakları ayır: markup oluşumu, CSS bağlamı, hassas değerin erişilebilirliği, korunan işlemin tetiklenmesi, ayrıcalıklı kod değiştirme yetkisi. İlk basamağı gözlemek RCE kanıtı değildir. CSS injection ile JavaScript çalıştırma da aynı olay değildir. Bağlı videoyu izlemediğimiz için zaman damgası veya bağımsız yürütme kanıtı vermiyoruz; kaynakta anlatılan zincirin ön koşullarını değerlendiriyoruz.

## Araç yöntemi bonus materyal ve düzeltme

Methodology/Tooling, Hackvertor, Turbo Intruder ve malformed Punycode fuzzer bölümlerini araç kurulum reçetesi olarak uygulamadık. Araçların rolü dönüşümü üretme, gözleme ve daraltmadır; bu notta kod çalıştırma tag'i açılmadı, otomatik e-posta gönderilmedi. Bonus bölümündeki SMTP optional parameter ve eski yönlendirme örnekleri, aynı adresin farklı protokol gramerlerine tekrar girmesi dersini genişletir. [Yöntem ve bonus](https://portswigger.net/research/splitting-the-email-atom#methodology-tooling)

Özgün güvenli tasarımda posta kutusu kimliğiyle kurum yetkisi ayrılır. Doğrulama token'ı seçilmiş mailbox ve bekleyen hesaba bağlanır; adres değişirse eski doğrulama geçerli sayılmaz. SSO'dan gelen e-posta metni de tek başına kurum üyeliği olmaz. Bağımsız kurum üyelik kaydı veya güvenilir issuer/subject eşlemesi gibi uygulama politikaları gerekir.

Kaynağın 2024 tarihli düzeltme çizelgesi tarihsel sonuçtur; bugün herhangi bir hedefin yamalı/yamasız olduğunu kanıtlamaz. References içindeki üçüncü taraf çalışmalar, Materials deposu ve CTF ayrı kuyruktadır. Dış araştırmacıların katkıları PortSwigger'a mal edilmez. [Defence, Timeline ve Materials](https://portswigger.net/research/splitting-the-email-atom#defence)

## Çözümlü alıştırmalar

**Kolay:** `To` başlığında `ogrenci@okul.test` görünüyor. Ulaşan doğrulama mesajı bu kimliği tek başına doğrular mı?

> **Success:** Çözüm
> Hayır. SMTP zarf alıcısı, uygulamadaki bekleyen kimlik ve token bağı da gerekir. Başlık sunumu teslim ve yetki kararının yerine geçmez.

**Orta:** HTML encoding'den sonra IDN decode yapılıyor. Son çıktıda hiç script etiketi görmemek hangi iddiayı kanıtlamaz?

> **Success:** Çözüm
> Çıktının bütün HTML/CSS bağlamlarında veri kaldığını kanıtlamaz. Sonraki dönüşüm yapısal karakter yaratabilir; son sink için uygun encoding ve bağlam kontrolü gerekir. Script etiketi tek tehlikeli biçim değildir.

**Zor:** Kod yazmadan üç fixture tanımla: normal adres, desteklenmeyen encoded-word adresi, adres değişikliği sonrası eski token. Beklenen durumları seç.

> **Success:** Çözüm
> Normal adres aynı canonical mailbox ve hesaba bağlı tek kullanımlık doğrulama ister. Desteklenmeyen gramer mailer'a geçmeden reddedilir. Değişmiş adres için eski token yeni kimliği doğrulamaz. Bu gereksinim tablosu burada yürütülmüş SMTP testi değildir.

## İlgili dersler

Kimlik bağı [PF09A - OAuth ve OIDC Rollerini İşleme Bağlamak](../temeller/ps-pf09a.md); dönüşüm sırası [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md). Kullanıcı öğrenme ve Academy hesap durumu bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/splitting-the-email-atom)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc5321.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc2047.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc5890.html)
