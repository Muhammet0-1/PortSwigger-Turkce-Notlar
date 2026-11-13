---
id: ps-s4c33cee64e7e
title: Parametre Varlıklarıyla DTD İçinde OAST Tetikleme Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A11-02
- A11-03
- B30
- B31
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-02](../academy/ps-a11-02.md), [A11-03](../academy/ps-a11-03.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Parametre Varlıklarıyla DTD İçinde OAST Tetikleme Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Uygulama normal harici entity tanımını metin filtresiyle engeller fakat parserın parameter entity değerlendirmesini açık bırakır. DTD içindeki harici parameter entity çözülünce parser kontrollü URL’ye gider. Kök neden filtre eksikliği değil, gerekmeyen parser yeteneğinin açık olması ve savunmanın sözdizimi kara listesine dayanmasıdır.

## Kamu çözümünün açıklamalı akışı

1. Normal stok isteği ve değer yansıtmayan response baseline olarak kaydedilir.

2. Kaynak, DTD içinde harici parameter entity tanımı ve referansı kullanır; exact ifade burada bulunmaz.

3. İstek gönderildikten sonra public Collaborator görünümünde benzersiz işaret için DNS ve HTTP olayları aranır.

4. Korelasyonlu etkileşim kaynak tamamlanma sinyalidir; veri exfiltration veya hedef yanıtı bu labın kanıtı değildir.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Regular entity reddi pozitif filtre sinyalidir ama güvenli parser kanıtı değildir. Kullanılmayan parameter entity, harici çözümleme kapalı parser ve kontrollü geçersiz hedef negatif kontrollerdir. DNS-only/HTTP ayrımı ve kendi araç trafiğinin elenmesi korunur.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

General ve parameter external entity çözümlemesini parser API’sinde açıkça kapat; DTD gerekmiyorsa tamamen reddet. Regex veya payload kara listesi kullanma. Ağ egress sınırı ve parser konfigürasyonunu farklı entity türlerini kapsayan otomatik regresyon testleriyle doğrula.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Savunma tehlikeli XML yeteneğini kapatmak yerine belirli bir sözdizimini filtrelemiş; parserın DTD içindeki harici parameter entity çözümlemesi açık kaldığı için aynı ağ eylemi alternatif dil yapısıyla erişilebilir.

## Tamamlanma ve araç koşulu

Kamu labı, normal external entity kalıbı engellenirken XML parameter entity aracılığıyla Academy Collaborator hizmetinde DNS ve HTTP etkileşimi üretmeyi öğretir. Exact DTD/payload ve Collaborator değeri saklanmadı; canlı OAST yapılmadı.

Kaynak Burp Suite Professional ve public Collaborator ister. Bu görev ağ etkileşimi veya payload çalıştırmadı.

İlgili dersler: [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities)
