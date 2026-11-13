---
id: ps-lca4355fc376b
title: NoSQL Enjeksiyonunu Kontrollü Karşılaştırmalarla Saptamak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A12-02
kaynaklar:
- https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp/veritabanı
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A12-02](../academy/ps-a12-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp/veritabanı yok  

# NoSQL Enjeksiyonunu Kontrollü Karşılaştırmalarla Saptamak

## Lab kartı ve hedef

**Resmî başlık:** Detecting NoSQL injection  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)

Kategori filtresindeki syntax etkisini ve görünmemesi gereken kayıt sonucunu ayrı kanıtlamak.

Ön koşullar: [A12-02 - Sözdizimi Enjeksiyonunda Bağlam ve Koşullu Kanıt](../academy/ps-a12-02.md)

## Önce kendi modelini kur

1. Normal kategori baseline'ı nedir?
2. Geçersiz, dengelenmiş ve true/false kontroller hangi sırayla gider?
3. Body farkı ile yayımlanmamış ürün markerı nasıl ayrılır?

Her oku parser, sorgu, kayıt seçimi, oturum ve son iş etkisi olarak ayrı çiz. Hata veya redirect bütün zinciri kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce normal isteği tekrarla.

> **Tip:** İpucu 2
> Hata sinyalini dengelenmiş ve true/false çiftle daralt.

> **Tip:** İpucu 3
> Son ölçüt görünmemesi gereken kayıt markerıdır.

İpuçları kamu gövdesinin mekanizmasını özetler. Exact kaynak payloadı, credential, kullanıcı adı, gizli değer veya geçici token kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Normal işlev | Gerçek istek ve normal sonuç |
| Aday mekanizma | Kaynakta anlatılan NoSQL sınırı | Tek değişkenli gözlem ve alternatifler |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya kanıtı |

## Alıştırma

Baseline, false-control ve true-control için gözlem ve alternatif açıklama tablosu kur.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sca4355fc376b.md) geç. Çözümün varlığı labın çalıştırıldığı anlamına gelmez.

## Medya ve promosyon okuma sınırı

Kaynak Proxy, Repeater ve response-in-browser akışını anlatır; bu görev araç çalıştırmadı. Kamu HTML gövdesi, Solution ve varsa Tip okundu. 2 community başlığına bağlı medya açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı Academy labı, login, Burp, Intruder, veri çıkarımı veya payload çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)
