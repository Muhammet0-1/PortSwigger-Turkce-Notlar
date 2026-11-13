---
id: ps-pf05
title: HTML JavaScript DOM ve Source Sink Akışını Okumak
tur: ders
seviye: başlangıç
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://portswigger.net/web-security/dom-based
- https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model
- https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTML JavaScript DOM ve Source Sink Akışını Okumak

**Hedef:** Kaynak HTML, canlı DOM, JavaScript değişkeni ve ekrandaki görünümün neden aynı kanıt olmadığını açıklamak. Ön koşullar PF01 ve PF02. Genel başvuru: XSS DOM ve İstemci Tarafı Güvenliği (bu derleme dışında).

## Belgeden canlı ağaca

HTML bir belge işaretleme dilidir. Tarayıcı bu metni ayrıştırarak düğüm ağacı kurar; JavaScript bu ağacı okuyup değiştirebilir. DOM, JavaScript dilinin kendisi değildir: tarayıcının belgeyi programlara açan API modelidir. Düğümler, metinler, özellikler ve olay dinleyicileri bu modelin parçalarıdır. [MDN DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model#concepts_and_usage) bu ayrımı açıklar.

Kendi öğretici belgemiz `<p id="greeting">Merhaba</p>` olsun. Sunucudan gelen source bu metindir. Sonradan script p'nin metnini “İyi günler” yaparsa Network/response hâlâ eski metni içerebilir; Elements panelinde ise değişmiş düğüm görünür. Ekran görüntüsü yalnız render edilen hali gösterir. Hiçbiri tek başına diğer iki katmanın kaydı değildir.

Attribute ile property de aynı anda aynı şeyi göstermeyebilir. Form elemanının kaynak HTML'deki başlangıç değeri, kullanıcının şu an yazdığı değerle aynı olmak zorunda değildir. Akışı incelerken “input'un değeri” yerine hangi API ve hangi anda okunan değer olduğunu yaz.

## JavaScript'in rolü

`const` bir bağın yeniden atanmasını sınırlar; bağlı nesnenin bütün özelliklerini otomatik immutable yapmaz. String bir metin değeridir; bu string bir HTML parser'ına, URL navigation API'sine veya metin düğümüne verilince farklı yorumlanır. Function yalnız adını görmekle çalışmış olmaz: hangi olayın hangi argümanla çağırdığı bulunmalıdır.

Bir input olayı için `addEventListener("input", handler)` callback kaydeder. Event geldiğinde handler çalışır. Aynı anonim işlev metnini yeniden oluşturmak yeni işlev nesnesi yaratabilir; “aynı kod” olması tek dinleyici bulunduğunu garanti etmez. `AbortSignal` ile listener yaşam döngüsü yönetilebilir. Kaynak: [addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener). Bu ayrıntı, aynı DOM değişikliğinin neden iki kez gerçekleştiğini teşhis ederken yararlıdır.

## Source dönüşüm ve sink

Academy'nin [DOM dersi](https://portswigger.net/web-security/dom-based#taint-flow-vulnerabilities), kontrol edilebilir girdinin source olarak nereden geldiğini ve sink'te nasıl tüketildiğini izler. URL, depolama veya mesaj gibi girişler farklı yollardan gelebilir. Sink'in işlevi etkiyi belirler; HTML üretimi, yönlendirme ve veri saklama aynı sorun sınıfı değildir. Bir source'un varlığı ya da bir sink adına rastlamak, aralarındaki etkin veri yolunu kanıtlamaz.

Kendi karşılama uygulamamız için akış:

~~~mermaid
flowchart LR
    Q["Query label"] --> P["URLSearchParams"]
    P --> S["JavaScript string"]
    S --> L["Uzunluk sınırı"]
    L --> T["p.textContent"]
    S --> H["HTML yorumlayan alternatif"]
~~~

Bu çizimde uzunluk sınırı kaynak tüketimi/ürün davranışı için olabilir; string'i HTML içinde güvenli hale getiren bir mekanizma değildir. HTML yorumlayan alternatife giden veri yolunu ayrıca incelemek gerekir.

## Zararsız karşılaştırma örneği

Aşağıdaki kod açıklama amaçlıdır; bu not yazılırken tarayıcıda çalıştırılmış sonuç olarak kaydedilmedi:

~~~javascript
const label = "<b>Atölye</b>";
const plain = document.createElement("p");
plain.textContent = label;

const parsed = document.createElement("p");
parsed.innerHTML = label;
~~~

Beklenti: plain içinde `<b>Atölye</b>` metnini taşıyan text node, parsed içinde b elemanı oluşur. Örnek ağ isteği, event payload'ı veya script çalıştırma içermez. Ölçülecek değişken yazının kalın görünmesi değil, `childElementCount` ve düğüm türüdür. CSS nedeniyle görsel fark görülmese bile parser ayrımı mevcut olabilir.

`textContent` ataması çocukları metin düğümüyle değiştirir; `innerHTML` ise HTML yorumlar. `innerText` render/stil davranışı nedeniyle textContent ile aynı ölçüm değildir. Kaynak: [textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent#differences_from_innerhtml). textContent yalnız normal metin düğümü bağlamı için seçtiğimiz güvenli API'dir; aynı string'i URL, CSS veya script bağlamında kullanmanın doğrulamasını sağlamaz.

## Keşif soruları ve kontroller

İlk sorular: Değeri kim belirliyor? Query gerçekten okunuyor mu? Fragment yalnız tarayıcıda mı işleniyor? Ara değişkenler değiştiriliyor mu? Sink'e giden son değer hangisi? Veri yolu ilk yüklemede mi, belirli kullanıcı eyleminden sonra mı çalışıyor?

Baseline sıradan “Atölye” metnidir. Zararsız varyant b etiketi içeren string'dir. Negatif kontrol query parametresini tamamen kaldırıp uygulamanın varsayılanını görür. Bir diğer kontrol aynı değeri textContent üzerinden yerleştirmektir. Bu testler parser farkını gösterir; kullanıcıya ait gizli verinin okunması veya JavaScript çalışması hakkında kanıt üretmez.

Statik inceleme aday yol gösterir. Dinamik doğrulama gerçekten kullanılan source, ara dönüşümler, sink ve tetikleyiciyi kaydeder. Console'da elle bir DOM düğümü yaratmak, uygulamanın kullanıcı girdisini oraya taşıdığını ispatlamaz. Bu yüzden DevTools breakpoint veya DOM Invader gibi araçlarla gerçek uygulama yoluna bağlanan gözlem gerekir. İlgili mevcut not: DOM Invader ve İstemci Tarafı Analiz (bu derleme dışında).

## Bağlama göre düzeltme

Karşılama metni için HTML üretme ihtiyacı yoksa text node üret. Ürün gerçekten sınırlı biçimlendirme gerektiriyorsa hangi HTML ailesinin desteklendiğini tanımla; o bağlama uygun, bakımı yapılan sanitizer ve çıktı sözleşmesi seç. Sadece kelime kara listesi veya uzunluk sınırı güvenli HTML politikası değildir.

URL alanı için HTML encoding'e güvenmek başka bir kategoriyi karıştırır. Hedef scheme ve gerekli origin/path kuralları ayrıca değerlendirilir. Mesaj verisini kontrol etmek de gönderici kimliğinin doğrulanmasını ortadan kaldırmaz; PF06 bu güven sınırını anlatır.

## Yanlış pozitif ve eksik doğrulama

Network yanıtında işaretin bulunmaması, fragment kaynaklı DOM yolunun yokluğunu göstermez. Tersine response içinde metnin görünmesi, browser'ın bunu executable bağlamda kullandığını göstermez. Elementin oluşması ile kodun çalışması farklı gözlemlerdir. CSP engeli bir yolun denenip engellendiğini gösterebilir; kök veri/kod karışımının düzeldiği anlamına gelmez.

Tarayıcı sürümü, frame, event ve sayfa durumu kaydedilmeli; başka bir scriptin sonradan düğümü silmesi veya değiştirmesi sonucu maskeleyebilir. Tek ekran görüntüsünün bu zaman sırasını taşımadığı unutulmamalıdır.

## Alıştırmalar

1. HTML source değişmediği halde DOM neden değişebilir?
2. `<b>Atölye</b>` ekranda düz görünüyorsa HTML parser kullanılmadığı kesin mi?
3. Bir dosyada location.search ve innerHTML bulundu; güvenlik açığı kanıtlandı mı?
4. String'i bir defa HTML encode etmek bütün sonraki bağlamları korur mu?

> **Success:** Açıklamalı cevaplar
> 1. JavaScript veya kullanıcı etkileşimi canlı düğüm ağacını değiştirmiş olabilir; response sabit kalır.
> 2. Hayır. CSS biçimi kaldırmış olabilir. DOM düğümü ve kullanılan API ölçülür.
> 3. Hayır. Aradaki veri akışı, dönüşüm, tetikleyici ve güvenlik etkisi doğrulanmalıdır.
> 4. Hayır. Dönüşüm tüketen bağlama bağlıdır; tekrar decode veya başka parser yeni anlam üretebilir.

**Durum:** Örnekler kaynak temelli ve açıklama amaçlıdır. AP04'te gerçek browser doğrulaması ayrı kaydedilecektir. DOM clobbering ve tek tek DOM açık aileleri burada tamamlanmış sayılmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
