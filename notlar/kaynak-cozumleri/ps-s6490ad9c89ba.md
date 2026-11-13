---
id: ps-s6490ad9c89ba
title: Dil Geçişi ve Çeviri Kaynağı İçin İki Cache Kaydını Zincirlemek Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A23-01
- A23-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities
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

# Dil Geçişi ve Çeviri Kaynağı İçin İki Cache Kaydını Zincirlemek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kaynakta İngilizce dışındaki çeviri akışı JSON’u DOM’a güvensiz taşır. Bir cache kaydı çeviri hostunu değiştirir; diğer kayıt kullanıcıyı önce normalleştirme redirect’i üzerinden farklı dile geçirir. İngilizce hedefin ilk durumu zincirin parçasıdır.

## Kamu çözümünün açıklamalı akışı

1. X-Forwarded-Host ile çeviri JSON kaynağının değiştirilebildiği, İngilizce dışı render dalının farklı olduğu kaynak kod üzerinden ayrılır.
2. Lab veri sunucusu doğru çeviri şeması ve CORS koşuluyla hazırlanır; ayrıntılı payload kasaya alınmaz.
3. Localized sayfa için ilk kayıt veri hostunu değiştirir ama İngilizce ziyaretçi bu dalı doğrudan tüketmez.
4. Dil değiştirme yanıtı Set-Cookie yüzünden saklanamaz; X-Original-URL içindeki path normalizasyon redirect’i önce cachelenebilir bir yönlendirme üretir.
5. Bu redirect kullanıcıyı gerçek dil kurma akışına taşır; ardından localized sayfadaki zehirlenmiş veri kaydı tüketilir.
6. İki kaydın ömürleri ve sıradaki ziyaretçi durumu birlikte gerekir; tek kaydın başarılı görülmesi tam zincir değildir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** İngilizce render dalı aynı çeviri injection etkisini üretmez; yalnız localized kaydı hazırlamak İngilizce başlangıç kullanıcısını etkilemeye yetmez.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Çeviri hostunu sabitle, çevirileri güvenli text olarak işle, original-URL override güvenini daralt ve durum değiştiren redirect’leri yanlış anahtarda paylaşma.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Zincir iki yazma ve bir kullanıcı durum geçişi içerir. Cachelenebilir normalizasyon redirect’i, cachelenemeyen dil kurma yanıtına kullanıcıyı taşır; ardından ayrı kayıt DOM verisini değiştirir.

## Tamamlanma ve araç koşulu

Bu lab birden çok davranışın zincirlenmesini gerektirir. Hedef kullanıcı ana sayfayı yaklaşık dakikada bir ziyaret eder ve başlangıç dili İngilizcedir. Kaynağın istediği sonuç, bu başlangıç durumundaki kullanıcının tarayıcısında cookie metnini gösteren uyarıdır; kendi seçtiğin farklı kullanıcı durumu tek başına hedefi temsil etmez. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-04 - Cache Zincirlerinde DOM Verisi CORS ve Birden Fazla Kayıt](../academy/ps-a23-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities)
