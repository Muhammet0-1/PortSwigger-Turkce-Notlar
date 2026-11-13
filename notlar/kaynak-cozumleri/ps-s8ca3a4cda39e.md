---
id: ps-s8ca3a4cda39e
title: Kid Değerinin Dosya Seçimine Dönüşmesi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A27-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-03](../academy/ps-a27-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Kid Değerinin Dosya Seçimine Dönüşmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Key ID dosya yolu olarak güvensiz çözülür ve bilinen içerikli dosya HMAC keyi olur. Gizli key çalınmadan yanlış key seçtirilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak normal kullanıcının tokenını ve yönetim reddini gözler.
2. Dosya yolu yorumuna geçen kid alanı, tahmin edilebilir içerikli kaynak seçimiyle bağlanır; amaç dosya içeriğinin doğrulayıcıda key olmasıdır.
3. Kaynak boş key gösterimi ile imza ve dosya okuma sonucunu eşler. Boş string ile null byte ifadeleri farklı gösterimlerdir; not gerçek bayt eşitliğini yürütülmüş saymaz.
4. Değiştirilmiş tokenın yönetim kabulü son etki olarak açıklanır; dosya yolu/payload üretilmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kullanıcıya ait orijinal tokenın kendi hesabındaki davranışı ile korunan yönetim işleminin reddi birlikte başlangıç kontrolüdür. Cookie, token ve son principal aynı kayıtta izlenir.

**Pozitif kontrol:** Orijinal token normal kullanıcı hesabını açar; bu, endpoint ve oturumun çalıştığını gösterir.

**Negatif kontrol:** Seçilen dosya içeriğiyle eşleşmeyen key baytları doğru MAC üretmez; yalnız path kabulü token kabulü değildir.

## Yanlış pozitif ve alternatif açıklamalar

Eski yönetici cookie değeri, süresi dolmuş token, cache, yalnız 200 yanıtı veya client UI değişikliği son yetki etkisini yanlış gösterebilir. Token kabulü ve son işlem ayrıca gözlenir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Kid değerini sabit key haritasının kimliği yap; kullanıcı metninden filesystem yolu oluşturma ve boş/bilinmeyen keyleri reddet.

## Yeniden test sınırı

Orijinal izinli kullanım korunurken kusurlu token sınıfı reddedilmeli; yönetim principalı veya yasak iş etkisi oluşmamalı. Bu görevde test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Sorun bir secretı okumak zorunda olmadan doğrulayıcıya bilinen key seçtirmektir; dosya seçimi authorization sınırıdır.

## Tamamlanma ve araç koşulu

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Kaynak JWT Editor ve Linux dosya davranışı varsayar; burada dosya seçimi, token veya key üretimi yok.

İlgili dersler: [A27-03 - JWT Headerında Anahtar Kaynağı, URL ve Dosya Seçimi Sınırları](../academy/ps-a27-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Note bilinen içerikli dosya koşulunu açıklar; boş key ile null-byte metni arasındaki gösterim belirsizliği ders içinde sınırlandı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (6) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-kid-header-path-traversal)
