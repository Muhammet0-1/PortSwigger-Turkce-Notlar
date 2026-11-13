---
id: ps-ap10
title: Bağımsız Kanıttan Sınırlı ve Yeniden Üretilebilir Bulgu Raporuna
tur: uygulama
seviye: orta
on_kosullar:
- AP06
- PF10
kaynaklar:
- https://portswigger.net/web-security/race-conditions
- https://docs.python.org/3.14/library/threading.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı; AP06 kanıtı ve rapor bütünlüğü
  incelendi
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [AP06](ps-ap06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı; AP06 kanıtı ve rapor bütünlüğü incelendi  

# Bağımsız Kanıttan Sınırlı ve Yeniden Üretilebilir Bulgu Raporuna

## Uygulamanın çıktısı

Bu uygulamanın ürünü çalıştırılabilir kod sayısını artırmak değil, bağımsız doğrulanmış küçük bir kusuru inceleyenin tekrar edebileceği bir rapora dönüştürmektir. AP06'nın generator ve Lock uygulamasını yeniden yazmıyoruz. Aynı kanıtı kullanan rapor, manifest ve açıklama birlikte kalır. Okuyucu rapordaki her teknik iddiayı gerçek bir gözlem veya açık kapsam sınırına bağlayabilmelidir.

Tam örnek: AP10R — Yerel kapasite aşımı eğitim raporu (bu derleme dışında). Örnek eğitim amaçlıdır ve dışarıya gönderilmedi. PortSwigger, bir web sitesi veya gerçek rezervasyon ürünü için bulgu iddiası değildir.

## Kurulum ve girdi

Python arka planı AP06 ile aynıdır; yeni paket kurulumu gerekmez. Girdi bir scanner alarmı değildir: kasıtlı hatalı model, modelin açık iş kuralı, bağımsız yeniden üretim, baseline, düzeltme kontrolü ve 14 testin gerçek logudur. Kullanıcı için hazırlanmış sentetik veri dışında bilgi bulunmaz.

Kod yazımından ayrı bir bağımsız inceleme yapıldı. İnceleyici accepted listesini sayıp kapasite toplamını kendisi hesapladı; programın `invariant=false` alanını yalnız başına doğruluk otoritesi kabul etmedi. Bu bağımsızlık ayrı bir veritabanı veya ayrı runtime doğrulaması değildir; aynı kaynak ve sentetik model üzerinde ayrı incelemedir.

## Kanıt zinciri

| Aşama | Gereken somut dayanak | Bu uygulamadaki karşılığı |
|---|---|---|
| Yetki | İzin verilen tam varlık ve işlem | Yerel AP06 dosyaları, ağ0, bellek fixture'ı |
| Hipotez | İhlal edilmesi olası iş kuralı | Kabul toplamı kapasiteyi aşabilir |
| Yeniden üretim | Gerçek tekrar ve çıktı | ABAB izi, iki kabul |
| Doğrulama | Güvenlik özelliği ve alternatif kontrol | Kapasite invariantı, AABB baseline |
| Etki | En küçük somut sonuç | Tam bir fazla sentetik kabul |
| Raporlanabilirlik | Kanıt yeterliliği ve kapsam | Yalnız AP10 eğitim raporu için REPORTABLE |
| Rapor | Sınırları korunmuş açıklama | AP10R |

Bu çizelge kanıta verilen adları açıklar; metni yazmak alttaki durumu yükseltmez. Bounty uygunluğu, severity ve kabul edilme ihtimali bu yerel eğitim sözleşmesinden çıkmaz. [Academy race dersi](https://portswigger.net/web-security/race-conditions) mekanizmayı öğrenmek için; AP06 kayıtları belirli yerel iddiayı doğrulamak için kullanılır.

## Raporu adım adım üretme

Önce “nerede, hangi koşulda, ne gerçekleşti” cümlesini yaz. Burada varlık `naive_schedule`, koşul kapasite1 ve ABAB, sonuç iki kabul. Ardından expected/observed farkını sayısal tabloya koy. Açıklamanın bir kabul ile iki yanıtı karıştırmadığını kontrol et; idempotency aynı işlemin sonucunu yeniden verebilir.

Kök nedene giderken yalnız “race condition var” deme. Okunan eski durumun iki işlem tarafından kullanıldığını ve kabul/güncelleme arasındaki ortak korumanın bulunmadığını belirt. Düzeltmeyi kanıtın ölçtüğü alanda tut: tek süreçte ortak Lock. Veritabanı transaction'ı için ayrıca motor ve isolation kanıtı gerektiğini yaz.

Sonra her etki cümlesini gözleme geri götür. Bir fazla sentetik kabul desteklenir; gerçek para kaybı desteklenmez. Thread deneyinin bir kez geçmesi bütün olası zamanlamaların kanıtı değildir. Sınırlılıkları yazmak bulguyu belirsizleştirmez; iddianın hangi ortamda geçerli olduğunu belirler.

## Gözlenen ve beklenen çıktıyı ayır

Rapordaki iz bağımsız çalışmanın JSON kaydından alındı. Model tekrar çalıştırılırsa baseline ve ABAB sonucu deterministiktir; atomik iki-thread kontrolünde kazanan aktör değişebilir. Test kazananın kimliğine değil bir kabul ve bir iş etkisi şartına bağlıdır. Bu ayrımı yapmadan eski terminal metnini aynen yeni gözlem gibi kullanma.

Kanıt kopyaları hash ile doğrulandı. Hash eşitliği iki dosyanın aynı içeriği taşıdığını gösterir; dosyadaki iddianın doğru olduğunu tek başına göstermez. Doğruluk için kaynak incelemesi ve iş sonucuna bağlı assert gerekir. Kaynak hash'i değişirse eski rapor otomatik olarak yeni sürüme uygulanmaz; eski rapor tarihsel kalır ve yeni sürüm ayrıca değerlendirilir.

## Hata durumları ve yeniden test

İnceleme kaydı yoksa veya sadece scanner sinyali varsa bu örnekteki REPORTABLE etiketini kopyalama. Kanıt dosyası eksikse sonucu hafızadan üretme. Baseline da kapasiteyi aşıyorsa kontrolün anlamını yeniden değerlendir. Düzeltilmiş model herkesi reddediyorsa invariant korunuyor diye ürünü başarılı sayma; izinli başvurunun da çalışması gerekir.

Yeniden test komutu AP10R'dedir ve aynı bağımsız betiği kullanır. Bu not hazırlanırken komut yeniden çalıştırılmadı; mevcut inceleme çıktısı kullanıldı. Kanonik kasa doğrulaması AP06'nın 14 testini zaten içerir. Rapor yazma aşaması yeni hedef, scanner veya test trafiği başlatmaz.

## Alıştırmalar

1. Raporun “remaining=0” kanıtı tek başına neden yetersiz?
2. AtomicWorkshop için iki başarılı yanıt alındığında iki koltuk ayrıldığını söyleyebilir misin?
3. Aynı kaynak başka bir uygulamaya kopyalanırsa bu rapor o uygulamada doğrulanmış bulgu olur mu?
4. Dosya hash'leri aynı, fakat intended property tanımı yok. Eksik olan nedir?

> **Success:** Açıklamalı cevaplar
> 1. Hatalı yürütmede de sayaç sıfırdır; kabul toplamı ve kapasite ilişkisi gerekir.
> 2. Hayır. Aynı mantıksal işlemin tekrar yanıtı olabilir; benzersiz iş etkisini ölç.
> 3. Hayır. Yeni varlık, çağrı yolu ve ortam için ayrı yetki ve doğrulama gerekir.
> 4. Hangi davranışın ihlal sayıldığına dair otorite. Bayt bütünlüğü iş sözleşmesini kurmaz.

## Doğrulama durumu

Rapor, mevcut bağımsız kanıt ve teknik raporlanabilirlik kaydıyla karşılaştırıldı; bütün referans hash'leri eşleşti. Kasa dışında üretilmiş inceleme kayıtlarının küçük, secretsiz kopyaları projeler/ap10 altında saklandı. Kullanıcının öğrenme ve Academy hesabı durumu bilinmiyor. Bu uygulamanın bitmesi genel PortSwigger müfredatının veya laboratuvarların bitmesi anlamına gelmez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions)
- [docs.python.org](https://docs.python.org/3.14/library/threading.html)
