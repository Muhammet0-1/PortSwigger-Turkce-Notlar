---
id: ps-sd09b7f06be04
title: Gizli Host Girdisi ile User Agent Cache Varyantını Birleştirmek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A23-01
- A23-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header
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

# Gizli Host Girdisi ile User Agent Cache Varyantını Birleştirmek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kaynak çözümde keşfedilen X-Host script kaynağını belirler; Vary: User-Agent ise hangi okuyucuların aynı kaydı aldığını sınırlar. Kendi browser varyantındaki başarılı davranış hedef varyant için yeterli değildir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözüm Param Miner ile X-Host girdisini belirler; otomatik keşif bu görevde çalıştırılmadı.
2. Bu girdinin tracking script URL’sine taşınması ayrı eğitim anahtarında yorumlanır; lab sunucusu aynı resource yolunu sunar.
3. Vary yanıtı User-Agent’ın key’e katıldığını gösterir; aynı path’in birden fazla kaydı olduğu modellenir.
4. Kaynakta yorumdaki izinli HTML üzerinden simüle ziyaretçi exploit servera istek yapar ve ziyaretçi varyantı öğrenilir; burada yorum gönderilmedi, log/kişisel UA saklanmadı.
5. Kaynak son aşamada doğru UA varyantını yazıp o varyanttaki temiz okuyucunun script import etkisini bekler.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal yanıt, kontrollü değiştirilmiş yanıt ve değiştirilen girdiyi taşımayan okuyucu yanıtını ayrı karşılaştır. HIT başlığı ve TTL yalnız cache gözlemidir; browser etkisi ayrıca gösterilir.

**Pozitif kontrol:** Normal asset/veri/ana sayfa akışının doğru içerikle çalışması ve tekrar isteğinde aynı güvenli varyantın alınması baseline’dır.

**Negatif kontrol:** Farklı User-Agent varyantı doğru ayrılıyorsa zehirlenen kaydı almamalıdır; bu cache key modelinin negatif kontrolüdür.

## Yanlış pozitif ve alternatif açıklamalar

Kendi değiştirilmiş isteğindeki yansıma veya eski browser cache’i, temiz okuyucuya origin’den bağımsız dağıtımı kanıtlamaz. Vary, farklı edge, cache expiry ve önceki denemenin kaydı alternatif açıklamalardır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

İstemci X-Host değerinden script URL’si üretme; güvenli public base URL kullan ve Vary ile gerçek yanıt varyantı arasında tutarlı politika kur.

## Yeniden test sınırı

Normal kullanıcı akışını ve ilgili anahtar/ayrıştırıcı karşıörneğini düzeltmeden sonra yeniden karşılaştır. Paylaşılan yanıt yalnız doğru varyanta ulaşmalı; güvenilmeyen veri son yorumlayıcıda kod veya kaynak seçimi olmamalıdır.

## Alıştırmanın gerekçeli cevabı

Hedefleme için host kusuru kadar varyant eşleşmesi gerekir. Kaynak UA keşfi bir lab prosedürüdür; bu not kullanıcı takibi veya canlı ziyaretçi kanıtı içermez.

## Tamamlanma ve araç koşulu

Hedef kullanıcı yazılan yorumları görür; lab yalnız belirli bir kullanıcı alt kümesine sunulan cache varyantını etkilemeyi ister. Resmî son koşul, doğru alt kümedeki hedefin tarayıcısında cookie metnini gösteren uyarıdır. Kendi tarayıcının etkilenmesi hedef varyantının da etkilendiğini kanıtlamaz. Bu not kamu çözümünün açıklamasıdır; canlı lab tamamlanma kaydı değildir.

Kaynak çözüm Repeater, browser ve bazı lablarda exploit server/Param Miner kullanır. Burada açıklanan sıra yürütülmedi; exact payload, cookie değeri, geçici host ve kullanıcı tanımlayıcısı saklanmadı.

İlgili dersler: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-03 - Header Cookie ve Resource Import Üzerinden Cache Tasarım Hataları](../academy/ps-a23-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Labın kamu açıklaması, varsa Hint ve Solution metni sonuna kadar okundu. Bağlı community videolarının içeriği okunmadı. Canlı sonuç ve tekrar sayısı iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header)
