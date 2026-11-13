---
id: ps-s289e9d26ad4d
title: location.search Verisinin document.write ile IMG Niteliğine Akması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A15-04
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-04](../academy/ps-a15-04.md), [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# location.search Verisinin document.write ile IMG Niteliğine Akması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Tarayıcı kodu `location.search` verisini HTML stringine ekleyip `document.write` ile parsera verir. HTML stringindeki `img src` nitelik sınırı korunmazsa veri yeni öğe veya event alanına taşabilir. Server-side response source güvenli görünse bile DOM sonradan değişebilir.

## Kamu çözümünün açıklamalı akışı

1. Normal arama sayfasında `document.write` çağrısını ve query kaynağını bul.
2. Rastgele markerın son DOM'da `img src` içine girdiğini kaynak çözümdeki gibi doğrulama ölçütü olarak koy.
3. Çift tırnakla nitelik sınırının nasıl kapanacağını ve sonraki parçanın neden ayrı HTML öğesi olabileceğini çiz.
4. Resmî çözüm tarayıcıda script etkisi veren bir öğe kullanır; burada yalnız dönüşüm/kanıt ilişkisi saklanır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aynı marker `textContent` veya URL nesnesiyle `img.src` property atamasında yeni öğe oluşturmaz. Response source ile final DOM ayrı gözlemdir.

**Pozitif kontrol:** Kaynak kodda query markerı document.write ile img src stringine taşınır.

**Negatif kontrol:** DOM property atamasında marker yeni tag veya event attribute oluşturmaz.

## Yanlış pozitif ve alternatif açıklamalar

Query değerinin URL'de görülmesi veya JavaScript stringine girmesi, sinke ulaşmadan yürütme kanıtı değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

HTML string birleştirme ve `document.write` yerine `createElement`/property ataması kullan; URL'yi scheme ve hedef politikasıyla doğrula.

## Yeniden test sınırı

Query markerını farklı quote/angle karakter sınıflarıyla yerel fixture'da denetle; son DOM'da yalnız beklenen img özelliği değişmeli, yeni öğe oluşmamalı.

## Alıştırmanın gerekçeli cevabı

Kaynak `location.search`, riskli dönüşüm HTML string inşası, sink `document.write` ve kritik parser HTML attribute kapanışıdır; son DOM'a bakmadan etkili olduğu söylenemez.

## Tamamlanma ve araç koşulu

Sunucu yanıtındaki yansımadan ayrı olarak tarayıcı JavaScript'inin URL query değerini `document.write` içine taşımasını izlemek.

Bu taslak tarayıcıda URL açmadı veya `document.write` kodu çalıştırmadı.

İlgili dersler: [A15-04 - DOM XSS Source Sink Dönüşüm ve Canlı Tarayıcı Kanıtı](../academy/ps-a15-04.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution markerın `img src` içine girdiğini belirtir; Community medya okunmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)
