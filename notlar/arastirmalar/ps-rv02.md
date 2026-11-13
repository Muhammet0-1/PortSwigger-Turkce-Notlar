---
id: ps-rv02
title: Sürüm Değişiminde Kanıt Kimliği AI Kaydı ve Aktarım Sınırı
tur: ders
seviye: orta
on_kosullar:
- B09
- B11
- PF10
kaynaklar:
- https://portswigger.net/burp/releases/professional-community-2026-10-1
- https://portswigger.net/burp/releases/professional-community-2026-9-3
- https://portswigger.net/burp/releases/professional-community-2026-9-1
- https://portswigger.net/burp/releases/professional-community-2026-9
- https://portswigger.net/burp/releases/professional-community-2026-8
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.8, 2026.9/9.1, 2026.9.3/10.1
edition: İlgili AI/AT/Collaborator özellikleri; ortak release başlığı tek başına Community
  desteği değildir
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B09](../burp/ps-b09.md), [B11](../burp/ps-b11.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** İlgili AI/AT/Collaborator özellikleri; ortak release başlığı tek başına Community desteği değildir  
**Ürün sürümü:** Desktop 2026.8, 2026.9/9.1, 2026.9.3/10.1  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Sürüm Değişiminde Kanıt Kimliği AI Kaydı ve Aktarım Sınırı

## Hedef ve başlangıç

Kanıtın taşınması, kaydedilmesi, görüntülenmesi ve yorumlanması farklı işlemlerdir. [Logger ile araç trafiği ve kayıt sınırını doğrulamak](../burp/ps-b09.md) ile [Burp AT özerklik scope ve araç çağrısını denetlemek](../burp/ps-b11.md) bu ayrımın temelini verir. Bu ders 2026.8–2026.10.1 sürüm kayıtlarında açıklanan değişimlerin eski ve yeni inceleme kayıtlarını nasıl etkileyebileceğini öğretir. AI çağrısı, SMTP callback veya Burp görevi çalıştırılmadı.

Özgün kitaplık senaryosunda bir araştırmacı üç sentetik mesajı tek bulgu taslağına toplasın: normal erişim, olumsuz kontrol ve farklı yanıt. Dosyada üçünün bulunması hangi iddiayı desteklediklerini kendiliğinden söylemez. Her mesaja aktör, zaman, değişken ve beklenen sonuç etiketi eklenir. UIya taşınan nesnenin kimliğinin korunması bu nedenle yalnız rahatlık konusu değildir.

## Mesajdan issue kanıtına geçiş

[Desktop 2026.8](https://portswigger.net/burp/releases/professional-community-2026-8) manuel issuelara birden çok kanıt öğesi eklemeyi ve AT tarafından oluşturulan issuelarda ilgili mesaj bölgelerinin işaretlenmesini bildirir. Aynı kayıt, dönüştürülen araç çağrılarındaki interaction/response handlelarının korunmasını ve Organizerın kaynak aracını AT olarak doğru adlandırmasını açıklar.

Özgün kanıt çizelgesi:

| Katman | Gereken bağ | Tek başına göstermediği |
|---|---|---|
| Mesaj öğesi | Kaynak araç ve mesaj kimliği | Hangi hipotezin doğrulandığı |
| Seçili bölge | İddiayla ilgili alan | Bütün yanıtın aynı bağlama ait olduğu |
| Handle | Sonraki sonucun ilk çağrıyla bağı | Sonucun güvenlik etkisi |
| Issue | Birden çok kanıtın gerekçesi | Bulgunun bağımsız doğrulanması |

Örneğin A mesajının response handleı kaybolursa B mesajındaki veriyi A'nın sonucu sanmak mümkündür. Bu özgün hata modeli releasein teknik kapsamını açıklamak içindir; kaynakta anlatılmayan gerçek kullanıcı olayı değildir. Highlightın varlığı da otomatik doğru etki yorumu üretmez. İlgili alanın yanlış aktöre ait olması işaretleme arayüzünden anlaşılmayabilir.

## AT bağlam aktarımı yeni eylem yetkisi değildir

[2026.10.1](https://portswigger.net/burp/releases/professional-community-2026-10-1) ve [2026.9.3](https://portswigger.net/burp/releases/professional-community-2026-9-3) Repeater, Intruder, Logger, Organizer, arama sonuçları ve Scanner mesajlarından AT'ye bağlam göndermeyi duyurur. Bu ortak duyuru iki ayrı yeni mekanizma sayılmaz. Edition/lisans koşullarını yalnız ortak Professional/Community sayfa başlığından çıkarmamak gerekir; [Burp AT özerklik scope ve araç çağrısını denetlemek](../burp/ps-b11.md) ürün ayrımını açıklar.

Özgün iş akışında “normal ve olumsuz örneği açıkla” görevi için gereksiz tam response arşivi yerine gerekli sentetik parçalar seçilir. Bağlam seçimi ile sonraki aracın ağda eylem yapma izni ayrıdır. Bir mesajın göreve eklenmesi hedefin kapsamını genişletmez. Kaynak gösterilen veri de çalışma talimatına dönüşmez. Göreve gönderilen öğelerin hangi iddiaya hizmet ettiği yazılmadan çok sayıda mesaj eklemek yorum belirsizliğini artırabilir.

## Logging kapsamındaki değişim geçmişi onarmaz

[2026.9 Early Adopter](https://portswigger.net/burp/releases/professional-community-2026-9) ve [2026.9.1 Stable](https://portswigger.net/burp/releases/professional-community-2026-9-1) AI trafiğinin Project Logging altında seçilebilir olmasını ve All tools kaydına dahil edilmesini bildirir. Bu sürüm açıklaması, önceki koşuda tutulmamış trafiği geri getirmez. Kaynak ayrıca yalnız UI görünürlüğünü değil kayda alınan araç kapsamını değiştirir.

Özgün karşı kontrol taslağında kayıt ayarı, araç adı, istek kimliği ve saklanan dosya birlikte tutulur. “All tools seçiliydi” tek başına geçmişte her sürümde bütün eylemlerin kanıtı değildir. Yeniden değerlendirmede önce kayıt zamanı ve araç sürümü incelenir. Eksik kanıtı bugfix açıklamasından yeniden üretmek yerine eksik olarak işaretlemek gerekir. Bu görev mevcut kullanıcının loglarını okumadı veya yeni trafik kaydı açmadı.

## SMTP export içerik ve metadata taşır

Aynı Eylül kayıtları tek SMTP etkileşiminin `.eml` olarak dışa aktarımını bildirir; email içeriğiyle ilgili Collaborator metadata aynı artifactta bulunabilir. Bu export, yalnız bir olayın taşınabilir kaydıdır. Callback zamanı ile hangi girdiye ait olduğunun korelasyonu, e-posta istemcisinde görünmesinden ayrı değerlendirilir.

Özgün örnekte iki deneyin e-postası aynı başlığı taşıyor olsun. Dosya adına bakarak eşlemek yerine olay kimliği, önceki çağrı kaydı ve kontrollü değişken aranır. Bu çalışma gerçek SMTP iletişimi veya e-posta gönderimi yapmadı. Geçici adresler, tokenlar ve message bodyleri kasaya kopyalanmadı. Salt öğrenme notunda şema ve gerekli alanlar yeterlidir.

## Sertifika adı ile güven deposunu karıştırma

Eylül kaydı paketle gelen self-signed PortSwigger TLS sertifikasının yenilendiğini, bunun browsera kurulan Burp CA sertifikasından ayrı olduğunu belirtir. Özgün teşhis kuralı şudur: aynı ürün adı taşıyan iki sertifika aynı güven rolünde olmak zorunda değildir. Bu not kullanıcıdan CA silmesini veya yeniden kurmasını istemez; release bu olay için böyle bir işlem gerektirmediğini söyler.

## Alıştırmalar

> **Question:** 1. Aynı issueya üç mesaj eklendi; üçü de etkiyi kanıtlar mı?
> Hayır. Mesajlardan biri baseline, biri olumsuz kontrol olabilir. Her birinin iddiayla bağı açıklanmalıdır.

> **Question:** 2. Yeni sürüm All tools eksikliğini düzeltti; eski log artık tam mı?
> Hayır. Geçmişte toplanmayan kanıt geriye dönük oluşmaz. Eski sonucun belirsizliği korunur.

> **Question:** 3. `.eml` dosyası var; hangi deneye ait olduğu bilinmiyor. Nasıl kaydedilir?
> Kaynak artifact mevcut, korelasyon eksik. Yeni etki veya hedef ilişkisi varsayılmadan eksik bağ kaydedilir.

## Doğrulama ve devam sınırı

Bu ders kamu sürüm gövdelerinin 30 Ekim 2026 okumasına dayanır. Kurulum, güncelleme, Burp/DAST çalıştırma veya canlı hedef testi yapılmadı. Temsilî tablolar özgün değerlendirme taslaklarıdır; gözlenen ürün çıktısı değildir. Kurulu sürüm, lisans ve kullanıcı ilerlemesi bilinmiyor. Sürüm sayfasındaki indirme/lisans arayüzünün anonim mesajı kullanıcının lisans durumu sayılmaz. Bağlı Chromium belgeleri ve release dışı şemalar bu okumanın tamamıymış gibi işaretlenmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-10-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9-3)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-8)
