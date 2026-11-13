---
id: ps-b62
title: Intruder havuzunda ortak kapasiteyi ve gerçek istek bütçesini ayırmak
tur: ders
seviye: orta
on_kosullar:
- B58
- B26
- B17
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/resource-pool
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B58](ps-b58.md), [B26](ps-b26.md), [B17](ps-b17.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder havuzunda ortak kapasiteyi ve gerçek istek bütçesini ayırmak

## Hedef ve ön koşul

[B58 - Intruder attack type seçimini kombinasyon hesabıyla açıklamak](ps-b58.md), [B26 - Audit bütçesini hız doğruluk ve atlanan kapsamla okumak](ps-b26.md) ve [B17 - HTTP ayarları streaming ve bağlantı ömrü](ps-b17.md) sonrasında “kaç payload”, “kaç aynı anda işlem” ve “kaç gerçek istek” sorularını ayrı yanıtla. Bu not kaynak havuzunun Intruder'a özgü paylaşımını ve görünmeyen ek isteklerin deney tasarımını ele alır. Hiçbir hız denemesi veya trafik üretimi yapılmadı; sayılar sonlu masa başı örneklerdir.

## Havuz sınırı onu paylaşan görevler içindir

Aynı resource pool içindeki görevler kaynak sınırını paylaşır. Yeni havuz, yapılandırılan attack başlatıldığında oluşturulur. Havuzda maksimum eşzamanlı istek, sabit/rastgele/artırımlı gecikme ve seçili yanıt kodlarına bağlı yavaşlatma ayarları bulunur. Görev başka havuza taşınabilir. [Kaynak havuzu](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/resource-pool#resource-pool-settings).

Özgün modelde A ve B görevleri aynı iki yuvalı havuzu paylaşsın. “Her görev iki istek gönderebilir, toplam dört olur” yorumu ortak kapasiteyi görev başına kapasite sanır. Bir görev boşluk buldukça ilerleyebilir; belirli sırada adil paylaşım garantisi bu modelde varsayılmaz. Daha sonra B başka havuza taşınırsa önceki toplam sınır artık iki görevi birlikte kısıtlamaz. Deney raporunda görev-havuz ilişkisi de ayar kadar önemlidir.

## Eşzamanlılık hızın üst sınırıyla aynı değildir

İki istek yuvası ve her yanıtın yaklaşık yarım saniye sürdüğü ideal bir sistemde kaba kapasite hesabı saniyede dört tamamlanmadır. Aynı yuvada süre onda bir saniyeye düşerse sayı değişir. Bu basit oran kuyruk, gecikme, bağlantı kurulumu ve sunucu değişkenliğini yok sayar; gerçek ürün ölçümü değildir. Eşzamanlılık değerini “saniyede iki istek” diye okumamak için karşıörnek olarak kullanılır.

Sabit aralık, rastgele aralık ve yanıt koduyla yavaşlama farklı davranışlar doğurur. Geçici yavaşlatma tepkisi, bütün hedefler için kalıcı bir güvenli hız garantisi değildir. Yetkili çalışmada izin verilen hız ve toplam istek sınırı dış koşuldur; araç ayarı bu koşulu izlemek için tasarlanır. Bu ders yalnız hesap ve kontrol gereksinimini gösterir.

## Üretilen varyant ile gönderilen mesaj ayrılır

Attack settings isteğe bağlı değişmemiş baseline'ı sonuçta 0 numarasıyla ekleyebilir; ağ hatası yeniden denemeleri ve yönlendirmeler ek trafik doğurabilir. Content-Length güncellemesi ve HTTP bağlantı tercihleri de istek biçimini etkiler. [Ek davranışlar](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings).

Özgün bütçede 12 temel varyant, bir baseline, iki yeniden gönderim ve üç ek yönlendirme isteği tanımlarsak toplam 18 mesaj vardır. Bunlar birbirinden ayrılmış sayımlardır; bir redirect zincirinin bütün mesajlarını tek sonuç satırı diye saymıyoruz. Buna karşılık yalnız tabloda 13 satır görünmesi 13 ağ mesajı gönderildiğini kanıtlamaz. Ağ hatası sunucunun isteği hiç işlemediğini de garanti etmez.

## Yönlendirme zinciri deney bağlamını değiştirebilir

Yönlendirme izleme ve yönlendirmede gelen cookie'leri işleme ayrı ayarlardır. [Yönlendirmeler](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings#redirections). Kendi modelimizde katalog yanıtı başka bir oturum durumuna geçiren sayfaya yönlendirirse sonraki deneme öncekiyle aynı başlangıç koşulunda olmayabilir. Son yanıtı tek başına incelemek ilk hata veya geçişi gizler.

Kontrol defterinde ilk yanıt, ara adımlar ve son yanıt birbirinden ayrılır; havuz, yeniden deneme ve cookie kararları kayda girer. [B18 - Cookie jar ile hesap ve oturum bağlamını korumak](ps-b18.md) cookie jar'ın genel rolünü anlatır. Burada kazanım, aynı payload'ın farklı yol ve durumla sonuçlanabileceğini bütçe hesabına da taşımaktır. Auto-pause sinyal koşuluna göre duraklatabilir; ilk hatalı veya beklenmeyen durumdan sonra kalan isteklerin tümünün iptal edilmiş olduğunu varsaymak doğru bir kanıt yöntemi değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İki görev üç yuvalı tek havuzda. Altı eşzamanlı istek varsayımı doğru mu? Hayır; ortak sınır üçtür. Gerçek zamanlama ayrıca gözlenmelidir.
2. 8 varyant, 1 baseline, 2 retry ve toplam 4 ek redirect mesajı kaç eder? 15; sonuç satırı sayısı bunları tek tek temsil etmeyebilir.
3. Bir bütçe tablosu tasarla. Temel varyant, baseline, retry, redirect ve toplam sütunlarını ayrı tut; gerçekleşen sayıları planlanan üst sınırla karşılaştır. Sunucu tarafı işlemin tekrar edilme riskini mesaj sayısından bağımsız kaydet.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder resource pools](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/resource-pool)
- [Burp Intruder attack settings](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/resource-pool)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings)
