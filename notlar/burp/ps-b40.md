---
id: ps-b40
title: DOM Invader canary akışında kaynak bağlam ve yürütme koşulu
tur: ders
seviye: orta
on_kosullar:
- B39
- AP04
- PF05
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/canary
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B39](ps-b39.md), [AP04](../uygulamalar/ps-ap04.md), [PF05](../temeller/ps-pf05.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DOM Invader canary akışında kaynak bağlam ve yürütme koşulu

## Hedef ve ön koşul

[B39 - DOM Invader gözlemini değiştirilmiş tarayıcı ortamından ayırmak](ps-b39.md) ve [AP04 - Tarayıcıda Source Dönüşüm ve DOM Düğümü Laboratuvarı](../uygulamalar/ps-ap04.md) sonrasında bir işaretleyicinin DOM'da görünmesiyle çalıştırılabilir XSS koşulunu ayır. Professional/Community DOM görünümü kaynak temelli anlatılıyor; AP04 yerel örneğinin doğrulaması bu ürünün çalıştırıldığı anlamına gelmez. Buradaki işaretleyici yalnız metindir.

## Canary bir akış izidir

DOM Invader ayırt edici canary metninin sink'lere ulaşmasını izler; bağlam, frame, olay ve stack trace incelemeyi daraltır. [Canary ve bağlam](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss#injecting-a-canary). Canary'nin sayfada doğal olarak bulunmaması önemlidir; değiştirildikten sonra update ve reload gerekir. [Canary ayarları](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/canary#changing-the-canary).

Özgün örnekte işaretleyici `DERSKUSU42` olsun. Sayfa zaten aynı metni açıklama olarak taşıyorsa işaretleyicinin görülmesi girişimizden geldiğini tek başına göstermez. Önce işaretleyici yokken temel görünüm kaydedilir; sonra tek bir kaynakta yeni işaret kullanılır. Böylece gözlenen ilişkinin tesadüfi eşleşme olma olasılığına karşı kontrol kurulmuş olur.

## Source ve sink arasına dönüşüm sütunu koy

Sentetik üç akışı karşılaştır:

| Kaynak | Ara işlem | Çıkış yolu | İlk yorum |
|---|---|---|---|
| Query label | Düz metin kabulü | textContent | Metin olarak gösterim |
| Query label | HTML entity kodlama | innerHTML | Dönüşüm ve bağlam incelenmeli |
| Query label | Değişiklik yok | innerHTML | HTML yorumlama adayı |

Bu tablo bir uygulamada gözlenen bulgu değildir. Aynı işaretleyici üç durumda da görülebilir; metnin görünmesi hangi karakterlerin hangi parser'a ulaştığını söylemez. Sink adı da tek başına yeterli değildir: kontrol edilen girdi, çevreleyen metin, işlem sırası ve ulaşılabilir kod yolu birlikte değerlendirilir.

## Bir kaynakla başlamak nedenselliği korur

URL parametrelerini ve form alanlarını topluca değiştirmek uygulamayı bozabilir; kaynak birer birer incelemeyi önerir. Form alanına otomatik canary koymak ile formu göndermek de ayrı adımlardır. [Çoklu kaynaklar](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss#injecting-a-canary-into-multiple-sources). Tüm alanlar aynı anda değişince sink'e hangi kaynağın yol açtığı daha zor anlaşılır.

Özgün modelde `mode=preview` kod dalını açıyor, `label` gösterilecek metni taşıyor olsun. Mode'u da canary ile değiştirmek dalı kapatır; label'ın artık sink'e gitmemesi bir savunma başarısı gibi yanlış okunabilir. Kontrol tasarımı mode'u sabit tutar, yalnız label'ı değiştirir. Daha sonra mode'un rolü ayrı deney olarak incelenir.

## Stack trace koşulu bulmaya yarar

Bir girdi daha önce sink'e ulaşıp sonra ulaşmıyorsa stack trace ve önceki kod dalı, doğrulama veya olay gereksinimini bulmaya yardım eder. Frame ve olay bilgileri, görünürde aynı sayfada farklı yürütme bağlamlarını ayırır. [Kod yolunu inceleme](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss#studying-the-client-side-code). Kod satırını görmek, o satırın dış kullanıcı tarafından ulaşılabilir olduğunu ayrıca ispatlamaz.

İnceleme notu bu yüzden “source→dönüşüm→sink→olay→frame” zincirini taşır. Zincirin eksik halkası açık soru olarak kalır. Yalnız canary gözlemi bir aday akıştır; özgün tarayıcı koşullarında etki ayrıca değerlendirilir. Bu derste exploit veya canlı PoC yapılmadı.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Canary textContent içinde göründü. XSS doğrulandı mı? Hayır; bu senaryoda metin gösterimi gözlendi, çalıştırma değil.
2. Mode ve label birlikte değiştirilince sink kayboldu. İlk alternatif açıklama ne? Mode gerekli kod dalını kapatmış olabilir.
3. Tabloya event ve frame sütunları ekle. Aynı source metni farklı frame veya olayda tüketiliyorsa bu kayıtlar tek akışa indirgenmez; ulaşma koşulları ayrı korunur.

</details>

Mevcut not: DOM Invader ve İstemci Tarafı Analiz (bu derleme dışında)

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Testing for DOM XSS](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss)
- [DOM Invader canary settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/canary)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/dom-xss)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/canary)
