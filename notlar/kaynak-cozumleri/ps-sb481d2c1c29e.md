---
id: ps-sb481d2c1c29e
title: select İçindeki document.write Bağlamından Çıkış Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-04
- A15-05
- PF02
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-04](../academy/ps-a15-04.md), [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# select İçindeki document.write Bağlamından Çıkış Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

`location.search` içindeki `storeId` değeri `document.write` ile select seçeneği üreten HTML stringe girer. Parser select/option bağlamına göre bazı öğeleri farklı işler. Bu yapıyı kapatabilen veri yeni bir öğeyi select dışına taşıyabilir; etki sonraki event veya script davranışına bağlıdır.

## Kamu çözümünün açıklamalı akışı

1. Stok seçicisi kodunda `storeId` kaynağını ve `document.write` sinkini bul.
2. Rastgele markerın seçenek listesinde ortaya çıktığını ve DOM'da option içinde bulunduğunu ayır.
3. Resmî çözüm option/select sınırlarını kapatıp başka bir öğe oluşturur; burada yalnız parser ağacı değişimini açıkla.
4. Yeni öğenin browser olayından PoC üretmesini ayrı final kapı olarak değerlendir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Markerın option metni olarak escape edilmesi negatif kontrol; açık select kapanmadan yeni tagın gerçek DOM'da oluştuğu iddia edilmez.

**Pozitif kontrol:** Normal storeId seçeneği select içindeki option olarak görünür.

**Negatif kontrol:** Düzeltilmiş DOM API'si select dışına kullanıcı öğesi oluşturmaz.

## Yanlış pozitif ve alternatif açıklamalar

Kaynak HTML stringinde tag yazısı görülmesi, select parserının onu etkili bir DOM düğümüne dönüştürdüğünü kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

`document.write` yerine `document.createElement('option')` ve `textContent` kullan; `storeId` için yalnız beklenen mağaza ID biçimini kabul et.

## Yeniden test sınırı

storeId markerı option metni/property değeri kalmalı; select dışı yeni DOM düğümü doğmamalı ve stok seçimi işlevi sürmeli.

## Alıştırmanın gerekçeli cevabı

Seçenek metni olarak kalan içerik ile select dışına açılan yeni düğüm farklı parser sonuçlarıdır. Etki için son DOM ağacı ve olay ayrıca ölçülür.

## Tamamlanma ve araç koşulu

`storeId` query değerinin `select` içindeki yeni `option`a taşınmasını ve kapanış etiketinin parser konumunu nasıl değiştirdiğini anlamak.

Ürün sayfası/lab açılmadı, query gönderilmedi.

İlgili dersler: [A15-04 - DOM XSS Source Sink Dönüşüm ve Canlı Tarayıcı Kanıtı](../academy/ps-a15-04.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution `storeId`, option ve select kapanışı zincirini açıklar. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)
