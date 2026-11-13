---
id: ps-sc3a09c9c57f4
title: Script İçindeki Stringden İfade Bağlamına Çıkış Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Script İçindeki Stringden İfade Bağlamına Çıkış Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Yansıma script bloğunun JavaScript string literaline girer. Açılı ayraçları HTML encode etmek yeni markupı engelleyebilir ama string sınırındaki quote kaçışı eksikse JS parser girdiyi literal dışı ifadeye dönüştürebilir. Veri önce HTML script içeriği, sonra JS olarak okunur.

## Kamu çözümünün açıklamalı akışı

1. Normal arama sonucunda markerın script stringindeki konumunu saptama ölçütü belirle.
2. Açılı ayraçların kodlandığını ama string quote'un korunmadığını kaynak yanıtından ayır.
3. Resmî çözüm stringi ayıran ve aynı JS ifadesinde `alert` PoC'si kuran ifade yapısını kullanır; uzun payload kopyalanmaz.
4. Browser yürütmesini, yalnız response metni görünmesinden ayrı son gözlem olarak kaydet.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Quote/backslash birlikte doğru JavaScript string escaping negatif kontrolüdür; aynı markerı saf HTML metin bağlamında göstermek eşdeğer değildir.

**Pozitif kontrol:** Kaynak labda arama terimi script string literalinde yansır.

**Negatif kontrol:** Güvenli serileştirmede quote girdisi literal dışı ifade oluşturmaz.

## Yanlış pozitif ve alternatif açıklamalar

Burp yanıtındaki tek tırnak veya matematik işareti, JS parserın geçerli ve yürütülmüş ifade ürettiğini tek başına kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Veriyi script literaline elle yapıştırma; güvenli JSON serileştirmesi ve element içi script kapanışını da ele alan yöntem kullan ya da DOM veri niteliği/text API'sine taşı.

## Yeniden test sınırı

JS stringe gömülü sentetik quote/operatör girdisinde parse hatası veya literal dışı ifade oluşmamalı; normal arama scripti çalışmalı.

## Alıştırmanın gerekçeli cevabı

`<`/`>` HTML katmanını korur; JS string quote'u ayrı katmandır. İki parserın kuralları birbiri yerine geçmez.

## Tamamlanma ve araç koşulu

Açılı ayraçlar encode edilse de JavaScript string quote sınırının korunması gerektiğini anlamak.

Arama isteği veya script yürütmesi yapılmadı.

İlgili dersler: [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution string breakout'u anlatır; gerçek payload dizisi saklanmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)
