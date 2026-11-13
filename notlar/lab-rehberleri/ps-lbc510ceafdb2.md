---
id: ps-lbc510ceafdb2
title: E-posta Kısaltmasında Doğrulanan Değer ile Saklanan Değeri Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A06-02
- A06-05
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-02](../academy/ps-a06-02.md), [A06-05](../academy/ps-a06-05.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# E-posta Kısaltmasında Doğrulanan Değer ile Saklanan Değeri Ayırmak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Inconsistent handling of exceptional input  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input)

Teslim edilen tam adres ile daha sonra saklanan kısaltılmış adresin farklı kimlik kararlarına neden olabilmesini açıklamak.

Ön koşullar: [A06-02 - Girdi Türü Eksiklik ve Alan Sınırlarını Ayırmak](../academy/ps-a06-02.md) · [A06-05 - E-posta Ayrıştırmasında Temsil Teslim ve Kurum Kimliğini Ayırmak](../academy/ps-a06-05.md)

## Çözümden önce sorular

1. Doğrulama bağlantısı hangi tam adrese gitti?
2. Saklanan değer girişten sonra kısaltıldı mı?
3. UI kısaltması ile storage kısaltmasını hangi davranış ayırır?

## Deney kaydını kur

Önce normal izinli akışın başlangıç durumunu, aktörünü, nesnesini ve beklenen son durumunu yaz. Sonra yalnız bir koşulu değiştiren ret kontrolü tasarla. Yanıt kodu, UI metni, kalıcı kayıt ve muhasebe/rol etkisi ayrı kanıtlardır. Bir error veya redirect tek başına iş sonucunu anlatmaz. Bu çalışma sırasında söz konusu lab için yeni istek yürütülmedi.

## Artan ipuçları

> **Tip:** İpucu 1
> Uzun adresin kayıt, teslim ve profil gösterimini ayrı izle.

> **Tip:** İpucu 2
> Kaynakta sabit uzunluk sınırının nerede devreye girdiğini düşün.

> **Tip:** İpucu 3
> Yalnız görüntü son eki değil, rol kararının hangi temsil üzerinden verildiğini araştır.

## Kendini sınama

Profilde adresin sonu görünmüyor. Kimlik değiştiği kanıtlandı mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüme](../kaynak-cozumleri/ps-sbc510ceafdb2.md) geç. Çözümün kaynağa dayalı beklentisini kendi gözlemin yerine koyma.

## Araç ve ilerleme durumu

Proxy/HTTP history ve Repeater temel manuel karşılaştırmayı destekler. Kaynakta Discover content, macro, Intruder veya extension geçiyorsa bunların edition, hız ve scope koşulları ayrıca kontrol edilir; kullanıcının Professional lisansı varsayılmaz. Kaynak araç akışı burada çalıştırılmadı.

Kamu HTML açıklaması, varsa Hint/Required knowledge ve Solution okundu; bağlantılı videolar veya whitepaper otomatik okunmuş sayılmaz. Rehber yazıldı. Canlı lab çözümü, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek parola, cookie veya kişisel veri kaydedilmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input)
