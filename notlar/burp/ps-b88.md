---
id: ps-b88
title: DAST Jira bağlantısında hesap yetkisi ve ticket şemasını ayırmak
tur: ders
seviye: orta
on_kosullar:
- B49
- B54
- B82
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B49](ps-b49.md), [B54](ps-b54.md), [B82](ps-b82.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST Jira bağlantısında hesap yetkisi ve ticket şemasını ayırmak

## Hedef ve ön koşul

[B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) ve [B54 - DAST issue durumunda insan kararı kural kapsamı ve geri alma](ps-b54.md) sonrasında “Jira bağlandı” sonucunu proje erişimi, alan uyumu ve issue doğruluğundan ayır. Ders DAST Cloud/Self-hosted belge koşullarını karşılaştırır. Gerçek Jira hesabı, token veya ticket oluşturulmadı. Buradaki ekip ve proje adları özgün sentetik etiketlerdir.

## Dağıtım modeli bağlantı koşulunu değiştirir

DAST Cloud için Jira Cloud ve *.atlassian.com hosting koşulu belirtilir; Self-hosted Jira Cloud veya Data Center kullanabilir. Belgedeki Data Center destek aralığı 8.4.1–10.x'tir. SaaS CA imzalı sertifika ister; standard/Kubernetes on-premise kendi imzalı sertifikayı da yönetebilir. [Destek ve sertifikalar](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira#supported-versions-of-jira).

Bu tablo kullanıcının sisteminde doğrulanmış uyumluluk listesi değildir. Özgün örneğimizde ekip tarayıcısı şirket Jira'sını açabiliyor, DAST ise farklı dağıtımda çalışıyor olsun. Tarayıcı erişimi DAST'ın aynı ağ yoluna veya sertifika güvenine sahip olduğunu göstermez. Soruyu üçe böl: doğru ürün/deployment eşleşmesi var mı, bağlantı doğru adrese ulaşıyor mu, o bağlantının kimliği ve güveni uygun mu? Bunlardan önce “ticket alanı bozuk” teşhisine geçmek erken olur.

## Entegrasyon kimliği proje görünürlüğünü taşır

Jira'da ticket açma izni olan projeler bağlantı kullanıcısı üzerinden DAST'a sunulur; belge ayrı kullanıcı önerir. Cloud için e-posta/API token, Data Center için kullanıcı/parola akışı anlatılır. [Hesap ve bağlantı](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira#create-a-new-jira-user-recommended).

Özgün modelde destek hesabı Kütüphane ve Finans projelerinde yazabiliyor, eğitim entegrasyonu yalnız Kütüphane'yi kullanacak olsun. Hesabın görünen adını “eğitim” yapmak erişim kümesini daraltmaz. Kimliğin gerçekten hangi projeleri gördüğü, DAST'ta hangi ticket kuralının sunulduğu ve inceleyen kişinin hangi site sonucuna eriştiği ayrı sütunlarda tutulur.

Bu modelde bağlantı credential'ı taranan uygulamanın login'i değildir. Hedef uygulama kimliği sonuç üretir; entegrasyon kimliği bu sonucu başka iş sistemine taşır. İki kimliği aynı kayıt alanında birleştirmek bir sonraki hata incelemesinde yanlış credential'ın yenilenmesine neden olabilir. B82'deki kimlik amacı ayrımı burada başka bir entegrasyon sınırına uygulanır.

## Ticket tipi ve zorunlu alanlar ikinci sözleşmedir

Manual kural proje/ticket tipi ve gerektiğinde parent seçer. Desteklenen custom alan türleri metin, sayı, tekli ve çoklu seçimdir; başka zorunlu tür ticket üretimini engeller. Farklı ticket tipleri ayrı kurallarla sunulur. [Alan sözleşmesi](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira#adding-custom-ticket-fields).

Özgün vaka: normal görev tipi bir takım etiketi istiyor; farklı tip bir özel nesne alanını zorunlu kılıyor. İlk tipin başarılı olması ikinci tipin şemasını sınamaz. Bir bağlantının kurulması da ticket payload'ının her proje için kabul edileceğini göstermez. İnceleme tablosu aşağıdaki gibi hazırlanabilir; değerler ürün üzerinde denenmedi.

| Model satırı | Bağlantı | Ticket beklentisi | Eksik kanıt |
|---|---|---|---|
| Kütüphane / Görev | Doğru kullanıcı | Takım etiketi ve açıklama | Alanların gerçekten kabul edilmesi |
| Kütüphane / Alt görev | Aynı bağlantı | Parent ilişkisi | Parent ve tip uyumu |
| Başka proje / Görev | Aynı credential | Ayrı erişim kararı | Proje yetkisi ve kural görünürlüğü |

Bir alana sabit “güvenlik” metnini koymak çoğu zaman yönlendirme niyetini ifade eder; analizin teknik niteliğini doğrulamaz. Başlık ve etiketlerle kanıtın kendisini karıştırma. Ön koşul B54 issue'nun insan/scanner durumunu açıklamıştı; burada yeni katman bu sonucun dış sistemin veri şemasına aktarılmasıdır.

## Hatanın hangi aşamada olduğunu kaydet

Özgün hata sırası bağlantı kurulamadı, proje görünmedi, tip seçilemedi, zorunlu alan reddedildi, kayıt oluştu şeklinde ayrılabilir. Bunlar DAST'ın kesin hata kodları değil, öğrenme için bir teşhis modelidir. Her adımın girdisini bilmek sonraki hatayı daha küçük bir varsayıma indirir. “Jira'da kayıt yok” cümlesi hangi aşamanın tamamlandığını söylemez.

Kayıt oluştuğunda iş bitmiş sayılmaz: doğru projeye mi gitti, doğru issue ile mi ilişkili, alıcı gerekli bağlamı görebiliyor mu? Bunlar B90'da ele alınır. Bu nottan bir bağlantının veya gerçek kullanıcı izinlerinin doğrulandığı sonucu çıkmaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Ekip tarayıcısı Jira'yı açıyor; DAST bağlantısı da kesin çalışır mı? Hayır. Kaynak bileşen, deployment ve güven koşulları aynı olmak zorunda değildir.
2. Aynı proje için iki ticket tipi var. Tek tip başarısı diğerini kanıtlar mı? Hayır; zorunlu alan ve parent sözleşmeleri farklı olabilir.
3. Model tablosuna yanlış proje görünen bir satır ekle. İlk kontrol ne olur? Bağlantı kullanıcısının proje erişimi ve yayımlanan kural eşlemesi; scanner'ın vulnerability sonucunu yeniden yorumlamak bu hatayı açıklamaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Integrating Burp Suite DAST with issue tracking platforms](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms)
- [Integrating Burp Suite DAST with Jira](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-jira)
