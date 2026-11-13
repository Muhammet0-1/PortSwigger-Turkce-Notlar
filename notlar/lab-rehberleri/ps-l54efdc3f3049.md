---
id: ps-l54efdc3f3049
title: Rol Seçimi Ara Durumunda Güvenli Varsayılanı Korumak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A06-03
- AP03
- PF03
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-03](../academy/ps-a06-03.md), [AP03](../uygulamalar/ps-ap03.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Rol Seçimi Ara Durumunda Güvenli Varsayılanı Korumak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Authentication bypass via flawed state machine  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine)

Tamamlanmamış login akışında güvenli varsayılan ve adım yan etkisinin önemini açıklamak.

Ön koşullar: [A06-03 - Zaman Revizyon ve Alan Kurallarında Karar Bağını Korumak](../academy/ps-a06-03.md) · [AP03 - MFA ve Revizyona Bağlı Onay için Yerel Durum Makineleri](../uygulamalar/ps-ap03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Çözümden önce sorular

1. Login sonrası rol kararı hangi anda uygulanıyor?
2. Ara sayfanın yüklenmesi server durumunu değiştiriyor mu?
3. Eksik/başlatılmamış rol için varsayılan ne olmalı?

## Deney kaydını kur

Önce normal izinli akışın başlangıç durumunu, aktörünü, nesnesini ve beklenen son durumunu yaz. Sonra yalnız bir koşulu değiştiren ret kontrolü tasarla. Yanıt kodu, UI metni, kalıcı kayıt ve muhasebe/rol etkisi ayrı kanıtlardır. Bir error veya redirect tek başına iş sonucunu anlatmaz. Bu çalışma sırasında söz konusu lab için yeni istek yürütülmedi.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal login ile rol seçimi adımlarını ayır.

> **Tip:** İpucu 2
> Kaynağın ilk başarısız doğrudan erişim denemesini de kaydet.

> **Tip:** İpucu 3
> Adımı çalıştırıp seçim yapmamak ile adım isteğini hiç göndermemek aynı durumu üretir mi?

## Kendini sınama

Rol ekranını gördükten sonra admin erişimi reddedildi. Ekranı hiç çağırmayan akış da doğrulandı mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüme](../kaynak-cozumleri/ps-s54efdc3f3049.md) geç. Çözümün kaynağa dayalı beklentisini kendi gözlemin yerine koyma.

## Araç ve ilerleme durumu

Proxy/HTTP history ve Repeater temel manuel karşılaştırmayı destekler. Kaynakta Discover content, macro, Intruder veya extension geçiyorsa bunların edition, hız ve scope koşulları ayrıca kontrol edilir; kullanıcının Professional lisansı varsayılmaz. Kaynak araç akışı burada çalıştırılmadı.

Kamu HTML açıklaması, varsa Hint/Required knowledge ve Solution okundu; bağlantılı videolar veya whitepaper otomatik okunmuş sayılmaz. Rehber yazıldı. Canlı lab çözümü, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek parola, cookie veya kişisel veri kaydedilmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine)
