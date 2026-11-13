---
id: ps-s213bb47e0cd8
title: Query Dışlamasını Header Oracle ve Temiz Okuyucuyla Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A23-01
- A23-05
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-05](../academy/ps-a23-05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Query Dışlamasını Header Oracle ve Temiz Okuyucuyla Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Query bütünüyle key dışında kalır fakat origin response’ta yansır. Query-buster izolasyonu başarısızdır; kaynakta Origin headerı key’e katılan alternatif olarak kullanılır. Query’siz okuyucu da yazıcıya ait yanıtı alır.

## Kamu çözümünün açıklamalı akışı

1. Ana sayfa oracle olarak seçilir; query değişse de HIT kalması sorgunun dışlanması hipotezini oluşturur.
2. Kaynakta keyed Origin headerı geçici eğitim varyantı oluşturur; taze response’ta query yansıması görülür.
3. Kamu çözüm yansımanın HTML bağlamına etki eden sentinel kullanır; exact dize burada yoktur.
4. Aynı keyed header korunup query kaldırıldığında aynı kayıt gelir; böylece girdi olmadan dağıtım ayrılır.
5. Normal okuyucu anahtarında resmî browser etkisi ayrı tamamlanma koşuludur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Başka doğrulanmış Origin varyantı aynı sentinel’i almamalıdır; query’nin kaldırılması ise bu labda negatif kontrol değil dağıtım testidir.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Origin’in kullandığı query’yi key’den sessizce dışlama; gereksiz query’yi origin öncesi kaldır ve reflected çıktıyı güvenli işle.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Aynı query-buster’ın işe yaramaması parametrenin etkisizliğini değil cache izolasyonunun yanlışlığını gösterebilir. Kaynak Origin’i bu lab için kullanır; evrensel keyed header değildir.

## Tamamlanma ve araç koşulu

Bu lab query string’i cache anahtarının dışında tutar. Hedef kullanıcı ana sayfayı Chrome ile düzenli ziyaret eder. Kaynağın istediği sonuç, normal ana sayfa ziyaretinde sunulan cache yanıtının hedef tarayıcıda 1 değerini gösteren uyarı üretmesidir; yalnız özel query içeren kendi ziyaretin yeterli değildir. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-05 - Query Eleme Parameter Cloaking ve Fat GET Parser Farkları](../academy/ps-a23-05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query)
