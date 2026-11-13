---
id: ps-le02f1e021d2c
title: Blind XXE'de OAST Etkileşimini Etkiden Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A11-03
- A10-03
- B30
- B31
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [A10-03](../academy/ps-a10-03.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Blind XXE'de OAST Etkileşimini Etkiden Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Blind XXE with out-of-band interaction  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction)

Kamu labı, XML sonucu yanıtta görünmezken external entity aracılığıyla Academy’nin izin verdiği varsayılan public Burp Collaborator hizmetinde DNS ve HTTP etkileşimi gözlemlemeyi ister. Gerçek Collaborator alt alanı saklanmadı; polling veya callback yapılmadı.

Ön koşullar: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [A10-03 - Kör SSRF'de DNS HTTP ve Etki Kanıtını Ayırmak](../academy/ps-a10-03.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Önce kendi modelini kur

1. Uygulama yanıtı değişmezken DNS ve HTTP olayları hangi ikinci isteği kanıtlar?
2. DNS olayı ile HTTP teslimi neden ayrı kanıt düzeyleridir?
3. Benzersiz işaret, testçinin kendi önizlemesi veya güvenlik aracının isteğinden nasıl ayrılır?
4. Academy firewall notu neden keyfi üçüncü taraf OAST hedefini kapsam dışı bırakır?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Yanıta veri yansıması aramak yerine her denemeye özgü kontrollü bir OAST işareti düşün.

> **Tip:** İpucu 2
> Kaynak yalnız Academy için izinli varsayılan Collaborator hizmetini kullanır; başka dış hedef üretme.

> **Tip:** İpucu 3
> İlk boş poll kesin negatif değildir, fakat yeni istekten önce gözlem penceresi ve korelasyonu kaydet.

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

Aynı işaret için DNS olayı var, HTTP olayı yok. Savunulabilir en dar sonucu yaz.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-se02f1e021d2c.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Burp Suite Professional ve varsayılan public Collaborator hizmetini açıkça ister. Bu görev edition erişimi varsaymadı, payload üretmedi ve Poll now çalıştırmadı. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction)
