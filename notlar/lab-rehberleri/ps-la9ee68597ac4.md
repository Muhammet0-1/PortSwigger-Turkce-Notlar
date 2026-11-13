---
id: ps-la9ee68597ac4
title: Yanıta Yansıyan Harici Varlıkla Dosya Okuma Sınırı
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A11-01
- A11-02
- PF01A
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-01](../academy/ps-a11-01.md), [A11-02](../academy/ps-a11-02.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Yanıta Yansıyan Harici Varlıkla Dosya Okuma Sınırı

## Lab kartı ve hedef

**Resmî başlık:** Exploiting XXE using external entities to retrieve files  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files)

Kamu labı, XML tabanlı stok kontrolünde harici bir varlığın kaynakta belirtilen sistem dosyasını okuyup beklenmeyen ürün değeri üzerinden yanıta yansımasını öğretir. Tamamlanma sınırı dosya içeriğinin lab yanıtında görünmesidir; bu çalışma exact payloadı saklamadı, dosya okumadı ve canlı istek göndermedi.

Ön koşullar: [A11-01 - XML DTD Entity ve Çözümleyici Yetkisini Ayırmak](../academy/ps-a11-01.md) · [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Önce kendi modelini kur

1. İstek gövdesinin hangi bölümü XML parser tarafından yorumlanıyor, hangi değer uygulama yanıtına geri taşınıyor?
2. DOCTYPE bildirimi ile entity kullanımı neden iki ayrı adım ve iki ayrı kontrol noktasıdır?
3. Dosya içeriğinin görünmesi parser yetkisi, URI şeması ve uygulama yansıtması hakkında neyi kanıtlar?
4. Bir hata satırı veya dosya parçası neden sunucunun bütünüyle ele geçirildiğini kanıtlamaz?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce normal stok isteğinde ürün alanı ile yanıtın hata/geri yansıtma alanı arasındaki bağı kur.

> **Tip:** İpucu 2
> Harici kaynak tanımı ile o varlığa yapılan referansı ayrı düşün; yalnız tanım oluşturmak değeri yanıta taşımayabilir.

> **Tip:** İpucu 3
> Pozitif gözlemi yalnız labın atadığı sentetik dosya ve yanıt alanıyla sınırla; gerçek sistem hedefi genellemesi yapma.

İpuçları kamu gövdesindeki `Note` veya `Hint` varsa onu ve lab mekanizmasını açıklar. Kaynaktaki exact DTD/XML ifadesi, yerel yol, adres, geçici değer, kullanıcı adı veya Collaborator alanı kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği/zaman |
| Baseline | Normal XML veya dosya işleme davranışı | Gerçek istek/yükleme ve normal sonuç |
| Parser sınırı | Kaynağın anlattığı entity/DTD/XInclude akışı | Dar sinyal ve alternatif açıklamalar |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı/kanıtı |

Gerçek hedef, sistem yolu, iç ağ, kullanıcı, credential veya OAST değeri saklanmaz. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Bir yanıtta yalnız dosyanın ilk satırı görülüyor. Gözlem, kök neden ve henüz kanıtlanmamış daha geniş etkiyi üç ayrı cümleyle yaz.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sa9ee68597ac4.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Proxy/intercept ve Repeater akışını kullanır; belirli edition veya minimum sürüm söylemez. Exact payload kopyalanmadı ve istek çalıştırılmadı. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 4 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files)
