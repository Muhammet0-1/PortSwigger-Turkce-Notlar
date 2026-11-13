---
id: ps-s1fbf9d71e95e
title: Callbackten Frame Mesajına Uzanan Token Sızıntısı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A26-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A26-03](../academy/ps-a26-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Callbackten Frame Mesajına Uzanan Token Sızıntısı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Path kabulü tokenı bir yorum frame’ine getirir; frame tam URL’yi wildcard postMessage hedefiyle parent’a gönderir. Callback sınırı ve mesaj alıcısı sınırı birlikte kırılır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak callback path normalizasyonunun tokenı client içindeki farklı sayfaya taşıdığını belirler.
2. Yorum formu frame’inin tam URL’yi parent’a göndermesi, fragmentin HTTP ile gönderilmeden başka origin tarafından öğrenilebildiğini açıklar.
3. Parent mesaj gözlemi ile token gösterimi ayrıştırılır; surrounding URL encoding karakterleri tokenın parçası sanılmamalıdır.
4. Kaynak API’deki kullanıcı verisi ve hedef anahtar son etkiyi belirler. Bu not mesaj alıcısı veya exploit belgesi üretmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Başlangıç kullanıcı kimliği, işlem oturumu ve beklenen kaynak davranışı ayrı kaydedilir; yalnız başarılı HTTP kodu tamamlanma kanıtı değildir.

**Pozitif kontrol:** Normal kullanıcıya ait geçerli akışın kendi kimliği ve beklenen yetkisiyle tamamlanması başlangıç kontrolüdür.

**Negatif kontrol:** Tam URL’yi dış parent’a paylaşmayan sayfa aynı callback geçişinde mesaj sızıntısı üretmez. Yalnız frame yüklenmesi pozitif etki sayılmaz.

## Yanlış pozitif ve alternatif açıklamalar

Eski oturum, tüketilmiş code, yanlış aktöre ait token, cache veya yalnız yönlendirme gözlemi aynı sonucu açıklayabilir. Etkiyi son hesap veya kaynak kararıyla bağlamadan başarı denmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Callback URI’yi tam sınırla; hassas URL’yi mesajla paylaşma, targetOrigin ve beklenen window ilişkisini açık doğrula.

## Yeniden test sınırı

Aynı normal akış korunurken kusurlu bağın reddedildiğini ve yeni yetkisiz oturum, hesap bağı veya veri çıkışı oluşmadığını karşılaştır. Burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Fragment server’a doğrudan gitmez fakat JavaScript href’i okuyup mesajla taşıyabilir; ağ gösterimi ile DOM erişimini ayırmak gerekir.

## Tamamlanma ve araç koşulu

Resmî hedef ikinci client zafiyetiyle yönetici access tokenına, ardından API anahtarına erişip lab teslimini tamamlamaktır. Gerçek artefaktlar saklanmaz.

Kaynak Chrome/Chromium, frame ve postMessage davranışına dayanır; bu görevde browser yürütülmedi.

İlgili dersler: [A26-03 - OAuth Callback Hedefi ve Code Token Sızıntı Zincirleri](../academy/ps-a26-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Note Chrome/Chromium uyumu gerektirir; Solution içindeki frame mesajı ve API etkisi okundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page)
