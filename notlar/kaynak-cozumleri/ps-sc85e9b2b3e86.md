---
id: ps-sc85e9b2b3e86
title: Forwarded Host ile Script Import Kaynağının Cache Üzerinden Taşınması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A23-01
- A23-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-03](../academy/ps-a23-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Forwarded Host ile Script Import Kaynağının Cache Üzerinden Taşınması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Unkeyed X-Forwarded-Host değeri tracking scriptinin absolute URL’sini üretir. Cache bu HTML’yi aynı anahtardaki temiz okuyucuya sunar; script dosyasının import edilmesi son browser etkisini oluşturur.

## Kamu çözümünün açıklamalı akışı

1. Ana sayfanın normal script import yolu ve cache göstergesi kaydedilir; gerçekten keyed olduğu doğrulanan ayrı eğitim anahtarı seçilir.
2. Kaynak çözüm X-Forwarded-Host değerinin script hostuna taşındığını gösterir; zararsız host işareti veri yolunu anlamak içindir.
3. Kaynakta lab exploit serverı aynı script path’inde sentinel içeriği sunar; import yolu ile sunulan dosyanın eşleşmesi gerekir.
4. Değiştirilmiş headerı taşımayan okuyucunun aynı cache kaydından yabancı script URL’sini aldığı ayrılır.
5. Son koşul dosyanın metnini görmek değil, sayfa importu sırasında resmî sentinel’in çalışmasıdır; kaynak TTL ve simüle ziyaretçi zamanlamasını ayrıca ele alır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Aynı anahtara güvenli script hostuyla üretilen temiz kayıt sentinel yürütmez; farklı doğrulanmış anahtar eski işareti taşımamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Forwarded host yalnız güvenilir proxyden alınmalı; script public origin’i sabit konfigürasyondan üretilmeli ve yanıt varyantı buna uygun olmalıdır.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Yazıcı headerı yalnız yanıt üretimindedir; temiz okuyucunun aynı script URL’sini alması dağıtımı, sayfada çalışması etkiyi gösterir. Bu iki kapıyı bir HIT başlığı birleştirmez.

## Tamamlanma ve araç koşulu

Lab, anahtara katılmayan bir header girdisini güvensiz işler. Hedef kullanıcı ana sayfayı düzenli ziyaret eder. Resmî koşul, ortak cache yanıtının bu kullanıcının tarayıcısında cookie metnini gösteren uyarı üretmesidir; kendi isteğindeki yansıma bu koşulun yerine geçmez. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-03 - Header Cookie ve Resource Import Üzerinden Cache Tasarım Hataları](../academy/ps-a23-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-header)
