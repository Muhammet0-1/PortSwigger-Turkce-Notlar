---
id: ps-s4cb1387cbf9c
title: Kayıt Dışı Callbacke Giden Code ile Hesap Sonucunu Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A26-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri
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

# Kayıt Dışı Callbacke Giden Code ile Hesap Sonucunu Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Provider redirect_uri için kayıtlı hedef sınırını korumaz. Dışa çıkan code’un client callback’i tarafından değiştirilebilmesi ayrı ikinci koşuldur.

## Kamu çözümünün açıklamalı akışı

1. Normal code akışında callback ve aktif sağlayıcı oturumu belirlenir; ikinci girişin sessiz olması önceki sağlayıcı oturumundan kaynaklanabilir.
2. Kamu çözümü kayıt dışı callback kabulüyle code’un başka alıcıya taşındığını gösterir. Bu aşama yalnız sızıntı kanıtıdır.
3. Henüz tüketilmemiş ve geçerli code’un gerçek client callback’inde işlenmesi local hesap etkisini oluşturur; kaynaktaki son yönetim işlemi tamamlanma ölçütüdür.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Başlangıç kullanıcı kimliği, işlem oturumu ve beklenen kaynak davranışı ayrı kaydedilir; yalnız başarılı HTTP kodu tamamlanma kanıtı değildir.

**Pozitif kontrol:** Normal kullanıcıya ait geçerli akışın kendi kimliği ve beklenen yetkisiyle tamamlanması başlangıç kontrolüdür.

**Negatif kontrol:** Normal kayıtlı callback’e giden code beklenen client akışını tamamlar ve dış alıcıya ulaşmaz; ikinci kez kullanılan code’un reddi code yaşam döngüsünü sınar.

## Yanlış pozitif ve alternatif açıklamalar

Eski oturum, tüketilmiş code, yanlış aktöre ait token, cache veya yalnız yönlendirme gözlemi aynı sonucu açıklayabilir. Etkiyi son hesap veya kaynak kararıyla bağlamadan başarı denmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Tam callback kaydı, code-client-redirect bağının token endpointinde korunması ve uygun PKCE doğrulaması gerekir.

## Yeniden test sınırı

Aynı normal akış korunurken kusurlu bağın reddedildiğini ve yeni yetkisiz oturum, hesap bağı veya veri çıkışı oluşmadığını karşılaştır. Burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Callback değiştirme ve code’u kullanabilme iki ayrı kusur/koşuldur; birincisi görülünce ikincisi varsayılamaz.

## Tamamlanma ve araç koşulu

Resmî hedef yöneticiye ait authorization code üzerinden hesabına erişip kaynakta belirtilen kullanıcı silme koşulunu tamamlamaktır; burada yalnız kamu açıklaması işlendi.

Kaynak aktif sağlayıcı oturumu, browser ve exploit server gözlemleri varsayar; burada code üretilmedi veya kullanılmadı.

İlgili dersler: [A26-03 - OAuth Callback Hedefi ve Code Token Sızıntı Zincirleri](../academy/ps-a26-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kaynakta arbitrary redirect kabulü, code sızıntısı ve client üzerinden son kimlik sonucu okundu. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (0) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri)
