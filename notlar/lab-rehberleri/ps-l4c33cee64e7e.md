---
id: ps-l4c33cee64e7e
title: Parametre Varlıklarıyla DTD İçinde OAST Tetikleme
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-02](../academy/ps-a11-02.md), [A11-03](../academy/ps-a11-03.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Parametre Varlıklarıyla DTD İçinde OAST Tetikleme

## Lab kartı ve hedef

**Resmî başlık:** Blind XXE with out-of-band interaction via XML parameter entities  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities)

Kamu labı, normal external entity kalıbı engellenirken XML parameter entity aracılığıyla Academy Collaborator hizmetinde DNS ve HTTP etkileşimi üretmeyi öğretir. Exact DTD/payload ve Collaborator değeri saklanmadı; canlı OAST yapılmadı.

Ön koşullar: [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Önce kendi modelini kur

1. General entity ile parameter entity sözdizimi ve değerlendirme bağlamı nasıl farklıdır?
2. Normal entity filtresinin bulunması parser özelliğinin güvenli kapatıldığını neden göstermez?
3. Parameter entity yalnız DTD içinde kullanılırken ağ isteği hangi aşamada oluşur?
4. Callback, filtre bypassını mı yoksa daha geniş veri etkisini mi kanıtlar?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Yüzde işaretli entitynin tanım ve referansının DTD içinde kaldığını modelle.

> **Tip:** İpucu 2
> Input filtresinin bir sözdizimini engellemesi, alternatif parser özelliğini kapatmaz.

> **Tip:** İpucu 3
> OAST sonucu için DNS ve HTTP olaylarını ayrı kaydet; exact payloadı kalıcı nota taşıma.

İpuçları kamu gövdesindeki `Note` veya `Hint` varsa onu ve lab mekanizmasını açıklar. Kaynaktaki exact DTD/XML ifadesi, yerel yol, adres, geçici değer, kullanıcı adı veya Collaborator alanı kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği/zaman |
| Baseline | Normal XML veya dosya işleme davranışı | Gerçek istek/yükleme ve normal sonuç |
| Parser sınırı | Kaynağın anlattığı entity/DTD/XInclude akışı | Dar sinyal ve alternatif açıklamalar |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı/kanıtı |

Gerçek hedef, sistem yolu, iç ağ, kullanıcı, credential veya OAST değeri saklanmaz. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Uygulama ampersand tabanlı entityleri engelliyor ama parameter entity OAST olayı üretiyor. Savunma kusurunu tek cümlede tanımla.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s4c33cee64e7e.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Burp Suite Professional ve public Collaborator ister. Bu görev ağ etkileşimi veya payload çalıştırmadı. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities)
