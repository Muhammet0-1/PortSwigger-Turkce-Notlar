---
id: ps-s02c0baf2b3df
title: TECL Gövde Sınırından Sonraki Route Kayması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF08
- PF10
- A25-01
- A25-02
kaynaklar:
- https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md), [A25-01](../academy/ps-a25-01.md), [A25-02](../academy/ps-a25-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# TECL Gövde Sınırından Sonraki Route Kayması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Ön uç chunked bitişini kabul eder, backend daha kısa CL sınırında ayrılır. Chunk verisinin kalanındaki request yapısı sonraki istekle birleşir. Otomatik CL düzeltmesi veya eksik son CRLF, bu modeli başka bir mesaja dönüştürebilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak Repeater’da HTTP/1 seçimini ve otomatik Content-Length güncellemesinin kapatılmasını belirtir; böylece amaçlanan iki uzunluk kararı korunur.
2. Chunk verisinde bulunmayan route için iç request bulunur. Backend CL sınırından sonra kalan kısmı yeni mesaj olarak yorumladığı için sonraki kök isteğinin cevabı etkilenir.
3. Son chunk sonlandırmasının ardından gereken CRLF dizisi korunur; editörde görünen satırlarla wire baytlarının aynı olduğu varsayılmaz.
4. Kaynak ikinci cevabın 404 oluşunu hedefler. Temiz kök isteği baseline’ı ve aynı uzunluk alanlarının kontrolü yanlış framing kaynaklı timeoutu ayırır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstek sınırı, aynı bağlantıda kalan veri, takip isteğinin anlamı ve son uygulama etkisi ayrı kanıt kapılarıdır. Normal baseline ile yalnız incelenen değişkenin farklı olduğu kontrolü karşılaştır; 400, 404, timeout ve bağlantı kapanmasını tek bir sonuç sınıfına koyma.

**Pozitif kontrol:** Labın normal izinli akışında istek ve yanıt doğru eşleşmeli; kendi temiz takip isteğinin beklenen yanıtı ve kullanılan protokol kaydedilmelidir. Bu beklenen kontroldür, burada yürütülmüş test değildir.

**Negatif kontrol:** Katmanlar aynı gövde sınırını kullandığında takip kök isteği baseline yanıtını korumalı; eksik chunk güvenli ret ve kapanma üretmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Yanlış sayısal uzunluğun yarattığı bekleme veya malformed chunk nedeniyle alınan 400, hedeflenen route kayması değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Çelişkili çerçevelemeyi reddet ve backend’e tek doğrulanmış mesaj biçimi ilet; hata sonrası socket durumunu sıfırla.

## Yeniden test sınırı

Belirtilen negatif kontrolü düzeltme sonrasında yeniden değerlendir; normal gövdeli isteğin çalıştığını da koru. Belirsiz veya eksik mesajın takip isteğini değiştirmediği ve izin verilmeyen son işlemin reddedildiği ayrı gösterilmelidir. Bu not yeniden test sonucu bildirmez.

## Alıştırmanın gerekçeli cevabı

Alıştırma: otomatik uzunluk düzeltmesi açıkken timeout kayboluyor. Bu tek başına açığın düzeldiğini gösterir mi?

Hayır; araç farklı bir istek üretmiş olabilir. Hem gönderilen bayt sınırı hem takip isteğinin baseline’a dönmesi bilinmeden uygulama düzeltmesi sonucuna varılmaz.

## Tamamlanma ve araç koşulu

Backend’i chunked desteklemeyen labda, kök isteğinin önceki mesaj nedeniyle 404 almasını normal protokol hatasından ayır.

Kaynakta geçen Burp, Inspector, browser, eklenti veya lab sunucusu işlemleri burada yürütülmedi. Oturum değerleri, geçici hostlar ve çalıştırılabilir exploit dizileri saklanmadı. Verilen adımlar kaynak davranışını açıklar; trafik üretme talimatı olarak uygulanmış değildir.

İlgili dersler: [PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [A25-01 - HTTP Mesaj Sınırını Bayt Tüketimi ve Bağlantı Durumuyla Okumak](../academy/ps-a25-01.md) · [A25-02 - Zamanlama Sinyalinden Kontrollü Yanıt Farkına Geçmek](../academy/ps-a25-02.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Note/Hint ve gerçek Solution gövdesi bütünüyle okundu; açıklama özgün Türkçe sentezdir. Bağlı video/whitepaper içeriği bu lab okumasına dahil değildir. Canlı tamamlanma veya hesap sonucu iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/request-smuggling/finding/lab-confirming-te-cl-via-differential-responses)
