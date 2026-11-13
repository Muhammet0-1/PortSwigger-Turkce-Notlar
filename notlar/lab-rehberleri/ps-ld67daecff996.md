---
id: ps-ld67daecff996
title: REST URL SSPPde Yol Yorumunu Kanıtlamak
tur: lab rehberi
seviye: expert
on_kosullar:
- A13-05
kaynaklar:
- https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-05](../academy/ps-a13-05.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı API/login/Burp/lab yok  

# REST URL SSPPde Yol Yorumunu Kanıtlamak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting server-side parameter pollution in a REST URL  
**Seviye:** EXPERT  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url)

Dış scaların sunucu tarafı istekte query veya path olarak yorumlanmasını, eşdeğer yol gözlemlerini ve son etki kanıtını kademeli ayırmak.

Ön koşullar: [A13-05 - SSPP REST Yolu Yapısal Veri ve Savunma Sınırları](../academy/ps-a13-05.md)

## Önce kendi modelini kur

1. Girdi sunucu tarafı query mi path mi içine ekleniyor?
2. Eşdeğer yol gösterimleri hangi bileşende normalize ediliyor?
3. Bir route veya hata sınıfı değişimi hangi alternatif açıklamalarla sınanmalıdır?

Endpoint, method, temsil, kimlik, nesne/alan yetkisi ve son iş etkisini ayrı kutulara yaz. Keşif veya hata tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Normal recovery baseline'ını tekrarla.

> **Tip:** İpucu 2
> Zararsız path sınıfı sinyalleriyle query/path hipotezini ayır.

> **Tip:** İpucu 3
> İleri ipucu: base dışına çıkmadan önce dot segment eşdeğerliğini ölç.

> **Tip:** İpucu 4
> İleri ipucu: belge ve sürüm yalnız route/field envanteridir; final etki ayrı.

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

Baseline, eşdeğer-yol, reddedilen-yol, route-keşfi ve final-etki satırları için gözlem ile iddiayı ayıran tablo yaz.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sd67daecff996.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Repeater ve kademeli bir recovery akışı kullanır; burada path denemesi, token veya hesap işlemi yoktur. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. 3 community medya başlığı açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url)
