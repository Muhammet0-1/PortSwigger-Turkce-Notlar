---
id: ps-sc5149a9dcf57
title: İmzalardan Public Key Adayı ile Algoritma Karışıklığı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A27-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-04](../academy/ps-a27-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# İmzalardan Public Key Adayı ile Algoritma Karışıklığı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Açık key endpointi bulunmaması key confusion kusurunu kapatmaz; farklı RSA imzaları public modulus adaylarını vermeye yeterli olabilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak iki ayrı normal oturumdan farklı geçerli imzalı token elde edilmesini anlatır; bu not token saklamaz.
2. Yardımcı araç olası modulus ve X.509/PKCS1 gösterimleri üretir. Aday public key ile örnek token ayrı artefaktlardır; private key çıkarıldığı iddia edilmez.
3. Kaynak önce normal hesap sonucuyla uygun aday gösterimi seçer; yanlış adayların login yönlendirmesi/cookie davranışı ayrı gözlemdir.
4. Seçilen key gösteriminin simetrik role taşınmasıyla değiştirilmiş kimliğin yönetim etkisi açıklanır; araç çalıştırılmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kullanıcıya ait orijinal tokenın kendi hesabındaki davranışı ile korunan yönetim işleminin reddi birlikte başlangıç kontrolüdür. Cookie, token ve son principal aynı kayıtta izlenir.

**Pozitif kontrol:** Orijinal token normal kullanıcı hesabını açar; bu, endpoint ve oturumun çalıştığını gösterir.

**Negatif kontrol:** Yanlış public key adayı normal hesap doğrulamasında reddedilir; aday seçimini yönetim claiminden önce yapmak iki belirsizliği ayırır.

## Yanlış pozitif ve alternatif açıklamalar

Eski yönetici cookie değeri, süresi dolmuş token, cache, yalnız 200 yanıtı veya client UI değişikliği son yetki etkisini yanlış gösterebilir. Token kabulü ve son işlem ayrıca gözlenir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Public keyin keşfedilebilirliğine güvenme; izinli algoritma-key türü bağını uygulama profilinde zorunlu kıl.

## Yeniden test sınırı

Orijinal izinli kullanım korunurken kusurlu token sınıfı reddedilmeli; yönetim principalı veya yasak iş etkisi oluşmamalı. Bu görevde test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

İki imzadan elde edilen public bilgi sır değildir. Kusurun nedeni bu bilginin HMAC secret yerine kabul edilmesidir.

## Tamamlanma ve araç koşulu

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Kaynak Docker sig2n aracını ve ilk kullanımda image indirilmesini belirtir; kurulum, container veya key türetme yapılmadı.

İlgili dersler: [A27-04 - JWT Algoritma Karışıklığında Anahtar Türü ve Bayt Eşitliği](../academy/ps-a27-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Tip yardımcı araç, Hint X.509 PEM ve dört aşamalı Solution okundu; dış repo ayrıntıları okunmuş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (8) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)
