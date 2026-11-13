---
id: ps-b43
title: DOM clobbering gözleminde ad çakışmasını tür ve etkiyle açıklamak
tur: ders
seviye: orta
on_kosullar:
- B39
- PF05
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-clobbering
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types
- https://portswigger.net/web-security/dom-based/dom-clobbering
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B39](ps-b39.md), [PF05](../temeller/ps-pf05.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DOM clobbering gözleminde ad çakışmasını tür ve etkiyle açıklamak

## Hedef ve ön koşul

[B39 - DOM Invader gözlemini değiştirilmiş tarayıcı ortamından ayırmak](ps-b39.md) ve [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) sonrasında HTML kaynaklı ad çözümlemesinin JavaScript varsayımını nasıl değiştirebildiğini açıkla. DOM Invader'da DOM clobbering ayrı, varsayılan kapalı bir attack type'tır; reload sonrasında otomatik inceleme yapabilir. [Araç modu](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-clobbering#enabling-dom-clobbering). Bu derste çalıştırılmadı.

## HTML denetimi JavaScript değerine dönüşebilir

DOM clobbering, HTML'deki adlandırılmış öğelerin beklenen global veya nesne özelliği yerine DOM düğümü/koleksiyonu olarak çözülmesiyle kod davranışını değiştirebilir. Tehlike yalnız yeni bir script etiketi eklemekten oluşmaz. [Academy mekanizması](https://portswigger.net/web-security/dom-based/dom-clobbering#what-is-dom-clobbering). Bu ders Academy lab çözümü değildir; ilgili kaynak, araç sinyalini yorumlamak için okunmuştur.

Özgün modelde uygulama `window.ayarlar` değerinin sıradan bir yapılandırma nesnesi olduğunu varsaysın. Aynı ad DOM'dan gelen bir öğeye çözülüyorsa “değer var mı?” kontrolü geçebilir ama değer beklenen türde değildir. Ardından kod bu nesneden metin, URL veya yöntem almaya çalıştığında davranış değişir. Burada belirli tarayıcı sürümünde çalıştırılmış HTML örneği iddia edilmiyor; model tip varsayımını görünür kılmak için kullanılıyor.

## Varlık kontrolü sözleşme kontrolü değildir

Bir değerin truthy olması onun güvenilir yapılandırma, fonksiyon veya beklenen koleksiyon olduğu anlamına gelmez. Şema ve tür beklentileri açık değilse kod, beklenmeyen DOM nesnesini normal ayar gibi kullanabilir. Savunma yalnız kötü kelimeleri silmeye dayanırsa izinli `id` veya `name` değerleri yine ad çözümlemesini etkileyebilir.

Üç sütunlu kontrol modeli kur: beklenen değer türü, gerçekte okunan değer türü, ardından yapılan işlem. “Düz nesne / HTML öğesi / URL oluşturma” satırı, yalnız “değer değişti” cümlesinden daha öğreticidir. Tehlikeli son kullanım henüz gösterilmemişse sonuç aday davranış değişimidir. Bir exception üretmek ile başka bir script çalıştırmak farklı etkiler taşır.

## Prototype pollution ile aynı kök neden değildir

Önceki ders prototip zincirindeki miras alınan özellikleri ele aldı. Clobbering'de burada incelenen sınır, DOM ad çözümlemesi ve beklenen JavaScript değeridir. İkisi aynı sink'e ulaşabilir; fakat başlangıç yeteneği ve savunması farklıdır. Birinde prototipe yazmayı engelleyen kontrol, diğerindeki ad çakışmasını kendiliğinden çözmez.

Özgün karşılaştırmada G senaryosu miras alınan renk ayarını değiştiriyor; C senaryosu ayar nesnesi yerine bir DOM düğümü döndürüyor olsun. İkisi için aynı “prototype bozuldu” açıklamasını kullanmak ikinci mekanizmayı yanlış öğretir. Rapor, değişen özelliğin hangi çözümleme yolundan geldiğini kaydeder; araç adı yerine veri akışı öne çıkar.

## Savunmayı son tüketim noktasına bağla

Academy, nesne/fonksiyon beklentisini doğrulamayı, riskli global fallback kalıplarından kaçınmayı ve clobbering'i hesaba katan güvenilir sanitization kullanmayı ele alır. [Önleme](https://portswigger.net/web-security/dom-based/dom-clobbering#how-to-prevent-dom-clobbering-attacks). Bunlar tek bir truthy kontrolüne indirgenmez. Yapılandırmayı kontrollü yerel değişkenlerde tutmak, girdiyle DOM adlarını ayrıştırmak ve hassas tüketiciye yalnız doğrulanmış tür/veri vermek savunma tasarımının birlikte değerlendirilen parçalarıdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Değer truthy, beklenen ayar nesnesi olduğu kesin mi? Hayır; bir DOM düğümü de truthy olabilir.
2. Prototype pollution bulunmadı; clobbering dışlandı mı? Hayır; ad çözümlemesi ayrı mekanizmadır.
3. “Beklenen tür / gözlenen tür / tüketici / etki” tablosunda exception ve URL kullanımını ayrı satırlara koy. Tür sapması ortak olsa bile etki iddiası her tüketici için ayrı kanıt ister.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Testing for DOM clobbering with DOM Invader](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-clobbering)
- [DOM Invader attack types](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types)
- [DOM clobbering | Web Security Academy](https://portswigger.net/web-security/dom-based/dom-clobbering)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-clobbering)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types)
- [portswigger.net](https://portswigger.net/web-security/dom-based/dom-clobbering)
