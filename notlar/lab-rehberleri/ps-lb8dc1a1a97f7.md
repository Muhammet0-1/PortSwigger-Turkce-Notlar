---
id: ps-lb8dc1a1a97f7
title: Kullanılmayan Endpointte Method ve Media Type Sınırını Ölçmek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A13-02
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-02](../academy/ps-a13-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı API/login/Burp/lab yok  

# Kullanılmayan Endpointte Method ve Media Type Sınırını Ölçmek

## Lab kartı ve hedef

**Resmî başlık:** Finding and exploiting an unused API endpoint  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint)

UI'nin kullanmadığı operationı method, authentication, media type, body schema ve kalıcı fiyat etkisi kapılarıyla ayırmak.

Ön koşullar: [A13-02 - HTTP Method Media Type ve Gizli Endpoint Davranışını Karşılaştırmak](../academy/ps-a13-02.md)

## Önce kendi modelini kur

1. Normal product GET'i hangi route'u gösterir?
2. Method değişimi hangi hata katmanlarını açar?
3. Fiyat response'u ile gerçek checkout etkisi nasıl ayrılır?

Endpoint, method, temsil, kimlik, nesne/alan yetkisi ve son iş etkisini ayrı kutulara yaz. Keşif veya hata tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce GET baseline'ı.

> **Tip:** İpucu 2
> OPTIONS/Allow yalnız destek ipucudur.

> **Tip:** İpucu 3
> State-changing methodta auth ve media type hatalarını ayrı ele.

> **Tip:** İpucu 4
> LAB_PRICE değişimini ürün ve checkout markerlarında doğrula.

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

GET, OPTIONS ve state-changing method için auth, Content-Type, body ve final-state matrisi oluştur.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sb8dc1a1a97f7.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Repeater ve alışveriş akışını kullanır; bu görev ürün, fiyat veya sipariş değiştirmedi. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. 3 community medya başlığı açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint)
