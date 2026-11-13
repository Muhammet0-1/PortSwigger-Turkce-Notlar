---
id: ps-s76e884ff24ea
title: Callback Pathi ve Açık Yönlendirme Üzerinden Token Zinciri Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A26-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A26-03](../academy/ps-a26-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Callback Pathi ve Açık Yönlendirme Üzerinden Token Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Callback prefix’i path normalizasyonuyla başka client sayfasına taşınır; o sayfanın açık yönlendirmesi token taşıyan browser URL’sini dış alıcıya zincirler.

## Kamu çözümünün açıklamalı akışı

1. Normal userinfo API çağrısı ve tokenın fragmentte taşındığı akış belirlenir; UI oturumuyla API yetkisi ayrı tutulur.
2. Kaynak callback dış domaini reddetse de ek path ve normalizasyonla aynı origin içindeki başka sayfanın kabul edildiğini gösterir.
3. İkinci sayfanın açık yönlendirmesi son alıcıyı değiştirir. Browser fragmenti ve dış sayfada script tarafından okunması, server logundaki queryden ayrı gösterim aşamalarıdır.
4. Elde edilen tokenla kaynak API’deki hedef veri gözlenmesi tamamlanma koşuludur; burada token, script veya HTTP çağrısı oluşturulmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Başlangıç kullanıcı kimliği, işlem oturumu ve beklenen kaynak davranışı ayrı kaydedilir; yalnız başarılı HTTP kodu tamamlanma kanıtı değildir.

**Pozitif kontrol:** Normal kullanıcıya ait geçerli akışın kendi kimliği ve beklenen yetkisiyle tamamlanması başlangıç kontrolüdür.

**Negatif kontrol:** Aynı callback kapsamındaki yönlendirmeyen sayfa tokenı dış origin’e taşımayan karşılaştırmadır; sıradan UI girişi de API anahtarı etkisinin yerine geçmez.

## Yanlış pozitif ve alternatif açıklamalar

Eski oturum, tüketilmiş code, yanlış aktöre ait token, cache veya yalnız yönlendirme gözlemi aynı sonucu açıklayabilir. Etkiyi son hesap veya kaynak kararıyla bağlamadan başarı denmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Callbackte tam URI doğrulaması ve ikinci sayfada dış yönlendirme sınırı uygula; tokenı URL ve browser sızıntı yüzeylerinden uzaklaştıran uygun code+PKCE akışını değerlendir.

## Yeniden test sınırı

Aynı normal akış korunurken kusurlu bağın reddedildiğini ve yeni yetkisiz oturum, hesap bağı veya veri çıkışı oluşmadığını karşılaştır. Burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Dış host engeli aynı origin’deki proxy sayfayı güvenli yapmaz; iki yönlendirme kararı ve fragment davranışı birlikte incelenir.

## Tamamlanma ve araç koşulu

Resmî hedef yönetici access tokenıyla API anahtarına erişip lab teslim alanında doğrulamaktır. Kaynak Note, client UI hesabına girişin anahtarı göstermediğini açıklar; gerçek anahtar saklanmaz.

Kaynak browser fragment davranışı ve iki aşamalı teslim varsayar; burada browser veya token kullanımı yapılmadı.

İlgili dersler: [A26-03 - OAuth Callback Hedefi ve Code Token Sızıntı Zincirleri](../academy/ps-a26-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Note ve Solution okundu; UI ile API anahtarı farkı korundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect)
