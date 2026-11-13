---
id: ps-r24bdeddcac05
title: Yanıt dönüşümünde güvenlik kontrollerinin temsil sözleşmesi
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF02
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/when-security-features-collide
- https://developer.chrome.com/blog/chrome-78-deps-rems/
- https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/
- https://portswigger.net/cms/images/21/23/3039a5366769-article-when-security-features-collide-article.png
- https://portswigger.net/cms/images/migration/blog/whensecurityfeaturescollide-diagram.png
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Yanıt dönüşümünde güvenlik kontrollerinin temsil sözleşmesi

## Araştırma katkısı ve gerekli başlangıç koşulu

James Kettle'ın 6 Ekim 2017'de yayımlanan, 2 Ekim 2023'te güncellenen [araştırması](https://portswigger.net/research/when-security-features-collide), bir güvenlik özelliğinin yanıtı değiştirmesinin başka bir kontrolün varsayımını bozabildiğini gösterir. Vaka Cloudflare e-posta gizleme dönüşümü ile dönemin browser XSS filtreleri ve WAF değerlendirmeleri arasındadır. Kaynakta bir karakter dönüşümü ve ardından bağlam anlaşmazlığına dayanan varyant ele alınır. Anlatılan etki için başlangıçtaki uygulama XSS koşulu önemlidir; her güvenli sayfada yeni açık oluştuğu sonucu çıkarılmaz.

Bütün HTML gövdesi, kapak ve teknik şema doğrudan okundu. Bağlı sosyal gönderiler, demo ve diğer yazılar okunmuş veya çalıştırılmış sayılmadı. Teknik şema renklerle dört farklı bileşenin rolünü ayırıyor; kapak ise açıklayıcı çizimdir. Yeni hedef trafiği, Cloudflare ayar değişikliği veya browser deneyi yoktur.

## Kontrolün gördüğü temsil ile tüketicinin gördüğü temsil

Özgün düşünce modelinde bir içerik geçidi `x` girdisini denetlesin; ardından bir biçim dönüştürücü `T` uygulansın ve son bileşen `T(x)` değerini yorumlasın. Denetimin “uygun” dediği şey `x` ise bu kararın `T(x)` için de geçerli olduğunu ayrıca göstermek gerekir. Dönüşüm sırf güvenlik amacıyla yazıldığı için bu özellik kendiliğinden sağlanmaz.

Zararsız kâğıt örneğinde son tüketici boşlukla ayrılmış en fazla bir etiket kabul etsin. Geçit, `blue/red` metninde boşluk görmediği için tek etiket kararı veriyor. Sonraki görüntüleme dönüştürücüsü eğik çizgiyi boşluk yaparsa tüketici iki etiket görür. Bu örnek HTML veya XSS modeli değildir; kontrol anındaki sözleşmenin sonraki dönüşümle bozulmasını yalıtır. Çalıştırılmış test değil, elle izlenebilir bir karşı örnektir.

İnceleme günlüğünde yalnız ilk girdiyi tutmak yeterli olmaz. Girdi, kontrol sonucu, dönüştürülmüş çıktı ve son yorum ayrı alanlar olarak kaydedilmelidir. Aksi halde son aşamanın gördüğü karakterleri ilk bileşenin de gördüğü varsayılır. Hatanın hangi bileşende olduğu anlaşılmadan yalnız bir ürün adını “bypass edildi” diye raporlamak nedensellik zincirini gizler.

## Teknik şema: dört rolü tek ürün hatasına indirgememek

Doğrudan görülen şemada mavi bölüm HTML bağlamını farklı yorumlayan e-posta gizleme parserını, sarı bölüm dönemin Edge filtresinin karşılaştırmasını, turuncu bölüm Chrome filtresi tarafını, yeşil bölüm WAF'a sunulan gösterimi ayırıyor. Şema, parçaların aynı metinde farklı amaçlar taşıdığını öğretir; burada payload dizisi yeniden yayımlanmıyor. Resimdeki kod bir ölçüm kaydı değil, yazarın tarihsel mekanizma açıklamasıdır.

İki farklı ders çıkarabiliriz. İlkinde karakter dönüşümü, daha önce geçersiz veya farklı sınıflandırılmış sözdizimine yeni anlam kazandırabilir. İkincisinde parserlar aynı karakterleri farklı belge bağlamlarına yerleştirebilir; birinin “görünür e-posta” saydığı bölge diğerinin başka dildeki metni olabilir. İkinci durum yalnız tek bir karakteri yasaklamakla açıklanamaz. Bağlamı anlamayan string düzenleme, ilk varyant için yapılan dar düzeltmeden sonra da yanlış yerde dönüşüm yapabilir.

Bu ayrımı öğretmek için iki kontrol önerilir: dönüşümü kapatıp aynı son tüketiciye giden temsil farkını incelemek ve dönüşümü açık tutup yalnız bağlamı değiştirmek. Bunlar bu derste uygulanmadı. Bir üretim özelliğini rastgele kapatmak önerilmiyor; kontrollü geliştirme fixture'ında neden analizi için değişkenlerin nasıl ayrılacağı anlatılıyor.

## Güncel belgeler tarihsel sonucun yerine geçmez

[Cloudflare'ın güncel belgesi](https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/#how-it-works), gizlemenin HTML içindeki e-posta gösterimini dönüştürdüğünü ve istemci scriptinin görünür değeri geri getirdiğini anlatır. Aynı belge belirli element/attribute ve içerik türü istisnalarını açıklar. Bu seçili okuma, dönüşüm özelliğinin güncel sözleşmesine bağlam sağlar; 2017'deki her kusurun giderildiğine ilişkin bağımsız regresyon testi değildir. Belgeyi okumak herhangi bir sitenin o özelliği etkin kullandığını da kanıtlamaz.

[Chrome 78 değişiklik kaydı](https://developer.chrome.com/blog/chrome-78-deps-rems/#xss_auditor), XSS Auditor'ın kaldırıldığını belirtir. Dolayısıyla makaledeki eski browser filtresi davranışını güncel Chrome'da bulunan bir savunma katmanı gibi öğretmek yanlıştır. Browser filtresinin varlığına dayanan eski deney ile uygulamanın bugün uyguladığı çıktı kodlama, güvenli DOM API'si ve CSP farklı mekanizmalardır.

E-posta gizleme özelliğinin amacı adreslerin kolay toplanmasını zorlaştırmaktır. Bu amaç XSS temizliğiyle aynı sözleşme değildir. Dönüştürücüye HTML güvenlik filtresi rolü yüklemek veya WAF'ı tek başına uygulamanın çıktı güvenliği yerine koymak sorumluluk boşluğu oluşturur. Ürünün amacı ile zincirde fiilen aldığı yetki ayrı yazılmalıdır.

## Bileşenlerin birleşiminde korunacak özellik

Özgün tasarım hedefimiz şu olabilir: “Kullanıcı verisi, bütün izinli dönüşümlerden sonra da yalnız hedef bağlamın verisi olarak kalır.” Bunun sınanması için dönüşümler açıkça sıralanır; son tüketiciye yakın noktada bağlama uygun üretim kullanılır. Ham metni defalarca HTML'ye dönüştürmek yerine yapılandırılmış veriyi son render adımına kadar korumak incelemeyi kolaylaştırır.

Sadece kontrolü sona taşımak da tek başına evrensel reçete değildir. Kontrolden sonra başka DOM mutasyonu varsa yeni bir son aşama oluşur. Sıralama kadar, sonraki bileşenlerin hangi özellikleri koruması gerektiği de sözleşmeye bağlanmalıdır. Bir dönüşümün izinli metni bozması kullanılabilirlik hatası; veri alanına yeni yorumlayıcı yetkisi taşıması ise farklı bir güvenlik etkisidir. İkisini tek bir “beklenmedik çıktı” sayacında birleştirmemek gerekir.

[AP09](../uygulamalar/ps-ap09.md) temsil farkına ilişkin dar modelleri, hipotez ve düzeltme kanıtı olarak etiketlemeyi öğretir. Bu modeller Cloudflare'ın gerçek parserını veya tarihsel browser filtresini uygulamaz. Modelin geçmesi, burada anlatılan ürün zincirinin güvenli olduğunu göstermeyecektir.

## Atıf, düzeltme kapsamı ve yanlış pozitifler

Kaynak, başka araştırmacıların farklı varyantlarını ayrı atıflarla aktarır; bunları James Kettle'ın yaptığı bütün deneyler gibi birleştirmemek gerekir. Sonuç bölümündeki kısa düzeltme süresi Masato'nun ayrı bulgusuna ilişkindir. Her varyantın aynı anda, aynı kod değişikliğiyle giderildiği veya güncel bütün ürün sürümlerinde test edildiği çıkarılamaz.

Özgün incelemede şu zincir tamamlanmadan doğrulanmış etki denmez: uygulamada kontrol edilebilir veri, gerçekten uygulanan dönüşüm, son tüketicinin farklı yorumu ve ilgili güvenlik özelliğinin ihlali. Örneğin e-posta adresinin maskelenmesi veya HTML'nin biçim değiştirmesi tek başına XSS değildir. Bir WAF hata sayfasının kaybolması da kod yürütme veya yetkisiz veri erişimi kanıtlamaz.

Regresyon planı en az bir izinli içerik, dönüşümden etkilenmeyen negatif kontrol ve önceki karşı örneğin düzeltilmiş beklentisini içermelidir. Kabul ölçütü yalnız “eski metin reddediliyor” olursa filtre dar bir imzayı öğrenmiş olabilir. Daha güçlü ölçüt, izinli dönüşümlerin veri/kod sınırını korumasıdır. Burada bu ölçüt için yeni test yazılmadı; ders kaynak ve muhakeme düzeyindedir.

## Çözümlü alıştırmalar

1. **Tahmin:** Bir dönüşümün güvenlik amacı taşıması, önceki bütün kontrollerin kararını koruduğunu gösterir mi?
2. **Hata bulma:** 2017'deki XSS Auditor ekranı güncel Chrome'da aynı koruma katmanının bulunduğunu kanıtlamak için kullanılıyor. Hangi kaynak ve zaman sınırı ihlal edildi?
3. **Tasarım:** `blue/red` kâğıt modelinde bir düzeltme ve üç regresyon beklentisi yaz; sonra modelin HTML açığını neden kanıtlamadığını açıkla.

<details><summary>Gerekçeli çözümler</summary>

1. Hayır. Amaç ile dönüşümün koruduğu özellik ayrı kavramlardır. İlk kontrolün karar verdiği temsil değişmişse koruma ayrıca gösterilmelidir.
2. Tarihsel deney güncel ürün garantisine taşınmıştır. Chrome 78 resmî kaydı kaldırılmayı bildirir. Eski ekran kendi bağlamında yararlıdır, bugünün katman envanteri değildir.
3. Son tüketicinin sözleşmesini dönüştürülmüş değere uygulamak bu dar modelde düzeltmedir. `blue` korunmalı, `blue/red` iki etiket ürettiğinde reddedilmeli, boş veya gereğinden fazla etiketli sonuç açık hata vermelidir. Ancak model HTML ağaç kurma, script derleme, browser politikası veya gerçek e-posta gizleme algoritmasını içermez. Dolayısıyla gösterdiği şey kontrol–dönüşüm sırası problemidir; ürünün gerçek açığı değildir.

</details>

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/when-security-features-collide)
- [developer.chrome.com](https://developer.chrome.com/blog/chrome-78-deps-rems/)
- [developers.cloudflare.com](https://developers.cloudflare.com/waf/tools/scrape-shield/email-address-obfuscation/)
- [portswigger.net](https://portswigger.net/cms/images/21/23/3039a5366769-article-when-security-features-collide-article.png)
- [portswigger.net](https://portswigger.net/cms/images/migration/blog/whensecurityfeaturescollide-diagram.png)
