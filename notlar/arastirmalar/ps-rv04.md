---
id: ps-rv04
title: DAST Geçişinde Grup Eşlemesi Triage ve Entegrasyon Durumu
tur: ders
seviye: orta
on_kosullar:
- B49
- B54
- B12
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-10-2
- https://portswigger.net/burp/releases/dast-2026-10
- https://portswigger.net/burp/releases/dast-2026-9
- https://portswigger.net/burp/releases/dast-2026-8-2
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.8.2, 2026.9, 2026.10, 2026.10.2
edition: Burp Suite DAST; AI satın alma kapsamı ilgili kayıtta Cloud
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B49](../burp/ps-b49.md), [B54](../burp/ps-b54.md), [B12](../burp/ps-b12.md)

**Seviye:** orta  
**Edition:** Burp Suite DAST; AI satın alma kapsamı ilgili kayıtta Cloud  
**Ürün sürümü:** DAST 2026.8.2, 2026.9, 2026.10, 2026.10.2  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST Geçişinde Grup Eşlemesi Triage ve Entegrasyon Durumu

## Hedef ve bağlantılar

Bir yükseltmenin yönetim yüzeyi; kimlik eşlemesi, izin, varsayılan durum ve geçmiş sonuçlar üzerinde farklı etkiler yaratabilir. [DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](../burp/ps-b49.md), [DAST issue durumunda insan kararı kural kapsamı ve geri alma](../burp/ps-b54.md) ve [DAST ekip akışı ve dahili MCP sınırı](../burp/ps-b12.md) temel modelleri açıklar. Bu ders onları yeniden kurmak yerine 2026.8.2–2026.10.2 sürüm beyanlarındaki geçiş koşullarını karşılaştırır. DAST hesabına, IdPye veya ticket hizmetine bağlantı kurulmadı.

## Grup adı ile eşleme ilişkisi ayrılıyor

[DAST 2026.8.2](https://portswigger.net/burp/releases/dast-2026-8-2) SAML attribute seçimini ve IdP gruplarının yerel gruplarla açık eşlenmesini getirir. Var olan gruplar davranışını korur; yeni gruplar eşleme yapılana dek eşleşmez. Ad değiştirmek artık eşlenen IdP grubunu değiştirmez. LDAPta eşlenen değer grup CNidir.

Özgün okul ortamında IdPde `Kütüphane-Gözlem`, DASTta `İnceleyici` grubu olsun. İsimleri birbirine benzetmek yerine açık ilişkiyi kaydetmek ad ile yetkiyi ayırır. Yükseltme sonrasında üç kontrol gerekir: mevcut üyeler beklenen erişimi koruyor mu, yeni eşlenmemiş grup beklenmedik erişim kazanıyor mu, yalnız görünen ad değişince erişim ilişkisi değişiyor mu? Bunlar ileride uygulanabilecek değerlendirme sorularıdır; burada hesap değişikliği yapılmadı.

Bir eski grubun çalışıyor olması yeni grupların da otomatik bağlanacağı anlamına gelmez. Geçiş uyumluluğu ile yeni kayıt varsayılanı farklı koşullardır. Aynı kural, isimlerin güvenilir kimlik yerine kullanılmaması dersini başka yönetim sistemlerine de taşır.

## MCP açıkken AI neden kapalı kalabilir

2026.8.2 MCP sunucusunu Cloud/self-hosted için varsayılan açık ve mevcut izinlere bağlı olarak tanımlar; değişiklik yapan eylemlerde onay ister. Aynı release Cloud Burp AI satın alınabilirliğini açıklar, fakat AI kullanımını ve yeni sitelerde AI etkinliğini varsayılan kapalı tutar. Etkinleştirme ile yapılandırma izinleri de ayrıdır.

Bu iki varsayılan çelişmez: biri yönetim arayüzünün sunulması, diğeri belirli AI davranışının etkinliğidir. Özgün modelde `erişim arayüzü`, `kullanıcı yetkisi`, `site etkinliği`, `eylem onayı` dört ayrı sütundur. Birinin true olması diğerlerinin değerini belirlemez. API anahtarının varlığı da anahtar sahibinin bütün sitelerde her eylemi yapabildiğini kanıtlamaz.

Kaynak AI incelemesinin issue ayrıntılarına analiz eklediğini söyler; bu çıktı kullanıcıya ait gerçek bulgunun bağımsız doğrulanması yerine konmaz. Bu çalışma AI özelliği açmadı, kredi tüketmedi, login kaydetmedi veya kullanıcıdan credential istemedi.

## Triage kuralını silmek geçmiş kararı geri almaz

[DAST 2026.10](https://portswigger.net/burp/releases/dast-2026-10) bir issue kararı için tek issue, aynı URLdeki tür veya site genelindeki tür kapsamlarını açıklar. Eşleşen mevcut issuelar güncellenir ve gelecek eşleşmeler için kural oluşur. Kural silindiğinde daha önce değiştirilmiş issuelar otomatik geri dönmez. GraphQL üzerinden retest başlatma da bu sürümde duyurulur.

Özgün karşıörnekte Ece, bir URLdeki yanlış pozitifi bütün site türüne yaymış olsun. Sonra bu genellemenin fazla geniş olduğunu fark edip kuralı silsin. Silme, gelecekteki otomasyonu kesmekle geçmiş sınıflandırmaları geri almak arasındaki farkı gösterir. Doğru düzeltme planı hangi mevcut issue kayıtlarının yeniden inceleneceğini ayrıca listeler. “Kural listesi boş” ekranı geçmişte hiç karar uygulanmadığı kanıtı değildir.

Retest çağrısı da farklı durumlara ayrılır: talep alındı, görev başladı, ilgili kanıt yeniden değerlendirildi, sonuç oluştu. Release bir API yeteneğini duyurur; çağrının kabulünü tek başına düzeltmenin doğrulanması saymak hatadır. [DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](../burp/ps-b55.md) kapsam ve sonuç yorumunu derinleştirir. Bu not API komutu üretmez veya çalıştırmaz.

## Ticket ve export iş sonucunun başka görünümüdür

[2026.10.2](https://portswigger.net/burp/releases/dast-2026-10-2) ServiceNow bağlantısı, issue-ticket ilişkisi ve koşullu otomatik ticket oluşturmayı ekler. Gerekli alanlar hedef sistemden okunur; hata nedeni ve linked-ticket durumu görünür olur. Ticket sayısı ile doğrulanmış bulgu sayısı eşanlamlı değildir. DAST [2026.9](https://portswigger.net/burp/releases/dast-2026-9) Issues tabından CSV dışa aktarmayı bildirir; dosya üretilmesi de filtrelerin doğru olduğu kanıtı değildir.

Özgün izleme örneğinde issue oluşmuş, fakat gerekli ticket alanı bulunmadığı için dış kayıt oluşturulamamış olsun. “Ticket yok” gözlemi “issue yok” demek değildir. Tersi durumda eski ticketın açık kalması, son retestte açığın sürdüğü sonucunu otomatik vermez. Kaynak ve hedef durumları, eşleme anahtarı ve son senkron zamanı birlikte değerlendirilir. Bu çalışmada ServiceNow/Jira mesajı veya ticketı oluşturulmadı.

## Değişim incelemesinin küçük sözleşmesi

| İncelenen ilişki | Pozitif kontrol taslağı | Olumsuz kontrol taslağı |
|---|---|---|
| IdP eşlemesi | Var olan izinli grup beklenen rolü alır | Yeni eşlenmemiş grup yetki kazanmaz |
| AI site ayarı | Seçili yetkili site etkin kalır | Yeni site kendiliğinden etkin olmaz |
| Triage kuralı | Dar beklenen eşleşme uygulanır | Başka URL/tür gereksiz etkilenmez |
| Ticket aktarımı | Issue ve hedef kayıt kimliği bağlanır | Başarısız aktarım sessiz başarı sayılmaz |

Bu tablo çalıştırılmış regresyon paketi değildir. Başarılı geçişi anlamlı kılan karşılaştırmaları tanımlar. Gerçek ortamda geçerli izin, ürün sürümü ve geri dönüş planı ayrıca değerlendirilir.

## Alıştırmalar

> **Question:** 1. Grup adını değiştirdik; IdP ilişkisi de değişti mi?
> Bu sürümün yeni modelinde ad değiştirmek eşlemeyi değiştirmez. Açık eşleme alanı incelenmelidir.

> **Question:** 2. MCP açık; bütün sitelerde AI çalışır mı?
> Hayır. Arayüz erişimi, izin, site etkinliği ve eylem onayı ayrı koşullardır.

> **Question:** 3. Triage kuralını sildik; önceki false-positive kararları geri alındı mı?
> Hayır. Kaynak geçmiş issue değişimlerinin otomatik geri dönmediğini açıklar. Geri inceleme ayrı iş kalemidir.

## Doğrulama ve devam sınırı

Bu ders kamu sürüm gövdelerinin 30 Ekim 2026 okumasına dayanır. Kurulum, güncelleme, Burp/DAST çalıştırma veya canlı hedef testi yapılmadı. Temsilî tablolar özgün değerlendirme taslaklarıdır; gözlenen ürün çıktısı değildir. Kurulu sürüm, lisans ve kullanıcı ilerlemesi bilinmiyor. Sürüm sayfasındaki indirme/lisans arayüzünün anonim mesajı kullanıcının lisans durumu sayılmaz. Bağlı Chromium belgeleri ve release dışı şemalar bu okumanın tamamıymış gibi işaretlenmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10-2)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-9)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8-2)
