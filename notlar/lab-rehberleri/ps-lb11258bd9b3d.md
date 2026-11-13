---
id: ps-lb11258bd9b3d
title: Yerel DTD Yeniden Tanımıyla Hata Tabanlı Veri Alma
tur: lab rehberi
seviye: expert
on_kosullar:
- A11-03
- A11-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [A11-04](../academy/ps-a11-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# Yerel DTD Yeniden Tanımıyla Hata Tabanlı Veri Alma

## Lab kartı ve hedef

**Resmî başlık:** Exploiting XXE to retrieve data by repurposing a local DTD  
**Seviye:** EXPERT  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd)

Kamu labı, dış ağ erişimine ihtiyaç duymadan sunucuda kaynakça belirtilen mevcut DTD ve entityyi yeniden tanımlayıp sistem dosyası içeriğini parser hata mesajına taşımayı öğretir. Exact yerel yol/entity/payload kopyalanmadı; gerçek dosya keşfi veya okuma yapılmadı.

Ön koşullar: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [A11-04 - Gizli XML Yüzeyi XInclude Yükleme ve Güvenli Ayrıştırma](../academy/ps-a11-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. İç DTD’de parameter entity iç içeliği sınırlıyken hibrit internal/external DTD hangi istisnayı kullanıyor?
2. Yerel DTD dosyasının varlığı ve yeniden tanımlanabilir entity adı nasıl ayrı ön koşullardır?
3. Kaynakta verilen GNOME/Yelp örneği neden bütün Linux sistemleri için garanti değildir?
4. Parser hatasının görünmesi ile hassas içeriğin hataya eklenmesi hangi ayrı kanıtları gerektirir?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Önce yerel DTD’nin varlığı, sonra içindeki entity adı, sonra yeniden tanım zinciri düşünülür.

> **Tip:** İpucu 2
> Kaynak Hint bölümü belirli bir masaüstü bileşeni yolunu yalnız lab koşulu olarak verir; evrenselleştirme.

> **Tip:** İpucu 3
> Kök davranış hibrit DTD’de mevcut entityyi yeniden tanımlamak ve hata tabanlı kanalı tetiklemektir.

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

Bilinen DTD yolu yok ama uygulama ayrıntılı parser hatası döndürüyor. Hangi iki risk sürüyor, hangisi henüz kanıtlı değil?

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sb11258bd9b3d.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Proxy/intercept ve Repeater kullanır; belirli edition söylemez. Yerel DTD yolu, entity adı ve exact payload bu yapılandırmada saklanmadı veya çalıştırılmadı. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd)
