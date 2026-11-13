---
id: ps-l4ceac806c4da
title: SVG Yüklemesinde XML Ayrıştırıcı Sınırı
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A11-04
- A08-01
- A08-03
- PF01A
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-04](../academy/ps-a11-04.md), [A08-01](../academy/ps-a08-01.md), [A08-03](../academy/ps-a08-03.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/XML/dosya/ağ/OAST yok  

# SVG Yüklemesinde XML Ayrıştırıcı Sınırı

## Lab kartı ve hedef

**Resmî başlık:** Exploiting XXE via image file upload  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload)

Kamu labı, yorum avatarı olarak yüklenen SVG’nin kaynak senaryosundaki Apache Batik işlem hattında XML olarak ayrıştırılmasıyla sunucu hostname değerini işlenmiş görselde göstermeyi öğretir. Exact SVG/payload ve geçici hostname saklanmadı; dosya yüklenmedi.

Ön koşullar: [A11-04 - Gizli XML Yüzeyi XInclude Yükleme ve Güvenli Ayrıştırma](../academy/ps-a11-04.md) · [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md) · [A08-03 - Dosya İçeriği Ayrıştırıcı ve Tarayıcı Bağlamını Ayırmak](../academy/ps-a08-03.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Önce kendi modelini kur

1. Dosya kabulü, SVG/XML ayrıştırması, entity çözümlemesi ve işlenmiş çıktının sunulması hangi ayrı aşamalardır?
2. Bir dosyanın image MIME/uzantısıyla kabulü parserın hangi içerik özelliklerini çalıştıracağını kanıtlar mı?
3. Entity metni kaynak SVG’de mi, dönüştürülmüş görselde mi, yoksa HTTP yanıtında mı gözleniyor?
4. Apache Batik adı kaynak senaryosuna mı, bütün SVG işleyicilerine mi aittir?

XML'i tek bir metin parçası gibi değil, uygulama → parser → resolver/inclusion özelliği → dış kaynak → uygulama çıktısı zinciri olarak çiz. Her ok için kullanılan yetkiyi ve gözlenebilir kanıtı yaz. Parser hatası, DNS olayı veya yansıyan metin tek başına zincirin bütün halkalarını kanıtlamaz.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> A08’deki kabul–saklama–işleme–yayın zincirini XML parser kararlarıyla birleştir.

> **Tip:** İpucu 2
> Kaynak Hint bölümü SVG’nin XML kullandığını söyler; bu tek başına external entitynin açık olduğunu göstermez.

> **Tip:** İpucu 3
> Tamamlanma değeri işlenmiş avatar çıktısında görünür; dosyanın yüklenmiş olması yeterli değildir.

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

SVG kabul edildi ve 200 döndü, fakat avatar boş. Hangi dört aşamayı ayrı teşhis edersin?

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s4ceac806c4da.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak tarayıcıyla yorum/avatar akışını kullanır; Burp edition gereksinimi söylemez. Exact SVG, hostname veya gerçek yükleme bu görevde yoktur. Kamu HTML açıklaması ile `Solution` ve varsa `Note`/`Hint` okundu. Sayfadaki 4 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kanıtına katılmadı. Bu görevde XML, dosya yükleme, Proxy/Repeater, Collaborator, exploit server veya Academy labı çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload)
