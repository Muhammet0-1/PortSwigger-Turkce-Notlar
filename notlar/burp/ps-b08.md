---
id: ps-b08
title: Message editor ve Inspector ile temsil bayt ayrımı
tur: ders
seviye: orta
on_kosullar:
- B06
- PF02
- PF08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/message-editor
- https://portswigger.net/burp/documentation/desktop/tools/inspector
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B06](ps-b06.md), [PF02](../temeller/ps-pf02.md), [PF08](../temeller/ps-pf08.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Message editor ve Inspector ile temsil bayt ayrımı

## Hedef ve ön bilgi

Bir değerin okunabilir görünümü, gönderilen baytları ve sunucunun çözdüğü değer arasında fark olabileceğini açıklayabilmek. Encoding/parser sırası ve [B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) ön koşuldur. Araç ekranındaki kolay okunur temsil protokolün ham tel kaydı değildir.

## Görünümü soruya göre seç

Raw metin, Pretty okunabilir biçim, Hex bayt düzeyi ve Render görsel yorum için farklı araçlardır. HTTP/2 mesajları editörde HTTP/1 benzeri bir temsil alabilir; HTTP/2'ye özgü ayrıntıda Inspector pseudo-header görünümü daha uygundur. [Message editor](https://portswigger.net/burp/documentation/desktop/tools/message-editor). Pretty'de düzgün görünmek encoding veya yetkilendirmenin doğru olduğu anlamına gelmez; Render'da görülen ekran da kullanıcı etkileşimli tam browser davranışıyla eşit değildir.

## Decode zincirini görünür yap

Inspector URL/HTML/Base64 gibi dönüşümleri otomatik çözebilir; son değerin yanında uygulanan adımları incelemek gerekir. Düzenlenebilir bağlamda decoded değeri değiştirince zincir yeniden encode edilir. Protocol değişimi de Burp tarafından dönüştürülür. [Inspector](https://portswigger.net/burp/documentation/desktop/tools/inspector).

Özgün örnek: query'de `name=A%252FB` var. Bir URL decode sonrası `A%2FB`, ikinci sonrası `A/B` olur. Inspector'da slash görmen sunucunun iki decode yaptığına kanıt değildir. Hangi katmanın hangi dönüşümü yaptığını listele: editör görünümü, gönderilen query, reverse proxy, uygulama parser'ı. Katman bilinmiyorsa “iki decode olabilir” hipotezi olarak kaydet.

## Bayt ve karakter kontrolü

Temsilî JSON body `{"ad":"ş"}` on Unicode karakterdir; UTF-8'de on bir bayttır. HTTP gövde uzunluğunu karakter sayısı olarak hesaplamak doğru olmaz. Bu aritmetik örneği ağ sonucu değildir. Hex veya görünmeyen karakter gösterimi, CRLF ile LF ve çok baytlı karakteri ayırmak için seçilir. Selection, seçilen bölgenin dönüşümünü incelemeye yardım eder; bu görünümde fark edilen karakterin hedef parser üzerindeki etkisi ayrıca test edilmelidir.

Pozitif kontrol: yalnız beklenen metin alanını değiştirirken JSON yapısı geçerli kalır. Negatif kontrol: `%252F` yerine `%2F` ile iki ayrı temsilin gönderilen baytlarını karşılaştır. Sunucunun yanıtını da normalize edilen uygulama değeriyle ilişkilendir; yalnız editör görüntüsünü oracle yapma.

## Dönüşümün yan etkisini yakala

Bir HTTP/2 isteğinde `Connection` başlığının yok olması, sunucunun onu sildiği sonucunu tek başına vermez; Repeater dönüşümü önce gerçekleşmiş olabilir. Aynı yöntemle query/body encoding değiştirmek uygulamanın hangi parser'ı seçtiğini değiştirebilir. `Content-Type`, actual body biçimi ve uzunluk birlikte kontrol edilir.

Show response in browser özelliği seçili yanıtı yerel olarak sunabilir; render sırasında alt kaynaklar için ek ağ istekleri oluşabilir. “Yanıtı sadece görüntülüyorum” düşüncesi bu ikinci eylemi gizlememeli. Burada bu özellik kullanılmadı.

<details><summary>Alıştırmalar ve çözüm</summary>

1. `%252F` Inspector'da `/` görünüyor; double decode açığı var mı? Hayır, bu yalnız araç dönüşümü olabilir.
2. `ş` tek karakter ama gövde boyu neden iki artıyor? UTF-8 temsilinde iki bayt kullanır.
3. Dönüşüm çizelgesi hazırla: ham `A%252FB` → bir decode `A%2FB` → ikinci decode `A/B`. Her oka “araç mı, sunucu mu, henüz bilinmiyor mu?” etiketi ekle. Bilinmeyeni gerçek işlem diye işaretlememek güven sınırını korur.

</details>

Mevcut başvuru: Decoder Comparer ve Inspector (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp Suite message editor](https://portswigger.net/burp/documentation/desktop/tools/message-editor)
- [Inspector](https://portswigger.net/burp/documentation/desktop/tools/inspector)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/message-editor)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/inspector)
