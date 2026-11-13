---
id: ps-b32
title: Public ve private Collaborator için veri ve polling sınırları
tur: ders
seviye: orta
on_kosullar:
- B30
- B16
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/collaborator/server
- https://portswigger.net/burp/documentation/collaborator/server/security
- https://portswigger.net/burp/documentation/desktop/settings/project/collaborator
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B30](ps-b30.md), [B16](ps-b16.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Public ve private Collaborator için veri ve polling sınırları

## Hedef ve ön koşul

[B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](ps-b30.md) ve [B16 - TLS sertifika rollerini ve güven deposunu ayırmak](ps-b16.md) sonrasında servis seçiminin veri kontrolü, kullanılabilirlik ve sonuç erişimini nasıl değiştirdiğini açıkla. Professional/DAST genel sunucu belgeleri kullanıldı; ayar adları Professional'a aittir. Bu not bir sunucu kurulum rehberi veya kurulmuş altyapı raporu değildir.

## Public private ve kapalı seçenekleri

Public Collaborator ortak servistir ve varsayılan seçenektir; kullanılabilirlik garantisi verilmez. Private kurulum işletim sorumluluğunu kullanıcıya taşır. Collaborator'ı kapatmak ilgili kabiliyetleri kaldırır. [Server seçimi](https://portswigger.net/burp/documentation/collaborator/server#private-or-public-server).

Özgün karar örneğinde eğitim ağı internetten izoledir. Public servisten yanıt beklemek yanlış beklentidir; private seçeneğin varlığı ise kendiliğinden DNS, TLS, rota ve güvenli polling yapılandırması sağlamaz. “Kendi sunucumuz” cümlesi veri yaşam döngüsü ve erişim kontrolü tasarımının yerine geçmez. Bu unsurlar ayrı derslerin ve yetkili işletim planının konusudur.

## Saklanmayan veri ile gelebilen veri

Belge hedefe gönderilen asıl request'in Collaborator'da saklanmadığını, ancak etkileşimle uygulamaya özgü veri gelebileceğini belirtir. Private etkileşimler geçici process belleğinde; public etkileşimler şifreli Redis kaydında tutulur. Alınan veya eskimiş kayıtlar temizlenir. [Data storage](https://portswigger.net/burp/documentation/collaborator/server/security#data-storage).

Bu yüzden “asıl request saklanmıyor” cümlesi “hiç hassas veri gelmez” anlamına gelmez. Özgün karşıörnekte bildirim e-postasının gövdesi hesap bilgisini taşıyabilir. Eğitim hedefi yalnız dış etkileşimin varlığını anlamakken gerçek hesap verisini bu kanala yönlendirmek gereksizdir. Sentetik işaret ve hesap verisi ayrımı öğrenme hedefini korur.

## Sonuç erişiminin dayanağı ve istisnası

Polling, payload kimliğinden ayrı bir secret'a dayanır; varsayılan aktarım HTTPS'tir. Kimliği bilmek normal akışta sonucu sorgulama yetkisiyle aynı değildir. Ama aynı e-posta iki istemciye ait kimlik içerirse her iki istemci mesajı alabilir; resmî belge public Collaborator e-posta adresiyle siteye kaydolmayı bu nedenle önermiyor. [Data retrieval ve email](https://portswigger.net/burp/documentation/collaborator/server/security).

Özgün düşünce deneyinde mesaj alıcısının işareti X, saldırgan kontrollü açıklama alanının işareti Y olsun. Tek mesajda ikisi birleşirse “yalnız benim ürettiğim işaret var” varsayımı bozulur. Bu örnek herhangi bir mesaj göndermez; veri birleştiren uygulama davranışının erişim modelini etkileyebildiğini gösterir.

## Ayarların ağ katmanı etkisi

Private Server location IP olarak verilirse DNS'e bağlı Collaborator özellikleri kullanılamaz. Polling location ayrı arayüz/port olabilir. Unencrypted HTTP seçimi varsayılan TLS güvencesini kaldırır. Ayarlar user kapsamındadır; project override ile daraltılabilir. [Collaborator settings](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator).

Yanlış ayar örneği: proje A için özel sunucu seçildi sanılırken user ayarı değişmiş, proje B de aynı servisi kullanmaya başlamıştır. İkinci hata: etkileşim IP'si ile polling arayüzü karıştırılmıştır. Bu durumlar “hedefte sorun yok” diye yorumlanamaz; önce yapılandırmanın hangi projeye ve hangi ağ yoluna uygulandığı incelenir.

## Tasarım kaydı ve alıştırmalar

Karar kaydı en az servis türü, erişebilen ağlar, polling yolu, TLS koşulu, veri türü, proje kapsamı ve saklama beklentisini içerir. Kaynak burada belirli bir retention süresi vermediği için sayısal gün/saat garantisi uydurulmaz. Canlı sunucu davranışı ve kullanıcı kurulumu bilinmiyor olarak kalır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Public servis asıl HTTP request'i saklamıyor. E-postada hassas veri gelemez mi? Gelebilir; etkileşim içeriği ayrı veri yoludur.
2. Private location yalnız IP. DNS tabanlı kontroller aynı mı? Hayır; belgede DNS'e bağlı özelliklerin kullanılamayacağı belirtilir.
3. Proje A/B için ayrı ayar matrisi hazırla. User değeri, project override ve gerçek polling adresini yaz; böylece bir proje değişikliğinin diğerine sessiz taşınması görünür olur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Burp Collaborator server](https://portswigger.net/burp/documentation/collaborator/server)
- [Burp Collaborator data security](https://portswigger.net/burp/documentation/collaborator/server/security)
- [Collaborator settings](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/collaborator/server)
- [portswigger.net](https://portswigger.net/burp/documentation/collaborator/server/security)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator)
