---
id: ps-lf8e6e2cacce5
title: Tamamlanmamış Kayıtta Token Türü ve Görünürlük Sınırı
tur: lab rehberi
seviye: expert
on_kosullar:
- A09-02
- A09-03
kaynaklar:
- https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A09-02](../academy/ps-a09-02.md), [A09-03](../academy/ps-a09-03.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab yok  

# Tamamlanmamış Kayıtta Token Türü ve Görünürlük Sınırı

## Lab kartı ve hedef

**Resmî başlık:** Partial construction race conditions  
**Seviye:** EXPERT  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction)

Kullanıcı kaydının var olması ile doğrulama bilgisinin hazır olması arasındaki ara durumu incele. Resmî tamamlanma, sahip olunmayan lab e-posta adresiyle kaydı tamamlamak, giriş yapmak ve belirtilen kullanıcıyı silmektir. Bir hata mesajındaki Array sözcüğü boş array veya null eşitliği kanıtı değildir.

Ön koşullar: [A09-02 - Yarış Hipotezini Başlangıç Ölçümü ve Kanıtla Sınamak](../academy/ps-a09-02.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md)

## Önce kendi modelini kur

1. Eksik parametre, boş string, array, null ve henüz atanmamış alan neden aynı şey değildir?
2. Kullanıcı kaydı hangi noktada başka isteklere görünür oluyor?
3. Aynı kullanıcı adını yeniden kullanmak karşılaştırmayı nasıl farklı kod yoluna taşır?

Başlangıç durumu, ortak kayıt anahtarı, değişen tek koşul ve beklenen son invariantı yaz. Ardışık kontrol ile karşılaştırılan denemenin eşdeğer başlangıçta olduğundan emin olunmadan zamanlama çıkarımı yapılamaz. Yanıt kodu/mesajı, kalıcı iş etkisi ve labın tamamlanma koşulu ayrı alanlardır.

## Artan ipuçları

> **Tip:** İpucu 1
> Kaynakta istemci JavaScripti onay uç noktasının biçimini gösterir; formu görmek tokena sahip olmak değildir.

> **Tip:** İpucu 2
> Bir hata metni girdinin farklı tür yoluna girdiğine ipucu verebilir; iç array öğeleri ve karşılaştırma kuralı ayrıca bilinmelidir.

> **Tip:** İpucu 3
> Hızlı bir onay yanıtı, kayıt oluşturma ara durumuyla örtüştüğünü göstermez.

## Deney defterindeki kanıt ayrımı

| Alan | Bu notta bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kaynak | Kamu HTML açıklaması ve çözümü okundu | Kullanılan lab ve ürün sürümü |
| Baseline | Kaynakta beklenen normal davranış | Gerçek başlangıç ve gözlem |
| Sapma | Çözümün anlattığı aday mekanizma | İstek/sonuç bağı ve ret kontrolleri |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı etki ve sınırı |
| İlerleme | Kullanıcı ve hesap bilinmiyor | Kullanıcının kendi beyanı/kanıtı |

Bu satırlar boş bir lab çalışmasını yapılmış gibi göstermez. Genel yerel örnek [AP06 - Yarış Durumu Atomik Kapasite ve Idempotency Uygulaması](../uygulamalar/ps-ap06.md), kapasite ve idempotency sözleşmesini sınar; bu labın HTTP, token, e-posta veya hesap davranışını doğrulamaz.

## Alıştırma

Bracket parametresine Invalid token: Array yanıtı geldi. Hangi iki iddiayı henüz kuramazsın?

Gerekçeni yazdıktan sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sf8e6e2cacce5.md) geç.

## Araç ve okuma sınırı

Kaynak lab Burp Suite 2023.9 veya üstünü belirtir. Bu kaynak alt sınırıdır; kullanıcının kurulu sürümü/editionı gözlenmedi. Repeater grubu Community ve Professional belgelerinde bulunur; Professional custom action ayrı kolaylıktır. Kaynak ayrıca güncel Turbo Intruder ister; bu görevde extension kurulmadı.

Kamu açıklaması ve varsa Tip/Hint/Note ile Solution okundu; bağlantılı community videoları izlenmedi. Gerçek lab başlatılmadı, giriş yapılmadı ve çözüm uygulanmadı. Rehberin varlığı solved durumu değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction)
