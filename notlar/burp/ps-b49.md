---
id: ps-b49
title: DAST kullanıcı grup rol ve site izinlerini birlikte modellemek
tur: ders
seviye: orta
on_kosullar:
- B48
- B27
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/role-based-access-control
- https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-groups
- https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/restricting-access-to-sites
- https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-roles
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B48](ps-b48.md), [B27](ps-b27.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST kullanıcı grup rol ve site izinlerini birlikte modellemek

## Hedef ve ön koşul

[B48 - DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak](ps-b48.md) sonrasında DAST içindeki eylem yetkisini hedef uygulamadaki hesap yetkisinden ayır. Ders dashboard içeren Cloud/self-hosted kullanıcı yönetimini kapsar. Kimseye rol verilmedi, grup kurulmadı veya SSO bağlantısı açılmadı; aşağıdaki isimler sentetik ekip etiketleridir.

## Dikey ve yatay sınırlar farklı eksenlerdir

DAST'ta kullanıcı kişi veya API sistemi olabilir; roller eylem izinlerini, gruplar kullanıcı–rol ilişkisini taşır. Site kısıtları yatay erişimi daraltır. [RBAC](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/role-based-access-control). Bir kullanıcının scan başlatabilmesi ile hangi sitenin sonuçlarını görebildiği aynı sorunun iki cevabı değildir.

Özgün yetki taslağı:

| Kimlik | Eylem | Site | Beklenti |
|---|---|---|---|
| İnceleyen A | Sonuç oku | Eğitim-A | İzinli |
| İnceleyen A | Scan başlat | Eğitim-A | İzinli değil |
| İnceleyen A | Sonuç oku | Eğitim-B | İzinli değil |
| CI-A | Onaylı scan akışı | Eğitim-A | Ayrı izin modeli |

Bu tablo ürün üzerinde test edilmedi. Birinci satırın çalışması diğerlerini doğrulamaz; olumlu ve olumsuz kontroller farklı hücreleri sınar. Ayrıca DAST'ta izinli eylem, gerçek hedef sahibinin test izni yerine geçmez.

## Birden fazla grup etkili yetkiyi değiştirir

Kullanıcı birden fazla gruba ait olabilir ve bu grupların rol/izinlerini alır. Site kısıtları da değerlendirilmelidir; varsayılan grupların site kısıtı yoktur. [Grup modeli](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-groups), [site kısıtları](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/restricting-access-to-sites). Yalnız bir dar gruba bakıp bütün kullanıcıyı dar yetkili ilan etmeyiz.

Özgün örnekte A hem “Eğitim-A okuyucu” hem “Genel bakım” grubuna eklenmiş olsun. İlk grubun adını görmek ikinci grubun etkisini gizler. Kontrol defteri bütün üyelikleri ve gerçek erişim beklentisini birlikte listeler. Rol/grup adları niyeti anlatabilir; etkili izinlerin kanıtı değildir. Kısıtların birleşimini kaynakta açıklanmayan varsayımsal bir deny önceliğiyle tamamlamayız; gerçek hesap incelemesi ayrıca gerekir.

## Rol düzenleme bağımlılık taşır

Bazı izinler başka izinlere bağlıdır; örneğin düzenleme için aynı varlığı görüntüleme gerekir. Yerleşik roller değiştirilemez veya silinemez; özel roller düzenlenebilir. [Rol yönetimi](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-roles). Gri görünen kutu her zaman lisans veya arayüz hatası değildir; bağımlılık olabilir.

Modify settings ve Manage extensions gibi geniş yetkiler, dolaylı yetki etkileri taşıyabilir. Bu yüzden “yalnız ayar değiştirecek” açıklaması dar izin kanıtı sayılmaz. Eğitim matrisinde hangi eylemin hangi veriye ve hangi sonraki işlemlere kapı açtığı yazılır. Bu not istismar denemesi yapmaz; yönetim sözleşmesini açıklar.

## Hedefteki login ayrı kimliktir

DAST kullanıcısı ile scan'in uygulamada kullandığı login farklı sistemlerde yaşar. DAST'ta admin olmak, hedef uygulamada admin olarak tarama yapılmasını gerektirmez. Tersine düşük DAST rolü verilen bir operatörün seçtiği uygulama credential'ı yüksek yetkili olabilir. B27/B28'deki oturum kapsamı bu eksene bağlanır; iki kimliği tek “kullanıcı” alanına sıkıştırmayız.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Sonuç okumak çalışıyor. Scan başlatma da izinli mi? Ayrı eylem izni; çıkarılamaz.
2. Kullanıcı bir dar grupta. Sadece o siteyi görür mü? Diğer üyelikler ve etkili izinler incelenmeden söylenemez.
3. Tabloya DAST kimliği ve hedef login'i ayrı sütunlar olarak ekle. Böylece yönetim erişimiyle uygulama test rolü birbirine karışmaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Role-based access control](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/role-based-access-control)
- [Managing groups locally](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-groups)
- [Restricting access to sites](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/restricting-access-to-sites)
- [Managing roles locally](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-roles)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/role-based-access-control)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-groups)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/restricting-access-to-sites)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/users-and-permissions/managing-roles)
