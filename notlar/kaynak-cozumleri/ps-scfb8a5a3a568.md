---
id: ps-scfb8a5a3a568
title: Web Message, Hatalı Şema Kontrolü ve Navigasyon Sink'ini Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A19-02
- A19-03
- A19-05
- PF06
kaynaklar:
- https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A19-02](../academy/ps-a19-02.md), [A19-03](../academy/ps-a19-03.md), [A19-05](../academy/ps-a19-05.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Web Message, Hatalı Şema Kontrolü ve Navigasyon Sink'ini Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Listener mesajın herhangi bir yerinde HTTP/HTTPS belirteci arar; gerçek URL scheme'ini ayrıştırmaz. Kontrolü geçen tüm mesaj `location.href` değerine yazılır. Kaynak çözüm, yürütülebilir scheme ile kontrolü tatmin eden protokol metnini aynı mesajda birleştirir.

## Kamu çözümünün açıklamalı akışı

1. Ana sayfadaki `message` listener'ı, substring temelli protokol kontrolü ve `location.href` sink'i belirlenir.
2. Normal HTTPS mesajı pozitif; protokol metni taşımayan değer negatif baseline olarak ayrılır.
3. Eğitim frame'i yüklenince `LAB_MESSAGE_URL` yollar; mesajın gerçek scheme'i ile kontrolün aradığı metin farklı konumlarda olabilir.
4. Sink'in lab sentinel'ini çalıştırdığı kaynak çözümde gösterilir; exact JavaScript URL/payload verilmez.
5. Kaydetme/teslim ve kurban sonucu yalnız resmî kaynak prosedürüdür, yürütülmemiştir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Substring kabulü, sink'e yazma ve kod yürütme ayrı kapılardır. Yalnız redirect veya parse hatası DOM XSS kanıtı değildir.

**Pozitif kontrol:** Tam parse edilmiş ve izinli HTTPS origin'ine giden uygulama URL'si normal navigasyon baseline'ıdır.

**Negatif kontrol:** Uygulamanın aradığı protokol belirtecini taşımayan sıradan metin koşulu geçmemeli ve navigasyon/sentinel üretmemelidir.

## Yanlış pozitif ve alternatif açıklamalar

Kaynakta `location.href` ve `indexOf()` görülmesi yeterli değildir; source'un koşulu geçip scheme başını denetlemesi ve browserın kod bağlamını işlemesi gerekir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Mesaj göndereni exact origin/source ile doğrula; URL'yi parserla ayrıştırıp HTTPS ve tam izinli origin allowlist'i uygula; yürütülebilir scheme'leri reddet.

## Yeniden test sınırı

İzinli HTTPS akışı çalışmalı; host metni başka yerde geçen, farklı scheme/port/origin taşıyan tüm mesajlar sink öncesi reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

Ham mesaj, parse edilmiş scheme, koşul sonucu, sink argümanı ve son browser etkisi için boş tablo hazırla.

Kaynak çözüm, URL doğrulaması yerine mesaj içinde protokol metni arandığı için kontrolün yanıltılabildiğini ve tüm değerin navigasyon sink'ine gittiğini gösterir. Exact payload/host verilmedi ve lab çalıştırılmadı.

## Tamamlanma ve araç koşulu

Mesaj içinde güvenli protokol metnini herhangi bir konumda arayan hatalı kontrolün asıl değeri `location.href` sink'ine geçirerek lab sentinel'ini çalıştırdığı kaynak akışını açıklamak.

String kontrolü statik okunabilir; browser scheme davranışı ve final sentinel yalnız yetkili labda doğrulanmalıdır.

İlgili dersler: [A19-02 - Web Message Kaynağında Origin, Veri Şeması ve Hedef Pencere](../academy/ps-a19-02.md) · [A19-03 - DOM Yönlendirme ve Bağlantı Hedeflerinde URL Güven Sınırı](../academy/ps-a19-03.md) · [A19-05 - JavaScript Yürütme, document.domain ve DOM XSS Aile Sınırı](../academy/ps-a19-05.md) · [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md)

## Kaynak okuma sınırı

Resmî PortSwigger kamu lab açıklaması ve Solution bölümü okunarak özgün Türkçe sentezlendi. Canlı lab başlatma, login, exploit teslimi, geçici host, gerçek payload veya kurban etkileşimi yapılmadı; lab çözülmüş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (0) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url)
