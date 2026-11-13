---
id: ps-l672df4bb48d0
title: Operatör Enjeksiyonunda Kimlik Sorgusunu Ayırmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A12-03
- PF03
kaynaklar:
- https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp/veritabanı
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A12-03](../academy/ps-a12-03.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp/veritabanı yok  

# Operatör Enjeksiyonunda Kimlik Sorgusunu Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting NoSQL operator injection to bypass authentication  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication)

String→operatör nesnesi, çoklu eşleşme ve seçilen hesap kimliğini ayrı kanıtlamak.

Ön koşullar: [A12-03 - Operatör Enjeksiyonunda JSON Tipi ve Kimlik Kararı](../academy/ps-a12-03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Önce kendi modelini kur

1. Normal ve yanlış parola davranışı nedir?
2. İki alan neden ayrı değiştirilir?
3. Redirect hangi hesabı kanıtlar mı?

Her oku parser, sorgu, kayıt seçimi, oturum ve son iş etkisi olarak ayrı çiz. Hata veya redirect bütün zinciri kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce tek alanın nesne kabulünü gözle.

> **Tip:** İpucu 2
> Çoklu kayıt seçimi kimlik değildir.

> **Tip:** İpucu 3
> Son kanıt LAB_TARGET_USER markerıdır.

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

Normal, yanlış parola ve iki tek-alan varyantı için kayıt sayısı ve iddia tablosu yaz.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s672df4bb48d0.md) geç. Çözümün varlığı labın çalıştırıldığı anlamına gelmez.

## Medya ve promosyon okuma sınırı

Kaynak Proxy, Repeater ve browser oturumu kullanır; burada login veya credential kullanımı yoktur. Kamu HTML gövdesi, Solution ve varsa Tip okundu. 2 community başlığına bağlı medya açılmadı; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı Academy labı, login, Burp, Intruder, veri çıkarımı veya payload çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication)
