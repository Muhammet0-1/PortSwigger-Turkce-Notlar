---
id: ps-se02f1e021d2c
title: Blind XXE'de OAST Etkileşimini Etkiden Ayırmak Çözümü
tur: kaynak açıklaması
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
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [A10-03](../academy/ps-a10-03.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Blind XXE'de OAST Etkileşimini Etkiden Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Blind durumda entity değeri response’a dönmez. Parser yine de harici HTTP kaynağını çözümlediğinde kontrollü alanda DNS ve HTTP olayları oluşabilir. Bu olaylar parser ağ isteğinin dar kanıtıdır; okunan veri, hedef yanıtı veya daha geniş etki hakkında tek başına sonuç vermez.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü stok XML isteğini Burp Suite Professional ile yakalar ve normal response’un değeri göstermediğini kabul eder.

2. External entity kaynağı benzersiz Collaborator işaretine bağlanır; gerçek alt alan yapılandırmaya alınmaz.

3. Entity yansıyan veri alanında kullanılır ve Collaborator görünümünde gecikmeli DNS/HTTP olayları poll edilir.

4. Kaynak tamamlanma sinyali korelasyonlu etkileşimdir; bu görev yalnız dokümanı okudu ve hiçbir etkileşim üretmedi.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Her deneme benzersiz işaret, kaynak istek kimliği ve zaman penceresi taşır. DNS-only sonuç HTTP isteğinin tamamlandığını göstermez; HTTP olayı da iç veri okunmasını göstermez. Testçinin kendi tarayıcı/önizleme istekleri, scanner ve dış gürültü ayrılır. Academy dışı hedef kullanılmaz.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

External entity ve gerekmeyen DTD desteğini kapat; parser sürecinin egress erişimini kısıtla. OAST çıkışını yalnız engellemek kök nedeni düzeltmez, ancak zarar azaltır. Parser konfigürasyonu ve ağ politikasını DNS ve HTTP negatif regresyon fixture’larıyla birlikte doğrula.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Uygulama bağlamıyla korelasyon doğruysa parser veya onun kullandığı ağ katmanı kontrollü adı çözümlemeye çalışmıştır. HTTP bağlantısının kurulduğu, yanıtın okunduğu, veri sızdığı veya güvenlik etkisi oluştuğu söylenemez.

## Tamamlanma ve araç koşulu

Kamu labı, XML sonucu yanıtta görünmezken external entity aracılığıyla Academy’nin izin verdiği varsayılan public Burp Collaborator hizmetinde DNS ve HTTP etkileşimi gözlemlemeyi ister. Gerçek Collaborator alt alanı saklanmadı; polling veya callback yapılmadı.

Kaynak Burp Suite Professional ve varsayılan public Collaborator hizmetini açıkça ister. Bu görev edition erişimi varsaymadı, payload üretmedi ve Poll now çalıştırmadı.

İlgili dersler: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [A10-03 - Kör SSRF'de DNS HTTP ve Etki Kanıtını Ayırmak](../academy/ps-a10-03.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction)
