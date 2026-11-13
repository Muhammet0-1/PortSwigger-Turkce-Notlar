---
id: ps-rv15
title: Tablo Kimliği Metin Seçimi ve Koleksiyon Kanıtının Görsel Sınırı
tur: ders
seviye: orta
on_kosullar:
- B37
- B38
- RV08
- PF10
kaynaklar:
- https://portswigger.net/burp/releases/professional-community-2026-2
- https://portswigger.net/burp/releases/professional-community-2026-1-3
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.2 Early Adopter ve 2026.1.3 Stable — 13 Şubat 2026
edition: Desktop; şifreli Organizer paylaşımı Professional koşullu
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B37](../burp/ps-b37.md), [B38](../burp/ps-b38.md), [RV08](ps-rv08.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Desktop; şifreli Organizer paylaşımı Professional koşullu  
**Ürün sürümü:** Desktop 2026.2 Early Adopter ve 2026.1.3 Stable — 13 Şubat 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Tablo Kimliği Metin Seçimi ve Koleksiyon Kanıtının Görsel Sınırı

## Hedef ve sürüm bağlamı

[Organizer içinde snapshot kökenini ve çalışma durumunu korumak](../burp/ps-b37.md) snapshot kökenini, [Organizer koleksiyonlarında kopya paylaşım ve dışa aktarım sınırları](../burp/ps-b38.md) koleksiyon paylaşımının sınırlarını anlatır. Bu ders görünür sıra, seçilen metin, highlight ve paylaşılmış kayıt arasında doğru kimliği koruma sorununa odaklanır. Hiçbir koleksiyon paylaşılmadı ve veri gönderilmedi.

[Desktop 2026.2 Early Adopter](https://portswigger.net/burp/releases/professional-community-2026-2) 13 Şubat gövdesi Organizer inbox/koleksiyonları ve Professional şifreli bağlantı paylaşımını tanıtır. Aynı gövde metin seçimi ile görsel highlightın Windows ölçeklendirmesi altında uyuşmamasını ve issue Next adımının yanlış karakterleri işaretleyebilmesini düzeltir. [2026.1.3 Stable](https://portswigger.net/burp/releases/professional-community-2026-1-3) aynı gün tabloya entry ID ile gitmeyi ekler. İki kayıt farklı kanallardır; birbirinin tam karşılığı değildir.

## Görünür satır konumu nesnenin kimliği değildir

Komut paletindeki top/bottom/entry gezintisi kullanıcıyı tablodaki bir yere götürür. Entry komutu entry IDyi kullanır. Bu hareket aranan kaydın iş anlamını veya kanıtın doğruluğunu açıklamaz.

Özgün tabloda M-104, M-209 ve M-311 mesaj kimlikleri olsun. Sıralama tersine dönünce ekrandaki ilk kayıt değişebilir; M-209 kimliği aynı nesneyi işaret etmeye devam etmelidir. “İkinci satır” bir görünüm koordinatıdır. “M-209, şu olayın kopyası” ise kimlik ve köken kaydıdır. Bu, ürünün tüm filtre veya ID kalıcılık kurallarını yeniden tanımlayan bir garanti değildir; görebildiğimiz IDyle bağlamı birlikte yazma ilkesidir.

Yanlış örnekte öğrenci rapora yalnız “tablonun üstündeki yanıt” yazar. Daha sonra sıralama değiştiğinde okuyucu başka mesajı görür. Daha sağlam kayıt mesaj/olay kimliği, kaynak araç, zaman ve ilgili alanı taşır. ID kaydı da tek başına payloadın veya sonucun yorumunu doğrulamaz; kimliğin doğru nesneye bağlanması ilk koşuldur.

## Seçim ve highlight iki ayrı temsil olabilir

2026.2 gövdesindeki Windows seçimi ve issue highlight düzeltmeleri, ekrandaki işaretin ham metinle eşleştirilmesini önemli kılar. Release kök nedeni veya ürünün offset birimini açıklamaz; pixel/UTF-16/UTF-8 gibi bir implementasyon tahmini yapılmaz.

Özgün kısa metin `ad=kitap;rol=okur` olsun. Amaç yalnız `okur` alanının değerini incelemekken görünen renk `kitap` üstündeyse iki farklı aralık söz konusudur. İlgili alanın adı, seçilmiş ham içerik ve annotation birlikte değerlendirilir. Burada gerçek ekran görüntüsü veya çalışan UI yoktur; iki temsilin uyuşmaması kavramsal olarak gösterilir.

Bu durum RV08deki CRLF kaybından farklıdır. Orada bayt dizisinin dönüşümü vardı; burada ham metin aynı kalırken insanın hangi kısmın seçildiğini düşündüğü farklılaşabilir. İkisi de görsel görünümün tek başına ham kanıt olmadığını öğretir, fakat farklı kontrol gerektirir. [Bayt Ayar ve Duyuru Sınırında Sürüm Kanıtını Korumak](ps-rv08.md) bayt eşitliğini açıklar.

## Görüntü düzeni kontrol çiftini kendiliğinden kurmaz

2026.2 Intruder request/response çiftini yan yana göstermeyi de ekler. Aynı anda iki panel görmek, ikisinin aynı işlem veya doğru kontrol çifti olduğunu kendiliğinden göstermez. Ürün hatası iddia etmiyoruz; kullanıcının rapora hangi ilişkiyi atfettiğini açıklıyoruz.

Özgün karşılaştırmada normal mesaj N ve kontrol mesajı K var. İki yanıtı yan yana koymadan önce değişen öğe ve olay kimlikleri belirlenir. Birinin cached snapshot, diğerinin daha yeni çalışma olması zaman koşulunu değiştirir. Panellerin hizalanması zaman ve actor eşitliği değildir. Bu ders Intruder görevi veya ağ isteği başlatmadı.

## Koleksiyon amacı her öğenin kanıt iddiasını değiştirmez

Organizer koleksiyonu aynı çalışma bağlamındaki öğeleri düzenleyebilir; Professional paylaşım yolu da bu grubu başka kullanıcıya iletebilir. Şifrelenmiş bir paylaşım, içeriğin doğru annotate edildiğini veya alıcının doğru yorumlayacağını garanti etmez. B38 paylaşımın tam davranışını anlattığı için burada bağlantı üretim adımları tekrar edilmez.

Özgün koleksiyon taslağı normal yanıt, olumsuz kontrol ve bir belirsiz gözlem içersin. Koleksiyonun adı “Tamamlanan inceleme” diye değişince belirsiz öğe doğrulanmış kanıta dönüşmez. Grubun amaç notu ve öğe bazındaki durum birbirini tamamlar. Aynı mesaj iki koleksiyona kopyalanırsa yine aynı olayın iki düzenleme görünümü vardır.

Bir öğrenci kapanış notunu şu yapıda yazabilir: “Koleksiyon amacı X; M-209 temel kayıt; M-311 farklı koşul; işaretlenen alan Y; zaman/actor farkı açık.” Bu yapı gerçek hassas içerik olmadan ilişkiyi korur. Ekrandaki renkler veya Done etiketi, bağımsız doğrulama durumunun yerine geçirilmez.

## Alıştırmalar

> **Question:** 1. Sıralama değişti; “ilk satır” aynı kanıtı buldurur mu?
> Hayır. Görünüm koordinatı değişebilir. Olay/mesaj kimliği ve bağlam birlikte kaydedilmelidir.

> **Question:** 2. Highlight `kitap`, amaçlanan alan `okur`. Sorun kesin bayt bozulması mı?
> Hayır. Ham metin değişmeden seçim veya gösterim ilişkisi bozulmuş olabilir. Release kök nedeni açıklamadığından ürün implementasyonu tahmin edilmez.

> **Question:** 3. Şifreli koleksiyon linki oluştu; içindeki gözlemler doğrulandı mı?
> Paylaşımın korunması ile kanıt doğruluğu ayrı sorulardır. Her öğenin iddiası, kökeni ve açık koşulu kendi kaydında kalmalıdır.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu release gövdeleri okundu. Bağlı ürün sayfaları, paketler ve Chromium belgeleri bu partide okunmuş veya çalıştırılmış sayılmadı. Örnekler özgün masa başı modelleridir; gözlenen ürün sonucu değildir. Ürün kurulumu, site oluşturma, import, scan, pre-scan, login veya hesap işlemi yapılmadı. Kullanıcının editionı, kurulu sürümü, lisansı ve öğrenme durumu bilinmiyor. Anonim indirme arayüzünün lisans mesajı bu durumları belirlemez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-1-3)
