---
id: ps-b51
title: DAST scanning pool ağ yolu ve eşzamanlılık sınırları
tur: ders
seviye: orta
on_kosullar:
- B48
- B30
- B50
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/scanning-pools
- https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/scanning-pools
- https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/self-hosted/scanning-pools
- https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/configuring-network-and-firewall-settings
- https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/assigning-scan-limits
- https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/managing-scanning-machines
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B48](ps-b48.md), [B30](ps-b30.md), [B50](ps-b50.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST scanning pool ağ yolu ve eşzamanlılık sınırları

## Hedef ve ön koşul

[B48 - DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak](ps-b48.md) ve [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](ps-b30.md) sonrasında siteye hangi worker'ın ulaşacağını, bağlantının nereden çıkacağını ve kapasitenin hangi ölçüyle sınırlandığını ayır. Cloud üzerindeki self-hosted worker'lar ile standard self-hosted dağıtımların pool kuralları ele alınıyor; Kubernetes veya CI için aynı davranış varsayılmıyor. Ağ/firewall değişikliği yapılmadı.

## Pool bir eşleştirme kuralıdır

Scanning pool self-hosted makinelerle siteleri ilişkilendirir; siteyi aynı pool'daki uygun makineler tarar. Cloud instance içinde self-hosted worker pool'u kullanılabilir. Standard self-hosted pool belgesi Kubernetes'i ve CI-driven scan'leri bu tahsisin dışında tutar. [Cloud pool](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/scanning-pools), [self-hosted pool](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/self-hosted/scanning-pools).

Özgün modelde A pool'u iç ağdaki eğitim uygulamasına ulaşabiliyor, B pool'u yalnız dış eğitim segmentine erişiyor olsun. Siteyi B'ye bağlamak login veya zafiyet kontrolü başarısızlığından önce temel erişim hatası doğurabilir. Pool adı “güvenli” olsa bile firewall yolu ayrıca gerekir. Pool mekanizmasını ağ izolasyonu veya hedef test izninin yerine koymayız.

## Trafik kaynağını deployment adına bakarak tahmin etme

Site firewall'ı Cloud scanner, self-hosted worker veya CI container/agent kaynağına göre farklı giriş yolu görür. OAST için hedefin dışarıya bağlantısı ayrı akıştır. [Network ayarları](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/configuring-network-and-firewall-settings). Dashboard'a erişebilmek bu iki yolun çalıştığını göstermez.

Üç ok çiz: operatör→dashboard, worker→hedef, hedef→OAST altyapısı. İkinci ok kapalıysa audit yanıt alamaz; üçüncü ok kapalıysa bazı OAST gözlemleri eksik kalabilir. Üçüncü okun sessizliği uygulamanın dış etkileşim oluşturamadığının kesin kanıtı değildir; ağ kısıtı alternatif açıklamadır. Canlı health check veya callback bu derste yapılmadı.

## Scan limiti request rate değildir

Standard sabit worker için concurrent scan limit aynı anda çalışan scan sayısını sınırlar; yeni makinelerde belge varsayılanı bir olarak verir. Makine kapasitesi ve lisans ayrıca etkilidir. [Scan limit](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/assigning-scan-limits). Bir scan içinde birçok istek olabilir; iki scan sınırı saniyede iki istek demek değildir.

Özgün bütçe tablosu worker başına scan sayısı, scan başına istek davranışı ve hedefin izin verilen trafik bütçesini ayrı yazar. İlkini düşürmek toplam yükü azaltabilir, fakat doğrudan üçüncünün sağlandığını ispatlamaz. Kaynak kapasitesi ile hedef koruması farklı sorumluluklardır. Throttle gibi davranışlar B50'deki etkin custom ayarlarla birlikte incelenir.

## Bağlantı kimliği ile çalışan ömrü ayrıdır

Cloud self-hosted worker token'ı kullanıldığı aktif scan varken iptal edilemez; iptalden sonra ilgili makineler disconnected görünür. [Worker token yönetimi](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/managing-scanning-machines#managing-authentication-tokens). Token iptaliyle makinenin işletim sisteminden kaldırılması aynı işlem değildir. Bu derste hiçbir token görülmedi veya değiştirilmedi.

Kapanış kaydı “pool atandı” yerine beklenen worker, ağ yolu, kapasite ve doğrulama sınırını taşır. Yanıt alınamayan scan'i sıfır bulgulu başarılı kapsam olarak sunmamak gerekir; hangi okun doğrulanamadığı yazılır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Site ve worker farklı pool'da. Yalnız login'i düzeltmek yeterli mi? Önce uygun worker tahsisi ve ağ erişimi incelenir.
2. Concurrent scan=2, hız 2 istek/saniye mi? Hayır; scan eşzamanlılığı farklı ölçüdür.
3. Üç oklu çizime her okun kanıtını ekle. Yönetim erişimi, hedef yanıtı ve OAST gözlemi birbirinin yerine geçmez.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Managing scanning pools](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/scanning-pools)
- [Scanning pools for Cloud instances of Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/scanning-pools)
- [Scanning pools for self-hosted instances of Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/self-hosted/scanning-pools)
- [Configuring network and firewall settings for a site](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/configuring-network-and-firewall-settings)
- [Assigning scan limits](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/assigning-scan-limits)
- [Managing self-hosted scanning machines with a Cloud instance](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/managing-scanning-machines)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/scanning-pools)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/scanning-pools)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/self-hosted/scanning-pools)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/configuring-network-and-firewall-settings)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/assigning-scan-limits)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-scanning-resources/cloud/managing-scanning-machines)
