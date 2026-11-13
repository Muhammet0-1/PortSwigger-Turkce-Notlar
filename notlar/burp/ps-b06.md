---
id: ps-b06
title: Repeater ile tek değişkenli istek deneyi
tur: ders
seviye: orta
on_kosullar:
- B05
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/repeater/http-messages
- https://portswigger.net/burp/documentation/desktop/settings/tools/repeater
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B05](ps-b05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Repeater ile tek değişkenli istek deneyi

## Hedef ve ön koşul

[B05 - Proxy interception history ve görünmeyen mesaj](ps-b05.md) üzerinden yakaladığın isteği, tekrar üretilebilir bir hipotez testine dönüştür. HTTP gövdesi, Cookie/oturum ve baseline kavramları ön koşuldur. Bu dersteki istekler gönderilmedi; yanıt beklentileri bizim tasarladığımız yerel senaryoya aittir.

## İstek kopyası deney bağlamı ister

Send to Repeater bir istek sekmesi oluşturur. Sekmede mesaj kadar hedef host/port, seçilen protokol ve geçmiş de önemlidir; `Host` başlığını değiştirmen bağlantı hedefini otomatik olarak aynı kavrama dönüştürmez. Geçmişte önceki referansa dönebilir, sekme notuyla hipotezi saklayabilirsin. [HTTP Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater/http-messages).

## Üç istekli temsilî çalışma

Yerel uygulama yalnız sayısal ve pozitif id kabul ediyor olsun. Aynı test hesabıyla şu referans istek kullanılır:

```http
GET /training/item?id=7 HTTP/1.1
Host: example.test
Accept: application/json
X-Lab-Case: reference

```

Gövde ve oturum gerekmeyen sentetik uç nokta tasarladık; gerçek uygulamada Cookie gerekiyorsa bu örnek onu var saymaz. İlk referansın rolü servisin normal davranışını tanımaktır. Sonraki varyantta yalnız `id=8`, negatif kontrolde yalnız `id=abc` değişir. `X-Lab-Case` değerini deney boyunca sabit bırak; değiştirilecekse bunu ayrı izleme değişkeni olarak kaydet.

Beklenti: 7 ve 8 geçerli nesneler, abc reddedilen tür. Bu beklentiden sapma gözlemdir. Yetki hipotezi kurmak için 8'in başka kullanıcıya ait olduğunu gösteren ek senaryo gerekir. Tür doğrulama deneyinden doğrudan IDOR raporu çıkmaz.

## Mesajı araç da değiştirebilir

Repeater varsayılanları Content-Length'i yenileyebilir, HTTP/1 satır sonlarını normalize edebilir, sıkıştırılmış yanıtı açabilir; HTTP/2 için Connection başlığını kaldırabilir. Bu nedenle protokol deneyi “editöre ne yazdım?” sorusuyla bitmez. [Repeater ayarları](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater). Normal uygulama testinde doğru gövde uzunluğu faydalıdır; framing deneyinde dönüşümün hipoteze etkisini ayrıca açıklamak gerekir.

Redirect takibi de sonucu değiştirebilir. Başlangıçta redirect'i adım adım görmek, 302 ile son 200'ü birbirine karıştırmayı önler. `In-scope only` seçimi scope tanımına bağlıdır; `On-site only` aynı izin ifadesi değildir. Redirect cookie işleme ayarı oturumun sonraki adımını etkileyebilir. Gerçek session akışını browser ile karşılaştırırken bu değişkeni not et.

## Gözlemi yorumlama

Yanıt süresi tek ölçümde farklıysa işlem maliyeti, ağ, bağlantı kurulumu veya cache alternatiflerdir. Body uzunluğu değiştiyse tarih, rastgele kimlik veya hata sayfası olabilir. Küçük kontrollü örneklerle tekrar ve içerik farkı gerekir; daha fazla isteği körlemesine göndermek kanıt kalitesini artırmaz. Repeater isteği reddedildiğinde önce oturum/CSRF geçerliliği, hedef, protokol ve otomatik kuralları değerlendir.

<details><summary>Alıştırmalar ve çözüm</summary>

1. 200 ve 200 farklı uzunlukta: erişim ihlali mi? Nesne/iş etkisi bilinmeden değil; yanıt farkının anlamını incele.
2. POST gövdesini uzattın, Content-Length değişti. Neden? Otomatik güncelleme etkin olabilir; hata veya sunucu davranışı diye yorumlama.
3. Bir test planı yaz: referans id=7, varyant id=8, negatif id=abc, aynı hesap ve hedef; her sonuçta nesne/tür/yan etki kaydı. Bu plan birbirinden farklı hipotezleri karıştırmamayı sağlar.

</details>

Mevcut geniş başvuru: Repeater ile Manuel İstek Analizi (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Working with HTTP messages in Burp Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater/http-messages)
- [Repeater settings](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/repeater/http-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)
