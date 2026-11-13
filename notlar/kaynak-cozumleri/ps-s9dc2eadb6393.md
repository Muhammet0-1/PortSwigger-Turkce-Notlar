---
id: ps-s9dc2eadb6393
title: Görünüşte Aynı Giriş Hatasında Biçimsel Hesap Varlığı Sızıntısı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Görünüşte Aynı Giriş Hatasında Biçimsel Hesap Varlığı Sızıntısı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: uygulama hata cümlesini aynılaştırsa da noktalama veya boşluk gibi biçim farkları hesap-varlığı dalını açığa çıkarabilir. İnsan gözüyle benzerlik, dış yanıt sözleşmesinin eşitliği değildir. Ham response farkının dinamik veri mi güvenlik kararı mı olduğu ayrıca açıklanmalıdır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak önce başarısız girişlerin aynı anlama gelen hata mesajlarını karşılaştırır; tüm response’un büyüklüğü yerine ilgili metin alanının sınırı önem kazanır.
2. Küçük biçim farkının farklı iç kararlarla tutarlı olduğu gösterilir. Bu, normalleştirilmiş görünümün saklayabileceği bir sızıntıdır; farkın tam karakteri burada uygulama reçetesi olarak kullanılmaz.
3. Kaynak kullanıcı-varlığı ayrımından sonra parola doğrulaması sonucuna geçer. Bu iki aşama birleştirilip tek bir hata farkı hesap erişimi diye sunulmaz.
4. Son kabul ölçütü ilgili kullanıcının hesap sayfasıdır. Bir response sınıfı giriş adayını işaret etse de doğru principal ayrıca gerekir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** Normal izinli kullanıcı geçerli giriş kanıtıyla kendi hesabına ulaşmalıdır; hata sözleşmesini birleştirmek bu akışı bozmamalıdır.

**Negatif kontrol:** Sentetik başarısız kullanıcı durumları, ilgili hata alanının noktalama ve boşlukları dahil ayırt edilemeyen dış sözleşmeye uymalıdır.

## Yanlış pozitif ve alternatif açıklamalar

HTML render farkı, sıkıştırma, dil ayarı veya değişen request kimliği hesap varlığı sinyali sanılabilir. Tek karakter farkı tekrarlanabilir iç karar bağı olmadan yeterli değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Hata üretimini ortak sunucu yolunda tut; metin, durum ve yönlendirme tutarlılığını koru. Yalnız ekrandaki cümleyi değiştirmek zamanlama ve diğer yan kanalları otomatik kapatmaz.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: kullanıcıya görünen cümle aynı, ham cevaplar farklı. Sadece ekran görüntüsüyle enumeration kapandı denebilir mi?

Hayır; istemci ham yanıtı da gözleyebilir. Farkın niteliği ve hesap-varlığı ile bağı değerlendirilmeden görsel eşitlik güvenlik kanıtı değildir.

## Tamamlanma ve araç koşulu

Resmî lab geçerli kullanıcı adını belirlemeyi, parola kanıtı üzerinden o kullanıcı olarak giriş yapmayı ve hesap sayfasını açmayı ister. Aday listeler ve deneme otomasyonu bu notta yoktur.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Solution hata metnindeki ince biçim farkına ve ayrı hesap erişimi aşamasına dayanır; otomatik veri çıkarma veya aday deneme ayarları aktarılmadı. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
