---
id: ps-r2ec46f2df507
title: Form hedefinde CSP fallback gönderici öğe ve kanıt sınırı
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF03
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/using-form-hijacking-to-bypass-csp
- https://www.w3.org/TR/CSP3/
- https://html.spec.whatwg.org/multipage/form-control-infrastructure.html
- https://portswigger.net/cms/images/e8/ff/6719-article-article.png
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF03](../temeller/ps-pf03.md), [PF05](../temeller/ps-pf05.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Form hedefinde CSP fallback gönderici öğe ve kanıt sınırı

## Kaynak katkısı ve kanıt sınırı

Gareth Heyes’in 5 Mart 2024 tarihli [makalesi](https://portswigger.net/research/using-form-hijacking-to-bypass-csp), script kısıtlamasının form hedefini korumaya yetmediğini anlatır. HTML injection, gönderim hedefi değişikliği ve uygun kullanıcı/otomatik doldurma davranışı birleşirse form verisi beklenmeyen bir yere gidebilir. Kaynak iki olayın sınırını ayırır: Mastodon türevindeki örnekte HTML kusuru ve etkileşim vardır; PortSwigger’a bildirilen CSP sertleştirmesinde ise HTML injection bulunmadığı açıkça yazılır. İkisini aynı doğrulanmış veri kaybı olarak sunmuyoruz.

HTML gövdesinin bütün teknik başlıkları ve kapak çizimi okundu. Bağlı HackerOne raporu, Black Hat PDF’si, önceki olay yazısı ve sürüm sayfası ayrıca okunmadı. Makalenin Burp pasif kontrolleri hakkındaki duyurusu 2024 ürün bağlamıdır; güncel sürüm testi değildir. Yeni form gönderimi, tarayıcı veya parola yöneticisi deneyi yapılmadı. Aşağıdaki örnekler özgün sözleşme ve gözlem tasarımlarıdır.

## Form gönderimini bir işlem olarak modellemek

Özgün ürünümüz bir belge talep formu olsun. Kullanıcı adını değil yalnız sentetik `talep-42` etiketini düşünelim. Güvenlik hedefi “bu etiket, yalnız ürünün tanımladığı işlem alıcısına gönderilir” olsun. Formun görünümü, gönderilen alanlar, gönderimi başlatan öğe ve hedef aynı işlemde birleşir. Bunlardan birinin meşru görünmesi diğerlerinin doğru olduğunu garanti etmez.

HTML’de gönderici düğmenin `formaction` niteliği, ilgili durumda form sahibinin `action` değerinin önüne geçer. Bu yüzden incelemede yalnız en dış form etiketine bakmak yetersizdir. Form sahipliği de DOM ilişkisi olarak değerlendirilir. [HTML form submission attributes](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#form-submission-attributes)

Özgün tehdit modeli dört gerekli bağı ayrı kaydeder: güvenilmeyen içerik aktif HTML’ye dönüşebiliyor mu; form hedefi etkilenebiliyor mu; gönderilecek veri gerçekten o forma bağlı mı; gönderim gerçekten başlatılıyor mu? Bir parola yöneticisinin bazen veri doldurması bütün ürünlerde zorunlu davranış değildir. Bu nedenle otomatik doldurma, varsayılan gerçek yerine sürüm ve etkileşim gerektiren ayrı koşul olarak tutulur.

## form-action ve default-src sınırı

`form-action` için `default-src` fallback’i yoktur. `'self'`, bütün aynı-site alt alanlarını açan bir etiket değildir; CSP origin eşlemesiyle değerlendirilir. Report-Only politika engelleme sağlamaz. [CSP3 form-action](https://www.w3.org/TR/CSP3/#directive-form-action)

Bu kuralları özgün ürün sözleşmesine çevirdiğimizde ilk soru “ne kadar katı header yazabilirim” değil, “hangi gönderimler meşru” olur. Form özelliği olmayan bir görünüm, form gönderimine ihtiyaç duymadığını açıkça ifade edebilir. Yalnız kendi işlem alıcısını kullanan görünüm ile haricî ödeme sağlayıcısına giden görünüm farklı gereksinimler taşır. Aynı genel policy metnini bütün ekranlara kopyalamak bu farkı gizleyebilir.

| Tasarım durumu | Özgün kabul ölçütü | Ayrı doğrulanacak konu |
|---|---|---|
| Form gerekmeyen görünüm | Gönderim yolu kapalı | Meşru etkileşimler bozulmuyor |
| Kendi işlem alıcısı | Yalnız tanımlı hedef sınıfı | Hedefte nesne/işlem yetkisi |
| Haricî meşru sağlayıcı | Dar ve belgelenmiş hedef | Alıcıya hangi veri gönderilebilir |
| Geçişte Report-Only | İhlal gözlemleri toplanıyor | Henüz engelleme iddiası yok |

Tablo hazır üretim ayarı değildir. Özellikle izin verilen bir alıcıya gönderim yapılabilmesi, o alıcının her yolunun her veri için güvenli olduğu anlamına gelmez. CSP hedef sınırlaması, uygulamanın veri minimizasyonu ve yetki sözleşmesinin yerini alamaz. Düzeltmenin bir katmanı HTML injection’ın kaynağını kapatmak, başka katmanı gönderim politikasını açıklaştırmaktır.

## Script ve style kontrolünün ayrı soruları

Kaynak, izinli script kaynakları, güvenilmeyen script çalıştırma ve style çalıştırmayı ayrı pasif kontrol sınıfları olarak sayar. Özgün değerlendirme formumuzda bunları tek bir “CSP zayıf” başlığına yığmıyoruz. Bir kaynak adresinin izinli oluşu ile o kaynaktaki kodun hangi veriyi yorumladığı; inline script ile dinamik kod üretimi; CSS’nin görsel ve ağ etkileri ayrı sorulardır.

Nonce veya hash bulunan kaynak listesinde `'unsafe-inline'` sözcüğünün görünmesi tek başına bütün inline içeriğe izin verildiğini göstermez. Kaynağın kısa önerileri, tüm politika birleştirme ve eşleme kurallarının yerine geçmez. [CSP3 inline eşleme](https://www.w3.org/TR/CSP3/#allow-all-inline)

Nonce kullanacak ürün için özgün inceleme gereksinimi, değerin yanıtlar arasında nasıl üretildiğinin ve izin verilen kodun ne yaptığı bilgisinin birlikte tutulmasıdır. Dokümandaki `RANDOM` gibi yer tutucular dağıtılacak gerçek değer değildir. “Nonce var” kontrolüyle, DOM’dan yanlış öğe seçen veya güvenilmeyen girdiyi yönergeye çeviren izinli kod akışı görünmez kalabilir. Bu derste nonce üreticisi geliştirilmedi; mevcut nonce dersi ayrıntıyı taşır.

Style konusunda da script çalışmaması tek başına etkisizlik kanıtı değildir. Buna karşılık bir style politikasındaki gevşeklikten doğrudan token kaybı çıkarılamaz. Veri konumu, seçilebilen DOM özellikleri ve gözlem kanalı ayrı kurulmalıdır. Bu ayrım, kaynakta geçen risk kategorisini somut uygulama etkisine dönüştürürken atlanmaması gereken kanıt adımıdır.

## Sözdizimini niyetten ayırmak

Makalenin malformed syntax ve in-the-wild bölümlerini, özgün dört inceleme sorusuna dönüştürüyoruz. `https` yazımı gerçekten amaçlanan scheme ifadesi mi? Eksik noktalı virgül sonraki direktifi öncekinin değeri yapmış mı? `DENY` başka bir header dilinden yanlış aktarılmış mı? Nonce/hash ifadesi gereken kaynak türü olarak tanınmış mı? Bu soruların cevabı bütün politikanın otomatik olarak yok sayıldığı değildir; etkilenen parça ve kalan karar ayrı belirlenir.

Örneğin bir ekip `script-src` sonrasına yeni bir direktif eklediğini sanıyor olabilir; ayırıcı eksikse niyet ile parser çıktısı farklıdır. İnceleme raporu iki sütun tutmalıdır: **insanın amaçladığı direktif kümesi** ve **uygulanan direktif kümesi**. Bir tarayıcı konsol mesajı ikinci sütun için yararlı ipucu olabilir ama uygulamanın gerçek izin kararını ayrıca gözlemlemek gerekir. Bu derste konsol veya browser parser çalıştırılmadı.

`https` ile `https:` aynı ifade değildir; ilkini her bağlamda “bütün policy geçersiz” diye açıklamayız. `frame-ancestors DENY`, CSP’nin `'none'` anahtarının eşdeğeri değildir; `DENY` başka bir dildeki niyetini buraya taşımaz. Benzer biçimde tırnaksız nonce/hash metni, doğru nonce/hash kaynağı gibi kabul edilmiş sayılamaz. Bunlar yeniden üretilecek durumda beklenen davranışı daraltan teşhis sorularıdır; burada bir gerçek sitenin korumasının aşıldığı ileri sürülmez.

## Clickjacking ve uygulanmayan politika

Enforce `frame-ancestors`, X-Frame-Options işlemesine göre önceliklidir; XFO’nun bütünüyle tanımsız kaldığı sonucu çıkmaz. `frame-ancestors` ayrıca meta ile uygulanmaz. [CSP3 XFO ilişkisi](https://www.w3.org/TR/CSP3/#frame-ancestors-and-frame-options)

Bu dersin özgün muhakemesi, karşılaştırılan davranışın yönünü netleştirmektir. Bir formun nereye gönderildiği ile sayfanın kim tarafından gömüldüğü aynı karar değildir. Bu iki kontrol ayrı tablolarda izlenirse, birinin varlığı diğerine kanıt yapılmaz. Kaynak metindeki direktif yazım yanlışı da bir API adı gibi taşınmamalıdır; doğru ad `frame-ancestors`tır.

Non-enforced CSP bulgusu ise iki ayrı duruma ayrılmalıdır: politika gözlem modunda olabilir veya hiç dağıtılmamış olabilir. Ürün bilinçli geçiş aşamasındaysa hedefi ve tamamlanma ölçütü vardır; yanlışlıkla öyle kaldıysa dağıtım hatası vardır. Her ikisi de tek başına HTML injection bulunduğu anlamına gelmez. Kaynağın PortSwigger örneği, bu savunma eksikliği ile gerçekleşmiş sömürünün ayrımını özellikle destekler.

## Pasif sinyalden kanıt planına

Özgün kayıt şemamız altı alan kullanır: görülen header, politika modu, etkilenen direktif, uygulamadaki gerekli eylem, eksik ön koşul ve henüz gösterilmemiş etki. Pasif araç ilk alanları doldurabilir. Kullanıcının gerçek verisinin bir yere gönderildiğini ise yalnız header dizgesinden çıkaramaz. Bir kurumun geçmişte sertleştirme raporuna ödeme yapması başka programın kabul veya ödeme kuralını belirlemez.

Gelecekte yapılacak yetkili yerel testte sahte veriyle dört gözlem ayrı kaydedilmelidir: düğme görünümü, gönderim girişimi, sunucuda alınan veri ve beklenen işlem sonucu. Bu notta bu sütunlar gerçekleşmiş olarak doldurulmamıştır. Aynı fixture’ın meşru gönderimi korunurken farklı hedefin engellenmesi, yalnız negatif sonucun varlığından daha anlamlı regresyon sağlar.

[Kapak çizimi](https://portswigger.net/cms/images/e8/ff/6719-article-article.png), script oklarını durduran bir kalkanın çevresinden geçen form yolunu anlatır. Çizim okundu; görülen alanlar maskeli ve temsilîdir. Gerçek credential, parola yöneticisi deneyi veya yeni HTTP kanıtı değildir.

## Çözümlü alıştırmalar

1. **Tahmin:** Sadece `default-src 'none'` görülen bir sayfada form hedefi bütünüyle kapatılmış sayılabilir mi?
2. **Hata analizi:** Pasif kontrol “form-action eksik” diyor. Rapor “kullanıcı parolası çalındı” başlığıyla açılıyor. En az üç eksik bağ yaz.
3. **Tasarım:** Yalnız sentetik talep etiketi gönderen yerel bir fixture için yanlış hedef kontrolü ve meşru akış regresyonu tasarla. Gerçek parola kullanmadan hangi gözlemleri ayırırsın?

<details><summary>Gerekçeli çözümler</summary>

1. Hayır; ilgili fallback yoktur. Yine de başka politika/uygulama kontrolleri bulunabilir. Tek header parçası hem tam güvence hem tam etkisizlik için yetersizdir.
2. HTML’nin etkilenebilirliği, gönderim hedefinin gerçekten değişmesi, verinin forma bağlanması, etkileşimin gönderimi başlatması ve verinin alıcıya ulaşması ayrı eksik bağlardır. Bunlardan hiçbirini pasif header sinyali tamamlamaz.
3. Sabit `talep-42` etiketli meşru gönderimin hedefte alınması pozitif kontrol olur. Aynı görünümde yalnız hedef kararı değiştirilince beklenen ret, negatif kontroldür. Düğmenin görünmesi, tarayıcı gönderim girişimi ve alıcı kaydı ayrı gözlemlenir; bunlar uygulama kusurunu anlamaya yeterli olacak biçimde tutulur. Bu tasarım burada çalıştırılmadığı için sonuç satırları boştur.

</details>

## İlgili öğrenme hattı

[Nonce ve DOM güveni](ps-rab0256e82f62.md) izinli kodun davranışını; [CSS koşulları](ps-red97a490cfe8.md) style etkisinin ön koşullarını işler. [AP09](../uygulamalar/ps-ap09.md) küçük model ile araştırma kaynağını ayırmayı öğretir; bu form akışı için yeni deney yapıldığı anlamına gelmez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/using-form-hijacking-to-bypass-csp)
- [www.w3.org](https://www.w3.org/TR/CSP3/)
- [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html)
- [portswigger.net](https://portswigger.net/cms/images/e8/ff/6719-article-article.png)
