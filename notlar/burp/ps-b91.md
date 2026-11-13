---
id: ps-b91
title: DAST GitLab ve Trello bağlantılarında kimlik ve sürüm sınırı
tur: ders
seviye: orta
on_kosullar:
- B88
- B90
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-trello
- https://docs.gitlab.com/security/tokens
- https://docs.gitlab.com/administration/settings/account_and_limit_settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu sürüm çifti doğrulanmadı
edition: DAST Cloud/Self-hosted manual akışları; connector ve sağlayıcı koşulları
  ayrı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B88](ps-b88.md), [B90](ps-b90.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted manual akışları; connector ve sağlayıcı koşulları ayrı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu sürüm çifti doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST GitLab ve Trello bağlantılarında kimlik ve sürüm sınırı

## Hedef ve ön koşul

[B88 - DAST Jira bağlantısında hesap yetkisi ve ticket şemasını ayırmak](ps-b88.md) ve [B90 - DAST ticket ilişkilerinde kanıt erişimi gruplama ve unlink anlamı](ps-b90.md) sonrasında GitLab/Trello connector'larında yönetici kurulum yetkisini dış sistemde işlem yapan kimlikten ayır. Manual kullanım sayfaları Cloud/Self-hosted olarak işaretli; connector sayfalarının sürüme bağlı ayrıntıları ayrıca okunur. Token üretilmedi, OAuth izni verilmedi, global ayar değiştirilmedi ve dış kayıt açılmadı.

## Kurulum aktörü ile işlem kimliği farklıdır

GitLab belgesi DAST/GitLab yönetici erişimi ve proje için Maintainer/Owner ön koşulunu; bağlantı kullanıcısını ise seçilen projelere Reporter olarak ekleme modelini anlatır. Impersonation token belirli kullanıcı adına işlem içindir ve api scope ile tarif edilir. [GitLab bağlantısı](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab#prerequisites).

Bu rolleri tek “admin token” cümlesine indirmemek gerekir. Özgün tabloda A kurulumu yapan kişi, B otomasyonun adına ticket açtığı hesap, C ticket'ı okuyan geliştirici olsun. A'nın erişebildiği her projeyi B'nin de görmesi şart değildir; C'nin okuyabilmesi ise başka kontroldür. Böylece kurulum kolaylığı için seçilen güçlü bir insan hesabının etkisini fark etmek mümkün olur.

[GitLab'ın token rehberinin impersonation bölümü](https://docs.gitlab.com/security/tokens/#impersonation-tokens), bu türün yönetici tarafından belirli kullanıcı için üretildiğini ve scope/son kullanma tarihinin sınırlanabildiğini doğrular. Bu kaynak bütün GitLab token türlerinin DAST connector'ına takılabilir olduğunu söylemez. “Daha dar token var” bilgisi tek başına connector uyumluluğu kanıtı değildir.

## Sürümü belirsiz workaround genel kurala dönüşmemeli

PortSwigger sayfası prefix nedeniyle 20 karakter sınırına takılan token için instance prefix'ini boşaltma workaround'u içeriyor. Hangi kurulu DAST/GitLab sürüm çiftinde hâlâ gerektiği sayfada belirlenmemiş. Bu, burada denenmiş bir sorun veya uygulanmış çözüm değildir. [Belgedeki not](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab#generate-a-gitlab-impersonation-token).

GitLab'ın [güncel prefix ayarı](https://docs.gitlab.com/administration/settings/account_and_limit_settings/#personal-access-token-prefix) global bir yönetim ayarıdır; token ayırt etme ve secret detection davranışıyla ilişkilidir. Bu nedenle yalnız bu connector paragrafına dayanarak bütün ortam için değişiklik önerisi üretmiyoruz. Doğru inceleme kaydı ürün sürümleri, token türü, reddin oluştuğu katman ve gizlenmiş hata bilgisini birlikte tutar.

Özgün teşhis örneğinde form bir değeri uzunluk yüzünden reddediyor olsun. Bu, dış API'nin token yetkisini değerlendirdiğini göstermez; istek henüz oraya ulaşmamış olabilir. Tersinde bağlantı kabul edilip proje görünmüyorsa yalnız metin uzunluğunu değiştirmek ilgisizdir. Token'ı kesmek veya prefix'ini elle silmek de aynı credential'ın eşdeğer gösterimi kabul edilmez. Bu örnek runtime sonucu değil, katmanları ayıran düşünce deneyidir.

## Manual seçenek listesi ile automatic eşik ayrı ayardır

GitLab connector'ında manual proje/tip girdileri ayrı tanımlanır; automatic seçim minimum severity/confidence üzerinden yapılır. Trello'da manual board/list eşleşmeleri, automatic için hedef board/list ve eşikler vardır. Her iki bağlantıda yapılandırmayı tamamlamak için en az bir mod etkinleştirilir. [GitLab modları](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab#enable-gitlab-issues-to-be-raised-manually), [Trello modları](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-trello#enable-manual-trello-card-creation).

B89'daki Jira seçili kümelerini bütün connector'lara aynı UI davranışı olarak aktarma. Özgün uygulama defterinde “izinli seçenekler” ve “kendiliğinden dış yazma koşulu” ayrı sütunlardır. Bir projeyi elle seçilebilir yapmak, her issue'nun otomatik gönderileceğini ifade etmez. Yüksek eşik seçmek de alttaki issue'ları DAST'tan silmez; bu ders sadece dış iş akışına yönlendirmeyi ele alır.

## Trello erişimi board kimliğine bağlı okunur

Trello bağlantısı belirli kullanıcı, API key ve authorization token akışıyla kurulur; ayrı kullanıcıya verilen board erişimi sunulan kapsamı belirler. [Kimlik ve izin](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-trello#connect-burp-suite-dast-to-trello).

Özgün örnekte “Eğitim” adlı iki board olsun; biri eski, biri yeni ekibe ait. Etiket eşitliği yeterli kimlik değildir. Bağlantı hesabı, board ilişkisi, listesi ve kayıt hedefi birlikte kaydedilir. Yanlış board'a düşmüş doğru teknik açıklama, doğru teslim sayılmaz. B90'daki dış kayıt ilişkisi bu yönlendirme kararından sonra gelir.

Dersin çıkarımı bütün platformların aynı dedup, kapanma veya senkronizasyon davranışını paylaştığı değildir. Jira için belgelenen proje bazlı tekrar mantığını GitLab/Trello'ya kanıtsız genellemeyiz. Eksik özellik bilgisi açık kalır; ekrandaki benzer “Create” düğmesi aynı yaşam döngüsü sözleşmesi sağlamaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Kurulumu admin yaptı. Otomasyonun bütün projelerde admin olması gerekir mi? Böyle bir sonuç çıkmaz; kurulum aktörü ve işlem hesabının rolü ayrı incelenir.
2. Belge 20 karakter workaround'u anlatıyor. Güncel bütün sürümlerde prefix silinir mi? Hayır. Sürüm/katman kanıtı yok; global ayarın etkisi ve desteklenen connector yolu ayrıca değerlendirilir.
3. İki board aynı adla görünüyor. Bir yönlendirme tablosu çiz. Hesap, board kimliği/bağlamı, listesi ve beklenen alıcıyı yaz; adı tek anahtar olarak kullanma.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026: iki PortSwigger gövdesi tamamen, GitLab rehberlerinde yalnız bağlantılı seçili token/prefix bölümleri okundu. Kısmi okumalar tam belge okuması olarak işaretlenmedi. Burp/DAST veya sağlayıcı runtime doğrulaması yok.

- [Integrating Burp Suite DAST with GitLab - PortSwigger](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab)
- [Integrating Burp Suite DAST with Trello - PortSwigger](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-trello)
- [GitLab token overview](https://docs.gitlab.com/security/tokens)
- [GitLab account and limit settings](https://docs.gitlab.com/administration/settings/account_and_limit_settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-gitlab)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/integrating-trello)
- [docs.gitlab.com](https://docs.gitlab.com/security/tokens)
- [docs.gitlab.com](https://docs.gitlab.com/administration/settings/account_and_limit_settings)
