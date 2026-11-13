---
id: ps-b37
title: Organizer içinde snapshot kökenini ve çalışma durumunu korumak
tur: ders
seviye: orta
on_kosullar:
- B09
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/organizer
- https://portswigger.net/burp/documentation/desktop/tools/organizer/annotate
- https://portswigger.net/burp/documentation/desktop/tools/organizer/filter
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B09](ps-b09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Organizer içinde snapshot kökenini ve çalışma durumunu korumak

## Hedef ve ön koşul

[B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) ve [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) sonrasında ilginç mesajları yeniden bulabileceğin bir inceleme kaydı kur. Organizer'ın temel toplama ve not işlemleri Professional ve Community'dedir. Koleksiyon paylaşımı ayrı Professional özelliğidir; sonraki derste ele alınır. Bu derste yalnız sentetik kanıt düzeni tasarlanır.

## Snapshot yeni bir istek değildir

Organizer'a gönderilen öğeler request ve response'un salt okunur kopyalarıdır; gelen not ve renk işaretleri de taşınır. Tool sütunu mesajın özgün üretici aracını gösterir, son aktarma noktasını değil. [Mesaj toplama](https://portswigger.net/burp/documentation/desktop/tools/organizer#sending-messages-to-organizer). Bu ayrım, Logger üzerinden gelen bir öğenin ağda Logger tarafından üretildiği yanılgısını önler.

Özgün senaryoda Repeater'da R1 isteğini ve yanıtını görüp Organizer'a O1 olarak kaydetmiş olalım. Sonradan Repeater metnini düzenlemek O1'in gözlem zamanı ve anlamını yeni deneye dönüştürmez. Yeni gözlem gerekiyorsa ayrı kayıt ve ayrı etiket gerekir. Kopya oluşturmak da ikinci bağımsız sunucu gözlemi değildir; aynı olayın başka düzenleme alanında tutulmasıdır.

## İş durumu kanıt durumu değildir

Organizer New, In progress, Postponed, Done ve Ignored gibi çalışma etiketleri sunar. Not ve renk, bağlamı hatırlatır. [Annotation](https://portswigger.net/burp/documentation/desktop/tools/organizer/annotate). Done seçmek “zafiyet bağımsız doğrulandı” anlamına gelmez; analistin o öğeyle planladığı işin bittiğini ifade eder. Kendi notumuzda hangi işin bittiğini yazmamız gerekir.

| Öğe | Organizer işi | Kanıtın anlamı | Sonraki eylem |
|---|---|---|---|
| O1 | Done | Temel yanıt kaydedildi | Karşı kontrol bekleniyor |
| O2 | In progress | Tek beklenmeyen fark | Alternatif açıklama açık |
| O3 | Ignored | Aynı olayın kopyası | Kaynağa O1 ile bağlandı |

Bu özgün tablo, iş akışı ile güvenlik iddiasını iki ayrı sütunda tutar. Böylece çok sayıda Done satırı, çok sayıda doğrulanmış bulgu gibi raporlanmaz. Ignored da kaydın yanlış olduğunu zorunlu kılmaz; tekrar veya amaç dışı olabilir.

## Filtre eksik kayıt yanılsaması yaratabilir

Organizer filtresi yalnız görüntüyü değiştirir; gizlediği öğeleri silmez. Aynı filtre inbox ile collections arasında geçişte de uygulanır. [Filtre](https://portswigger.net/burp/documentation/desktop/tools/organizer/filter). Örneğin yalnız In progress gösterirken başka koleksiyona geçince boş tablo görmek, o koleksiyonda hiç öğe bulunmadığını kanıtlamaz.

Kontrol tasarımında önce aktif filtre ve seçili koleksiyon kaydedilir. Aranan öğe yoksa filtre koşulları tek tek değerlendirilir; silinme varsayımıyla başka kaynakları çoğaltmaya başlanmaz. Yalnız response içerenleri gösteren filtre, yanıt alınamayan önemli bir hata kaydını görünmez kılabilir. Görsel temizlik ile test kapsamının tamamlığı aynı hedef değildir.

## Kısa not yeniden düşünme maliyetini azaltır

Sentetik bir not şöyle kurulabilir: “Okuyucu A, nesne B, geçerli session; 403 gözlendi. O1 temel kayıt. Tek değişen nesne kimliği. İşlev etkisi gösterilmedi.” Bu metin sonuç, bağlam, kontrol ve sınırı taşır. “İlginç” kelimesi ise neden geri dönüleceğini söylemez. Gerçek credential veya cookie değerlerini serbest not alanında tekrar etmek, aynı sırrın gereksiz ikinci kopyasını yaratır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Organizer öğesinde Tool=Repeater, aktarma Logger'dan yapıldı. Çelişki mi? Hayır; Tool özgün üreticiyi korur.
2. Yeni koleksiyon boş göründü. İlk kontrol ne? Seçili koleksiyonla birlikte aktif filtre; gizli öğeler silinmiş sayılmaz.
3. O2 için Done seçmeden bir kapanış notu yaz. Örnek: “Fark header sırasından kaynaklanıyor; işlev farkı yok; ham kayıt ve karşılaştırma O1'e bağlı.” Böylece tamamlanan işin kapsamı açık olur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Organizer](https://portswigger.net/burp/documentation/desktop/tools/organizer)
- [Annotating Organizer items](https://portswigger.net/burp/documentation/desktop/tools/organizer/annotate)
- [Filtering Burp Organizer](https://portswigger.net/burp/documentation/desktop/tools/organizer/filter)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/organizer)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/organizer/annotate)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/organizer/filter)
