---
id: ps-l345d62acd40b
title: Bildirim Şifreli Metninin Oturum Yetkisine Taşınmasını Ayırmak
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-04](../academy/ps-a06-04.md), [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Bildirim Şifreli Metninin Oturum Yetkisine Taşınmasını Ayırmak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Authentication bypass via encryption oracle  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle)

Kriptografik olarak çözülebilir bir değerin başka amaçta yetki kanıtı olmadığını açıklamak.

Ön koşullar: [A06-04 - Kriptografik Geçerlilik Amaç ve Yetki Ayrımı](../academy/ps-a06-04.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Çözümden önce sorular

1. Hangi özellik seçtiğin verinin şifreli temsilini üretiyor?
2. Aynı temsil başka hangi tüketicide kabul ediliyor?
3. URL/Base64 dönüşümü ile şifre çözme aynı işlem mi?

## Deney kaydını kur

Önce normal izinli akışın başlangıç durumunu, aktörünü, nesnesini ve beklenen son durumunu yaz. Sonra yalnız bir koşulu değiştiren ret kontrolü tasarla. Yanıt kodu, UI metni, kalıcı kayıt ve muhasebe/rol etkisi ayrı kanıtlardır. Bir error veya redirect tek başına iş sonucunu anlatmaz. Bu çalışma sırasında söz konusu lab için yeni istek yürütülmedi.

## Artan ipuçları

> **Tip:** İpucu 1
> Kaynağın bildirim ve remember-me özelliklerini ayrı veri akışları olarak çiz.

> **Tip:** İpucu 2
> Çözülen içeriğin türünü ve amacını hangi server kararı bağlıyor?

> **Tip:** İpucu 3
> Prefix uzunluğunu metin karakteri yerine kullanılan byte gösteriminde düşün.

## Kendini sınama

Bir cookie başarıyla decrypt edildi. Oturum için güvenilir principal kanıtı mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüme](../kaynak-cozumleri/ps-s345d62acd40b.md) geç. Çözümün kaynağa dayalı beklentisini kendi gözlemin yerine koyma.

## Araç ve ilerleme durumu

Proxy/HTTP history ve Repeater temel manuel karşılaştırmayı destekler. Kaynakta Discover content, macro, Intruder veya extension geçiyorsa bunların edition, hız ve scope koşulları ayrıca kontrol edilir; kullanıcının Professional lisansı varsayılmaz. Kaynak araç akışı burada çalıştırılmadı.

Kamu HTML açıklaması, varsa Hint/Required knowledge ve Solution okundu; bağlantılı videolar veya whitepaper otomatik okunmuş sayılmaz. Rehber yazıldı. Canlı lab çözümü, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek parola, cookie veya kişisel veri kaydedilmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle)
