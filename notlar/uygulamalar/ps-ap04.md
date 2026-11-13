---
id: ps-ap04
title: Tarayıcıda Source Dönüşüm ve DOM Düğümü Laboratuvarı
tur: uygulama
seviye: orta
on_kosullar:
- PF02
- PF05
- PF06
kaynaklar:
- https://portswigger.net/web-security/dom-based
- https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Tarayıcıda Source Dönüşüm ve DOM Düğümü Laboratuvarı

## Hedef ve kurulum

PF05'teki source→dönüşüm→sink çizimini gerçek bir tarayıcı belgesinde izle. Aynı girdi bir tarafta normal metin düğümüne, diğer tarafta HTML parser'ına gider. Yalnız ekrandaki yazıyı değil DOM element sayısını ve ara değerleri karşılaştır.

Bu kasa için yazılmış tek dosyalık uygulama standart HTML/CSS/JavaScript kullanır. Kurulum, paket yükleme veya sunucu başlatma gerekmez. Yerel DOM atölyesini aç (yerel dosya; yayın dışında). Dosyayı tarayıcıda açmak yeterlidir; Obsidian'ın kaynak görünümü uygulamayı çalıştıran browser değildir.

Girdi dili düz metin ve attributesiz `<b>…</b>` etiketiyle sınırlıdır. Ağ, oturum, depolama, harici script/font veya hesap işlemi yoktur. Bu dar gramer genel amaçlı HTML sanitizer olarak tasarlanmadı. Uygulama, unsafe HTML yükleri denemek için genişletilmiş bir hedef değildir.

Ön koşullar PF02, PF05 ve PF06. [Academy DOM dersi](https://portswigger.net/web-security/dom-based#what-is-taint-flow) kaynak ile tüketen API ayrımı için öğrenme bağlamıdır. Yerel düzeneğin kodu, örnek dili ve testleri özgündür.

## Akış nasıl çalışır

Formdaki textarea bir source'tur. Seçim, ek olarak sıfır, bir veya iki `decodeURIComponent` adımı uygular. Dönüşüm izi her ara string'i korur. Sonraki dar gramer kontrolünden geçen değer hem `textContent` hem `innerHTML` ile ayrı div'lere yerleştirilir. Element sayısı ve textContent ölçülür.

Sayfa ilk açıldığında URL fragment'ındaki `label` de bir source olabilir. Uygulama fragment metnini `URLSearchParams` ile çözer; bunun yaptığı parse/percent dönüşümü, formdaki ek decode sayısından **öncedir**. “Decode sayısı 0” bütün URL pipeline'ında hiç decode olmadığı anlamına gelmez. API davranışı: [URLSearchParams percent encoding](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams#percent_encoding).

`textContent` HTML parser çağırmadan normal metin düğümü oluşturur. `innerHTML` string'i HTML olarak yorumlar. API ayrımı [MDN textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent#differences_from_innerhtml) kaynağında açıklanır. Bu uygulama normal div üzerinde çalışır; script/style elemanındaki metin, URL attribute veya başka bir sink için genel güvenlik sonucu çıkarılmaz.

## Deney sırası ve gerçek gözlemler

1. **Düz metin** düğmesine bas: iki tarafta da Atölye, element sayısı 0.
2. **b etiketi** düğmesine bas: sol taraf literal `<b>Atölye</b>`, sağ taraf b elementi altında Atölye.
3. **Kodlanmış örnek** düğmesine bas: percent metni bir kez çözülür, sağda bir b elementi oluşur.
4. `%253Cb%253EA%253C%252Fb%253E` değerini gir. Bir dönüşüm sonunda `%3Cb%3EA%3C%2Fb%3E` kalır; iki dönüşüm sonunda b elementi oluşur.
5. `&lt;b&gt;Atölye&lt;/b&gt;` gir ve decode sayısını 0 yap. Sağda literal `<b>Atölye</b>` metni görünür fakat element sayısı yine 0'dır.

Bu sonuçlar 2026-10-30 gerçek Chromium çalışmasında gözlendi. Beşinci adım özellikle önemlidir: HTML karakter başvurusunun çözdüğü “<” işaretleri aynı parse geçişinde otomatik olarak yeni bir etiket haline tekrar yorumlanmaz. Ekranda açılı parantez görmek tek başına DOM düğümü veya script çalışması kanıtı değildir.

## Hata davranışı

`%ZZ` değerini bir decode ile çalıştırınca açık hata gösterilir; önceki başarılı çıktı korunur. Girdi alanı invalid olarak işaretlenir ve odak ona döner. Boş girdi, 200 karakter üstü girdi ve desteklenmeyen i etiketi de reddedilir. Yeni geçerli girdi geldiğinde hata temizlenir ve akış yeniden çalışır.

Korunan eski sonuç “son deneme başarılı” gibi sunulmaz: hata metni son başarılı sonucun tutulduğunu açıkça söyler. Bir incelemede hata mesajı ile eski çıktı aynı ekran görüntüsünde bulunabilir; bunu yeni girdinin sink'e ulaştığı şeklinde yorumlama.

## Fragment ve tetikleyici

Bu uygulama fragment'ı **belge yüklenirken** okur; hashchange listener'ı içermez. Mevcut sayfanın yalnız `#label=...` bölümünü değiştirmek başlangıç script'ini tekrar çalıştırmaz. Fragment örneği için belgeyi yeniden yüklemek gerekir.

İlk testte aynı sayfaya yalnız yeni fragment ile gitmek yeterli sanıldı ve source=form kaldığı için test başarısız oldu. Test şimdi gerçekten yeniden yükleyerek bu tetikleyiciyi doğruluyor. Bu, güvenlik incelemesinde yalnız source adını bulmanın yetmediğini; kodun ne zaman çalıştığını da belirlemek gerektiğini gösterir. Hash değişimini canlı izlemek ayrı bir geliştirme alıştırmasıdır.

## Kaynak ve CSP sınırı

Belge yalnız kendi inline script ve stil içeriğinin SHA-256 hash'lerine CSP izni verir; default-src, connect-src ve img-src kapalıdır. Formun varsayılan gönderimi event handler ile durdurulur, form-action da kapalıdır. Hash CSP bu kapalı eğitim belgesinin yükleme sözleşmesidir; bütün DOM güvenlik sorunlarının çözüldüğüne dair kanıt değildir. CSP'nin rolü için [MDN rehberi](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP).

Script veya stil elle değiştirilirse CSP hash'i de değişmelidir; aksi halde kodun çalışmaması beklenir. Kullanıcı notunu otomatik düzeltmek yerine değişen kaynak ve hash ilişkisi incelenmelidir. Testte Console hatası bulunmaması kontrol edilir, fakat işlev testlerinin yerine kullanılmaz.

## Doğrulama kaydı

**13 test geçti.** Ortam: Chromium **153.0.8010.12**, Linux, headless. Viewport'lar 1280×900 ve 375×812 CSS piksel. Mobil boyut gerçek telefon testi değildir. App build `ap04-v1` ve açılan file URL doğrulandı; kaynak dosyanın SHA-256 değeri kanıt kaydında bulunur.

| Ölçüt | Beklenen ve gözlenen | Durum |
|---|---|---|
| W-ENV / W-FLOW | Doğru dosya/build; normal, HTML, encoding ve entity akışları | Geçti |
| W-KEYBOARD | Tab sırası, görünür odak, Enter ile ana işlem | Geçti |
| W-FORM / W-ERROR | Boş/uzun/bozuk girdi reddi, son çıktı korunması, düzeltme | Geçti |
| W-NAV | İlk yüklemede fragment kaynağı ve yeniden yükleme koşulu | Geçti |
| Responsive | 375 px'de yatay taşma yok; kontroller ve çıktı kullanılabilir | Geçti |
| Görsel kontrol | Masaüstü ve dar ekran görüntüleri incelendi | Geçti |
| Kontrast | Seçilen ana metin, yardımcı metin, düğme ve hata çiftleri ≥4,5:1 | Geçti |
| HTTP(S) | Offline context ve abort; gözlenen sayfa isteklerinde dış trafik yok | Geçti |
| Firefox / WebKit | Runtime'lar kurulu değil | Yapılmadı |
| Ekran okuyucu / gerçek telefon | Böyle bir oturum yürütülmedi | Yapılmadı |
| W-SESSION / W-DATA | Uygulama oturum ve kalıcı veri kullanmıyor | Uygulanamaz |

Test kodunun çalıştırılması:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 1 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Ayrıntılı browser kanıtı (yerel dosya; yayın dışında), masaüstü görüntüsü (yerel dosya; yayın dışında) ve dar ekran görüntüsü (yerel dosya; yayın dışında) kasa dışındaki görev alanında tutulur. Kalıcı küçük özet ayrıca özel çalışma kaydı (yayın dışında) altında yer alır. Çalışma gerçek Academy labı veya bir zafiyetin gerçek uygulamada doğrulanması değildir.

## Alıştırmalar

1. Entity örneğinde ekranda b etiketi gibi görünen metin neden element değildir?
2. Fragment'tan gelen değerde decode=0 ne demektir?
3. Girdi hatası sonrasında eski DOM'un görünmesi nasıl yanlış yoruma yol açabilir?
4. Hashchange desteği eklesen hangi yeni test gerekir?

> **Success:** Açıklamalı cevaplar
> 1. Parser karakter başvurusunu metin karakterlerine dönüştürmüştür; aynı parse bunları yeni markup olarak tekrar işlememiştir. childElementCount gözlemi ayrımı doğrular.
> 2. URLSearchParams aşamasından sonra ek decode uygulanmadığı demektir; tüm pipeline'ın hiç dönüşüm yapmadığını söylemez.
> 3. Eski başarılı sonucu yeni girdiye bağlayabilirsin. Hata, input ve run/trace bağlamını birlikte kaydet.
> 4. Belge yeniden yüklenmeden fragment değişince yeni değerin işlendiğini, boş/bozuk fragment'ın ürün sözleşmesine göre ele alındığını ve skip link'in veri kaybettirmediğini sınamalısın.

## Tam kaynaklar


```html
<!doctype html>
<html lang="tr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="ap04-build" content="ap04-v1"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'sha256-xaWPQkBYIICALiVRmOvoBL8ZNmhJ47hzN2UOaQ0Q3hM='; style-src 'sha256-5lR2ckOg0/FQs15aHv1HnSX67/xkqAGe+4SHABW1xfE='; connect-src 'none'; img-src 'none'; form-action 'none'; base-uri 'none'">
<title>DOM Atölyesi · Metin ve HTML</title><style>
:root{color-scheme:dark;--bg:#0d1726;--surface:#162235;--text:#edf2f7;--muted:#b6c4d4;--line:#53667e;--accent:#5eead4;--error:#ffb4a6}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:17px/1.6 system-ui,sans-serif}
main{max-width:1120px;margin:auto;padding:40px 28px 64px}header{border-bottom:1px solid var(--line);padding-bottom:24px;margin-bottom:28px}
.eyebrow{color:var(--accent);font:600 13px/1.5 ui-monospace,monospace;letter-spacing:.12em}
h1{font-size:clamp(30px,4vw,44px);line-height:1.15;letter-spacing:-.025em;margin:12px 0 16px;max-width:22ch}
h2{font-size:21px;line-height:1.3;margin:0 0 14px}p{max-width:76ch;margin:8px 0 16px}.muted,small{color:var(--muted)}
.step{display:inline-block;color:var(--accent);font-family:ui-monospace,monospace;margin-right:10px}
.workbench{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:28px}.pane{min-width:0}
label{font-weight:600;display:block;margin:12px 0 8px}textarea,select,button{font:inherit}
textarea,select{width:100%;border:1px solid var(--line);border-radius:5px;background:var(--surface);color:var(--text);padding:12px}
textarea{resize:vertical;min-height:112px;font:16px/1.6 ui-monospace,monospace}select{min-height:48px}
button{cursor:pointer;min-height:46px;border-radius:5px;padding:9px 14px;border:1px solid var(--line);background:var(--surface);color:var(--text)}
button:hover{border-color:var(--accent)}button:active{background:#223851}
.primary{background:var(--accent);color:var(--bg);font-weight:700;border-color:var(--accent);width:100%;margin-top:16px}
.primary:active{background:#99f6e4}.samples{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.samples button{font-size:14px}
:focus-visible{outline:3px solid var(--accent);outline-offset:4px}
.skip{position:absolute;left:16px;top:-100px;padding:10px;background:var(--accent);color:var(--bg);z-index:2}.skip:focus{top:12px}
.error{color:var(--error);margin-top:10px;min-height:28px}[aria-invalid=true]{border-color:var(--error)}
.output{border:1px solid var(--line);padding:18px;border-radius:6px;margin-bottom:16px;background:var(--surface)}
.output h3{font:600 15px/1.5 ui-monospace,monospace;margin:0 0 12px;color:var(--accent)}
.rendered{min-height:48px;padding:12px;background:var(--bg);border-radius:4px;overflow-wrap:anywhere;white-space:pre-wrap}
.metric{font:14px/1.5 ui-monospace,monospace;color:var(--muted);margin:12px 0 0}
pre{font:14px/1.6 ui-monospace,monospace;white-space:pre-wrap;overflow-wrap:anywhere;color:var(--muted);margin:0}
code{font: .9em ui-monospace,monospace;overflow-wrap:anywhere}details{border-top:1px solid var(--line);margin-top:24px;padding-top:20px}
summary{cursor:pointer;font-weight:600;min-height:44px}details p{margin-top:12px}#status{margin-top:20px;color:var(--accent)}
footer{border-top:1px solid var(--line);padding-top:20px;margin-top:32px;font-size:14px;color:var(--muted)}
@media(max-width:760px){main{padding:28px 20px 40px}.workbench{grid-template-columns:1fr}.samples button{flex:1 1 auto}}
@media(prefers-reduced-motion:reduce){*{scroll-behavior:auto}}
</style></head>
<body data-build="ap04-v1"><a class="skip" href="#main">Deneye geç</a><main id="main">
<header><div class="eyebrow">PORTSWIGGER ÇALIŞMA DEFTERİ / AP04</div><h1>Aynı girdi, farklı DOM.</h1>
<p class="muted">Bir metnin dönüşüm izini takip et. Metin düğümüyle HTML olarak yorumlanan içeriği yan yana karşılaştır.</p></header>
<div class="workbench"><section class="pane" aria-labelledby="input-heading"><h2 id="input-heading"><span class="step">01</span>Girdi ve dönüşüm</h2>
<form id="lab-form" novalidate><label for="source">İncelenecek girdi</label><textarea id="source" rows="3" aria-describedby="hint error">Atölye</textarea>
<p id="hint" class="muted"><small>1–200 karakter. Deney dili: düz metin ve <code>&lt;b&gt;…&lt;/b&gt;</code>. Diğer HTML etiketleri bu düzeneğin dışında.</small></p>
<label for="passes">Percent decode sayısı</label><select id="passes"><option value="0">0 — dönüşüm yok</option><option value="1">1 — bir kez çöz</option><option value="2">2 — iki kez çöz</option></select>
<button class="primary" type="submit">Akışı incele</button><div id="error" class="error" role="alert"></div></form>
<div class="samples" aria-label="Hazır örnekler"><button type="button" data-example="plain">Düz metin</button><button type="button" data-example="markup">b etiketi</button><button type="button" data-example="encoded">Kodlanmış örnek</button></div>
<p id="status" role="status" aria-live="polite"></p>
<details><summary>Bu deney neyi gösterir?</summary><p>Bir girdinin kaynağını, percent dönüşümlerini ve tüketildiği DOM API'sini gösterir. Element oluşması, JavaScript yürütülmesiyle aynı kanıt değildir.</p><p>Girdi kısıtı bu küçük deneyin dilidir; genel amaçlı HTML sanitizer değildir. Ağ, hesap veya depolama işlemi yapılmaz.</p></details>
</section><section class="pane" aria-labelledby="output-heading"><h2 id="output-heading"><span class="step">02</span>Düğümleri karşılaştır</h2>
<article class="output"><h3>textContent · metin olarak</h3><div id="plain" class="rendered"></div><p id="plain-metric" class="metric"></p></article>
<article class="output"><h3>innerHTML · HTML olarak</h3><div id="parsed" class="rendered"></div><p id="parsed-metric" class="metric"></p></article>
<article class="output"><h3>Dönüşüm izi</h3><pre id="trace" aria-label="Deneyin veri akışı"></pre></article>
</section></div><footer>Yerel öğrenme düzeneği · Sonuçlar bu belgenin DOM davranışını gösterir. Canlı Academy labı veya gerçek uygulama bulgusu değildir.</footer>
</main><script>
"use strict";
const form = document.querySelector("#lab-form");
const input = document.querySelector("#source");
const passes = document.querySelector("#passes");
const error = document.querySelector("#error");
const status = document.querySelector("#status");
const plain = document.querySelector("#plain");
const parsed = document.querySelector("#parsed");
let runCount = 0;
let sourceKind = "form";
function fail(message) {
  error.textContent = message + " Son başarılı sonuç korunuyor.";
  input.setAttribute("aria-invalid", "true");
  input.focus();
}
function render() {
  const raw = input.value;
  const count = Number(passes.value);
  if (raw.length === 0 || raw.length > 200) {
    fail("1–200 karakter gir."); return;
  }
  let transformed = raw;
  const trace = [raw];
  try {
    for (let i = 0; i < count; i++) {
      transformed = decodeURIComponent(transformed);
      trace.push(transformed);
    }
  } catch {
    fail("Percent kodlaması çözülemedi; girdi veya dönüşüm sayısını düzelt."); return;
  }
  if (!/^(?:[^<>]|<b>[^<>]*<\/b>)*$/u.test(transformed)) {
    fail("Bu deney düz metin ve yalnız <b>…</b> etiketi kabul eder."); return;
  }
  plain.textContent = transformed;
  parsed.innerHTML = transformed;
  document.querySelector("#plain-metric").textContent = "Element: " + plain.childElementCount + " · Düğüm: " + plain.childNodes.length;
  document.querySelector("#parsed-metric").textContent = "Element: " + parsed.childElementCount + " · Düğüm: " + parsed.childNodes.length;
  const snapshot = {
    source: sourceKind, raw, decodePasses: count, trace,
    text: {textContent: plain.textContent, elements: plain.childElementCount},
    html: {textContent: parsed.textContent, elements: parsed.childElementCount}
  };
  document.querySelector("#trace").textContent = JSON.stringify(snapshot, null, 2);
  error.textContent = "";
  input.removeAttribute("aria-invalid");
  runCount++;
  status.textContent = "Deney " + runCount + " tamamlandı. Düğüm sayılarını ve dönüşüm izini karşılaştır.";
}
form.addEventListener("submit", event => {event.preventDefault(); render();});
input.addEventListener("input", () => {sourceKind = "form";});
for (const button of document.querySelectorAll("[data-example]")) {
  button.addEventListener("click", () => {
    const examples = {
      plain: ["Atölye", "0"],
      markup: ["<b>Atölye</b>", "0"],
      encoded: ["%3Cb%3EAt%C3%B6lye%3C%2Fb%3E", "1"]
    };
    [input.value, passes.value] = examples[button.dataset.example];
    sourceKind = "form";
    render();
  });
}
const fragment = new URLSearchParams(location.hash.slice(1)).get("label");
if (fragment !== null) {
  input.value = fragment;
  sourceKind = "fragment";
}
render();
document.body.dataset.ready = "true";
</script></body></html>
```

### Browser testleri


> **Yayın dışında bırakılan kaynak bloğu:** Bu 190 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
