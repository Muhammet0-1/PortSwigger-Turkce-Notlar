---
id: ps-sfc9a4fca700d
title: Browser H1 Bağlantısından Yorum Depolamasına Client Side Desync Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- PF08
- PF10
- A25-01
- A25-10
kaynaklar:
- https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md), [A25-01](../academy/ps-a25-01.md), [A25-10](../academy/ps-a25-10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Browser H1 Bağlantısından Yorum Depolamasına Client Side Desync Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kaynak kök POST’unun body’yi tüketmeden dil yönlendirmesi yaptığını gösterir. Browser aynı H1 bağlantısını kullanınca kalan iç yorum POST’u takip request başını comment verisi olarak saklar. CORS hatası ilk redirect takibini durdurmak için kullanılır; no-cors response okuma yetkisi vermez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak kök redirect’inde boş body fakat pozitif CL ile hemen response alınmasını aday sinyal sayar. Sonra doğru uzunluklu iki kendi isteğini aynı bağlantıda sıralayıp takip 404 farkını gösterir; erken yanıt tek başına yeterli değildir.
2. Proxy’siz ayrı Chrome’da başka origin’den browser-uyumlu POST ve takip fetch sırası incelenir. İlk CORS hatası redirect’i keser, catch dalındaki takip isteği aynı havuzdaki desync etkisini tüketir; bu CORS verisi okuma bypass’ı değildir.
3. Yorum gadget’ının post kimliği, lab oturumu, analytics cookie ve CSRF gereklilikleri normal formdan alınır. İç comment alanı en sona konur; gövde sayısı prefix’i tamamlayacak fakat gereksiz veri bekletmeyecek aralıkta tutulur.
4. Önce kendi kontrollü takip request’inin yorumda görünmesi Burp’ta, sonra browser’dan ayrı gösterilir. Aynı görünür metin iki farklı istemci/protokol koşulunu kendiliğinden kanıtlamaz.
5. Kaynak son olarak simüle ziyaretçiye teslim ve saklanan oturumla hesap erişimini yapar. Bu not teslim, cookie toplama veya hesap erişimi içermez; yalnız kaynak zincirini açıklar.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstek sınırı, aynı bağlantıda kalan veri, takip isteğinin anlamı ve son uygulama etkisi ayrı kanıt kapılarıdır. Normal baseline ile yalnız incelenen değişkenin farklı olduğu kontrolü karşılaştır; 400, 404, timeout ve bağlantı kapanmasını tek bir sonuç sınıfına koyma.

**Pozitif kontrol:** Labın normal izinli akışında istek ve yanıt doğru eşleşmeli; kendi temiz takip isteğinin beklenen yanıtı ve kullanılan protokol kaydedilmelidir. Bu beklenen kontroldür, burada yürütülmüş test değildir.

**Negatif kontrol:** Server body’yi drain eder veya erken yanıttan sonra socketi kapatırsa browser takip isteği etkilenmemeli; normal yorum formu doğru veriyi saklamaya devam etmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Burp sonucu browser sonucu değildir; proxy H1/H2 seçimini değiştirebilir. CORS hatası tek başına desync kanıtı, kendi cookie’sinin yorumu ise başka hesap etkisi değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Her endpoint gövdeyi tüketmeden reuse yapmasın; redirect ve hata yollarında da framing korunsun. Browser tarafı CORS/credential kontrolleri kök server kusurunun yerine geçmez.

## Yeniden test sınırı

Belirtilen negatif kontrolü düzeltme sonrasında yeniden değerlendir; normal gövdeli isteğin çalıştığını da koru. Belirsiz veya eksik mesajın takip isteğini değiştirmediği ve izin verilmeyen son işlemin reddedildiği ayrı gösterilmelidir. Bu not yeniden test sonucu bildirmez.

## Alıştırmanın gerekçeli cevabı

Alıştırma: CORS hatası görülüyor ama ikinci request normal sayfa alıyor. Hangi kaynak iddiası henüz desteklenmiyor?

Browser bağlantısında gerçek desync ve takip request etkisi desteklenmiyor. CORS hata kolu yalnız kontrol akışı olabilir; veri saklama ve hesap etkisi daha sonraki ayrı aşamalardır.

## Tamamlanma ve araç koşulu

Kartın hedeflerini ayır: araçta ve proxy’siz browser’da desync, metin saklama işlevi, cross-domain istek dizisiyle simüle kullanıcının session cookie’sinin açığa çıkması ve bu cookie ile hesabına erişim. Bir aşamayı diğerinin yerine kullanma.

Kaynakta geçen Burp, Inspector, browser, eklenti veya lab sunucusu işlemleri burada yürütülmedi. Oturum değerleri, geçici hostlar ve çalıştırılabilir exploit dizileri saklanmadı. Verilen adımlar kaynak davranışını açıklar; trafik üretme talimatı olarak uygulanmış değildir.

İlgili dersler: [PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [A25-01 - HTTP Mesaj Sınırını Bayt Tüketimi ve Bağlantı Durumuyla Okumak](../academy/ps-a25-01.md) · [A25-10 - Client Side Desync İçin Browser Bağlantı ve Cache Koşulları](../academy/ps-a25-10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Note/Hint ve gerçek Solution gövdesi bütünüyle okundu; açıklama özgün Türkçe sentezdir. Bağlı video/whitepaper içeriği bu lab okumasına dahil değildir. Canlı tamamlanma veya hesap sonucu iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync)
