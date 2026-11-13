---
id: ps-lefd4fb55df4c
title: CSRF Tokenının Oturum ve Cookie Bağını Araştırmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A16-03
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A16-03](../academy/ps-a16-03.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# CSRF Tokenının Oturum ve Cookie Bağını Araştırmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** CSRF where token is tied to non-session cookie  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie)

Token doğrulamasının kullanıcı oturumuna mı, başka bir tarayıcı değerine mi bağlandığını ve teslim koşulunu ayrı incele.

Ön koşullar: [A16-03 - CSRF Token Kontrolü Oturum Bağı ve Cookie Tuzakları](../academy/ps-a16-03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Normal istekte token ve oturum dışında hangi tarayıcı değerleri yer alıyor?
2. Farklı hesap bağlamları karşılaştırıldığında hangi değer değişiyor?
3. Sunucu kabulü ile ikinci aktörün tarayıcısında aynı koşulun oluşması nasıl ayrılır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce session cookie'si ile csrfKey'in rollerini ayrı test et.

> **Tip:** İpucu 2
> İki eğitim hesabında yalnız csrfKey+token çiftini taşı; hedef sessionı değiştirme.

> **Tip:** İpucu 3
> Arama teriminin response `Set-Cookie` başlığına yansımasını ayrı kapı olarak incele.

> **Tip:** İpucu 4
> Kaynak iki aşama kullanır: cookie yerleşimi ve ardından e-posta formu; sırayı browser izinde doğrula.

İpuçları açıklama içinde katlanır; önce soruları yanıtla. Exact kamu payloadı, credential, geçici lab hostu, gerçek kullanıcı değeri ve token kasaya alınmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının yetkili çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Labın normal davranış sınıfı | Başlangıç isteği/yanıtı ve aktör |
| Mekanizma | Kamu açıklamasındaki sınır | Kontrollü değişken, tarayıcı bağlamı, negatif kontrol |
| Etki | Resmî tamamlanma koşulu | Etkiyi ve son durumu gösteren kanıt |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya doğrulanmış kayıt |

## Alıştırma

Oturum, token, diğer tarayıcı değerleri ve son durum için boş kanıt tablosu hazırla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sefd4fb55df4c.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Cookie değerleri, iki eğitim hesabının parolaları, geçici lab hostu ve header enjeksiyon dizisi saklanmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie)
