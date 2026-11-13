---
id: ps-scdcd3ed92096
title: İmzasız JWT Profilinin Authenticationda Kabul Edilmesi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A27-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification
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

# İmzasız JWT Profilinin Authenticationda Kabul Edilmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Server authentication için imzasız token sınıfını kabul eder. Saldırgan kontrollü alg değeri server politikasını değiştirebilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak normal token ve yönetim reddiyle baseline kurar; claim değişikliği ayrı kaydedilir.
2. Unsecured biçim ile imza bölümü arasındaki format ilişkisi açıklanır; biçimsel parse ile güvenlik kabulü ayrı tutulur.
3. Kaynak değiştirilmiş belgenin yönetim principalı üretmesini ve son iş etkisini gösterir. Burada belge oluşturulmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kullanıcıya ait orijinal tokenın kendi hesabındaki davranışı ile korunan yönetim işleminin reddi birlikte başlangıç kontrolüdür. Cookie, token ve son principal aynı kayıtta izlenir.

**Pozitif kontrol:** Orijinal token normal kullanıcı hesabını açar; bu, endpoint ve oturumun çalıştığını gösterir.

**Negatif kontrol:** Aynı normal kullanıcı tokenı yönetim yetkisi vermez; yalnız değişen claimin eski imzayla reddedilmesi imzasız kabul örüntüsünü hiç-doğrulamama örüntüsünden ayırabilir.

## Yanlış pozitif ve alternatif açıklamalar

Eski yönetici cookie değeri, süresi dolmuş token, cache, yalnız 200 yanıtı veya client UI değişikliği son yetki etkisini yanlış gösterebilir. Token kabulü ve son işlem ayrıca gözlenir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Authentication profilinde imzasız belgeyi reddet; izinli algoritma listesini headerdan bağımsız belirle.

## Yeniden test sınırı

Orijinal izinli kullanım korunurken kusurlu token sınıfı reddedilmeli; yönetim principalı veya yasak iş etkisi oluşmamalı. Bu görevde test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Formatın geçerli olması güvenilir issuer kanıtı değildir; imzasız belge bu profilin kabul kümesinden çıkarılmalıdır.

## Tamamlanma ve araç koşulu

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Kaynak Inspector ve Repeater akışıdır; burada token veya payload üretimi yok.

İlgili dersler: [A27-02 - JWT İmza Atlaması ile Zayıf HMAC Anahtarını Birbirinden Ayırmak](../academy/ps-a27-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution ve unsecured compact gösterimdeki ayırıcı koşulu okundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (5) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)
