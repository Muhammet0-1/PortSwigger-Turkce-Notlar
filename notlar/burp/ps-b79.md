---
id: ps-b79
title: DAST pre scan kontrolünde erişim giriş ve kapsam kanıtını ayırmak
tur: ders
seviye: orta
on_kosullar:
- B48
- B28
- B78
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve Self-hosted pre-scan; hedefe bağlantı kuran özellik burada
  çalıştırılmadı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B48](ps-b48.md), [B28](ps-b28.md), [B78](ps-b78.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve Self-hosted pre-scan; hedefe bağlantı kuran özellik burada çalıştırılmadı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST pre scan kontrolünde erişim giriş ve kapsam kanıtını ayırmak

## Hedef ve ön koşul

[B48 - DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak](ps-b48.md), [B28 - Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](ps-b28.md) ve [B78 - DAST başlangıç URLsi ile etkin tarama kapsamını ayırmak](ps-b78.md) sonrasında pre-scan sonucunun hangi ön koşulu gösterdiğini ve hangi güvenlik iddiasını göstermediğini yaz. Bu özellik pasif bir ayar ekranı değildir: URL bağlantısı kurar, uygulanabiliyorsa recorded login'i çalıştırır ve giriş aşamalarından görüntü alır. [Pre-scan sözleşmesi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check). Bu görevde düğmeye basılmadı, hedefe veya hesaba bağlantı yapılmadı. Kaynak Cloud ve Self-hosted sürümlerini etiketliyor.

## Pre scan bir ön koşul denetimidir

Özgün ders uygulamasında üç durum düşün: worker uygulamanın adresine ulaşamıyor; adrese ulaşıyor fakat giriş başarısız; giriş başarılı fakat arşiv işlevi başka yetki istiyor. Bunları tek “hazır/hazır değil” sütununa sıkıştırmak sonraki tarama sonucunu yanlış yorumlatır. Erişim, oturum ve işlev yetkisi farklı sorulardır.

Bir URL'den yanıt gelmesi bütün endpoint'lerin erişilebilir olduğu anlamına gelmez. Aynı şekilde giriş ekranının yüklenmesi eğitim hesabının başarıyla tanındığını göstermez. Kendi defterimiz URL bağlantısı, beklenen login adımları, oturum doğrulama ölçütü ve erişilmesi planlanan işlevleri ayrı tutar. Sonuncu katman pre-scan'in bütün güvenlik kontrollerini yaptığı varsayımıyla doldurulmaz.

## Connection checks hatanın katmanını daraltır

Connection checks sekmesi URL durumunu gösterir; View response istek/yanıtı incelemeye açar ve hata durumunda öneriler bulunabilir. [Bağlantı kontrolü](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check). Bu veriler bir teşhis başlangıcıdır, otomatik kök neden kanıtı değildir.

Özgün modelde analistin kendi browser'ı sayfayı açarken worker açamasın. Bu iki gözlem çelişmek zorunda değildir; ağ yolu, isim çözümleme, güven deposu ve uygulanan bağlantı ayarları farklı olabilir. B48/B51 bu aktörleri ayırır. “Bende açılıyor” cümlesi worker sonucunu geçersiz kılmaz. Teşhis kaydı erişimi yapan aktörü ve hata katmanını içerir.

Yanıtın varlığı da her zaman beklenen uygulamaya erişim demek değildir. Sentetik örnekte uygulama yerine bir bakım sayfası veya giriş yönlendirmesi dönüyor olabilir. Durum kodu, ilgili içerik ve beklenen kaynak kimliği birlikte değerlendirilir. Kanıtın gösterdiğinden fazlasını çıkarmamak için “URL yanıtı alındı” ile “istenen işlev kullanılabilir” ayrı yazılır.

## Görüntü almak iş akışını bütünüyle doğrulamaz

Pre-scan recorded login sırasında sabit görüntüler sağlar. JSON tabanlı eylemler, giriş etiketi, doğrulama URL'si ve confirmation text düzenlenebilir. [Recorded login yönetimi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check#managing-recorded-logins). Görüntü adımın incelenmesine yardım eder; bütün sonraki oturum ömrünü temsil etmez.

Kendi giriş taslağımızda “Dersler” sözcüğü hem anonim tanıtım sayfasında hem giriş sonrası menüde bulunsun. Yalnız bu metne güvenen bir doğrulama niyeti, yanlış pozitif oturum yorumu üretebilir. Burada ürünün eşleştirme algoritmasını yeniden uygulamıyoruz; seçilen ölçütün gerçekten yalnız başarılı oturuma özgü olup olmadığını sorguluyoruz. Pozitif kontrol girişli sayfa, negatif kontrol aynı işin anonim durumudur.

Etiket değiştirmek de hesap rolünü değiştirmez. “Yönetici girişi” adı verilmiş akış gerçekte öğrenci hesabına giriyorsa resim veya etiket doğru yetki kanıtı değildir. Kayda rol beklentisi ve doğrulama nesnesi ayrı yazılır; gerçek parola veya cookie değeri eğitim notuna taşınmaz.

## Tek başarılı giriş uzun taramanın garantisi değildir

Özgün zaman çizgisinde giriş t0 anında başarılı, oturum t1 anında sona ermiş olsun. Pre-scan'in t0 gözlemi t1 sonrası bütün isteklerin aynı kimlikle gittiğini göstermez. Token yenilemesi, oturum süresi ve uygulama durum geçişleri ayrıca önem taşır. B21/B22'deki geçerlilik ve izleme düşüncesi bu ayrımı tamamlar; buradaki açıklama DAST'ın o masaüstü ayarlarını birebir kullandığı iddiası değildir.

Benzer biçimde bir role ait login'in geçmesi diğer rollerin de hazır olduğu anlamına gelmez. Küçük kontrol matrisi her gerekli aktör için normal başlangıç, anonim/yanlış oturum ve izin verilen örnek işlev sütunlarını ayrı tutar. Bu matris tarama yerine geçmez; taramadan beklenen kapsamın hangi ön koşullara dayandığını anlaşılır yapar.

## Sonucu kanıt düzeyiyle kaydet

Bir örnek rapor cümlesi “Bağlantı kontrolü uygulama URL'sinden yanıt aldı; recorded login'in belirtilen adımı ve ölçütü incelendi; sonraki bütün işlevler için yetki/kapsam doğrulanmadı” olabilir. Bu cümleye gerçek ölçüm yapılmadıkça tamamlandı etiketi verilmez. Buradaki metin yalnız böyle bir kaydın nasıl sınırlanacağını öğretiyor.

Login akışını düzenlemek ileride kullanılacak tarama koşulunu değiştirir. Eski giriş kaydıyla yeni akışın sonucunu birleştirmemek için sürüm, değişiklik gerekçesi ve hangi rolün etkilendiği korunur. Bir sonraki denemede değişen öğe açık olduğunda yanlış başlangıç varsayımını teşhis etmek kolaylaşır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Pre-scan hiçbir hedef trafiği üretmeyen yerel doğrulama mı? Hayır; belge URL bağlantısı ve ilgili giriş akışının çalıştırılmasını anlatır. Bu derste yalnız belgeler okundu.
2. “Dersler” anonim sayfada da var. Bu confirmation text seçimi niçin zayıf? Oturuma özgü değil; olumlu ve olumsuz bağlamları ayıramaz. Girişli/anonim iki fixture beklentisi tasarla.
3. t0 girişi başarılı, t1 oturum süresi doldu. Bütün tarama kimlikli sayılır mı? Hayır. Giriş anı ile tarama boyunca oturumun geçerliliği ayrı kanıttır; zaman ve rol kaydı korunur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Performing a pre-scan check](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/pre-scan-check)
