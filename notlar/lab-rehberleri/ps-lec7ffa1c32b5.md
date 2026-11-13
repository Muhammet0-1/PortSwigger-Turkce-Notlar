---
id: ps-lec7ffa1c32b5
title: İzinli Hedefte Open Redirect Sonrası Kararı Yenilemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A10-02
- A10-04
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-02](../academy/ps-a10-02.md), [A10-04](../academy/ps-a10-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/ağ isteği yok  

# İzinli Hedefte Open Redirect Sonrası Kararı Yenilemek

## Lab kartı ve hedef

**Resmî başlık:** SSRF with filter bypass via open redirection vulnerability  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection)

Kamu labı, stok fetcher'ı yalnız yerel uygulamaya izin verse de aynı uygulamadaki open redirect üzerinden labın iç yönetim hedefine ulaşmayı ve atanmış test kullanıcısını silmeyi öğretir. Kesin iç adres ve işlem yolu kasaya alınmaz.

Ön koşullar: [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md) · [A10-04 - SSRF Savunmasını İstek Yaşam Döngüsüne Dağıtmak](../academy/ps-a10-04.md)

## Önce kendi modelini kur

1. İlk URL allowlist'ten geçince redirect hedefi hangi bileşen tarafından tekrar değerlendiriliyor?
2. Location göreli/mutlak çözümü, yöntem ve header aktarımı nasıl değişebilir?
3. Open redirect'in varlığı SSRF etkisini tek başına mı, yoksa fetcher redirect takibiyle birlikte mi oluşturuyor?
4. Son yönetim işlemi hangi kalıcı durumla doğrulanıyor?

İlk kullanıcı isteği ile sunucunun ikinci isteğini ayrı mesajlar olarak çiz. Her biri için aktör, hedef, servis kimliği, yöntem, bağlantı adresi ve son iş etkisini yaz. Status, hata mesajı, OAST olayı veya farklı uzunluk tek başına bütün zinciri kanıtlamaz.

## Kaynak Note ve artan ipuçları

> **Tip:** İpucu 1
> Önce doğrudan başka host seçiminin engellendiğini baseline olarak kaydet.

> **Tip:** İpucu 2
> Yerel uygulamadaki sonraki ürün işlevinin Location üretme davranışını ayrı açık olarak incele.

> **Tip:** İpucu 3
> İlk URL'nin izinli olması redirect sonrası hedefe yetki taşımaz.

İpuçları yalnız kamu labının mekanizmasını ve varsa `Note` sınırını öğretir. Kaynaktaki kesin iç adres, atanmış kullanıcı, payload, Collaborator alanı veya tarama dizisi kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği/zaman |
| Baseline | Normal stok/ürün akışı | Gerçek istek ve normal sonuç |
| Aday | Kaynağın anlattığı SSRF/yorumlama zinciri | Dar sinyal ve alternatif açıklamalar |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı/kanıtı |

Gerçek target, iç ağ, kullanıcı veya OAST değeri saklanmaz. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Redirect zinciri için her hopta scheme, host, port, yöntem, taşınan header, bağlanan IP ve karar alanlarını içeren state tablosu kur.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sec7ffa1c32b5.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Araç medya ve okuma sınırı

Kaynak Repeater kullanır; sayfa belirli edition/sürüm belirtmez. Redirect veya iç hedef isteği çalıştırılmadı. Kamu HTML açıklaması, varsa Note ve Solution okundu. Sayfada 2 community video iframe'i keşfedildi; hiçbiri izlenmedi. Proxy/Repeater/Intruder/Collaborator adları kaynak akışını açıklar, fakat bu görevde istek veya araç çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection)
