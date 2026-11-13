---
id: ps-b03
title: Scope kurallarını izin sınırına çevirmek
tur: ders
seviye: orta
on_kosullar:
- B01
- PF02
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/scope
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B01](ps-b01.md), [PF02](../temeller/ps-pf02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Scope kurallarını izin sınırına çevirmek

## Hedef ve temel ayrım

Bu derste yazılı izin sınırını URL eşleştirmesine dönüştürecek, dahil edilmemesi gereken örneklerle kuralı sınayacaksın. Ön koşul: URL'deki scheme, host, port, path ve query ayrımı. Burp scope'un kaynağı izin belgesidir; site map'te bir host görünmesi onu yetkili yapmaz. [B01 - Ürün edition ve çalışma bağlamını seçmek](ps-b01.md)

## Normal ve advanced eşleştirme

Normal scope statik URL önekleri kullanır; wildcard ifadesi desteklenmez. Protokol yazılmadığında HTTP ve HTTPS beraber eşleşebilir. Alt domain ekleme seçeneği ayrı genişletmedir. Advanced kurallar protokol, host/IP, port ve file/path koşullarını birlikte sınar; query string path eşlemesinde dikkate alınmaz. Boş host, port veya file alanı bu boyutu sınırlamaz. [Scope kuralları](https://portswigger.net/burp/documentation/desktop/tools/target/scope).

Sadece “example.test” yazmanın tam bir izin modeli olmamasının nedeni budur: bir program yalnız HTTPS, 443 ve `/training/` alanını açmış olabilir. Host, taşıma ve uygulama yolu farklı sınırlar taşır.

## Kurgusal sözleşmeyi kurala dönüştürme

Aşağıdaki tablo bizim tasarladığımız yerel eğitim sözleşmesidir; gerçek programa izin vermez. İzin: `https://example.test:443/training/` altı; logout yolu hariç; alt domain ve HTTP yasak.

| Alan | Advanced kural fikri | Neden |
|---|---|---|
| Protocol | HTTPS | HTTP erişimini otomatik kapsamaz |
| Host | `^example\.test$` | Nokta ve son ek eşleşmesini daraltır |
| Port | `^443$` | Farklı servisleri ayırır |
| File | `^/training/` | `/training-old/` yolunu içermez |
| Exclude file | `^/training/logout$` | Oturum bozan yolu ayırır |

Kurala pozitif örnek `https://example.test/training/item?id=7`; negatif örnekler `http://example.test/training/item`, `https://example.test.evil.test/training/item`, `https://api.example.test/training/item` ve `/training-old/item` yoludur. `/training/item?next=https://outside.test/` URL'si ilk hedef bakımından eşleşebilir; query içindeki ikinci URL'ye istek göndermek ayrıca yetki ister. Bu kontrol scope regex'inin URL parser veya uygulama yetkilendirmesi yerine geçmediğini gösterir.

## Filtre ve davranış birbirine eşit değildir

Scope history görünümünü filtreleyebilir, Proxy interception/logging kurallarına veya Repeater redirect seçimine girdi olabilir. Bunun her aracı tek bir ağ güvenlik duvarına çevirdiğini varsayma. Bir isteği saklamak, gizlemek, yeniden yollamak ve redirect takip etmek ayrı eylemlerdir. Pro live task gibi otomasyonlar kendi yapılandırmasıyla incelenir.

Tanı yöntemi: önce exact hedefi oku; sonra eşleştirme kuralını; ardından aracı kullanan ayarı. Scope doğru fakat history görünmüyorsa view filter; Repeater başka hedefe gittiyse redirect davranışı; yanlış oturum varsa session rule araştır. İlk olarak kapsamı genişletmek sorunun nedenini gizler.

<details><summary>Alıştırmalar ve çözüm</summary>

1. `/training/item?a=1` ve `?a=2` için advanced file kuralı farklı mı? Hayır, query bu kuralın parçası değildir; parametre düzeyindeki izin ayrıca denetlenir.
2. `example.test` normal öneğine `*.example.test` eklemek neden aynı yöntem değildir? Normal prefix wildcard desteklemez; alt domain seçeneğinin kapsam etkisi açıkça değerlendirilir.
3. `/training/public/` altını yalnız görüntülemek için ne eklersin? İzin kaydında “pasif/görüntüleme” kısıtı ve araç görevi ayrımı. Scope include tek başına aktif audit yetkisini ifade edemez.

</details>

İlgili mevcut çalışma: Projeler Ayarlar Target ve Scope Yönetimi (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Scope](https://portswigger.net/burp/documentation/desktop/tools/target/scope)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/scope)
