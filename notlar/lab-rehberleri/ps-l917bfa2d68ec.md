---
id: ps-l917bfa2d68ec
title: Negatif Sepet Miktarında Satır ve Toplam Değişmezlerini Korumak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A06-01
- A06-02
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-01](../academy/ps-a06-01.md), [A06-02](../academy/ps-a06-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Negatif Sepet Miktarında Satır ve Toplam Değişmezlerini Korumak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** High-level logic vulnerability  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level)

Geçerli tamsayı ile geçerli iş miktarını ayırmak; yalnız toplam kontrolünün satır hatasını gizleyebilmesini açıklamak.

Ön koşullar: [A06-01 - İş Kuralını Sunucu Sözleşmesine Çevirmek](../academy/ps-a06-01.md) · [A06-02 - Girdi Türü Eksiklik ve Alan Sınırlarını Ayırmak](../academy/ps-a06-02.md)

## Çözümden önce sorular

1. Miktar güncellemesi mutlak değer mi fark mı?
2. Bir satır sıfırın altına inebilir mi?
3. Sipariş toplamının uygun görünmesi bütün satırları geçerli yapar mı?

## Deney kaydını kur

Önce normal izinli akışın başlangıç durumunu, aktörünü, nesnesini ve beklenen son durumunu yaz. Sonra yalnız bir koşulu değiştiren ret kontrolü tasarla. Yanıt kodu, UI metni, kalıcı kayıt ve muhasebe/rol etkisi ayrı kanıtlardır. Bir error veya redirect tek başına iş sonucunu anlatmaz. Bu çalışma sırasında söz konusu lab için yeni istek yürütülmedi.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal adet artışını ve azalışını karşılaştır.

> **Tip:** İpucu 2
> UI’nın izin verdiği aralık ile server’ın kabul ettiği aralık aynı mı?

> **Tip:** İpucu 3
> Tek satırdaki negatif katkının diğer satır toplamını nasıl etkilediğini hesapla.

## Kendini sınama

Toplam 50 birim, bakiye 60; bir satırın miktarı −2. Sadece bakiye kontrolü yeterli mi?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüme](../kaynak-cozumleri/ps-s917bfa2d68ec.md) geç. Çözümün kaynağa dayalı beklentisini kendi gözlemin yerine koyma.

## Araç ve ilerleme durumu

Proxy/HTTP history ve Repeater temel manuel karşılaştırmayı destekler. Kaynakta Discover content, macro, Intruder veya extension geçiyorsa bunların edition, hız ve scope koşulları ayrıca kontrol edilir; kullanıcının Professional lisansı varsayılmaz. Kaynak araç akışı burada çalıştırılmadı.

Kamu HTML açıklaması, varsa Hint/Required knowledge ve Solution okundu; bağlantılı videolar veya whitepaper otomatik okunmuş sayılmaz. Rehber yazıldı. Canlı lab çözümü, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek parola, cookie veya kişisel veri kaydedilmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level)
