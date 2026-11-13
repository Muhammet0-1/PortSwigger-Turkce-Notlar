---
id: ps-sc0fd2d7aa28d
title: JSON Mesaj Şeması, Switch Dalı ve Frame Kaynak Atamasını Çözmek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A19-02
- A19-05
- A19-07
- PF06
kaynaklar:
- https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A19-02](../academy/ps-a19-02.md), [A19-05](../academy/ps-a19-05.md), [A19-07](../academy/ps-a19-07.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# JSON Mesaj Şeması, Switch Dalı ve Frame Kaynak Atamasını Çözmek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Listener mesaj stringini `JSON.parse()` ile nesneye çevirir. İşlem türünü seçen switch'in kanal yükleme dalı, mesajın URL alanını oynatıcı iframe'inin `src` propertysine verir. Origin ve güvenli URL scheme kontrolü olmadığı için kaynak çözüm yürütülebilir bir URL ile lab sentinel'ini tetikler.

## Kamu çözümünün açıklamalı akışı

1. Message listener, JSON parse işlemi ve beklenen alanlar kaynak koddan çıkarılır.
2. Normal mesaj türü/URL biçimi pozitif; bozuk JSON ve bilinmeyen tür negatif kontrol yapılır.
3. Sembolik `LAB_MESSAGE_OBJECT` seçilen kanal dalına ulaşır; URL alanının frame `src` sink'ine gittiği belirlenir.
4. Kaynak çözümün lab sentinel'i, yürütülebilir URL alanının browser tarafından işlenmesiyle çağrılır; exact JSON/payload verilmez.
5. Exploit server teslimi ve kurban sonucu kaynak notudur; fiilen yapılmamıştır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

JSON parse başarısı, switch dalı, frame src ataması ve kod yürütme aynı kanıt değildir. Her kapı ayrı görülür.

**Pozitif kontrol:** Beklenen mesaj türü ve sabit izinli media URL'si doğru frame kaynağını yüklemelidir.

**Negatif kontrol:** Bozuk JSON parse aşamasını geçmemeli; geçerli fakat bilinmeyen işlem türü ise hiçbir hassas etki üretmemelidir.

## Yanlış pozitif ve alternatif açıklamalar

`JSON.parse()` ve `iframe.src` aynı handlerda görünse bile saldırganın şemayı kurabildiği, dala ulaşabildiği ve scheme kontrolünü geçtiği gösterilmeden DOM XSS doğrulanmaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Exact origin/source doğrula; kapalı mesaj şeması ve enum uygula; URL'yi parserla yalnız sabit HTTPS origin/path allowlist'ine sınırla; yürütülebilir scheme'i reddet.

## Yeniden test sınırı

Normal media mesajı çalışırken bozuk/ek alanlı JSON, yanlış tür/origin ve JavaScript benzeri scheme frame sink'ine ulaşmamalıdır.

## Alıştırmanın gerekçeli cevabı

Ham JSON, parse sonucu, seçilen dal, URL doğrulaması, frame property ve son etki sütunlarıyla boş tablo kur.

Resmî çözümde JSON nesnesinin kanal yükleme dalındaki URL alanı iframe `src` değerine taşınır; origin ve URL scheme doğrulaması yoktur. Akış özetlendi, exact mesaj/payload/host çıkarıldı ve lab çalıştırılmadı.

## Tamamlanma ve araç koşulu

Origin kontrolü olmayan listener'ın JSON mesajındaki işlem türüne göre seçtiği dalda URL alanını frame `src` değerine vermesiyle lab sentinel'inin çalıştığı kaynak zincirini açıklamak.

DevTools ile handler/property değişimi incelenebilir; gerçek exploit mesajı veya teslim yapılmadı.

İlgili dersler: [A19-02 - Web Message Kaynağında Origin, Veri Şeması ve Hedef Pencere](../academy/ps-a19-02.md) · [A19-05 - JavaScript Yürütme, document.domain ve DOM XSS Aile Sınırı](../academy/ps-a19-05.md) · [A19-07 - Yerel Dosya Yolu ve İstemci JSON Ayrıştırmasında Veri Sınırı](../academy/ps-a19-07.md) · [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md)

## Kaynak okuma sınırı

Resmî PortSwigger kamu lab açıklaması ve Solution bölümü okunarak özgün Türkçe sentezlendi. Canlı lab başlatma, login, exploit teslimi, geçici host, gerçek payload veya kurban etkileşimi yapılmadı; lab çözülmüş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse)
