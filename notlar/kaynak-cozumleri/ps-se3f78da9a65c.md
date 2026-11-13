---
id: ps-se3f78da9a65c
title: Diagnostic Bilginin Proxy Güvenini Açığa Çıkarması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A07-04
kaynaklar:
- https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A07-04](../academy/ps-a07-04.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Diagnostic Bilginin Proxy Güvenini Açığa Çıkarması Çözümü

## Kaynak ve uygulama ayrımı

**Spoiler:** Authentication bypass via information disclosure — APPRENTICE. [Resmî çözüm kaynağı](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass). Aşağıdaki akış kaynak temelli özgün anlatımdır; burada canlı istek gönderildiğine veya labın tamamlandığına dair kayıt yoktur. Kullanıcı ve hesap durumu bilinmiyor.

## Hipotez ve açıklamalı çözüm

1. Labda GET /admin baseline ret açıklamasını incele; sonra aynı tahsisli yolun TRACE tanılama yanıtını karşılaştır.
2. Resmî çözüm, ara katmanda X-Custom-IP-Authorization alanının eklendiğini gösterir. Labda bu alanı 127.0.0.1 değeriyle taşıyan istek yönetim erişimini değiştirir.
3. Resmî çözüm Proxy match/replace ile bunu uygular. Kuralı yalnız lab ve ilgili araç kapsamında tut, gönderilen son mesajı denetle, çalışma bitince kaldır. Kaynağın tamamlanma koşulu labın sentetik carlos hesabını silmektir; burada erişim veya silme yapılmadı.

## Temsilî inceleme parçası

~~~http
TRACE /admin HTTP/1.1
Host: LAB_HOST
~~~

Bu parça açıklama amaçlıdır, gerçek çıktı değildir. LAB_HOST/LAB_GIT_COPY yer tutucudur. Cookie, parola ve environment değeri eklenmedi. İlgili kaynak labı dışındaki sistemlerde bu örnek yetki sağlamaz.

## Neden bu gözlem anlamlı

İlk gözlem başlığın adını ve aradaki dönüşümü açığa çıkarır. İkinci gözlemde dış beyanın yetki kararını değiştirmesi ayrı kusurdur. TRACE'in kapatılması birinci yolu azaltır; origin hâlâ istemcinin aynı beyanına güveniyorsa ikinci kusur sürer.

## Başarısız denemeleri ayır

Genel match/replace kuralı başka trafiği de değiştirebilir. Aynı header'ın iki kez gönderilmesi veya session rule'un başka hesabı kullanması sonucu belirsizleştirebilir. Yönetici sayfasında link görünmesi tek başına işleme izin verildiğinin kanıtı değildir. Yıkıcı tamamlanma işlemi yalnız kullanıcının tahsisli lab senaryosunun parçasıdır.

## Kök düzeltme ve yeniden test

Gateway dış beyanı temizleyip güvenilir bağlam üretmeli; origin bu bağlamı yalnız yetkili proxy kanalından kabul etmeli ve eylem iznini ayrıca kontrol etmelidir. Aynı dış header normal kullanıcıyı yöneticiye dönüştürmemeli; meşru yönetim erişimi çalışmalıdır.

## Alıştırmanın açıklamalı cevabı

Hayır. İstemcinin ürettiği alan hâlâ iç otorite yerine kullanılıyorsa güven varsayımı düzelmemiştir. İsim gizliliği doğru kaynak bağlamının yerine geçmez.

## Sınır ve ilişkiler

Bu kaynak çözümünün okunması yerel model testi veya tahsisli instance doğrulaması değildir. Etkiyi, response'a gelen ipucu ile gerçekten değişen yetki/iş sonucu olarak ayır. Ek exploit, gerçek hesap verisi veya daha geniş etki varsayılmaz. [Mekanizma dersi](../academy/ps-a07-04.md) · [Spoilersız rehbere dön](../lab-rehberleri/ps-le3f78da9a65c.md).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass)
