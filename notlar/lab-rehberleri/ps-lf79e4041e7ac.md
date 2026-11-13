---
id: ps-lf79e4041e7ac
title: Path Delimiter Ayrışmasında Cache Etkisini İzlemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A14-02
kaynaklar:
- https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı cache/CDN/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A14-02](../academy/ps-a14-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı cache/CDN/login/Burp/lab yok  

# Path Delimiter Ayrışmasında Cache Etkisini İzlemek

## Lab kartı ve hedef

**Resmî başlık:** Exploiting path delimiters for web cache deception  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters)

Origin delimiter davranışı ile cache static-extension kuralını ayırıp LAB_TARGET_ACTOR yanıtındaki LAB_TARGET_SECRET değerini resmî tamamlanma adımına bağlamak.

Ön koşullar: [A14-02 - Yol Eşleme Ayırıcı ve Kod Çözme Ayrışmalarını İzlemek](../academy/ps-a14-02.md)

## Önce kendi modelini kur

1. Origin hangi sembolik delimiter sınıfında aynı endpointi seçiyor?
2. Cache aynı delimiterı yolun parçası mı sayıyor?
3. Browserın gönderdiği request-target nasıl doğrulanır?

Browserın gönderdiği request-target, cache key/kuralı, origin route'u, aktör bağlamı, özel marker ve son tamamlanma etkisini ayrı kutulara yaz. Cache sinyali veya route eşdeğerliği tek başına exploit değildir.

## Kaynak Note Hint ve artan ipuçları

> **Tip:** İpucu 1
> Normal özel endpointi ve geçersiz suffix'i karşılaştır.

> **Tip:** İpucu 2
> Delimiter listesini hedefe topluca gönderme; tek aday ve tek değişken kullan.

> **Tip:** İpucu 3
> Ham fragment görünümünün browser tarafından gönderilmeyebileceğini hesaba kat.

> **Tip:** İpucu 4
> Farklı aktör secret markerını görmeden tamamlanma iddiası kurma.

İpuçları kademelidir. Exact kaynak route'u, delimiter/payload, kullanıcı adı, credential, geçici lab hostu, cache-buster, secret veya CSRF değeri kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Normal private/public yanıt sınıfı | Gerçek request-target ve aktör markerı |
| Cache | Kural/anahtar ayrışması adayı | MISS/HIT, key izolasyonu ve TTL |
| Etki | Resmî tamamlanma koşulu | Farklı aktör özel markerı ve son işlem |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya kanıtı |

## Alıştırma

LAB_DELIMITER için browser, cache ve origin yorumlarını üç sütunda; secret/submit etkisini iki ayrı satırda yaz.

Önce kendi çözümünü yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sf79e4041e7ac.md) geç. Çözüm notu labı çözülmüş yapmaz.

## Medya ve promosyon okuma sınırı

Kaynak Repeater, delimiter listesi ve Exploit server kullanır; burada delimiter isteği, kurban trafiği, secret okuma veya submit yoktur. Kamu HTML gövdesi, Required knowledge, Solution ve alt çözüm başlıkları okundu. Community medya başlığı yoktur; 1 promosyon başlığı öğretim kanıtına katılmadı. Canlı lab, login, Burp, kurban etkileşimi, cache doldurma, submit, state-changing işlem, tarama veya payload yoktur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters)
