---
id: ps-s345d62acd40b
title: Bildirim Şifreli Metninin Oturum Yetkisine Taşınmasını Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A06-04
- PF02
- PF03
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-04](../academy/ps-a06-04.md), [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Bildirim Şifreli Metninin Oturum Yetkisine Taşınmasını Ayırmak Çözümü

## Kaynak çözümü ile gözlemi ayır

[Resmî açıklama ve Solution](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle) okundu. Aşağıdaki anlatım özgün bir öğretim sentezidir; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l345d62acd40b.md).

## Kaynak akışı

Public çözüm, hatalı e-posta içeren yorumun şifreli notification değeri ürettiğini ve sonraki görünümün bunu açık hata metnine dönüştürdüğünü inceler. Remember-me değerinin bu başka tüketicide çözülebilmesi amaçlar arası ortak kabulü ortaya çıkarır. Kaynak, otomatik prefix ve blok sınırını düzenleyerek oluşturulan temsilin remember-me bağlamına taşınabildiğini gösterir. Kaynakta yönetim işlevine erişim bir ara aşamadır; resmî tamamlanma koşulu belirtilen eğitim kullanıcısının admin işlevi üzerinden silinmesidir. Bu görevde cookie üretimi, şifre çözme, giriş veya kullanıcı silme yapılmadı.

## Kök neden ve güven sınırı

Bir özelliğin ürettiği şifreli veri başka bağlamda kimlik iddiası sayılırsa uygulama yetkisi ile kriptografik geçerlilik karışır. Bu örneği asimetrik şifrelemenin evrensel özelliği diye anlatma. Kaynaktaki16-byte blok hatası tek başına tam algoritma veya modu belirlemez. AEAD bile doğru amaç ve yetki kontrolünü uygulamanın yerine yapmaz.

## Kontrol ve örnek aktarımı

Kaynak prefix’i23 ASCII byte, ek dolgu9 ASCII byte; toplam32 byte hesabı yerelde kontrol edildi. Bu, herhangi bir ciphertext kırpmanın gerçekten geçerli olduğu kanıtı değildir. URL decode, Base64 decode ve kriptografik decrypt üç ayrı katmandır. Geçerli şifre çözümü ile doğru amaç/rol/süre kontrolü ayrı gözlemlenir.

## Başarısızlık teşhisi

Önce aynı normal akışın hâlâ çalıştığını kontrol et. Oturum değişmesi, önceki denemeden kalan durum, yanlış nesne/revizyon veya yapılmamış ara adım farkı açıklayabilir. Seçilen hipoteze göre response içeriği ile gerçek son durumu birlikte değerlendir; başka aktörün sonucu ile kendi aktörünü karıştırma. Kaynak labın özel koşulunu bütün uygulamalar için genelleme.

## Düzeltme ve yeniden test

Bildirim ve oturum verilerinin amaç, format, anahtar bağlamı ve tüketici sınırını açık ayır. Uygun doğrulanmış kriptografik yapı yanında süre, tekrar kullanımı ve yetki politikası uygula; istemcinin keyfî kimlik iddiasını yetkili biçimde mühürleyen bir arayüz sunma. Yeniden test yanlış amaçtaki değerin geçerli biçimli olsa bile reddini sınar.

## Alıştırmanın gerekçeli cevabı

Hayır. Kaynağı, amacı, bütünlüğü, geçerlilik süresi ve uygulama politikası bağlamı ayrıca doğrulanmalıdır.

İlgili dersler: [A06-04 - Kriptografik Geçerlilik Amaç ve Yetki Ayrımı](../academy/ps-a06-04.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

**Doğrulama:** Kaynak temelli çözüm hazırlandı. Bu notun labı çalıştırılmadı; satın alma, hesap değiştirme/silme, e-posta gönderme, token/cookie üretimi veya tekrar otomasyonu yapılmadı. AP03/AP06 gibi yerel modellerin sonuçları yalnız kendi dar sözleşmelerine aittir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle)
