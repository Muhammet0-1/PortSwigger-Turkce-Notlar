---
id: ps-s82e625b1cfc3
title: CLTE ile Ön Uç Route Kontrolünün Backend Yetkisinden Ayrılması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF08
- PF10
- A25-01
- A25-03
kaynaklar:
- https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md), [A25-01](../academy/ps-a25-01.md), [A25-03](../academy/ps-a25-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# CLTE ile Ön Uç Route Kontrolünün Backend Yetkisinden Ayrılması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Ön uç izinli dış route’u değerlendirir, chunk sonrasındaki yönetim isteği backend’de ayrı mesaj olur. Kaynak backend’in ayrıca yerel Host beklediğini ve takip headerlarının duplicate Host sorununa yol açabildiğini gösterir. Route filtresi aşılması tüm yetki kapılarının geçilmesi değildir.

## Kamu çözümünün açıklamalı akışı

1. Normal yönetim isteğinin ön uç tarafından engellendiği kaydedilir. Kaynak CL.TE prefix’iyle aynı route’u backend’e ayrı mesaj olarak ulaştırır.
2. Backend’in yerel erişim koşulu verdiği ret, ön uçtan geçiş ile backend yetkilendirmesinin farklı aşamalar olduğunu gösterir; iç Host yerel authority’ye göre değiştirilir.
3. Takip isteğinin headerları ikinci Host oluşturduğunda hata çıkar. Kaynak iç gövde alanıyla takip baytlarını veri olarak tüketerek bu parsing çatışmasını giderir.
4. Yönetim görünümü elde edilince kaynak yalnız labda belirlenmiş hesap silme bağlantısını kullanır. Bu görevde panel açılmadı ve hiçbir hesap değiştirilmedi.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstek sınırı, aynı bağlantıda kalan veri, takip isteğinin anlamı ve son uygulama etkisi ayrı kanıt kapılarıdır. Normal baseline ile yalnız incelenen değişkenin farklı olduğu kontrolü karşılaştır; 400, 404, timeout ve bağlantı kapanmasını tek bir sonuç sınıfına koyma.

**Pozitif kontrol:** Labın normal izinli akışında istek ve yanıt doğru eşleşmeli; kendi temiz takip isteğinin beklenen yanıtı ve kullanılan protokol kaydedilmelidir. Bu beklenen kontroldür, burada yürütülmüş test değildir.

**Negatif kontrol:** Son backend yönetim işlemi kullanıcı rolünü bağımsız doğrularsa dış route kabul edilse de yetkisiz işlem reddedilmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Backend kaynaklı bir erişim-ret sayfasına ulaşmak yönetici erişimi değildir; duplicate header hatası da panelin açık olduğunu kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Framing tutarlılığına ek olarak backend her yönetim isteğinde kimlik ve rolü doğrulamalı; istemcinin seçtiği Host yerellik kanıtı olmamalıdır.

## Yeniden test sınırı

Belirtilen negatif kontrolü düzeltme sonrasında yeniden değerlendir; normal gövdeli isteğin çalıştığını da koru. Belirsiz veya eksik mesajın takip isteğini değiştirmediği ve izin verilmeyen son işlemin reddedildiği ayrı gösterilmelidir. Bu not yeniden test sonucu bildirmez.

## Alıştırmanın gerekçeli cevabı

Alıştırma: ön uç ret ekranı yerine backend’in yerel erişim uyarısı geldi. Hangi kapı geçildi, hangisi açık kaldı?

Route filtresi sınırı aşılmış olabilir; backend’in yerellik/yetki koşulu henüz geçilmemiştir. Son hesap işlemi için ayrıca izin ve sonuç gerekir.

## Tamamlanma ve araç koşulu

Doğrudan yönetim erişimini engelleyen ön uç ile backend kararlarını ayır; yönetim paneline erişip kartta belirtilen lab kullanıcısını silme hedefinin ayrı yetki ve sonuç kanıtlarını açıkla.

Kaynakta geçen Burp, Inspector, browser, eklenti veya lab sunucusu işlemleri burada yürütülmedi. Oturum değerleri, geçici hostlar ve çalıştırılabilir exploit dizileri saklanmadı. Verilen adımlar kaynak davranışını açıklar; trafik üretme talimatı olarak uygulanmış değildir.

İlgili dersler: [PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [A25-01 - HTTP Mesaj Sınırını Bayt Tüketimi ve Bağlantı Durumuyla Okumak](../academy/ps-a25-01.md) · [A25-03 - Ön Uç Kontrolleri İç Headerlar ve Yanıt Üretim Zinciri](../academy/ps-a25-03.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Note/Hint ve gerçek Solution gövdesi bütünüyle okundu; açıklama özgün Türkçe sentezdir. Bağlı video/whitepaper içeriği bu lab okumasına dahil değildir. Canlı tamamlanma veya hesap sonucu iddia edilmez. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/request-smuggling/exploiting/lab-bypass-front-end-controls-cl-te)
