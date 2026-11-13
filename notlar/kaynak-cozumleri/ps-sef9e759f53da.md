---
id: ps-sef9e759f53da
title: Ham ve URL Encoded Path Arasında Cache Normalizasyon Köprüsü Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A23-01
- A23-06
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-06](../academy/ps-a23-06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Ham ve URL Encoded Path Arasında Cache Normalizasyon Köprüsü Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Var olmayan path hata yanıtında yansır. Browser tehlikeli karakterleri URL-encode ettiği için doğrudan yansıma yürütmez; cache key normalizasyonu ham yazıcı ile encoded okuyucuyu aynı kayda bağlar.

## Kamu çözümünün açıklamalı akışı

1. Var olmayan zararsız path ile hata sayfasındaki yansıma bağlamı bulunur.
2. Kaynak proxy’de ham, browser’da encoded biçimin farklı origin çıktısı verdiğini karşılaştırır.
3. Ham biçimin response’u cache’e konduğunda encoded browser isteğinin aynı key’e düştüğü ayrılır.
4. Resmî sentinel davranışı bu cache köprüsüne bağlıdır; normal encoded doğrudan response yeterli değildir.
5. Kaynak lab teslimi özel URL’nin simüle ziyaretçiye verilmesini içerir; bu görevde teslim veya browser yürütmesi yapılmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Cache önceden zehirlenmeden browser’ın encoded isteği kaynakta kod yürütmez; bu doğrudan sömürülebilirliğin negatif kontrolüdür.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Cache ve origin normalizasyonunu aynı sözleşmeye bağla; hata çıktısındaki path’i güvenli veri olarak kodla.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Cache browser encoding’ini kapatmaz; encoded isteği önceden hazırlanmış ham response’un anahtarına eşler. Sonuç bu eşdeğerlikten doğar.

## Tamamlanma ve araç koşulu

Labda browser URL encoding’i nedeniyle doğrudan kullanılamayan bir XSS davranışı vardır. Kaynak, cache normalizasyonundan yararlanılarak hedef tarayıcıda 1 değerini gösteren uyarı oluşturulmasını ve ilgili URL’nin labın hedefe bağlantı teslim alanına sunulmasını ister. Cache kaydı, browser davranışı ve bağlantı teslimi ayrı koşullardır. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-06 - Normalizasyon Cache Key Injection ve Dinamik Alt Kaynaklar](../academy/ps-a23-06.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization)
