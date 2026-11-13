---
id: ps-sc3c3db092b14
title: Sıkı CSP Altında Form Hedefiyle CSRF Tokenı Sızması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-08
- A15-09
- A15-07
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-08](../academy/ps-a15-08.md), [A15-09](../academy/ps-a15-09.md), [A15-07](../academy/ps-a15-07.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Sıkı CSP Altında Form Hedefiyle CSRF Tokenı Sızması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hesap sayfasındaki email query yansıması markup sınırını değiştirip form içine yeni buton katabilir. Sıkı CSP inline script ve dış subresource yükünü durdurur; eksik `form-action` kısıtı formun `formaction` ile dış exploit servera yönelmesine izin verir. `formmethod=get`, gizli CSRF tokenını URL query'sine taşır. Kaynak çözüm sonra bu tokenla e-posta değişim isteği kurar; kullanıcı Click yapmalıdır.

## Kamu çözümünün açıklamalı akışı

1. Kamu Solution önce istemci email validation ile server yansımasını ayırır; DevTools alan türü değişimi server güvenliği sayılmaz.
2. CSP konsolunda scriptin engellendiğini ve email query yansımasından butonun gerçek DOM'a girdiğini ayrı gözlemler olarak koy.
3. İlk dış POST denemesinde token URL'de görünmez; resmî çözüm `formmethod=get` ile formun hidden tokenını dış alıcı query'sine taşır.
4. Exploit server yalnız laboratuvarın sağladığı alıcıdır; alınan LAB_CSRF_TOKEN sonrasında aynı kurban oturumunda e-posta değişimi ayrı kapıdır. Benzersiz e-posta gerekir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

`form-action 'self'` negatif dış gönderim kontrolü; butona basılmayan sayfa negatif sızma kontrolü; geçersiz tokenlı email POST reddi ayrı kontrol.

**Pozitif kontrol:** Kamu çözümünde form içi Click butonu GET hedefini değiştirebilir.

**Negatif kontrol:** form-action dış hedefi kapatır ve email yansıması buton oluşturmaz.

## Yanlış pozitif ve alternatif açıklamalar

CSP violation mesajı script engelini gösterir, form saldırısının imkânsızlığını değil. Dış POST yönlendirmesi tokenın URL'de sızdığını ispatlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Email yansımasını attribute bağlamına uygun encode et ve güvenli DOM ataması kullan; CSP'de `form-action`ı sınırla, tokenı URL'ye taşıyan akışları engelle.

## Yeniden test sınırı

Email yansıması buton oluşturmamalı; `form-action` dış hedefe GET/POST gönderimini engellemeli, normal e-posta değişimi tokenla çalışmalı.

## Alıştırmanın gerekçeli cevabı

Bu labda script bypassı gerekmez: eksik form-action ve enjekte edilmiş buton, kullanıcı tıklamasıyla hidden CSRF tokenını dış GET'e taşır; son e-posta değişimi ayrı doğrulanır.

## Tamamlanma ve araç koşulu

CSP scripti engellese de eksik `form-action` kuralı yüzünden formun dış hedefe gönderilebilmesi ve CSRF tokenı etki zincirini anlamak.

Hesaba giriş, gerçek e-posta, token, exploit server veya kurbana teslim yapılmadı.

İlgili dersler: [A15-08 - Dangling Markup Script Olmadan Veri Yakalama Sınırı](../academy/ps-a15-08.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [A15-07 - XSS Etkisi Oturum Verisi ve CSRF Koruması İlişkisi](../academy/ps-a15-07.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution client validation, CSP engeli, dış POST/GET farkı, form-action açığı ve iki aşamalı token kullanımını açıklar. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack)
