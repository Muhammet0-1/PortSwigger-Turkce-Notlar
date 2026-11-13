---
id: ps-r8c9bafe9b109
title: SAML imzasında nesne bağı namespace ve hata ile boş değer ayrımı
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF03
- PF09
- PF10
kaynaklar:
- https://portswigger.net/research/the-fragile-lock
- https://www.w3.org/TR/xmldsig-core1/
- https://www.w3.org/TR/xml-c14n11/
- https://www.w3.org/TR/xml-names/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md), [PF09](../temeller/ps-pf09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# SAML imzasında nesne bağı namespace ve hata ile boş değer ayrımı

## Araştırma ve kapsam

Zakhar Fedotkin'in 10 Aralık 2025 tarihli, 21 Ocak 2026 güncellemeli araştırması XML imzası doğrulaması ile tüketilen SAML iddiasının farklı yorumlanmasını inceler. Attribute pollution, namespace uyuşmazlığı ve başarısız canonicalization'ın boş çıktı gibi işlenmesi bir araya gelir. Belirli Ruby/PHP kütüphane sürümleri tarihsel vaka bağlamıdır; bu not bugünkü kurulumların açık olduğunu iddia etmez. [The Fragile Lock](https://portswigger.net/research/the-fragile-lock)

Makaledeki saldırının SAML özel akışını yeniden kurmuyoruz. Aşağıdaki kod, hata sonucu ile boş başarılı değerin karıştırılmasını ve doğrulanan/kullanılan nesne bağını gösteren özgün, ağsız bir modeldir. Gerçek XML parserı, XML Signature, anahtar, sertifika veya IdP içermez.

## İmzalanan şey ile kullanılan şey

SP-initiated akışta uygulama kimlik sağlayıcıya yönlendirir; imzalı yanıt tarayıcı üzerinden geri gelir. Tarayıcı taşıyıcıdır, kimlik iddiasının güven kaynağı değildir. Güven kararı imza doğrulamasının yanında doğru issuer, audience, recipient, süre ve istek bağlamının uygulanmasını gerektirir; “XML içinde bir imza geçerli” tek başına oturum açma kararı değildir.

XML Signature'da referans verilen verinin dönüşüm sonrası digest'i ve SignedInfo üzerindeki kriptografik doğrulama ayrı aşamalardır. İş mantığı daha sonra başka bir Assertion seçerse doğru imza yanlış nesneye güven kazandırmış gibi görünür. İyi arayüz yalnız `True` döndürmek yerine hangi düğümün ve hangi referansın doğrulandığını güvenilir nesne olarak sonraki aşamaya taşır. [XML Signature §3.2](https://www.w3.org/TR/xmldsig-core1/#sec-CoreValidation)

Bir kâğıt örneğinde A düğümünün sahibi Alice, B düğümünün sahibi Bob olsun. Doğrulayıcı A için başarı üretirken oturum kodu B'yi okuyorsa kriptografi bozulmamış olabilir; nesne seçimi bozulmuştur. Bu nedenle imza algoritmasını değiştirmek, seçim bağının eksikliğini tek başına gidermez.

## Namespace ve attribute kimliği

Bir XML adının kimliği local name ile namespace URI'sinin birleşimidir. Prefix yalnız belge içi kısaltmadır. `ID` ile başka namespace'teki `p:ID` aynı local name'i taşıyabilir ama aynı expanded name değildir. Default namespace'in unprefixed attribute'lara uygulanmadığı da önemlidir. Local name'e göre ilk/son alan seçen getter, namespace-aware doğrulayıcıyla başka nesne bulabilir. [Namespaces in XML §6.2–6.3](https://www.w3.org/TR/xml-names/#defaulting)

Araştırmadaki attribute order ve parser farklarını bütün XML kütüphanelerine genelleme. Hangi API'nin namespace-aware olduğu, sürüm ve hata politikasıyla incelenmelidir. Bir düzenek yalnız DTD'yi kapatmışsa bunun dışında kalan isim çözümleme ve düğüm seçimi davranışları hâlâ ayrı denetim konusudur. “DTD yok” bir korumadır; bütün XSW sınıfının bittiğinin kanıtı değildir.

Kendi kontrol tablonu üç sütunla kur: doğrulayıcının gördüğü expanded name/ID; iş mantığının gördüğü expanded name/ID; tüketilen gerçek nesne. Çıktılar yalnız kullanıcı adı metni olarak kaydedilirse bu fark görünmeyebilir. Aynı ID'nin iki düğüme verilmesi veya getter'ın ilkini seçmesi belirsizlik yaratır; modelimiz duplicate ID'yi kontrollü reddeder.

## Schema doğrulaması ve imza kapsamı

XML'in well-formed olması sözdizimi koşuludur; XSD'ye uygunluk yapı koşuludur; referans doğrulama bütünlük koşuludur; uygulamanın doğru assertion'ı kullanması güven kararıdır. Bunları dört ayrı kapı olarak düşün. Bir kapının geçilmesi sonrakinin gereksiz olduğu anlamına gelmez.

Şemadaki extension noktası, uygulamanın tanımadığı geçerli düğümlere izin verebilir. Geniş bir “belgede ilk Signature” araması yapısal olarak geçerli ama iş akışı açısından ilgisiz bir imzayı seçebilir. Dar konum, tekil kimlik, beklenen parent ilişkisi ve doğrulanan düğümün doğrudan tüketilmesi bu belirsizliği azaltır. Yalnız şemayı sıkılaştırmak bütün trust/policy kontrollerinin yerini tutmaz.

## Void canonicalization neden kripto kırılması değildir

Canonicalization farklı yazımların belirli kurallarla byte temsiline dönüştürülmesidir. İşlem başarısız olduğunda sonuç yoktur; bunu `b""` başarılı sonucu gibi ele almak iki ayrı durumu birleştirir. Boş verinin hash'i hesaplanabilir olması, asıl assertion'ın doğrulandığı anlamına gelmez. Araştırmada bu ayrım kaybı başka parser/kimlik sorunlarıyla birleştirilir.

Canonical XML 1.1 göreli namespace URI içeren belgelerde operation failure raporlanmasını ister. Bunun anlamı bütün göreli belge bağlantılarının aynı biçimde yasak olduğu değildir; namespace URI ile genel URI/base çözümlemesini ayır. Hata sessizce başarıya çevrilmemelidir. [Canonical XML §2.1](https://www.w3.org/TR/xml-c14n11/#DataModel)

Boş veriyi her koşulda yasaklamak da genel çözüm değildir: bazı dönüşümler meşru biçimde boş sonuç üretebilir. Güvenlik özelliği **başarı/başarısızlık bilgisinin kaybolmaması**dır. Uygulamaya göre ayrıca boş node-set kabul edilmeyebilir; bu ayrı politikadır. Aşağıdaki testin meşru boş sonucu kabul edip istisnayı reddetmesi bu ayrımı görünür kılar.

## Tam çalışan yerel model

`weak_digest` içindeki hata kasıtlıdır; üretimde kullanılmamalıdır. `strict_digest` yalnız dönüşüm hatası sınırını düzeltir, imza doğrulayıcı değildir. `select_bound` için `verified_key` güvenilir test bağlamından gelir; saldırganın verdiği bir alanı buraya geçirmek gerçek güven oluşturmaz. Node sayısı 4, anahtar 32 ve claim 64 karakterle sınırlandırılmıştır. Dosya/ağ erişimi yoktur.


```python
"""Synthetic digest/error boundary, NOT an XML/SAML signature verifier."""
from collections.abc import Callable
from dataclasses import dataclass
from hashlib import sha256


class TransformError(ValueError):
    pass


@dataclass(frozen=True)
class Node:
    key: str
    claim: str


def transform(node: Node) -> bytes:
    """Toy transform with one deliberate failure; no XML parsing/c14n."""
    if len(node.key) > 32 or len(node.claim) > 64:
        raise TransformError("budget exceeded")
    if node.claim == "FAIL":
        raise TransformError("synthetic transformation failure")
    return (node.key + ":" + node.claim).encode("utf-8")


def weak_digest(node: Node, claimed: bytes,
                convert: Callable[[Node], bytes] = transform) -> bool:
    """Deliberate defect: failure becomes a successful empty transformation."""
    try:
        canonical = convert(node)
    except TransformError:
        canonical = b""
    return sha256(canonical).digest() == claimed


def strict_digest(node: Node, claimed: bytes,
                  convert: Callable[[Node], bytes] = transform) -> bool:
    """Preserve failure. Digest equality alone is not authentication."""
    try:
        canonical = convert(node)
    except TransformError:
        return False
    if not isinstance(canonical, bytes):
        return False
    return sha256(canonical).digest() == claimed


def select_bound(nodes: tuple[Node, ...], verified_key: str,
                 selected_key: str) -> Node:
    """A toy post-verification binding contract; caller supplies test context."""
    if not 1 <= len(nodes) <= 4:
        raise ValueError("node budget")
    keys = [node.key for node in nodes]
    if len(set(keys)) != len(keys):
        raise ValueError("duplicate key")
    if selected_key != verified_key or selected_key not in keys:
        raise ValueError("verified/consumed node mismatch")
    return nodes[keys.index(selected_key)]


if __name__ == "__main__":
    bad = Node("A", "FAIL")
    empty_hash = sha256(b"").digest()
    print("weak accepts error:", weak_digest(bad, empty_hash))
    print("strict accepts error:", strict_digest(bad, empty_hash))
    try:
        select_bound((Node("A", "alice"), Node("B", "bob")), "A", "B")
    except ValueError as error:
        print("binding rejected:", error)
```

Çalıştırma:

```bash
python -B '60 - Araştırmalar/Ornekler/signature_boundary_model.py'
python -B -m unittest discover -s '60 - Araştırmalar/Ornekler' -p 'test_*.py' -v
```

Komutları PortSwigger kök dizininde çalıştır. Beklenen program çıktısı:

```text
weak accepts error: True
strict accepts error: False
binding rejected: verified/consumed node mismatch
```

Altı yeni regresyon testi normal/bozulmuş claim, exception/boş başarı, yanlış dönüş tipi, bütçe, aynı doğrulanan nesne, farklı veya yinelenmiş kimlik ve node bütçesini sınar. Önceki dokuz testle toplam **15/15**, Python 3.14.8 üzerinde geçti. Gerçek SAML kütüphanesinin açık veya yamalı olduğunu bu sonuçtan çıkaramayız.

## Geçerli imza kaynağı ve güven politikası

Araştırmanın önemli katkılarından biri, imzalı XML'in mutlaka başarılı kullanıcı girişinden gelmeyebileceğini göstermesidir: başka belge türleri ve hata yanıtları da imza taşıyabilir. Bu, imzanın bağlamını doğrulamanın neden gerekli olduğunu öğretir. Burada metadata veya hata yanıtı toplama işlemi yapılmadı; gerçek imzalar ve anahtarlar kullanılmadı.

Bir imzalı belge, “bu kullanıcı bu SP'de bu anda oturum açabilir” iddiasının bütün koşullarını taşımaz. Belge türü, trust anchor, referans kapsamı ve protokol bağlamı ayrı doğrulanır. İmzalı hata mesajının oturum verisi gibi tüketilmesi uygulama politika hatası olur. Digest'in sabit bir değere dönmesi de private key'in ele geçirildiğini kanıtlamaz.

Kaynakta Golden SAML Response ve final zincir için anlatılan sonuçlar belirli kusurlu doğrulama yollarına aittir. Bu ad, bütün IdP'lerde kullanılabilen evrensel bir geçiş bileti anlamına gelmez. Aynı şekilde email suffix'ini yetki sınırı yapmak, SAML imzasından bağımsız bir uygulama kararıdır; doğru kimlik doğrulama, yanlış tenant üyeliği kuralını düzeltemez.

## Savunma ve tarihsel sürüm değerlendirmesi

Doğrulanan düğümü tüket, tekrar arama yaparak başka düğüm seçme; namespace-aware erişim kullan; ID tekilliğini denetle; transform ve canonicalization hatalarını kapalı başarısızlık olarak koru; güvenilen issuer/anahtar ve protokol bağlamını uygulama politikasına bağla. Güncelleme gerekir, fakat paket sürümü tek başına yapılandırma ve politika doğruluğunu göstermez.

Makalenin zaman çizelgesi bildirim ve yama tarihlerinin araştırma bağlamını verir. Bu derste tarihsel Ruby-SAML/PHP/xmlseclibs sürümlerinden bugünkü “son güvenli sürüm” listesi üretilmedi. Bir sistemi değerlendirirken lockfile, transitif XML kütüphanesi, vendor advisory ve uygulamanın gerçekten çağırdığı API birlikte kontrol edilmelidir. Resmî kaynakta örnek araç bulunması burada kurulmuş olduğu anlamına gelmez.

## Alıştırmalar ve kapalı çözümler

1. `except TransformError: return sha256(b"") == claimed` yaklaşımı neden başarısız kapatma değildir?
2. Testte `verified_key="A"`, `selected_key="B"` olsun. İmza algoritmasını güçlendirmek sonucu düzeltir mi?
3. Yerel test dosyasında claim'i aynı tutup yalnız key'i değiştirerek digest uyuşmazlığını sınayan bir test yaz. Hangi özelliği ölçtüğünü belirt.

<details><summary>Gerekçeli çözümler</summary>

1. Hata, belirli bir doğru hash ile kabul üretmeye dönüşür. Doğru sonuç işlem başarısızlığıdır; boş başarılı girdiyle eşitlenmemelidir.
2. Hayır; modelde sorun A için üretilen güvenin B'ye uygulanmasıdır. Seçim bağı kontrolü ret üretmelidir. Gerçek sistemde güvenilir doğrulama nesnesi bu bağı taşımalıdır.
3. Normal `Node("A", "alice")` için digest üret; `strict_digest(Node("B", "alice"), digest)` sonucu False olmalı. Bu test modelin key'i byte temsiline dahil ettiğini gösterir; XSW'yi gerçek XML üzerinde doğrulamaz. Mevcut claim-bozma testiyle birlikte hangi alanların ölçüme girdiğini açıklar.

</details>

## İlgili bilgi ve kaynak sınırı

HTML araştırma gövdesi bütünüyle okundu. Bağlı PDF, slayt, demo ve araç deposu ayrı kuyrukta; izlenmiş veya çalıştırılmış sayılmıyor. Başarı kaydı sadece sentetik modele aittir; Academy kullanıcı durumu bilinmiyor.

[R7883bfd16593 - AI araştırmasında hipotez değerlendirme ve kanıt oraklı](ps-r7883bfd16593.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/the-fragile-lock)
- [www.w3.org](https://www.w3.org/TR/xmldsig-core1/)
- [www.w3.org](https://www.w3.org/TR/xml-c14n11/)
- [www.w3.org](https://www.w3.org/TR/xml-names/)
