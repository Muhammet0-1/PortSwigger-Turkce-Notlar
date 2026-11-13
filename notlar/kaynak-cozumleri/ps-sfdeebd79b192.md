---
id: ps-sfdeebd79b192
title: Uzak JWK Setinin Token Headerından Seçilmesi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A27-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection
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

# Uzak JWK Setinin Token Headerından Seçilmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Server jku URL kaynak güvenini doğrulamadan uzak JWK setinden key seçer; saldırgan key malzemesi doğru imzalı gibi kabul edilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak normal kullanıcı tokenı ile yönetim reddini kaydeder ve key setinin veri yapısını açıklar.
2. Uzak setteki key ID ile token headerının seçimi eşleştirilir; URL fetch edilmesi ve keyin kullanılabilmesi ayrı aşamalardır.
3. Bu key ile doğrulanan değiştirilmiş claim kaynakta yönetim principalı üretir; son işlem kaynağın tamamlanma ölçütüdür.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kullanıcıya ait orijinal tokenın kendi hesabındaki davranışı ile korunan yönetim işleminin reddi birlikte başlangıç kontrolüdür. Cookie, token ve son principal aynı kayıtta izlenir.

**Pozitif kontrol:** Orijinal token normal kullanıcı hesabını açar; bu, endpoint ve oturumun çalıştığını gösterir.

**Negatif kontrol:** Uzak sette eşleşen key ID olmaması seçimi bozar; ulaşılabilir URL tek başına doğru key veya kabul kanıtı değildir.

## Yanlış pozitif ve alternatif açıklamalar

Eski yönetici cookie değeri, süresi dolmuş token, cache, yalnız 200 yanıtı veya client UI değişikliği son yetki etkisini yanlış gösterebilir. Token kabulü ve son işlem ayrıca gözlenir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Key kaynağını güvenilir issuer metadata sözleşmesine sabitle; serbest jku, redirect ve key ID seçimini sınırlı politika ile değerlendir.

## Yeniden test sınırı

Orijinal izinli kullanım korunurken kusurlu token sınıfı reddedilmeli; yönetim principalı veya yasak iş etkisi oluşmamalı. Bu görevde test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Public keyin erişilebilir olması normaldir; kusur doğrulayıcının key kaynağını token sahibine bırakmasıdır.

## Tamamlanma ve araç koşulu

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Kaynak dış lab sunucusu ve JWT Editor varsayar; burada hosting, key üretimi veya fetch yapılmadı.

İlgili dersler: [A27-03 - JWT Headerında Anahtar Kaynağı, URL ve Dosya Seçimi Sınırları](../academy/ps-a27-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution uzak set hazırlama ve token kabulü olarak iki aşamada okundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (7) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection)
