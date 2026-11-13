---
id: ps-b38
title: Organizer koleksiyonlarında kopya paylaşım ve dışa aktarım sınırları
tur: ders
seviye: orta
on_kosullar:
- B37
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/organizer/collections
- https://portswigger.net/burp/documentation/desktop/tools/organizer
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: 'Professional ve Community: yerel koleksiyon; Professional: paylaşma ve içe
  alma'
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B37](ps-b37.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional ve Community: yerel koleksiyon; Professional: paylaşma ve içe alma  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Organizer koleksiyonlarında kopya paylaşım ve dışa aktarım sınırları

## Hedef ve ön koşul

[B37 - Organizer içinde snapshot kökenini ve çalışma durumunu korumak](ps-b37.md) sonrasında bir koleksiyonun düzenleme, paylaşma ve geri alma davranışlarını ayrı anlat. Temel koleksiyon yönetimi masaüstü edition'larda; bağlantıyla paylaşma ve içe alma Professional'dadır. Bu derste paylaşım bağlantısı üretilmedi, veri yüklenmedi ve CSV dışa aktarılmadı.

## Taşımak kopyalamaktan farklı bir karardır

Move öğeyi kaynak koleksiyondan çıkarıp hedefe taşır; Copy kaynaktakini korur. Koleksiyonun About notu bütün grubun amaç ve kapsamını anlatabilir. [Koleksiyon işlemleri](https://portswigger.net/burp/documentation/desktop/tools/organizer/collections#moving-messages-into-collections). Böyle bir grup, tek tek öğelerin bağlamını otomatik olarak doğru hale getirmez.

Özgün incelemede “Oturum süresi” ve “Yetki sınırı” koleksiyonları aynı temel mesaja ihtiyaç duysun. Mesajı iki gruba kopyalamak iki gözlem oluşturmaz. Ortak olay etiketi koymak toplam kanıt sayısının şişmesini engeller. Taşımak ise ilk gruptaki karşılaştırma çiftini eksiltebilir; grubun amaç notunda hangi temel kayda bağlı olduğu yazılır.

## Paylaşım yerel dosya hareketi değildir

Professional koleksiyonu cihazda şifreleyip PortSwigger sunucularına yükler, bağlantı üretir; bağlantıyı alan Professional kullanıcısı içe alabilir. Bağlantılar 90 gün sonra sona erer. Paylaşılmış koleksiyon değişiklik için önce unshare edilmelidir. [Paylaşım modeli](https://portswigger.net/burp/documentation/desktop/tools/organizer/collections#sharing-collections). Şifreleme, alıcının bu verilere yetkili olup olmadığı sorusunu cevaplamaz.

Sentetik paylaşım tasarımında üç sınıf düşün: zararsız temsilî istek, gerçek session taşıyan istek, başka kullanıcıya ait yanıt. İlkini eğitim için hazırlamak, diğer ikisini otomatik olarak eğitim malzemesine dönüştürmez. Veri azaltma kararı paylaşım öncesinde verilir; yalnız not alanını temizlemek ham mesaj içindeki secret'ı kaldırmaz. Bu derste gerçek veri incelemesi veya aktarımı yapılmadı.

## Unshare daha önceki kopyayı geri alamaz

Unshare sunucudaki paylaşımı kaldırır ve eski bağlantıyı kullanılamaz hale getirir; daha önce başka kullanıcıların içe aldığı içerik bundan etkilenmez. Tekrar share etmek yeni bağlantı üretir. [İçe alma ve paylaşımı durdurma](https://portswigger.net/burp/documentation/desktop/tools/organizer/collections#importing-collections). Dolayısıyla bağlantıyı kapatmak bütün kopyaların silinmesi anlamına gelmez.

Bu davranışı bir zaman çizelgesiyle inceleyelim: T0 paylaşım, T1 alıcının import etmesi, T2 unshare. T2 sonrası bağlantı üzerinden yeni alım engellenmiş olur; T1'de oluşan kopya ayrı yaşam döngüsündedir. Bir kapanış raporu “erişim bağlantısı kapatıldı” diyebilir, “bütün alıcı kopyaları yok edildi” diyemez. İkinci iddia için ayrıca kanıt gerekir.

## CSV gösterimi gizlilik sağlamaz

Organizer CSV çıktısında HTTP etkileşimleri Base64 ile temsil edilebilir; virgül ve tırnak için CSV kaçışları, bazı başlangıç karakterleri için Excel önlemi uygulanır. [Dışa aktarım](https://portswigger.net/burp/documentation/desktop/tools/organizer#exporting-results). Base64 şifreleme değildir. Dosyanın tabloya düzgün açılması, içeriğin alıcıya uygun seçildiği anlamına gelmez.

Özgün export kontrolünde dosya adı, seçili öğe listesi, alanların anlamı ve paylaşım amacı kaydedilir. Tabloda okunamayan uzun Base64 alanlarını “önemsiz metadata” sanmak tehlikeli bir yorumdur; içinde bütün mesaj bulunabilir. Seçim veya filtre davranışı varsayılmadan beklenen öğelerle dışa aktarılan kayıtlar karşılaştırılmalıdır; burada ürün üzerinde bu kontrol çalıştırılmadı.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İki koleksiyonda aynı mesaj var. İki ayrı sunucu gözlemi mi? Hayır; kopya ilişkisi olay sayısını değiştirmez.
2. Alıcı import ettikten sonra unshare yaptın. Alıcı kopyası silindi mi? Hayır; yalnız paylaşımın sunucu/link yaşam döngüsü sona erer.
3. T0/T1/T2 çizelgesi için doğru kapanış cümlesini yaz. “T2'de bağlantı kapatıldı; T1'de içe alınan kopyanın silinmesi doğrulanmadı.” Bu cümle işlemin sağladığı sınırı açık tutar.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Collections](https://portswigger.net/burp/documentation/desktop/tools/organizer/collections)
- [Burp Organizer](https://portswigger.net/burp/documentation/desktop/tools/organizer)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/organizer/collections)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/organizer)
