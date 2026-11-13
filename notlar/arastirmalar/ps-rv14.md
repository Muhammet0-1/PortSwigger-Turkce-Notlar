---
id: ps-rv14
title: Recorded Login Tekrarının Maliyeti ve Başarısız Adım Kanıtı
tur: ders
seviye: orta
on_kosullar:
- B27
- B28
- B79
- PF10
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-2
- https://portswigger.net/burp/releases/dast-2026-1
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.1 Stable — 2 Şubat; 2026.2 Stable — 23 Şubat 2026
edition: DAST recorded login/status checker; ölçüm modeli sentetik
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B27](../burp/ps-b27.md), [B28](../burp/ps-b28.md), [B79](../burp/ps-b79.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** DAST recorded login/status checker; ölçüm modeli sentetik  
**Ürün sürümü:** DAST 2026.1 Stable — 2 Şubat; 2026.2 Stable — 23 Şubat 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Recorded Login Tekrarının Maliyeti ve Başarısız Adım Kanıtı

## Hedef ve önceki bilgi

[Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](../burp/ps-b28.md) recorded loginin doğru sonuca ulaşmasını, [DAST pre scan kontrolünde erişim giriş ve kapsam kanıtını ayırmak](../burp/ps-b79.md) pre-scan gözleminin sınırını açıklar. Bu ders iki tarihli değişimi birleştirir: [DAST 2026.1 Stable](https://portswigger.net/burp/releases/dast-2026-1) başarısız login adımının görünürlüğünü, [2026.2 Stable](https://portswigger.net/burp/releases/dast-2026-2) status checker sayesinde login tekrarının azalmasını duyurur. Yeni arayüz veya hız beyanı gerçek kimlikli kapsam ölçümünün yerine geçmez.

## Tekrarlanan giriş bir çalışma maliyetidir

2026.2 gövdesi status checker iyileştirmesinin kayıtlı loginin daha az tekrarlanmasını sağladığını, kazanılan zamanın kapsamı artırmaya veya süreyi azaltmaya ayrılabileceğini anlatır. Özellikle oturumu sık düşen uygulamaları vurgular. Metin sabit bir yüzde, bütün uygulamalarda aynı hızlanma veya koşulsuz kapsam artışı söylemez.

Özgün maliyet modeli şu bileşenleri ayırır:

```text
Toplam süre = login tekrarları + oturum kontrolleri + keşif/audit + diğer beklemeler
```

Bu eşitlik bir ürün profilerı değildir. Modelde ilk koşu 10, ikinci koşu 4 giriş tekrarı yapsın; her giriş bir dakika sürsün. Aradaki 6 dakika brüt farktır. İkinci koşuda ek 30 kontrolün her biri bir saniye sürüyorsa bu örneğin net boşalan bütçesi 5,5 dakikadır. Sayılar tasarıma aittir; release ölçümü veya Burp sonucu değildir.

Boşalan süre ancak gerçekten yeni ve ilgili iş yapıldıysa kapsam katkısı olur. Toplam sürenin azalması da bütçenin farklı kullanılmasıdır; ikisini aynı anda ölçülmüş gibi yazmayız. Daha az login, kontrolün yanlış biçimde geçerli oturum sanmasından kaynaklanıyorsa görünürde hız kazanılırken kimlikli kapsam kaybolabilir. Bu bir ürün bug iddiası değil, ölçüt tasarımında korunacak alternatif açıklamadır.

## Ölçüt çifti kullan

Özgün değerlendirme tablosunda maliyet ve anlam ayrı tutulur:

| Maliyet gözlemi | Eşlik eden anlam kontrolü |
|---|---|
| Login kaç kez tekrarlandı? | Beklenen aktör korunuyor mu? |
| Kontrol ne kadar sürdü? | Geçersiz oturum ayrılıyor mu? |
| İş toplamda daha kısa mı? | Aynı kapsam koşulları kullanıldı mı? |
| Daha fazla sayfa görüldü mü? | Bunlar kimlikli ve ilgili işlevler mi? |

Bu tablo gerçek hedefte deney yürütme yönergesi değildir; eldeki sonuçları yorumlama sözleşmesidir. Kontrolün bir olumlu örneği ayırabilmesi, anonim ve süresi dolmuş durumları da doğru ayırdığını göstermez. B27deki aktör/rol matrisi burada performans karşılaştırmasının ön koşuludur.

## İlk başarısız adım kök nedeni tek başına söylemez

2026.1 recorded login replay timelineında başarısız adımı işaretlemeyi ekler. Arayüzdeki bu konum önemli bir teşhis başlangıcıdır; önceki adımlarda oluşan yanlış durumun sonradan görünmesini dışlamaz.

Özgün beş adımlı model düşün: başlangıç görünümü, kimlik seçimi, ek doğrulama, geçiş, hesap doğrulaması. Son adım başarısızsa problem yalnız o son ekranın metni olmayabilir. İkinci adımda farklı hesap seçilmiş, üçüncü adım tamamlanmamış veya geçiş başka bağlama gitmiş olabilir. Bunlar ürünün gerçekten yürüttüğü adımlar değil; hata konumu ile hata nedenini ayıran sentetik süreçtir.

İnceleme kaydı işaretlenen adımın kimliğini, o adımın beklediği ön koşulu ve önceki son doğrulanmış durumu ayrı yazar. Bütün önceki adımları başarılı saymak, yalnız timelineın bir yere hata koymasına dayanıyorsa fazla iddialıdır. Görünür başarıyla istenen actor durumunun eşitliği ayrıca gerekçelendirilir.

## Düzenleme ile yeniden çalıştırma farklı olaylardır

Aynı release pre-scan penceresinde kaydı düzenleyip Save and run pre-scan check ile yeniden çalıştırmayı ekler. Bu düğme yalnız yerel notu saklama anlamına gelmez; B79da açıklanan pre-scan ağ/giriş işlemini başlatabilir. Bu görev düğmeye basmadı veya akışı çalıştırmadı.

Özgün kayıt modelinde L1 eski login taslağı, L2 değişmiş taslak olsun. L2yi yazmak eski çalışmanın kanıtını düzeltmez. Yeni çalışma yapılırsa ona ayrı kimlik, zaman ve hedef/actor bağlamı gerekir. Önceki başarısız görselle sonraki başarılı sonucu aynı koşu gibi birleştirmek, hangi değişikliğin sonucu etkilediğini gizler.

Yalnız başarısız satırı düzenlemek de bütün işin doğrulandığını göstermez. Değişen alan akışın başka ön koşulunu etkileyebilir. Defterde değiştirilmiş öğe ve yeni gözlem ayrı kalır; yapılmamış kontrol tamamlandı diye yazılmaz.

## Alıştırmalar

> **Question:** 1. Modelde login maliyeti 6 dakika azaldı, yeni kontroller 30 saniye tuttu. Net fark?
> Diğer koşulların eşit varsayıldığı bu sentetik hesapta 5,5 dakika. Bu sayı ürün benchmarkı değildir; keşif/audit miktarının ayrıca ölçülmesi gerekir.

> **Question:** 2. Son login adımı kırmızı. Hata kesin son adımda mı başladı?
> Hayır. Yanlış önceki durum burada görünmüş olabilir. Beklenen ön koşul ve önceki doğrulanmış durum ayrı değerlendirilir.

> **Question:** 3. L2 editlendi; eski L1 raporu artık başarılı sayılır mı?
> Hayır. Düzenleme ve yeni çalışma ayrı olaylardır. Yeni kanıt varsa yeni koşuya bağlanır; yoksa sonuç bilinmiyor kalır.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu release gövdeleri okundu. Bağlı ürün sayfaları, paketler ve Chromium belgeleri bu partide okunmuş veya çalıştırılmış sayılmadı. Örnekler özgün masa başı modelleridir; gözlenen ürün sonucu değildir. Ürün kurulumu, site oluşturma, import, scan, pre-scan, login veya hesap işlemi yapılmadı. Kullanıcının editionı, kurulu sürümü, lisansı ve öğrenme durumu bilinmiyor. Anonim indirme arayüzünün lisans mesajı bu durumları belirlemez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-2)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-1)
