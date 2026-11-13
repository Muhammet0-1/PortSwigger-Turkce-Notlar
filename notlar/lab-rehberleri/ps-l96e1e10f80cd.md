---
id: ps-l96e1e10f80cd
title: Mass Assignmentta Görünen ve Yazılabilir Alanı Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A13-03
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-03](../academy/ps-a13-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı API/login/Burp/lab yok  

# Mass Assignmentta Görünen ve Yazılabilir Alanı Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting a mass assignment vulnerability  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability)

GET response alanından aday property çıkarma ile POST'ta yetkisiz kalıcı iş etkisini ayrı kanıtlamak.

Ön koşullar: [A13-03 - Gizli Parametre Mass Assignment ve Alan Yetkisini Ayırmak](../academy/ps-a13-03.md)

## Önce kendi modelini kur

1. GET ve POST şemaları hangi alanlarda ayrılıyor?
2. Yanlış tip ve geçerli tip neyi kanıtlar?
3. Checkout sonucu hangi kalıcı iş etkisini göstermeli?

Endpoint, method, temsil, kimlik, nesne/alan yetkisi ve son iş etkisini ayrı kutulara yaz. Keşif veya hata tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Aynı kaynak için read ve write gövdelerini karşılaştır.

> **Tip:** İpucu 2
> Response-only alanı LAB_HIDDEN_FIELD diye etiketle.

> **Tip:** İpucu 3
> Önce yanlış tip ret kontrolü, sonra zararsız geçerli değer.

> **Tip:** İpucu 4
> Normal checkoutı yetersiz-kredi baselineı olarak sakla; etkiyi yalnız değiştirilmiş POST /api/checkout yanıtı ve lab tamamlanma markerıyla karşılaştır.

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

Read-field, write-allowlist, wrong-type, valid-type ve final-total sütunlarıyla tablo kur.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s96e1e10f80cd.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Proxy, Repeater ve checkout kullanır; burada sepet, indirim, kredi veya sipariş değiştirilmedi. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. 3 community medya başlığı açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability)
