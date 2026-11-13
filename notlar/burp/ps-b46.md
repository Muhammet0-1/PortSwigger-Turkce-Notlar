---
id: ps-b46
title: CSRF PoC üretiminde tarayıcı isteği ile editör isteğini karşılaştırmak
tur: ders
seviye: orta
on_kosullar:
- PF06
- PF03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF06](../temeller/ps-pf06.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# CSRF PoC üretiminde tarayıcı isteği ile editör isteğini karşılaştırmak

## Hedef ve ön koşul

[PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md) ve [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) sonrasında bir HTTP isteğinden üretilen HTML'in aynı işlemi gerçekten yapabilmesi için gerekli koşulları ayır. Generate CSRF PoC Professional özelliğidir. Bu derste HTML üretilmedi, Test in browser açılmadı ve hiçbir hesap işlemi yapılmadı.

## Üretilen metin yürütülmüş kanıt değildir

Araç seçilen isteği form veya JavaScript ile üretmeye çalışır; request düzenlenince Regenerate gerekir. Auto tekniği uygun biçimi seçer, elle uygun olmayan teknik seçildiğinde best-effort çıktı ve uyarı olabilir. [PoC üretimi](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc). Çıktının varlığı, tarayıcının aynı baytları ve kimlik bağlamını göndereceği anlamına gelmez.

Özgün masa başı örnekte Repeater isteği JSON gövdeli bir renk tercihi değişikliği olsun. Editör istenen header'ı serbestçe yazabilir; tarayıcı formunun izin verilen biçimleri farklıdır. İki araç aynı URL'ye gidiyor diye taşıdıkları Content-Type, gövde ve cookie koşulları eşit sayılmaz. Deney taslağı, tarayıcının gerçekten üretebileceği istekle sunucunun kabul ettiği sözleşmeyi karşılaştırır.

## Gövdeyi eşlemek Content-Type eşlemek değildir

Plain-text form bazı özel gövdeleri üretmeye yardımcı olabilir; kaynak bu teknikte eşittir karakteri gereksinimini ve Content-Type farkını açıklar. Cross-origin XHR başka tarayıcı kısıtları ve preflight gereksinimleriyle karşılaşabilir. [Teknik koşullar](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc). Gövde metni benzer görünse bile sunucu biçim nedeniyle reddedebilir.

Özgün kontrol matrisinde üç satır kur: beklenen JSON ve doğru tür, aynı gövde ve text/plain türü, bozuk gövde ve doğru tür. İlk satır işlevin temel sözleşmesini; ikinci tür toleransını; üçüncü gövde parser'ını ayırır. Bu satırlar test edilmiş sonuç değildir. Her satırın dönüş durumunu uydurmak yerine yetkili incelemede hangi soruyu yanıtlayacağını belirtiriz.

## Cookie ve işlem yetkisi ayrı halkalardır

Bir çapraz site isteğinin oluşturulabilmesi, kullanıcının oturum bilgisinin o bağlamda taşındığını veya sunucunun işlemi kabul ettiğini garanti etmez. Cookie politikası, token kontrolü ve yeniden doğrulama gibi mekanizmalar farklı halkaları etkiler. CORS üzerinden yanıtı okuyabilmek ile durum değiştiren isteğin kabul edilmesi de aynı soru değildir; PF06 bu ayrımı açıklar.

Sentetik bir yanıt 200 olsa bile yalnız hata sayfası dönmüş olabilir. İşlev etkisi, örneğin yerel eğitim kartının önceki ve sonraki renginin değişmesiyle ilişkilendirilir. Gerçek kullanıcı veya hassas işlem yerine zararsız fixture tasarlamak, incelenen mekanizmayı netleştirir. Bu derste ne fixture çalıştırıldı ne etki doğrulandı.

## Otomatik gönderim inceleme dosyasını eyleme dönüştürür

Include auto-submit script seçeneği, JavaScript açık tarayıcıda sayfa yüklenince istek üretir. [Seçenekler](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc#csrf-poc-options). Bu yüzden üretilen dosyayı “yalnız açıp bakmak” da eylem doğurabilir. Güvenli inceleme taslağı kaynak metnini önce okur, gerçek hedef ve secret içermediğini kontrol eder; çalışma ancak tanımlı yetkili lab koşullarında ayrı adım olur.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. HTML oluştu, CSRF kesin mi? Hayır; gerçek tarayıcı isteği, oturum ve kabul edilen işlem etkisi henüz gösterilmedi.
2. JSON baytları aynı ama Content-Type farklı. Eşdeğer istek mi? Sunucu sözleşmesine göre farklı davranabilir; gövde ve tür ayrı kontrol edilir.
3. Üç satırlı matrise cookie ve önce/sonra durum sütunu ekle. Böylece parser reddi, kimlik eksikliği ve gerçek değişiklik birbirinden ayrılır.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Generate CSRF PoC](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/engagement-tools/generate-csrf-poc)
