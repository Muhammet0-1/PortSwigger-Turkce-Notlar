---
id: ps-sd1273f4e2fca
title: Parola Değiştirme Hatalarının Doğrulama Oracleı Oluşturması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Parola Değiştirme Hatalarının Doğrulama Oracleı Oluşturması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: hassas hesap değişikliği, hedef hesabı oturumdan değil istemci alanından seçiyor ve doğrulama dalları farklı hata bilgisi veriyorsa başka kullanıcı için kimlik kanıtı sorgulama yüzeyine dönüşebilir. Yeni parola politikasının kontrolü ile mevcut kimliğin doğrulanması arasındaki sıra, dışarıya beklenmeyen bilgi açıklayabilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak normal parola değiştirme akışında hedef kullanıcı seçimi ile mevcut parola ve yeni parola koşullarının ayrı girdi/kararlar olduğunu belirler. Gizli form alanı güvenilir sunucu kimliği değildir.
2. Hata ve hesap-kısıtlama davranışlarının doğrulama dallarına göre değişmesi kavramsal oracle’ı açıklar. Hangi değer birleşiminin hangi cevabı verdiği operasyonel deneme tablosu olarak aktarılmaz.
3. Kaynak mevcut parola kabulüne ilişkin bilgi ile gerçekten yeni parola kaydedilmesini ayırır. Bir değişiklik işlemi uygulanmasa bile doğrulama bilgisinin sızması ayrı güvenlik etkisidir.
4. Resmî tamamlanma hedef kullanıcı olarak normal giriş ve hesap sayfasıdır. Parola değiştirme cevabı veya hata sınıfı, bu son oturumun yerini tutmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** Kendi kontrollü kullanıcının taze kimlik kanıtıyla yaptığı izinli parola değişikliği yalnız kendi hesabını etkilemelidir.

**Negatif kontrol:** İstemcinin önerdiği başka hesap kimliği işlem hedefini değiştirmemeli; geçersiz değişiklikler başka kullanıcının mevcut parola doğrulama sonucunu açıklamamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Yeni parola politikası hatası mevcut parolanın doğru olduğu anlamına gelmeyebilir. Kilit state’i, eski session veya farklı validasyon yolu tek bir hata metninin anlamını değiştirebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Hedef hesabı sunucudaki doğrulanmış principal’dan türet; hassas değişiklikte taze kanıt iste. Validasyon sırasını ve dış hata sözleşmesini bilgi sızdırmayacak biçimde tasarla, bu endpointi de giriş risk bütçesine dahil et.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: işlem hiçbir parolayı değiştirmedi ama mevcut kimlik kanıtının sonucu farklı hatayla anlaşılabiliyor. Güvenlik etkisi neden yine vardır?

State değişikliği tek etki değildir; doğrulama oracle’ı başka authentication aşamasını zayıflatabilecek bilgi verir. Son hesap erişimi ise bundan ayrı kanıt gerektirir.

## Tamamlanma ve araç koşulu

Resmî hedef parola değiştirme işlevinin zayıflığından hareketle karttaki hedef lab kullanıcısına giriş yapıp hesap sayfasını açmaktır. Parola denemesi, değiştirme veya hesap işlemi yapılmadı.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Solution gizli kullanıcı alanı, validasyon dalları ve normal giriş sonucunu açıklar; hata kombinasyonları, parola listesi ve otomatik deneme düzeni aktarılmadı. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)
