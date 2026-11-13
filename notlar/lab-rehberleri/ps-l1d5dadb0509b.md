---
id: ps-l1d5dadb0509b
title: Sipariş Onay Görünümünü Ödeme Durumundan Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A06-03
- AP03
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-03](../academy/ps-a06-03.md), [AP03](../uygulamalar/ps-ap03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Sipariş Onay Görünümünü Ödeme Durumundan Ayırmak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Insufficient workflow validation  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation)

Son ekrana ulaşmanın önceki iş adımlarının tamamlandığını kanıtlamadığını açıklamak.

Ön koşullar: [A06-03 - Zaman Revizyon ve Alan Kurallarında Karar Bağını Korumak](../academy/ps-a06-03.md) · [AP03 - MFA ve Revizyona Bağlı Onay için Yerel Durum Makineleri](../uygulamalar/ps-ap03.md)

## Çözümden önce sorular

1. Sipariş tamamlandı kararını hangi server durumu verir?
2. Confirmation ekranı yalnız okuyor mu, iş durumunu değiştiriyor mu?
3. Eski onay isteği yeni sepeti etkileyebilir mi?

## Deney kaydını kur

Önce normal izinli akışın başlangıç durumunu, aktörünü, nesnesini ve beklenen son durumunu yaz. Sonra yalnız bir koşulu değiştiren ret kontrolü tasarla. Yanıt kodu, UI metni, kalıcı kayıt ve muhasebe/rol etkisi ayrı kanıtlardır. Bir error veya redirect tek başına iş sonucunu anlatmaz. Bu çalışma sırasında söz konusu lab için yeni istek yürütülmedi.

## Artan ipuçları

> **Tip:** İpucu 1
> Önce lab kredisinin yettiği normal akışı incele.

> **Tip:** İpucu 2
> Checkout sonrası redirect ile kalıcı sipariş durumunu ayrı olaylar olarak yaz.

> **Tip:** İpucu 3
> Son ekran isteğinin önceki adımlara server tarafında bağlı olup olmadığını düşün.

## Kendini sınama

Onay sayfası 200 döndü. Sipariş gerçekten tamamlandı diyebilir misin?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüme](../kaynak-cozumleri/ps-s1d5dadb0509b.md) geç. Çözümün kaynağa dayalı beklentisini kendi gözlemin yerine koyma.

## Araç ve ilerleme durumu

Proxy/HTTP history ve Repeater temel manuel karşılaştırmayı destekler. Kaynakta Discover content, macro, Intruder veya extension geçiyorsa bunların edition, hız ve scope koşulları ayrıca kontrol edilir; kullanıcının Professional lisansı varsayılmaz. Kaynak araç akışı burada çalıştırılmadı.

Kamu HTML açıklaması, varsa Hint/Required knowledge ve Solution okundu; bağlantılı videolar veya whitepaper otomatik okunmuş sayılmaz. Rehber yazıldı. Canlı lab çözümü, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek parola, cookie veya kişisel veri kaydedilmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation)
