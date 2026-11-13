---
id: ps-lff610b0c3a29
title: Focus Olayı, Event Path ve orderBy Bağını Okumak
tur: lab rehberi
seviye: expert
on_kosullar:
- A15-06
- A15-09
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-06](../academy/ps-a15-06.md), [A15-09](../academy/ps-a15-09.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Focus Olayı, Event Path ve orderBy Bağını Okumak

## Lab kartı ve hedef

**Resmî başlık:** Reflected XSS with AngularJS sandbox escape and CSP  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp)

CSP altında inline HTML handlerı yerine AngularJS directive/event expression yorumunun nasıl farklı bir yürütme yolu oluşturduğunu anlamak.

Ön koşullar: [A15-06 - İstemci Şablon Enjeksiyonu AngularJS Sürüm ve Sandbox Sınırı](../academy/ps-a15-06.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. CSP hangi doğrudan script yolunu engelliyor?
2. `ng-focus` ifadesi hangi browser event nesnesine erişir?
3. `orderBy` filtresi event pathindeki `window` nesnesiyle neden ilişkilidir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce CSP engelini, sonra AngularJS directive kabulünü ayır.

> **Tip:** İpucu 2
> Focus olayının fragmentle tetiklenmesi hangi ek koşulu ister?

> **Tip:** İpucu 3
> Kamu çözümündeki `composedPath()` ve açıklamadaki `path` sözcüklerini aynı her-browser garantisi sayma.

İpuçları açıklama içinde katlanır; önce soruları yanıtla. Exact kamu payloadı, credential, geçici lab hostu, gerçek kullanıcı değeri ve token kasaya alınmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının yetkili çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Labın normal davranış sınıfı | Başlangıç isteği/yanıtı ve aktör |
| Mekanizma | Kamu açıklamasındaki sınır | Kontrollü değişken, tarayıcı bağlamı, negatif kontrol |
| Etki | Resmî tamamlanma koşulu | Etkiyi ve son durumu gösteren kanıt |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya doğrulanmış kayıt |

## Alıştırma

LAB_FOCUS_TARGET → AngularJS event → event path → filter argümanı zincirini çiz; CSP ve sandboxın hangi aşamada devreye girdiğini belirt.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sff610b0c3a29.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kurban teslimi, cookie okuma, exploit server veya AngularJS browser çalıştırması yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp)
