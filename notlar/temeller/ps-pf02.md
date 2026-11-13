---
id: ps-pf02
title: URL Encoding ve Parser Sırasını İzlemek
tur: ders
seviye: başlangıç
on_kosullar:
- PF01
kaynaklar:
- https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings
- https://docs.python.org/3/library/urllib.parse.html
- https://docs.python.org/3/library/html.html
- https://docs.python.org/3/library/json.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# URL Encoding ve Parser Sırasını İzlemek

**Hedef:** Bir değerin hangi parser'dan, hangi sırayla geçtiğini çizmek; gösterim değişikliğini güvenlik etkisiyle karıştırmamak. Ön koşul PF01. Genel arka plan: HTTP Web İletişimi ve İstek Yaşam Döngüsü (bu derleme dışında).

## URL bir parçalar kümesidir

`https://example.test:8443/search?q=A%26B#results` örneğinde scheme, host/port, path, query ve fragment farklı rollerdedir. Query içindeki `%26` ile parametre ayıran çıplak `&` aynı temsil değildir. Fragment tarayıcı tarafında kullanılır; normal HTTP request-target'a fragment yazmak tarayıcının olağan davranışını yeniden üretmez. URL ayrıştıran bir kütüphanenin başarıyla dönmesi, hedefin güvenli veya izinli olduğu anlamına gelmez. Python `urlsplit` bölümlere ayırır; URL güvenlik doğrulayıcısı değildir. Tamamlayıcı kaynak: [urllib.parse](https://docs.python.org/3/library/urllib.parse.html).

Encoding bir temsil dönüşümüdür; şifreleme veya yetkilendirme değildir. Percent decoding, HTML karakter başvurusu ve JSON string kaçışları farklı yorumlayıcılara aittir. PortSwigger'ın [encoding dersi](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings#context-specific-decoding), kontrol eden bileşen ile tüketen bileşenin farklı dönüşüm uygulamasını araştırmayı öğretir. Bir değerin iki kez çözülmesi ancak kullanılan bağlamda buna bağlı bir güvenlik özelliği ihlal edilirse bulgudur.

## Kendi küçük deneyimiz

Aşağıdaki sonuçlar AP01'in yerel saf fonksiyonlarıyla gözlendi. Her satırın girdisi ve dönüşüm sayısı ayrı kaydedilir; dış hedef yoktur.

| Girdi | İşlem | Sonuç | Ders |
|---|---|---|---|
| %2541 | Bir percent decode | %41 | Bir katman kaldırıldı |
| %2541 | İki percent decode | A | Aynı görünür veri ikinci yorumdan geçti |
| A+B | unquote | A+B | Genel percent decode artıyı boşluğa çevirmedi |
| A+B | unquote_plus | A B | Form/query dönüşümünde artı farklı yorumlandı |
| x=A%2BB | Query parse | x değeri A+B | Kodlanmış artı, ayırma sırasında boşluk olmadı |
| q=A%26B&n=1 | Query parse | q=A&B, n=1 | Değer içindeki & yeni parametre olmadı |

`tag=a&tag=b` için sonuç liste olarak korunur. Sonradan sözlük yapmak, uygulamanın birinci/sonuncu değeri seçtiğini bilmeden kanıtı daraltır. Burp Inspector'ın çözdüğü görünümle Raw görünümünü birlikte karşılaştır; görünür `A` karakterinin başlangıçta literal `A` mı, `%41` mi olduğunu kaybetme.

## Sıra neden önemlidir

Özgün, zararsız bir giriş seçtik: `&#37;41`. Önce HTML çözülürse `%41`, sonra percent çözülürse `A` çıkar. Önce percent decode yapılırsa ilk adım değişiklik yapmaz; HTML decode sonunda yalnız `%41` kalır. Yani bu iki dönüşüm bu girdi üzerinde yer değiştiremez.

~~~mermaid
flowchart LR
    G["Girdi: &#38;#37;41"] --> H["HTML decode"]
    H --> P["%41"]
    P --> U["Percent decode"]
    U --> A["A"]
    G --> U2["Önce percent decode"]
    U2 --> H2["Sonra HTML decode"]
    H2 --> P2["%41"]
~~~

Bu diyagram gerçek tarayıcı pipeline'ının tamamını temsil etmez; iki fonksiyonun sırasını karşılaştıran yerel deneydir. Python `html.unescape` bütün DOM ayrıştırıcısı değildir. JavaScript'in string bağlamı, HTML attribute ve URL navigation bağlamı aynı işlem listesine sahip sayılmaz. [HTML modül belgesi](https://docs.python.org/3/library/html.html) yalnız bu yardımcı fonksiyonun sözleşmesini destekler.

## JSON ve UTF-8 katmanlarını ayır

`{"label":"\u0041"}` JSON parser'ından sonra label=A üretir; `{"label":"%41"}` ise label=%41 kalır. JSON parser'ı percent decode uygulamaz. JSON escape, byte encoding ve gösterim katmanı farklıdır. Python `json.loads` üzerinde bu iki durum test edilmiştir; tarayıcıdaki JavaScript davranışının tamamı doğrulanmış sayılmaz. Kaynak: [JSON decoder](https://docs.python.org/3/library/json.html).

UTF-8 için karakter sayısı ile bayt uzunluğunu ayrıca ölç. `errors="strict"` kullanmak bozuk UTF-8 dizisinde hata davranışını seçer; her hatalı percent işaretini veya tehlikeli iş girdisini reddeden genel bir güvenlik politikası kurmaz. Çözülmüş değeri kullanacağı bağlama göre doğrulamak hâlâ gerekir.

## Hipotez ve kontroller

Kurgusal uygulama, ürün kodunu önce filtreleyip sonra decode ediyorsa şu kayıt formunu doldur: ham değer; filtreden önceki temsil; uygulamanın kullandığı temsil; beklenen kod formatı; kontrol ve varyant. Filtrenin “farklı değer gördüğü” gözlemi ile ürün yetkisi/SQL/HTML etkisi ayrı tutulur. Baseline aynı ürünü literal izinli kodla seçer; negatif kontrol farklı ama zararsız bir kod olur. İçerik farkını oturum ve cache etkisinden ayırmadan açık sonucu yazma.

Savunma kararı iş bağlamından gelir: girdiyi belirlenen pipeline'da kanonik biçime getir, o biçimde iş kuralını denetle; çıktıyı yerleştirildiği bağlama uygun API ile üret. “Değişmeyene kadar decode et” sınırsız ve belirsiz bir politika oluşturabilir. Her katmanı payload filtresiyle düzeltmek yerine veri/kod ayrımını koru.

## Alıştırmalar

1. `%252541` iki decode sonunda neden hâlâ percent işareti içerir?
2. JSON içinde `\u0041` ile HTTP mesajındaki altı literal baytı nasıl ayırırsın?
3. Aynı input farklı parser'da değişti; açık kanıtlandı mı?

> **Success:** Açıklamalı çözümler
> 1. %252541 → %2541 → %41. Katman sayısı girdinin temsilinin parçasıdır; üçüncü dönüşümü sessizce ekleme.
> 2. Ham body baytlarını ve JSON parser'ı sonrasındaki değeri ayrı kaydet. Terminalin escape gösterimi gerçek wire bytes yerine geçmez.
> 3. Hayır. Önce beklenen güvenlik özelliği ve tüketen bağlamı belirle; sonra aynı kontrollü girdinin o özelliği bozduğunu göster. İki yardımcı fonksiyonun farklı sonucu yalnız parser ayrışması gözlemidir.

Bu ders temel dönüşüm hattını işler. PortSwigger kaynağındaki XML/JavaScript/SQL motoruna özgü ileri encoding aileleri Academy Essential Skills alt dersleriyle tamamlanacaktır; burada hepsi öğretilmiş sayılmaz.

Gövde biçimlerini aynı veriyle karşılaştırmak için [PF01A](ps-pf01a.md).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings)
- [docs.python.org](https://docs.python.org/3/library/urllib.parse.html)
- [docs.python.org](https://docs.python.org/3/library/html.html)
- [docs.python.org](https://docs.python.org/3/library/json.html)
