---
id: ps-sd15ab2ee68fc
title: Doğrulanmadan Kullanılan JWT Claimini Açıklamak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A27-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-02](../academy/ps-a27-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Doğrulanmadan Kullanılan JWT Claimini Açıklamak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Server tokenı decode ederek kimlik seçer fakat imzayı doğrulamaz; değişen claim eski imzayla otorite kazanır.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü önce normal session tokenının claim yapısını ve yönetim endpointinin normal kullanıcıya kapalı olduğunu belirler.
2. Kimlik belirleyen claim değiştiğinde eski imzanın artık aynı veriye ait olmadığı not edilir; amaç yeni key üretmek değildir.
3. Kaynak son server principalı ve yönetim işlevi sonucuyla kabul etkisini ayırır; silme koşulu kaynak tamamlanma ölçütü olarak korunur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kullanıcıya ait orijinal tokenın kendi hesabındaki davranışı ile korunan yönetim işleminin reddi birlikte başlangıç kontrolüdür. Cookie, token ve son principal aynı kayıtta izlenir.

**Pozitif kontrol:** Orijinal token normal kullanıcı hesabını açar; bu, endpoint ve oturumun çalıştığını gösterir.

**Negatif kontrol:** Orijinal normal kullanıcı tokenı yönetim erişimini reddettirir; değiştirilmiş claimle fark bu baseline üzerinde değerlendirilir.

## Yanlış pozitif ve alternatif açıklamalar

Eski yönetici cookie değeri, süresi dolmuş token, cache, yalnız 200 yanıtı veya client UI değişikliği son yetki etkisini yanlış gösterebilir. Token kabulü ve son işlem ayrıca gözlenir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Decode yerine güvenilir key ve sabit algoritma politikasıyla verify uygula, sonra claim ve authorization kontrolü yap.

## Yeniden test sınırı

Orijinal izinli kullanım korunurken kusurlu token sınıfı reddedilmeli; yönetim principalı veya yasak iş etkisi oluşmamalı. Bu görevde test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

JSON alanının okunması imza doğrulaması değildir; principal ancak doğrulanan belgeden kurulmalıdır.

## Tamamlanma ve araç koşulu

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Kaynak Inspector ve Repeater kullanır; burada token düzenlenmedi veya gönderilmedi.

İlgili dersler: [A27-02 - JWT İmza Atlaması ile Zayıf HMAC Anahtarını Birbirinden Ayırmak](../academy/ps-a27-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution ve JWT Inspector kullanımına ilişkin Tip okundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (5) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature)
