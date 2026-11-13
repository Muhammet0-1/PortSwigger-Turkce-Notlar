---
id: ps-l7cbfb3b13230
title: Kara Liste Filtresinde Temsil ve Decode Sırasını İzlemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A10-02
- PF02
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-02](../academy/ps-a10-02.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/ağ isteği yok  

# Kara Liste Filtresinde Temsil ve Decode Sırasını İzlemek

## Lab kartı ve hedef

**Resmî başlık:** SSRF with blacklist-based input filter  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter)

Kamu labı, stok URL'sindeki loopback hedef ve yönetim yolu için iki zayıf kara liste kontrolünün farklı temsil/decode aşamalarıyla aşılmasını ve atanmış test kullanıcısının silinmesini ister. Kesin gösterimler ve kodlanmış payload kasaya kopyalanmaz.

Ön koşullar: [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md)

## Önce kendi modelini kur

1. Filtre ham metin, bir kez decode edilmiş değer veya istemcinin bağlanacağı host üzerinde mi karar veriyor?
2. Aynı loopback hedefinin farklı yazımları hangi parser katmanında eşdeğer oluyor?
3. Yol alt dizesi hangi decode sayısından sonra filtre veya router tarafından görülüyor?
4. Bir blok mesajı ile gerçek bağlantı hedefi arasındaki ilişki nasıl kanıtlanır?

İlk kullanıcı isteği ile sunucunun ikinci isteğini ayrı mesajlar olarak çiz. Her biri için aktör, hedef, servis kimliği, yöntem, bağlantı adresi ve son iş etkisini yaz. Status, hata mesajı, OAST olayı veya farklı uzunluk tek başına bütün zinciri kanıtlamaz.

## Kaynak Note ve artan ipuçları

> **Tip:** İpucu 1
> Host ve path filtrelerini iki ayrı karar olarak modelle.

> **Tip:** İpucu 2
> Kaynak önce açık loopback gösterimini, sonra alternatif temsilini karşılaştırır.

> **Tip:** İpucu 3
> Yönetim yolundaki tek karakterin çok aşamalı decode davranışı lab kaynağına özgüdür; evrensel parser sonucu sayma.

İpuçları yalnız kamu labının mekanizmasını ve varsa `Note` sınırını öğretir. Kaynaktaki kesin iç adres, atanmış kullanıcı, payload, Collaborator alanı veya tarama dizisi kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği/zaman |
| Baseline | Normal stok/ürün akışı | Gerçek istek ve normal sonuç |
| Aday | Kaynağın anlattığı SSRF/yorumlama zinciri | Dar sinyal ve alternatif açıklamalar |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı/kanıtı |

Gerçek target, iç ağ, kullanıcı veya OAST değeri saklanmaz. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Ham URL, filtre-1 girdisi, filtre-2 girdisi, istemci parser sonucu ve gerçek bağlantı hedefini ayrı satırlarda gösteren dönüşüm tablosu yaz.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s7cbfb3b13230.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Araç medya ve okuma sınırı

Kaynak Repeater kullanır; kesin payloadlar kopyalanmadı, parser/runtime çalıştırılmadı ve edition gereksinimi belirtilmiyor. Kamu HTML açıklaması, varsa Note ve Solution okundu. Sayfada 3 community video iframe'i keşfedildi; hiçbiri izlenmedi. Proxy/Repeater/Intruder/Collaborator adları kaynak akışını açıklar, fakat bu görevde istek veya araç çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter)
