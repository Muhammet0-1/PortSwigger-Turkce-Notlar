---
id: ps-s88d06afeee4f
title: Stored XSS ile Sahte Giriş Alanından Kimlik Bilgisi Toplama Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-03
- A15-07
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-03](../academy/ps-a15-03.md), [A15-07](../academy/ps-a15-07.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Stored XSS ile Sahte Giriş Alanından Kimlik Bilgisi Toplama Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Stored yorum HTML olarak işlendiğinde saldırgan kontrollü username/password inputları sayfaya girer. Kaynak çözüm password alanındaki değişim olayı ile alan değerlerini Burp Collaborator kamu sunucusuna gönderir. Etkinin gerçekleşmesi alanların doldurulmasına ve olayın çıkmasına bağlıdır; görüntüleme anında sırf yorum açıldı diye kimlik bilgisi gönderildiği varsayılmaz.

## Kamu çözümünün açıklamalı akışı

1. Stored yorumun simüle ziyaretçiye gösterildiğini ve yeni inputların DOM'da oluşacağını kanıt kapısı olarak koy.
2. Password alanının `change` olayını ve değerin boş olmaması şartını kaynak çözümünden ayır.
3. Collaborator etkileşiminin body'de username/password taşıyıp taşımadığını gerçek değer kaydetmeden sınıflandır.
4. Resmî son adım alınan kimlik bilgileriyle login olmaktır; bu taslak giriş denemesi yapmadı. Kamu alternatifinin yoruma ifşa bıraktığını belirt.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Düz metin gösterilen yorum negatif DOM kontrolü; doldurulmayan alan negatif veri kontrolü; boş Collaborator etkileşimi geçerli credential kontrolü değildir.

**Pozitif kontrol:** Kamu çözümünde saklı yorum input alanlarını DOM'a ekler.

**Negatif kontrol:** Yorum markupı inputa dönüşmez, değişim olayı dış istek üretmez.

## Yanlış pozitif ve alternatif açıklamalar

Input alanının sayfaya eklenmesi kimlik bilgisi ele geçirildi demek değildir. `change` olayı, veri içeriği ve hesap girişinin her biri ayrıca gereklidir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Yorum HTML'ini sanitize et veya metin olarak göster; sahte giriş alanlarının kullanıcıya karışmasını engelleyen arayüz ve güvenli form sınırları kur.

## Yeniden test sınırı

Yorum içindeki input markupı form alanına dönüşmemeli; gerçek giriş formu çalışırken yorum kaynaklı change handler/dış istek oluşmamalı.

## Alıştırmanın gerekçeli cevabı

Bu labda cookie okuma yerine kullanıcı/otomatik doldurma kaynaklı parola değerleri hedeflenir; etki için alan, olay, dış alıcı ve geçerli giriş zinciri tamamlanmalıdır.

## Tamamlanma ve araç koşulu

Yorum içine eklenen alanların kullanıcı girişini ve değişim olayını nasıl yakalayabildiğini, otomatik cookie sızmasından farklı olarak açıklamak.

Gerçek credential, Collaborator alıcısı, yorum kaydı veya login kullanılmadı.

İlgili dersler: [A15-03 - Stored XSS Giriş Saklama Çıkış ve İkinci Aktör Zinciri](../academy/ps-a15-03.md) · [A15-07 - XSS Etkisi Oturum Verisi ve CSRF Koruması İlişkisi](../academy/ps-a15-07.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution password `onchange` yolunu, Collaborator Pro gereğini ve kimlik bilgileriyle son giriş adımını verir. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords)
