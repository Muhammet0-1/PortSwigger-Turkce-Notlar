---
id: ps-lab415aa18d70
title: API Dokümantasyonundan Yetkili İşlem Sınırını Kurmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A13-01
- A13-02
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-01](../academy/ps-a13-01.md), [A13-02](../academy/ps-a13-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı API/login/Burp/lab yok  

# API Dokümantasyonundan Yetkili İşlem Sınırını Kurmak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting an API endpoint using documentation  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation)

Exposed dokümantasyonu bulma ile state-changing operationın gerçekten yetkili ve etkili olmasını ayırmak.

Ön koşullar: [A13-01 - API Keşfinde Dokümantasyon ve Endpoint Envanterini Ayırmak](../academy/ps-a13-01.md) · [A13-02 - HTTP Method Media Type ve Gizli Endpoint Davranışını Karşılaştırmak](../academy/ps-a13-02.md)

## Önce kendi modelini kur

1. Normal UI hangi endpointi gösterir?
2. Base path ve belge görünürlüğü nasıl doğrulanır?
3. Method, kimlik, nesne ve son etki hangi sırayla kaydedilir?

Endpoint, method, temsil, kimlik, nesne/alan yetkisi ve son iş etkisini ayrı kutulara yaz. Keşif veya hata tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce normal profil güncelleme isteğini incele.

> **Tip:** İpucu 2
> Resource path'ten base path'e doğru ilerlerken her yanıtı sınıflandır.

> **Tip:** İpucu 3
> Dokümanda state-changing operationı bul; hedefi LAB_TARGET_OBJECT etiketiyle düşün.

> **Tip:** İpucu 4
> Son etkiyi ayrı GET veya UI markerıyla doğrula.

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

Route, method, auth, object, expected status ve final-state sütunlarıyla tek satırlık operation kartı oluştur.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sab415aa18d70.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Burp browser, Proxy, Repeater ve interaktif belgeyi kullanır; bu görev istek veya silme yapmadı. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. 3 community medya başlığı açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation)
