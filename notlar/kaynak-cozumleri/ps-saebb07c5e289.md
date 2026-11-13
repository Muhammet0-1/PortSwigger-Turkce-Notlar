---
id: ps-saebb07c5e289
title: Scheme ve Host Birleşimiyle Cachelenmiş Script Yönlendirmesi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A23-01
- A23-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers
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

# Scheme ve Host Birleşimiyle Cachelenmiş Script Yönlendirmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

X-Forwarded-Scheme redirect dalını açarken X-Forwarded-Host Location hedefini belirler. Script resource isteği için bu redirect cachelenirse sayfa importu farklı hosttaki scripti tüketir. Tek headerın etkisiz olması birleşik zinciri elemez.

## Kamu çözümünün açıklamalı akışı

1. Ana sayfanın tracking script isteği seçilir; ana HTML ile script response’u karıştırılmaz.
2. Kaynak çözüm host tek başınayken etkisiz, scheme farklıyken HTTPS redirect’i olduğunu karşılaştırır.
3. İki header birleştiğinde redirect hedefinin değiştiği görülür; bu dört-durumlu kontrol koşul ile hedefi ayırır.
4. Lab sunucusunda aynı resource yolu hazırlanır ve cachelenmiş redirect’in temiz resource okuyucusunu oraya götürmesi açıklanır.
5. Script URL’sini adres çubuğunda açınca yalnız kod metni görülebilir; son etki ana sayfanın script importuyla oluşur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Yalnız host değişirken redirect dalı açılmıyorsa aynı etki oluşmaz; yalnız scheme değişirken hedef normal origin’de kalabilir.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Proxy scheme/host bilgisi istemciden kabul edilmemeli; HTTPS redirect ve resource kökeni sabit güvenli konfigürasyondan türetilmelidir.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Gadget iki girdinin ortak etkisine bağlıdır. Redirect’in cachelenmesi dağıtım, script importu yürütme kapısıdır; doğrudan dosya metni yürütme kanıtı değildir.

## Tamamlanma ve araç koşulu

Kaynak kartı bu labdaki cache etkisinin birden fazla header birlikte kullanıldığında ortaya çıktığını belirtir. Hedef kullanıcı ana sayfayı yaklaşık dakikada bir ziyaret eder. Son koşul, ona sunulan cache yanıtının tarayıcıdaki cookie metnini gösteren uyarı üretmesidir. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-03 - Header Cookie ve Resource Import Üzerinden Cache Tasarım Hataları](../academy/ps-a23-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers)
