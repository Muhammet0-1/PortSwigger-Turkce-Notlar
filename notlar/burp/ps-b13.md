---
id: ps-b13
title: User project ve configuration önceliğini çözmek
tur: ders
seviye: orta
on_kosullar:
- B02
- B03
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings
- https://portswigger.net/burp/documentation/desktop/settings/library
- https://portswigger.net/burp/documentation/desktop/settings/project/scope
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B02](ps-b02.md), [B03](ps-b03.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# User project ve configuration önceliğini çözmek

## Hedef ve çalışma zemini

[B02 - Proje ömrü paylaşım ve güvenli yeniden açma](ps-b02.md) sonrasında aynı hedefin iki projede neden farklı sonuç verdiğini açıklayabilmek. Bu dersin kaynakları Community/Professional etiketlidir; kütüphanedeki Scanner görevini kullanmak ayrıca o aracın edition koşuluna bağlıdır. Ayar değişikliği yapılmadı.

## Bir değerin nereden geldiği

Project ayarı mevcut projeye, user ayarı makinedeki Burp kurulumları ve projelerine uygulanır. Bazı alanların **Override options for this project only** seçeneği kullanıcı varsayımını proje için geçersiz kılar. Settings araması ile All/User/Project filtreleri bu kaynağı bulmayı kolaylaştırır. JSON configuration dosyası da davranış taşıyan veri kabul edilmelidir. [Settings](https://portswigger.net/burp/documentation/desktop/settings).

Özgün örnek: kullanıcı düzeyinde kurum upstream proxy'si var; yerel lab projesi başka bağlantı gerektiriyor. Global ayarı değiştirerek labı düzeltmek diğer projelerin bağlantısını etkiler. Proje override'ı bu farkı dar alanda ifade eder. İyi kayıt “proxy kapatıldı” değil, “hangi düzeyde hangi değerle değiştirildi ve önceki değer neydi?” bilgisidir.

## Configuration listesinde sıra

Configuration library görev odaklı ayar kümeleri tutar. Bir kümede tanımlanmayan alan mevcut veya varsayılan değerden gelebilir; birden fazla configuration aynı alanı etkiliyorsa listede alttaki önceliklidir. [Configuration library](https://portswigger.net/burp/documentation/desktop/settings/library).

Sentetik iki küme düşün: `LabDar` timeout=5, scope=`/training/`; `UzunYanıt` timeout=20, scope tanımlamıyor. İkinci altta ise timeout 20 olur, scope hakkında yeni bir karar vermez. “Son dosya yüklendi, bütün ayarlar onunla değişti” varsayımı yanlıştır. Aynı ada sahip iki yapılandırmayı birleştirmek yerine etkin değerleri ve kaynaklarını karşılaştır.

## Scope drop seçeneği ayrı bir kontroldür

Scope tanımıyla out-of-scope isteklerin düşürülmesi ayrı ayarlardır. **Drop all out-of-scope requests** etkin olduğunda Burp, seçilen suite veya custom scope dışındaki giden istekleri düşürür; browser'ın açık talebi de bu denetimden etkilenebilir. [Scope settings](https://portswigger.net/burp/documentation/desktop/settings/project/scope). Bu kontrol, [B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) içindeki yalnız görünüm filtresiyle aynı değildir. Kapsam dışı bağımlılık yüzünden sayfanın eksik görünmesi uygulama zafiyeti veya sunucu arızası olarak yorumlanmamalıdır.

## Karşılaştırma deneyi

Aynı temsilî GET isteğini iki ayar kümesi altında düşün: birinde dar scope/drop açık, diğerinde aynı scope ama drop kapalı. Dış alt kaynak ilkinde engellenebilir; ikincisinde görünüm dışında olsa bile istenebilir. Bu beklenen ayrım ancak yetkili yerel düzende sınanır. Görev izni değişmediği için kontrol amacıyla gerçek üçüncü taraf trafiği üretme.

Pozitif kontrol değiştirilen alanın beklenen davranışı; negatif kontrol ilgisiz alanların sabitliğidir. Bir ayarı restore defaults yapmak da değişikliktir: bütün project grubunu sıfırlamak scope veya Logger capture filtresini beklenmedik değiştirebilir. En küçük ayar kümesini seçmek teşhisi okunabilir kılar.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Yeni projede eski upstream görünüyor. Hangi açıklama önce incelenir? User ayarı ve proje override durumu; yeni projeyi bozuk kabul etme.
2. İkinci configuration scope içermiyor. Scope kesin boşalır mı? Hayır, tanımlanmayan değer mevcut/varsayılan kaynaktan gelebilir.
3. Ayar değişim kaydı yaz: alan, önceki değer, yeni değer, user/project düzeyi, hipotez, geri alma ve karşılaştırma. Bu yedi bilgi düzeltme ile tesadüfi sonuç farkını ayırır.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Settings](https://portswigger.net/burp/documentation/desktop/settings)
- [Configuration library](https://portswigger.net/burp/documentation/desktop/settings/library)
- [Scope settings](https://portswigger.net/burp/documentation/desktop/settings/project/scope)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/library)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/project/scope)
