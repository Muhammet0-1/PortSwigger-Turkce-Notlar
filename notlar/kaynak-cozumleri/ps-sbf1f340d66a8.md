---
id: ps-sbf1f340d66a8
title: Set Cookie Saklama Kapısı ile JSON ve DOM Zinciri Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A23-01
- A23-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-04](../academy/ps-a23-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Set Cookie Saklama Kapısı ile JSON ve DOM Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Forwarded host geolocation veri URL’sini etkiler. İstemci aldığı JSON alanını güvensiz DOM sink’ine verir. Bu lab Set-Cookie taşıyan yanıtı cachelemediği için normal oturum kurulumu ile saklama koşulu ayrıca sağlanmalıdır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak X-Forwarded-Host değerinin data.host üzerinden initGeoLocate veri kaynağına ulaştığını belirler.
2. Geolocation kodunun JSON alanını nasıl DOM’a aktardığı incelenir; URL seçimi ile HTML yorumlama ayrı kusurlardır.
3. Lab serverında beklenen JSON şemasına uygun sentinel içeriği ve CORS okuma izni hazırlanması kaynak prosedürüdür.
4. İlk response Set-Cookie içerdiğinde bu labda saklanmaz; normal oturum kurulmuş sonraki requestin response’u farklı saklanabilirlik taşır.
5. Cache’den temiz okuyucuya URL aktarımı, JSON okunması ve DOM etkisi sırasıyla gerekir; hiçbir kapı fiilen yürütülmedi.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Set-Cookie içeren ilk response’un bu labda cachelenmemesi saklama kapısı negatif kontrolüdür; düz JSON metni aynı DOM akışında kod üretmez.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Veri kökenini istemci headerından üretme; JSON şemasını doğrula ve güvenli DOM text API kullan. Kullanıcı durumu kuran yanıtlar ortak cache’den ayrı kalsın.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

CORS yalnız JSON’un okunmasına izin verir. Etki için güvensiz DOM tüketimi ve cachelenebilir response birlikte gerekir; ilk ziyaretin Set-Cookie’si bu labdaki bağımsız engeldir.

## Tamamlanma ve araç koşulu

Kaynak kartı DOM tabanlı bir açık ile normalden sıkı cachelenebilirlik koşullarını birlikte verir. Hedef kullanıcı ana sayfayı yaklaşık dakikada bir ziyaret eder. Resmî son koşul, cache üzerinden taşınan yanıtın hedef tarayıcıda cookie metnini gösteren uyarı oluşturmasıdır; saklama kararı ile DOM etkisini ayrı izle. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-04 - Cache Zincirlerinde DOM Verisi CORS ve Birden Fazla Kayıt](../academy/ps-a23-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria)
