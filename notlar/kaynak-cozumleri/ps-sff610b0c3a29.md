---
id: ps-sff610b0c3a29
title: AngularJS Olay İfadesiyle CSP ve Sandbox Sınırı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A15-06
- A15-09
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-06](../academy/ps-a15-06.md), [A15-09](../academy/ps-a15-09.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# AngularJS Olay İfadesiyle CSP ve Sandbox Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Labda CSP doğrudan scripti sınırlarken AngularJS `ng-focus` expressionı framework tarafından değerlendirilebilir. Kaynak çözüm focus olayının `$event` nesnesini, event path üzerinden window bağlamını ve `orderBy` filtresinin expression argümanını birleştirir. Browser/event API ve eski AngularJS sürümü sonucu belirler.

## Kamu çözümünün açıklamalı akışı

1. Kamu açıklamasındaki CSP ve AngularJS varlığını iki ayrı savunma/yorum katmanı olarak tanımla.
2. Resmî çözüm odağa alınan input ve fragment üzerinden `ng-focus` olayını tetikler; elementin gerçekten focus aldığını ayrı kontrol et.
3. `$event.composedPath()` ile event yolunun alındığını, `orderBy` filtresinin expression argümanını window bağlamında değerlendirdiğini kaynak gerekçesiyle açıkla.
4. Son `document.cookie` uyarısı, CSP kuralı, AngularJS sürümü ve browser desteği birlikte sağlanırsa beklenir; alıcı veya gerçek cookie saklanmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

AngularJS derlemesi olmayan aynı input negatif framework kontrolü; focus almayan fragment negatif event kontrolü; CSP violation mesajı tek başına bypass kanıtı değildir.

**Pozitif kontrol:** Kaynak labda ng-focus ve AngularJS event expressionı kullanılabilir.

**Negatif kontrol:** Güvenli metin AngularJS directive olmaz; focus kod yürütmez.

## Yanlış pozitif ve alternatif açıklamalar

CSP'nin bir inline scripti engellemesi veya `ng-focus` attribute'unun DOM'da bulunması, AngularJS event expressionının çalıştığını kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Güvenilmeyen HTML'i AngularJS directive kapsamına katma; legacy frameworkü güncelle/kaldır, CSP'yi defense-in-depth olarak koru.

## Yeniden test sınırı

Focus/fragment koşullarında AngularJS event expressionı derlenmemeli; CSP violation kayıtları ve normal odak işlevi ayrı kontrol edilmeli.

## Alıştırmanın gerekçeli cevabı

Bu laboratuvar doğrudan inline script yerine AngularJS event expressionı ve event path/filter yorumunu kullanır; davranış sürüm ve browsera özgüdür.

## Tamamlanma ve araç koşulu

CSP altında inline HTML handlerı yerine AngularJS directive/event expression yorumunun nasıl farklı bir yürütme yolu oluşturduğunu anlamak.

Kurban teslimi, cookie okuma, exploit server veya AngularJS browser çalıştırması yapılmadı.

İlgili dersler: [A15-06 - İstemci Şablon Enjeksiyonu AngularJS Sürüm ve Sandbox Sınırı](../academy/ps-a15-06.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution örnekte `composedPath()` kullanır, açıklamada Chrome `path` özelliğini anar; ikisini koşulsuz eşitlemedik. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp)
