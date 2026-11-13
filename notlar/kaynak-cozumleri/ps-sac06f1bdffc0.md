---
id: ps-sac06f1bdffc0
title: Template Literalde Kaçırılmayan Interpolation Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Template Literalde Kaçırılmayan Interpolation Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Arama terimi script içindeki template literal metnine yansır. Açılı ayraçlar, quote, backslash ve backtick Unicode-escape edilse bile `${...}` interpolation dizisi korunursa JS engine expression bölümünü değerlendirir. Bu labda çıkış, template literal sınırından değil onun içindeki değerlendirme kuralındandır.

## Kamu çözümünün açıklamalı akışı

1. Arama markerının backtickler arasında olduğunu ve seçili karakterlerin Unicode escape edildiğini saptama ölçütü koy.
2. Interpolation delimiterlarının da escape edilip edilmediğini ayrı kontrol et.
3. Kamu Solution `alert` PoC'sini template expression konumuna koyar; burada gerçek ifade dizisi saklanmaz.
4. Scriptin parse edilmesi ve expressionın browserda çalışması son kanıttır; salt source yansıması değildir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Interpolation syntaxını da etkisizleştiren güvenli veri aktarımı negatif kontrol; normal JS string için quote kaçışı bu bağlamın kontrolü değildir.

**Pozitif kontrol:** Kaynakta arama terimi template literal metnine yansır.

**Negatif kontrol:** Interpolation işaretleri expressiona dönüşmeden literal veri kalır.

## Yanlış pozitif ve alternatif açıklamalar

Backtickin escape edildiğini görmek template literalin iç syntaxının da korunduğunu göstermez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Güvenilmeyen veriyi template literal kaynak koduna yapıştırma; güvenli JSON serialization ile değişkene veri olarak ata veya text API ile göster.

## Yeniden test sınırı

Interpolation işaretleri içeren arama girdisi literal metin kalmalı; normal template verisi render edilirken expression çalışmamalı.

## Alıştırmanın gerekçeli cevabı

Template literal sınırını korumak yetmez; `${...}` kuralı içeride expression çalıştırır. Kontrol parserın bütün özel dizilerini kapsamalıdır.

## Tamamlanma ve araç koşulu

Quote/backtick/backslash koruması varken template literal içindeki `${...}` değerlendirmesinin ayrı bir risk olduğunu görmek.

Expression veya canlı arama yürütülmedi.

İlgili dersler: [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution quote/backtick korumalarına rağmen interpolation sözdizimini kullanır. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped)
