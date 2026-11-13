---
id: ps-ap09
title: Araştırmadan yerel modele hipotez düzeltme ve regresyon
tur: uygulama
seviye: orta-ileri
on_kosullar:
- PF02
- PF10
- R6af8be674919
- Rfe5b46e68876
- R8c9bafe9b109
kaynaklar:
- https://portswigger.net/research/scalable-vector-grief
- https://portswigger.net/research/crlf-powered-desync-attacks
- https://portswigger.net/research/the-fragile-lock
- https://portswigger.net/research/can-ai-do-novel-security-research
- https://www.rfc-editor.org/rfc/rfc9110.html
- https://www.w3.org/TR/xmldsig-core1/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF10](../temeller/ps-pf10.md), [R6af8be674919](../arastirmalar/ps-r6af8be674919.md), [Rfe5b46e68876](../arastirmalar/ps-rfe5b46e68876.md), [R8c9bafe9b109](../arastirmalar/ps-r8c9bafe9b109.md)

**Seviye:** orta-ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Araştırmadan yerel modele hipotez düzeltme ve regresyon

## Amaç ve kapsam kararı

Bir araştırma makalesinden hareketle sınanabilir küçük bir özellik seç, hatalı davranışı göster, düzeltmeyi aynı koşullarda kontrol et ve aktarım sınırını yaz. Bu atölye önceki üç modeli **aynı kaynak dosyalarından** kullanır. Kodu kopyalayan ikinci bir uygulama oluşturmaz.

Kapsam **LAB / devam**: yalnız bu kasa için üretilmiş sabit sentetik XML, byte dizileri ve Node kayıtları. Soket, tarayıcı, gerçek oturum, dış hedef, scanner veya Academy lab oturumu yok. Girdi boyutları sınırlıdır; testler on saniyelik bütçeyle yürütüldü. Makalelerin gerçek istismar zincirleri bu atölyede doğrulanmış sayılmaz. Kullanıcının kendi öğrenme veya hesap durumu **bilinmiyor**.

## Araştırmadan küçük bir özelliğe

Kaynaklı araştırma ile özgün öğrenme modeli arasına açık bir sınır koy. SVG araştırması farklı yorumlayıcı bağlamlarını, CRLF araştırması verinin mesaj yapısına dönüşmesini, SAML araştırması imza işleme ve tüketim arasındaki tutarsızlıkları inceler. Biz bu büyük zincirlerden üç dar değişmez seçiyoruz. Kaynak makalelerin bütün sonuçları bu değişmezlere indirgenemez. [SVG](https://portswigger.net/research/scalable-vector-grief), [CRLF](https://portswigger.net/research/crlf-powered-desync-attacks), [SAML](https://portswigger.net/research/the-fragile-lock)

| Model | Ölçülen özellik | Ölçülmeyen mekanizma |
|---|---|---|
| namespace_model | Element local name'inin namespace URI'sinden ayrılmaması | SVG sanitizer, browser XSS, attributes ve CSS |
| header_model | Decode edilmiş değerin yeni alan satırı oluşturmasının engellenmesi | Nginx, gerçek HTTP parserı, desync, queue poisoning |
| signature_boundary_model | Dönüşüm hatasının boş başarıya çevrilmemesi; tüketilen düğüm bağı | XML c14n, dijital imza, SAML oturum açma |

Bir modelin basit olması eksiklik değildir; sınırının saklanması eksikliktir. Örneğin namespace modelinin foreign element'i reddetmesi, SVG'nin bütün tehlikeli özelliklerini temizlediğini göstermez. Bu yüzden “güvenli sanitizer yazdım” yerine “element kimliğinin URI kısmını koruyan politikayı sınadım” de.

## 1. Hipotezi önce yaz

Her deney için tek cümlede koşul, değişken ve beklenen ayrım bulunmalı. Bu uygulama için üç hipotez:

1. Aynı local name farklı namespace'e bağlanırsa, local-name-only politika kabul ederken expanded-name politikası reddetmelidir.
2. Encoded CRLF çözülüp bir header değerine katılırsa, zayıf birleştirici fazladan alan üretirken son değer denetimi girdiyi reddetmelidir.
3. Dönüşüm istisnası boş byte dizisine çevrilirse boş verinin digest'i yanlış başarı doğurabilir; hata bilgisini koruyan sürüm reddetmelidir.

Bu hipotezler bir ürün adı veya CVE başarı iddiası taşımaz. Bir hipotez değişkenine “saldırı” adı vermek, testin onu ölçtüğünü kanıtlamaz. Önce normal girdinin çıktısını belirle; sonra yalnız ilgili alanı değiştir. Değişkenlerin aynı anda değiştirilmesi hangi farkın sonuca yol açtığını belirsiz bırakır.

## 2. Baseline ve karşı kontroller

| Deney | Pozitif kontrol | Negatif veya eşdeğer kontrol | Düzeltme kontrolü |
|---|---|---|---|
| Namespace | Farklı URI ile zayıf kabul | Aynı URI'ye bağlı farklı prefix kabul | Farklı URI ret, normal URI kabul |
| Header | Decode sonrası ek satır | Decode edilmemiş percent metni yeni alan değil | CR/LF/NUL/DEL ret, sıradan değer kabul |
| Dönüşüm | Hata + boş hash zayıf kabul | Meşru boş başarılı dönüş ile hata ayrımı | Hata ret, normal digest kabul |
| Nesne bağı | Doğrulanan A yerine B seçimi | A doğrulanıp A kullanılır | B, bilinmeyen ve yinelenmiş kimlik ret |

İkinci sütun bilinçli hatanın görüldüğünü, üçüncü sütun kontrolün aşırı geniş olmadığını, dördüncü sütun düzeltmenin işlevi bozmadığını sınar. Yalnız kötü örneği reddeden bir test, bütün girdileri reddeden uygulamadan da geçebilir. Normal örneğin kabulünü bu yüzden ayrı tutuyoruz.

## 3. Minimal gösterimi çalıştır

Aşağıdaki komutları kasanın `Siber Güvenlik/PortSwigger` dizininden çalıştır. Python standart kütüphanesi yeterlidir; global paket kurulumu yoktur.

```bash
python -B '60 - Araştırmalar/Ornekler/namespace_model.py'
python -B '60 - Araştırmalar/Ornekler/header_model.py'
python -B '60 - Araştırmalar/Ornekler/signature_boundary_model.py'
python -B -m unittest discover -s '60 - Araştırmalar/Ornekler' -p 'test_*.py' -v
```

Beklenen program çıktıları sırasıyla:

```text
baseline: weak=True strict=True
foreign: weak=True strict=False
prefixed: weak=True strict=True

baseline fields: 2
unsafe fields: 3
safe rejected: invalid X-Lab field value

weak accepts error: True
strict accepts error: False
binding rejected: verified/consumed node mismatch
```

Bu çıktılar önceki partilerde gerçekten çalıştırıldı; ikinci partide bütün **15/15 test** Python 3.14.8 üzerinde yeniden geçti. Test logları çalışma dizininde saklanır; kasaya geçici test cache'i yazılmaz. Sistemde farklı Python sürümü kullanırsan kendi çalıştırma kaydına bunu ekle; eski sonucu yeni sürüm için doğrulama sayma.

## 4. Düzeltmenin yerini açıkla

Namespace modelinde düzeltme, elementin adını sadece görünen son parçayla karşılaştırmak yerine URI+local name olarak ele almaktır. Böylece prefix değişikliği davranışı bozmaz, anlamı değiştiren URI değişikliği reddedilir. Attribute'lar bu modelin dışında kalır; onları desteklemek ayrı bir özellik ve ayrı test ister.

Header modelinde kontrol, son serileştirilen değere uygulanır. Önce encoded metinde kontrol yapıp sonra decode etmek, yapısal karakteri kontrolün sonrasına taşır. HTTP alan değeri kuralları ile uygulamanın daha dar izinli karakter sözleşmesini ayır: model yalnız kendi `X-Lab` alanı için dar bir politika seçer. Bu genel bütün header'lar için evrensel parser değildir. [RFC 9110 §5.5](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.5)

Dönüşüm modelinde düzeltme, başarısızlığı boş başarıdan ayrı döndürmektir. Bu bir hash algoritması değişikliği değildir. Nesne bağında ise doğrulanmış kabul edilen kimlikle tüketilen kimlik aynı olmalıdır; yinelenmiş kimlik belirsizliğini reddederiz. Gerçek XML Signature, referans digest'leri ve SignedInfo doğrulaması yanında uygulamanın doğru nesneyi tüketmesini gerektirir. Modelde gerçek imza olmadığı için `verified_key` test fixture'ının sağladığı önkoşuldur. [XML Signature §3.2](https://www.w3.org/TR/xmldsig-core1/#sec-CoreValidation)

## 5. Sonucu kanıt düzeyinde kaydet

Bir deney kaydı altı satırdan oluşabilir: hipotez; kullanılan fixture; gözlenen çıktı; karşı kontrol; düzeltme sonucu; kapsam dışı kalan iddia. Örnek:

| Alan | Header deneyi kaydı |
|---|---|
| Hipotez | Son değer kontrolü yapılmadan eklenen decode edilmiş satır sonu alan sınırını değiştirir |
| Fixture | Dosyada tanımlı sentetik değer; dış hedeften alınmadı |
| Gözlem | Zayıf modelde alan sayısı 2'den 3'e çıktı |
| Kontrol | Decode edilmemiş percent metni aynı yapısal etkiyi üretmedi |
| Düzeltme | Son değer denetimi ValueError verdi, normal değer kabul edildi |
| Sınır | Bu model mesaj kuyruğu veya gerçek proxy içermiyor; desync bulgusu yok |

Notun yazılmış olması, örneğin çalışmış olması ve kullanıcının bağımsız öğrenmiş olması üç farklı durumdur. Bir modelin 15 testi geçmesi kullanıcı adına “çözüldü” yazma gerekçesi değildir. Aynı şekilde kaynaktaki gerçek bulgu bizim bağımsız yeniden üretimimiz değildir. HTTP Terminator dersindeki orakl ayrımı bu kaydın neden gerekli olduğunu açıklar. [Değerlendirme yöntemi](https://portswigger.net/research/can-ai-do-novel-security-research)

## 6. Alıştırma: yeni bir iddiayı sınırla

1. “Namespace testleri geçti, dosya yükleme sistemim güvenli” cümlesini ölçülmüş özelliğe indir.
2. Bir ekip arkadaşı zayıf digest sürümünü yalnız `if not canonical: return False` ekleyerek düzeltiyor. Meşru boş dönüş testi neden yararlı?
3. Mevcut test dosyasının bir çalışma kopyasında header değerinin tam sınır uzunluğu ve bir fazlası için iki vaka kur. Kaynak dosyanın izinli sınırını okuyarak kabul/ret beklentisini yaz; önce tahmin et, sonra çalıştır.
4. `select_bound` için key aynı, claim farklı iki nesne ver. Sonucun neden reddedilmesi gerektiğini açıkla; sadece listede ilk eşleşmeyi seçmek yeterli mi?

<details><summary>Gerekçeli çözümler</summary>

1. Yalnız element namespace kimliği politikasının sabit fixture'larda doğru çalıştığı gösterildi. MIME, dosya boyutu, image render, attribute/CSS, saklama ve erişim kontrolü ölçülmedi.
2. Hata ve başarı ayrımını giriş içeriğinin boş olup olmamasına indirgemek politika değiştirir. Bir genel transform meşru boş sonuç verebilir; dönüş durumu ayrı taşınmalı. Uygulama ayrıca boş sonuca izin vermiyorsa bu bağımsız politika olarak sınanır.
3. `header_model.py` içindeki 80-byte alan sınırına göre düz ASCII 80 byte kabul, 81 byte ret beklenir. Karakter ve byte uzunluğunu karıştırmamak için bu modelde ASCII kullanılır. Tam sınır ve sınırın üstü testleri yalnız belirli bir payload yerine sözleşmeyi sınar.
4. Yinelenmiş kimlik, doğrulanan nesnenin hangisi olduğunu belirsizleştirir. `select_bound` bu durumu `duplicate key` ile reddeder. İlk eşleşmeyi seçmek belge sırası değiştiğinde güven kararını değiştirebilir.

</details>

## Tekrar kullanma ve devam yolu

Tam kaynaklar ve mekanizma dersleri:

[R6af8be674919 - SVG temizliğinde namespace mutasyon ve sunum bağlamı](../arastirmalar/ps-r6af8be674919.md)

[Rfe5b46e68876 - CRLF dönüşümlerinde header injection ve mesaj sınırı ayrımı](../arastirmalar/ps-rfe5b46e68876.md)

[R8c9bafe9b109 - SAML imzasında nesne bağı namespace ve hata ile boş değer ayrımı](../arastirmalar/ps-r8c9bafe9b109.md)

[R7883bfd16593 - AI araştırmasında hipotez değerlendirme ve kanıt oraklı](../arastirmalar/ps-r7883bfd16593.md)

Gerçek bir ürün üzerinde ilerlemek için modelin dışında kalan bileşenleri tek tek eklemek gerekir: gerçek parser API'si, sürüm, doğru giriş/çıkış kaydı ve açık güvenlik özelliği. Bu bir otomatik canlı test geçişi değildir. Yetkili lab tahsisi ve taze scope kararı olmadan yalnız kaynak okuma ve yerel testte kal.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/scalable-vector-grief)
- [portswigger.net](https://portswigger.net/research/crlf-powered-desync-attacks)
- [portswigger.net](https://portswigger.net/research/the-fragile-lock)
- [portswigger.net](https://portswigger.net/research/can-ai-do-novel-security-research)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html)
- [www.w3.org](https://www.w3.org/TR/xmldsig-core1/)
