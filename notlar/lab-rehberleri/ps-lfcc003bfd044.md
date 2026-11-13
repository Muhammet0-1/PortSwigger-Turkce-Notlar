---
id: ps-lfcc003bfd044
title: Harici Varlık URL'siyle Sunucu İsteği Yetkisi
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A11-01
- A11-02
- A10-01
- A10-03
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-01](../academy/ps-a11-01.md), [A11-02](../academy/ps-a11-02.md), [A10-01](../academy/ps-a10-01.md), [A10-03](../academy/ps-a10-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Harici Varlık URL'siyle Sunucu İsteği Yetkisi

## Lab kartı ve hedef

**Resmî başlık:** Exploiting XXE to perform SSRF attacks  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf)

Kamu labı, external entity URL çözümlemesini labın simüle ettiği instance metadata ağacına yönlendirip kaynakta istenen credential alanına ulaşmayı öğretir. Link-local adres, kesin API yolu ve geçici credential bu yapılandırmada tutulmaz; gerçek bulut servisine istek gönderilmez.

Ön koşullar: [A11-01 - XML DTD Entity ve Çözümleyici Yetkisini Ayırmak](../academy/ps-a11-01.md) · [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [A10-01 - Sunucu İsteğinde Aktör Hedef ve Yetki Sınırlarını Ayırmak](../academy/ps-a10-01.md) · [A10-03 - Kör SSRF'de DNS HTTP ve Etki Kanıtını Ayırmak](../academy/ps-a10-03.md)

## Önce kendi modelini kur

1. Tarayıcı kullanıcısının erişimi ile XML parserın sunucu ağ bağlamındaki erişimi nasıl ayrılıyor?
2. İlk metadata yanıtının bir dizin adı olması, veri modelini ve sonraki kontrollü keşfi nasıl etkiliyor?
3. Yanıtın uygulama hatasına yansıması iki yönlü SSRF için hangi ek koşulu sağlıyor?
4. Credential alanını görmek ile onu kullanmak neden ayrı ve bu labın dışında bir güvenlik kararıdır?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Harici entity kaynağını dosya URI’si yerine labın simüle ettiği HTTP hizmeti olarak düşün.

> **Tip:** İpucu 2
> Kaynak çözüm tek adımda son değere atlamaz; dönen ağaç bilgisini kullanarak yolu kontrollü biçimde daraltır.

> **Tip:** İpucu 3
> Her ara yanıtı yalnız endpoint keşif kanıtı say; gerçek yetki veya credential kullanımı sonucu çıkarma.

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

İlk istek metadata servisinden yalnız bir klasör adı döndürdü. Bu gözlemin kanıtladığı ve kanıtlamadığı şeyleri yaz.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sfcc003bfd044.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Proxy/intercept ve Repeater kullanır; edition şartı belirtmez. Bu görev link-local hedefe veya başka bir ağa istek göndermedi. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf)
