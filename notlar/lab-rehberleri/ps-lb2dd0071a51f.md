---
id: ps-lb2dd0071a51f
title: İç API Query Birleştirmesinde SSPP Zincirini Kanıtlamak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A13-04
kaynaklar:
- https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-04](../academy/ps-a13-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı API/login/Burp/lab yok  

# İç API Query Birleştirmesinde SSPP Zincirini Kanıtlamak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting server-side parameter pollution in a query string  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string)

Dış parametrenin iç query'ye nasıl katıldığını, alan seçimini ve son güvenlik etkisini ayrı kapılarla modellemek.

Ön koşullar: [A13-04 - SSPP Query Birleştirme ve Çift Parametre Semantiği](../academy/ps-a13-04.md)

## Önce kendi modelini kur

1. Normal ve bilinmeyen kullanıcı yanıtı nedir?
2. Ayırıcı ve kesme sinyalleri hangi iç yapı hipotezlerini doğurur?
3. İç alan adını bilmek gizli değeri veya hesap etkisini kanıtlar mı?

Endpoint, method, temsil, kimlik, nesne/alan yetkisi ve son iş etkisini ayrı kutulara yaz. Keşif veya hata tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce aynı isteği tekrar ederek baseline kur.

> **Tip:** İpucu 2
> Zararsız bilinmeyen parametre ile iç parser sinyali ara.

> **Tip:** İpucu 3
> Kesme kontrolü eksik zorunlu alanın adını ima edebilir.

> **Tip:** İpucu 4
> İleri adımda alan adını kaynak JavaScript ve response semantiğiyle çaprazla.

İpuçları kademelidir. Exact kaynak route'u, kullanıcı adı, credential, payload, ürün/değer veya geçici token kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Normal API/UI akışı | Gerçek request ve normal final-state |
| Mekanizma | Kaynakta anlatılan API sınırı | Tek değişkenli gözlem ve alternatifler |
| Etki | Resmî tamamlanma koşulu | Gerçek nesne/hesap/iş sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya kanıtı |

## Alıştırma

Baseline, invalid-param, truncation, valid-field ve final-consumption satırları için beklenen iç request hipotezi tablosu çiz.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sb2dd0071a51f.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Repeater, Intruder ve normal recovery akışını kullanır; burada token çıkarımı, login veya silme yoktur. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. 3 community medya başlığı açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string)
