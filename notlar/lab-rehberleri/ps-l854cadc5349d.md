---
id: ps-l854cadc5349d
title: Harici DTD ile Blind XXE Veri Aktarımı
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A11-03
- PF04
- B30
- B31
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [PF04](../temeller/ps-pf04.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Harici DTD ile Blind XXE Veri Aktarımı

## Lab kartı ve hedef

**Resmî başlık:** Exploiting blind XXE to exfiltrate data using a malicious external DTD  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration)

Kamu labı, Academy exploit sunucusunda barındırılan harici DTD ile kaynakta belirtilen kısa sistem değerini kontrollü Collaborator isteğine taşıma zincirini öğretir. Gerçek DTD URL’si, Collaborator alt alanı ve okunan geçici değer saklanmadı; hiçbir callback üretilmedi.

Ön koşullar: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [PF04 - DNS TLS Proxy ve Cache Sınırlarını İzlemek](../temeller/ps-pf04.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Önce kendi modelini kur

1. İç DTD neden doğrudan aynı dinamik parameter-entity zincirini her parserda kuramayabilir?
2. Yerel değer, dinamik entity tanımı ve OAST isteği hangi sırayla değerlendirilir?
3. HTTP etkileşimindeki query verisi hangi encoding/karakter sınırlamalarına tabidir?
4. Callback içinde veri görmek ile sistemde daha geniş dosya erişimini kanıtlamak nasıl ayrılır?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Zinciri yerel kaynak → parameter entity → dinamik entity → kontrollü HTTP isteği olarak dört adıma böl.

> **Tip:** İpucu 2
> Kaynak, harici DTD’nin Academy exploit sunucusunda barındırılmasını ve varsayılan Collaborator’ı kullanmayı ister.

> **Tip:** İpucu 3
> Satır sonu gibi URL’de sorunlu karakterlerin her dosyada aynı biçimde taşınamayacağını unutma.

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

Collaborator yalnız harici DTD’nin indirildiğini gösteriyor; veri parametresi yok. Hangi aşama doğrulandı?

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s854cadc5349d.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Burp Suite Professional, Academy exploit server ve varsayılan public Collaborator kullanır. Bu görev bunların hiçbirini çalıştırmadı ve geçici URL/değer saklamadı. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration)
