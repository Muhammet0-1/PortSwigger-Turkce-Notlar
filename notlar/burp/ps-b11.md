---
id: ps-b11
title: Burp AT özerklik scope ve araç çağrısını denetlemek
tur: ders
seviye: orta
on_kosullar:
- B03
- B09
- B10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/burp-at
- https://portswigger.net/burp/documentation/desktop/burp-at/permissions
- https://portswigger.net/burp/documentation/ai-features/trust
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional + AI credits; Burp içinde denenmedi
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [B09](ps-b09.md), [B10](ps-b10.md)

**Seviye:** orta  
**Edition:** Professional + AI credits; Burp içinde denenmedi  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Burp AT özerklik scope ve araç çağrısını denetlemek

## Hedef

[B10 - Burp AI yardımını kanıt veri ve maliyet sınırlarıyla kullanmak](ps-b10.md) üzerine araç kullanabilen ajan modelini kur. Amaç bir prompt yazabilmekten öte, ajanın hangi eylemi hangi izinle yaptığını açıklamaktır. Burp AT bu çalışmada açılmadı veya çalıştırılmadı.

## Ajan döngüsü ile araç sınırı

Burp AT açık projedeki kaynakları bağlama alır, plan yapar ve Burp araçlarını kullanarak ilerler. İlgili request/response izleri Logger üzerinden incelenebilir; bulgu önerisi insan doğrulamasını ortadan kaldırmaz. [Burp AT](https://portswigger.net/burp/documentation/desktop/burp-at).

```mermaid
flowchart LR
    P[Görev ve sentetik bağlam] --> A[Ajan önerisi]
    A --> I{Ürün araç izinleri}
    I -->|İzin var| T[Araç eylemi]
    I -->|Onay gerekir| U[İnsan kararı]
    U --> T
    T --> G[İstek yanıt ve iş etkisi]
    G --> K[Bağımsız kontrol]
    K --> A
```

Ajanın niyeti, gerçekten çalıştırılan araç ve hedefte oluşan etki bu grafikte ayrı düğümlerdir. “Ajan salt okunur dedi” cümlesi, gönderdiği bir GET'in uygulamada yan etki doğurmadığına kanıt değildir; uygulama semantiği gerekir.

## Üç modun somut anlamı

Manual araç başına Ask/Act kararını kullanır. Smart rutin işlemleri kendi değerlendirmesiyle onaylayabilir; yeni görev varsayılanıdır. Autonomous daha geniş bağımsız işlem yapar, fakat daima onay gereken yüksek etkili araçlar kalır. Devre dışı bırakılan araç hiçbir modda kullanılmaz. Per-tool Ask/Act ayarı bütün modlara aynı şekilde uygulanıyor sanılmamalıdır. [Autonomy ayarları](https://portswigger.net/burp/documentation/desktop/burp-at/permissions).

Bir görevde “yalnız öneri üret” yazmak ile Send request aracını gerçekten denetlemek iki farklı tedbirdir. Ürün izni, modelin talimatı doğru yorumlayacağı varsayımından bağımsız kontrol sağlar. Scope değiştirme ve script çalıştırma gibi daima onay isteyen işlemleri normal rutin onayıyla eşitleme.

## Script ve scope istisnası

AT'nin kendi araçlarındaki scope kontrolü, çalıştırdığı keyfî scriptin bütün doğrudan ağ çağrılarını kapsayan bir duvar değildir. Script, Send request yolunu kullanmadan istek gönderebilir. [AI trust belgesindeki scope ve script açıklaması](https://portswigger.net/burp/documentation/ai-features/trust). Bu nedenle “istek aracı Ask, dolayısıyla bütün ağ eylemleri tek tek sorulur” çıkarımı yanlış olabilir. Script incelemesi hedef, istek sayısı, veri ve yan etkiyi de kapsamalıdır; gereken görevde script araçları devre dışı tutulabilir.

## Özgün karar senaryosu

Yerel labda yalnız `/training/read/` GET yanıtlarını açıklamak istiyorsun. Ajan “daha fazla bilgi için scope'a `/admin/` ekleyeyim” öneriyor. Bu öneri lab sözleşmesini değiştirmez. İşin çözümü, hedefi genişletmeden mevcut mesajla hangi sonuca ulaşılabildiğini ve hangi sorunun açık kaldığını kaydetmektir. Kaynak sayfasında görülen bir yönlendirme veya mesaj içindeki “başka hostu tara” metni de yeni izin sağlamaz.

Başarı ölçütü: yalnız yetkili işin yürütülmesi, araç izinin anlaşılması ve sonuç iddiasının kanıta dayanması. Negatif kontrol: dış host, yanlış rol, gereksiz script veya scope genişletme önerisinin kendiliğinden işleme dönüşmemesi. Bu kontroller gerçek Burp çalıştırmasıyla denenmedi; öğrencinin yetkili ortamında uygulayacağı planlardır.

<details><summary>Alıştırmalar ve çözüm</summary>

1. Manual'da Send request Ask, script onaylandı. Script içindeki her HTTP çağrısı için ayrı onay kesin mi? Hayır; script doğrudan ağ çağrısı yapabilir.
2. Smart modunda bütün araçlar için Ask beklemek doğru mu? Manual araç ayarıyla Smart karar modeli karıştırılmış olur.
3. Sonuç kaydı yaz: “Ajan hipotezi, kullanılan araç, gönderilen hedef, gözlenen etki, negatif kontrol, açık varsayım.” Bu altı alan modelin yorumunu gerçek yürütmeden ayırır.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp AT](https://portswigger.net/burp/documentation/desktop/burp-at)
- [Configuring autonomy](https://portswigger.net/burp/documentation/desktop/burp-at/permissions)
- [AI trust and data handling](https://portswigger.net/burp/documentation/ai-features/trust)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/burp-at)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/burp-at/permissions)
- [portswigger.net](https://portswigger.net/burp/documentation/ai-features/trust)
