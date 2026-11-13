---
id: ps-rv09
title: Extension Trafiğinde Yanıt Kökeni Servis Kimliği ve Seçim Sınırı
tur: ders
seviye: orta
on_kosullar:
- E02
- E03
- B09
- RV02
kaynaklar:
- https://portswigger.net/burp/releases/professional-community-2026-4-2
- https://portswigger.net/burp/releases/professional-community-2026-4
- https://portswigger.net/burp/releases/professional-community-2026-3-2
- https://portswigger.net/burp/releases/professional-community-2026-3
- https://portswigger.net/burp/releases/professional-community-edition-2026-2-3
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.2.3 Stable, 2026.3 EA/3.2 Stable, 2026.4 EA/4.2 Stable
edition: Desktop Professional/Community release kayıtları; alt özellik koşulları ayrıca
  değerlendirilir
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E02](../genisletme/ps-e02.md), [E03](../genisletme/ps-e03.md), [B09](../burp/ps-b09.md), [RV02](ps-rv02.md)

**Seviye:** orta  
**Edition:** Desktop Professional/Community release kayıtları; alt özellik koşulları ayrıca değerlendirilir  
**Ürün sürümü:** Desktop 2026.2.3 Stable, 2026.3 EA/3.2 Stable, 2026.4 EA/4.2 Stable  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Extension Trafiğinde Yanıt Kökeni Servis Kimliği ve Seçim Sınırı

## Hedef ve değişim

[Bambda BCheck Java check ve extension arasında seçim yapmak](../genisletme/ps-e02.md) küçük script, check ve extension bağlamlarını; [Montoya başlangıcı Java hedefi ve extension yaşam döngüsü](../genisletme/ps-e03.md) API/derleme/runtime ayrımını açıklar. Bu ders bir extensionın HTTP zincirindeki sonucunu yorumlamayı öğretir. Kaynak API imzası veya çalışan kod vermediğinden yeni bir Montoya çağrısı uydurulmaz.

[Desktop 2026.4](https://portswigger.net/burp/releases/professional-community-2026-4) 23 Nisan Early Adopter, [2026.4.2](https://portswigger.net/burp/releases/professional-community-2026-4-2) 8 Mayıs Stable gövdeleri extensionların isteği durdurmasını veya Burp içinde özel yanıtla tamamlamasını duyurur. İki kaynak aynı mekanizmanın kanal kayıtlarıdır. Önceki yalnız mesaj değiştirme modeline göre yanıtın kökeni artık özellikle önemlidir.

## Yanıtın kaynağı ayrı bir veri alanıdır

Özgün masa başı modelde bir kitaplık isteği üç farklı yola ayrılsın:

```text
Hazırlanmış istek
  ├─ geçiş kararı → ağ taşıması → uzak yanıt
  ├─ durdurma kararı → uzak gönderim yok
  └─ yerel tamamlama → extensionın ürettiği yanıt
```

Bu şekil ürünün callback sırası veya kesin UI durumlarını uygulamaz; duyurulan yetenekten çıkan kanıt ayrımını gösterir. İstek metninin varlığı, ağda gönderim yapıldığı anlamına gelmez. Yanıt gövdesinin varlığı da uzak sunucunun onu ürettiği anlamına gelmez. Kayda gönderim niyeti, uygulanan extension kararı ve yanıt kökeni ayrı yazılır.

Örneğin sentetik `200` yanıtı yerel bir eğitim adaptöründen dönsün. Öğrenci bunu sunucunun kitap kaydını kabul ettiği şeklinde yorumlarsa hiç gerçekleşmeyen uzak işlemi raporlamış olur. Benzer biçimde durdurulan istek için hedef uygulamanın ret verdiğini söylemek yanlıştır; hedefe ulaşma gözlemi yoktur. Bu senaryo çalışan extension veya gerçek hedef çıktısı değildir.

[Logger ile araç trafiği ve kayıt sınırını doğrulamak](../burp/ps-b09.md) araç trafiğinin kaynağını, [Organizer içinde snapshot kökenini ve çalışma durumunu korumak](../burp/ps-b37.md) kopya kanıtın kökenini tamamlar. Bir mesajı başka araca aktarmak bu kökeni değiştirmemelidir. Görsel başarı koduyla işlev etkisini aynı alan içine yazmamak, yerel modelin sonuçlarını gerçek uygulamaya atfetmeyi engeller.

## İstek içeriği ile hedef servis kimliği ayrı

[Desktop 2026.3](https://portswigger.net/burp/releases/professional-community-2026-3) 12 Mart Early Adopter ve [2026.3.2](https://portswigger.net/burp/releases/professional-community-2026-3-2) 8 Nisan Stable gövdeleri, ilişkili HttpService olmadan oluşturulan Montoya isteklerinin ağ işlemlerindeki sessiz başarısızlığını daha açık hataya dönüştürür. Bu kayıt eksik hedefin otomatik tahmin edildiğini veya artık her isteğin gönderilebildiğini söylemez.

Özgün modelimizde mesaj M yalnız yöntem, yol ve alanları; servis S ise bağlantı hedefinin kimliğini temsil eder. M'nin okunabilir oluşu S'nin doğru ve mevcut olduğunu ispatlamaz. Aynı M iki farklı yerel eğitim ortamına gönderilmek üzere hazırlanabilir; hedef seçimi mesaj metnine bakarak tamamlanmış sayılmaz. Model bir API constructor sözleşmesi değildir; kaynakta verilmemiş metod adlarını üretmiyoruz.

İyi bir hata kaydı `M oluşturuldu`, `S ilişkilendirildi`, `gönderim denendi`, `sonuç alındı` alanlarını taşır. İkinci alan eksikken dördüncü alanı hedefin reddi diye doldurmayız. Daha belirgin exception teşhisi iyileştirir; doğru hedefi seçme sorumluluğunu kaldırmaz. [Pasif Metin Atölyesi Montoya Extension Uygulaması](../uygulamalar/ps-ap07.md) yerel/fake testlerin gerçek entegrasyondan neden ayrı tutulduğunu gösterir.

## Filtrelenmiş listede ad ve nesne kimliği

[2026.2.3 Stable](https://portswigger.net/burp/releases/professional-community-edition-2026-2-3) filtrelenmiş extension listesinde yanlış ad gösterimini; Mart kayıtları ise filtreli listeden silerken yanlış extensionın kaldırılmasını düzeltir. İlki bir görünüm hatası, ikincisi seçili nesneye uygulanan eylem hatasıdır. Benzer görünmeleri aynı etkiye sahip olduklarını göstermez.

Özgün üç nesneli tabloda E1, E2, E3 extensionları var; filtre yalnız E2 ve E3ü gösteriyor olsun. Görünür ilk satırın mutlak listede de ilk nesne olduğu varsayılırsa yanlış ilişki kurulabilir. Bu yalnız olası bir öğretim modeli; release gerçek kök nedeni açıklamadığı için ürünün bu index hatasını kullandığını iddia etmiyoruz. Korunacak invariant, seçilen görünüm öğesiyle eylemin gerçek nesne kimliğinin aynı olmasıdır.

Bu örnek gerçek extension silme komutu değildir. Masa başı negatif kontrol, iki benzer adlı kayıt ve dar filtreyle hangi kimliğin seçildiğini açıklamaktır. Yanlış etiketin bulunduğunu bilmek, bütün extension eylemlerinin bozuk olduğunu veya sonraki sürümde her akışın doğrulandığını göstermez.

## Gösterim ve taşıma değişikliklerini karıştırma

Nisan gövdeleri Markdown notları, koleksiyon About alanı ve Organizer'a taşınan response timing gibi metadata yeniliklerini de içerir. Bunlar buradaki HTTP gönderim kararının kanıtı değildir. [Sürüm Değişiminde Kanıt Kimliği AI Kaydı ve Aktarım Sınırı](ps-rv02.md) kanıt kimliğini ve aktarımını açıklar; bir görünüm iyileşmesi yeni bağımsız ağ gözlemi sayılmaz. Kaynak bütün extensionların aynı log veya timing alanını nasıl dolduracağını bu release metninde ayrıntılandırmaz.

## Alıştırmalar

> **Question:** 1. Burp içinde 200 yanıtı var. Uzak sunucuya gidildiği kesin mi?
> Hayır. Yeni extension yeteneği yerel yanıt oluşturabilir. Gönderim kaydı ve yanıt kökeni ayrı kanıt ister.

> **Question:** 2. İstek metni doğru, HttpService yok. Açık hata neyi düzeltiyor?
> Sessiz başarısızlığın teşhisini. Hedefi otomatik seçtiği veya network işleminin başarılı olacağı sonucu çıkmaz.

> **Question:** 3. Filtrede ilk satır E2; temel listede ilk E1. Hangi invariant gerekir?
> Eylem E2'nin gerçek kimliğine bağlı kalmalı; görünür sıra nesne kimliği olarak kullanılmamalı. Bu ürün hatasının doğrulanmış kök nedeni değil, genel kontrol modelidir.

## Okuma ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen resmî release gövdeleri okundu. Kaynağın yayımlanma tarihi ile bu okuma tarihi farklıdır. Bağlı paket, browser notu, API veya kurulum rehberi bu partide okunmuş/çalıştırılmış sayılmadı. Özgün senaryolar açıklama amaçlıdır; runtime deneyi, Burp kurulumu, extension yükleme, tarama veya gerçek login yok. Kullanıcının kurulu sürümü, editionı, lisansı ve hesap durumu bilinmiyor. Anonim indirme ekranının lisans mesajı kullanıcı durumuna aktarılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-3-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-3)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-edition-2026-2-3)
