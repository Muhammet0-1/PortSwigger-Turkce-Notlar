---
id: ps-s68d3d9dee8c0
title: DOM attributes Propertysini Gölgeleyerek HTML Filtresini Atlatmak Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A19-10
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A19-10](../academy/ps-a19-10.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# DOM attributes Propertysini Gölgeleyerek HTML Filtresini Atlatmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

HTMLJanitor, bir formun `attributes` propertysini gerçek `NamedNodeMap` sanarak döngü kurar. Kaynak çözümde form içindeki aynı adlı child input bu propertyyi DOM node ile gölgeler; beklenen length bulunmadığı için filtre parent formun tehlikeli attribute'unu kaldırmadan geçer. Eğitim frame'i sayfa yüklendikten sonra fragmenti forma yöneltir; focus handlerı lab sentinel'ini çağırır.

## Kamu çözümünün açıklamalı akışı

1. Filtrenin izin verdiği form/input elemanları ve `attributes.length` üzerinden çalışan temizleme döngüsü belirlenir.
2. Sembolik `LAB_ATTRIBUTES_CLOBBER` parent form propertysini child DOM node ile gölgeler; exact HTML/event payloadı verilmez.
3. Sanitize sonrası normalde silinmesi gereken focus etkili attribute'un kaldığı kaynak çözümden anlaşılır.
4. Exploit serverdaki frame, yorum sayfasını açar ve kısa bir yükleme bekleyişinden sonra sembolik `LAB_FOCUS_FRAGMENT` ekler; böylece element odaklanır ve sentinel çağrılır.
5. Chrome önerisi korunur; yorum gönderme, frame teslimi veya lab çalıştırma yapılmamıştır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Filtre bypassı, DOM'da attribute kalması, focus oluşması ve sentinel yürütmesi ayrı kapılardır. Gecikme tek başına güvenilir senkronizasyon değildir.

**Pozitif kontrol:** Normal izinli form attribute'ları gerçek `NamedNodeMap` üzerinden dolaşılmalı; güvenli form/yorum görünümü bozulmamalıdır.

**Negatif kontrol:** Uygulamanın kullandığı property adlarıyla çakışmayan sıradan izinli işaretleme filtre sonucunu değiştirmemeli ve event etkisi üretmemelidir.

## Yanlış pozitif ve alternatif açıklamalar

Filter loop'un `length` görmemesi veya attribute'un DOM'da kalması tek başına yürütme değildir; odaklanabilir element, tetikleyici sırası ve browser desteği gerekir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Filtrede propertynin gerçekten `NamedNodeMap` olduğunu doğrula; DOM named-property gölgelemesine dayanıklı güncel sanitizer kullan; id/name ad alanını kısıtla ve event attribute'larını allowlist dışında bırak.

## Yeniden test sınırı

Normal yorum/form renderı sürerken `attributes` benzeri id/name, parent/child kombinasyonları, focus/event attribute'ları ve fragment odaklaması tüm desteklenen browserlarda yürütme üretmemelidir.

## Alıştırmanın gerekçeli cevabı

Input HTML, sanitizer traversal nesnesi, gerçek property tipi, kalan attribute, focus tetikleyicisi ve sentinel için boş kanıt tablosu kur.

Resmî çözüm child elementle formun `attributes` propertysini gölgeler; filtre yanlış nesneyi dolaştığı için focus handlerı kalır. Yükleme sonrası fragment odağı handlerı tetikler. Exact HTML/iframe/payload yoktur ve lab çalıştırılmadı.

## Tamamlanma ve araç koşulu

HTMLJanitor'ın form `attributes` koleksiyonunu dolaşırken aynı adlı child element nedeniyle yanlış nesneyi görmesi; tehlikeli focus handlerının kalması ve gecikmeli fragment odağıyla lab sentinel'inin çağrılması zincirini açıklamak.

Kaynakta Chrome önerisi ve Firefox uyumsuzluğu vardır; gerçek filtre bypassı, focus veya exploit teslimi denenmedi.

İlgili dersler: [A19-10 - DOM Clobbering ile Nesne Grafiği, Filtre ve Yürütme Zinciri](../academy/ps-a19-10.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî PortSwigger kamu lab açıklaması ve Solution bölümü okunarak özgün Türkçe sentezlendi. Canlı lab başlatma, login, exploit teslimi, geçici host, gerçek payload veya kurban etkileşimi yapılmadı; lab çözülmüş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (0) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based/dom-clobbering/lab-dom-clobbering-attributes-to-bypass-html-filters)
