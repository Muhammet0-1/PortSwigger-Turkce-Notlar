---
id: ps-b61
title: Recursive grep akışını durum makinesi olarak çözümlemek
tur: ders
seviye: orta
on_kosullar:
- PF11
- B60
- B20
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF11](../temeller/ps-pf11.md), [B60](ps-b60.md), [B20](ps-b20.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Recursive grep akışını durum makinesi olarak çözümlemek

## Hedef ve ön koşul

[PF11 - Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek](../temeller/ps-pf11.md), [B60 - Payload processing sırasında ham değer ile taşınan değeri ayırmak](ps-b60.md) ve [B20 - Macro bağımlılıkları CSRF ve yanıt çıkarımı](ps-b20.md) sonrasında bir önceki yanıtın sonraki isteğe veri verdiği akışın neden bağımsız bir liste olmadığını açıkla. Macro oturum/iş akışı hazırlığıyla ilgilidir; bu ders doğrudan Intruder payload üretiminde yanıt bağımlılığını inceler. İki edition'a ait belge mekanizması kaynak temellidir; kullanıcı ortamında çalıştırılmadı.

## Sonraki girdi önceki yanıtın sonucudur

Recursive grep başlangıç değerinden sonra önceki yanıttan extract grep ile alınan değeri kullanır. Belge, maksimum eşzamanlı istek sayısının bir olmasını ister; ardışık aynı payload'da durma seçeneği vardır. [Recursive grep](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types#recursive-grep). Sonraki değerin henüz bilinmediği bir zinciri paralel bağımsız istekler gibi ele alamayız.

Kendi sentetik sayfalama modelimizde ilk cursor `basla`; yanıtlar sırayla `c2`, `c3`, `bitti` sonraki değerini taşısın. Dört sütunlu bir iz, ilişkiyi görünür kılar:

| Adım | Kullanılan cursor | Beklenen yanıt türü | Çıkarılan sonraki değer |
|---|---|---|---|
| 1 | basla | katalog sayfası | c2 |
| 2 | c2 | katalog sayfası | c3 |
| 3 | c3 | son katalog sayfası | bitti |

`bitti` burada bizim modelimizin sonlandırma sembolüdür; Burp'un özel sözcüğü değildir. Gerçek protokolde sonlandırmanın hangi alan veya yoklukla tanındığı ayrı bir sözleşmedir. Aracın bir metin bulması, onun geçerli cursor olduğunu garanti etmez.

## Tek eşzamanlılık tek başına doğru veri sağlamaz

Üçüncü yanıt katalog yerine süre dolmuş oturum sayfası olsun. Aynı konumdaki bir metin `giris` değerini içeriyorsa çıkarma kuralı bunu sonraki cursor sanabilir. Artık zincir sayfalama sistemini ölçmüyor; oturum hatasını yeniden besliyor. Yanıt türü, çıkarılan alanın biçimi ve beklenen durum geçişi birlikte denetlenmelidir. [B21 - Session validity ve güvenilir oturum yenileme](ps-b21.md) oturum geçerliliği kontrolünün neden ayrı bir kapı olduğunu anlatır.

Bu özgün modelde geçerli değerler `c` ardından pozitif küçük tamsayı veya açık sonlandırma durumudur. `giris`, boş dizi ve iki değer içeren belirsiz sonuç aynı sınıfa konmaz. Boş sonucu sessizce önceki değerle doldurmak hatayı gizler; mevcut cursor'u tekrar ederek sonsuz benzeri döngü oluşturabilir. Eksik veriyle yanlış veri farklı hata kayıtları gerektirir.

## Ardışık tekrar denetimi bütün döngüleri yakalamaz

`c2,c2` ardışık tekrardır. Buna karşılık `c2,c3,c2,c3` iki durumlu döngüdür; yan yana eşit değer yoktur. Belgede anlatılan ardışık tekrar seçeneği genel visited-set algoritması olarak sunulamaz. Kendi sonlu modelimiz toplam adım bütçesi, görülen değerler kümesi ve terminal durumuyla daha güçlü bir durma gerekçesi kurar. Bunlar eğitim modelinin kontrolleridir; otomatik Burp seçenekleri olduğu iddia edilmez.

Ayrıca her cursor yalnız bir kez kullanılabiliyorsa bir ağ hatasından sonra aynı isteği tekrar etmek “hiçbir şey olmamış gibi” devam etmeyebilir. İstek sunucuda işlendiği halde yanıt kaybolmuş olabilir. Bu durum istemci tarafından alınan yanıtla sunucunun ilerlemesinin ayrıldığını gösterir. Protokolü anlamadan kör yeniden deneme, zincirin kalanını geçersizleştirebilir.

## Defter hata noktasını korumalıdır

Başlangıç değeri, adım numarası, ham yanıt referansı, çıkarma kuralı, çıkarılan değer ve durma nedeni tutulduğunda bir zincir yeniden incelenebilir. Sadece son cursor'u kaydetmek hatalı geçişi bulmayı güçleştirir. Kayıtlar hassas tokenlar yerine sentetik karşılıklarla paylaşılmalıdır. Bir labda canlı çalışmanın ayrıca doğrulanması gerekirdi; burada yalnız durum ilişkileri ve karşıörnekler öğretilmiştir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Sonraki cursor önceki yanıttan geliyorsa beş paralel istek neden uygun değildir? Henüz üretilmemiş bağımlı girdiler gerekir; geçiş sırası bozulur.
2. `c2,c3,c2,c3` dizisini yalnız ardışık tekrar kuralı durdurur mu? Hayır; genel döngü kontrolü veya toplam bütçe gerekir.
3. `basla→c2→giris` fixture'ı için durma kaydı yaz. İkinci yanıtın türü/çıkarılan değer beklenen sözleşmeye uymadığı için zincir durur; `giris` sonraki cursor diye kabul edilmez. Bu kullanıcı oturumu veya parser sorununu araştıran ayrı bir sinyaldir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder payload types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)
