---
id: ps-s917bfa2d68ec
title: Negatif Sepet Miktarında Satır ve Toplam Değişmezlerini Korumak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A06-01
- A06-02
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-01](../academy/ps-a06-01.md), [A06-02](../academy/ps-a06-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Negatif Sepet Miktarında Satır ve Toplam Değişmezlerini Korumak Çözümü

## Kaynak çözümü ile gözlemi ayır

[Resmî açıklama ve Solution](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level) okundu. Aşağıdaki anlatım özgün bir öğretim sentezidir; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l917bfa2d68ec.md).

## Kaynak akışı

Kaynak çözüm POST /cart quantity alanının sepet miktarına etkisini inceler. Negatif değişiklik mevcut miktarı aşınca satır ve toplam negatif olabilmektedir. Bir başka ürünün negatif katkısı, labın hedef ürününü içeren toplamı mağaza kredisinin altına indirir; siparişin tamamlanması lab koşuludur. Bu görevde alışveriş veya canlı istek yoktur.

## Kök neden ve güven sınırı

Tamsayı parse edilmesi, miktarın stok ve iş kuralına uygun olması değildir. Azaltma eylemi meşru olabilir; son satır miktarının negatif kalması ayrı sorundur. Toplamın pozitif veya bakiye altında olması, her satırın geçerli miktar taşıdığını kanıtlamaz.

## Kontrol ve örnek aktarımı

Özgün örnekte 2 kitaplık satırdan 1 azaltma normaldir; 3 azaltma sonucunda −1 kitap kalması ret beklenen durumdur. Bu aritmetik düşünce deneyi gerçek sipariş testi değildir. İade akışındaki eksi tutar ile satın alma satırındaki negatif adet aynı politika değildir.

## Başarısızlık teşhisi

Önce aynı normal akışın hâlâ çalıştığını kontrol et. Oturum değişmesi, önceki denemeden kalan durum, yanlış nesne/revizyon veya yapılmamış ara adım farkı açıklayabilir. Seçilen hipoteze göre response içeriği ile gerçek son durumu birlikte değerlendir; başka aktörün sonucu ile kendi aktörünü karıştırma. Kaynak labın özel koşulunu bütün uygulamalar için genelleme.

## Düzeltme ve yeniden test

Eylem türünü ve güncelleme sonrasındaki her satır miktarını doğrula. Toplamı yalnız geçerli satırlardan sunucuda hesapla; iade ve satın alma yollarını açık iş kurallarıyla ayır. Yeniden test ret halinde diğer satırların ve bakiyenin değişmediğini de ölçer.

## Alıştırmanın gerekçeli cevabı

Hayır. Toplam uygun görünürken satır değişmezi ihlal edilmiştir; toplam kontrolünden önce satırların iş geçerliliği gerekir.

İlgili dersler: [A06-01 - İş Kuralını Sunucu Sözleşmesine Çevirmek](../academy/ps-a06-01.md) · [A06-02 - Girdi Türü Eksiklik ve Alan Sınırlarını Ayırmak](../academy/ps-a06-02.md)

**Doğrulama:** Kaynak temelli çözüm hazırlandı. Bu notun labı çalıştırılmadı; satın alma, hesap değiştirme/silme, e-posta gönderme, token/cookie üretimi veya tekrar otomasyonu yapılmadı. AP03/AP06 gibi yerel modellerin sonuçları yalnız kendi dar sözleşmelerine aittir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level)
