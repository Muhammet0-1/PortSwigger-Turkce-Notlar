---
id: ps-b16
title: TLS sertifika rollerini ve güven deposunu ayırmak
tur: ders
seviye: orta
on_kosullar:
- B14
- B15
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/network/tls
- https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate
- https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/proxy-troubleshooting
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B14](ps-b14.md), [B15](ps-b15.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# TLS sertifika rollerini ve güven deposunu ayırmak

## Hedef ve ön koşul

[B14 - Proxy listener yönlendirme ve mesaj dönüşümü](ps-b14.md) ve [B15 - Upstream SOCKS DNS ve timeout yolunu ayırmak](ps-b15.md) üzerine tarayıcı CA güveni, upstream server doğrulaması ve client TLS kimliğinin farklı amaçlarını yerleştir. Community/Professional belgeleri incelendi; hiçbir sertifika yüklenmedi veya güven deposu değiştirilmedi.

## Üç farklı sertifika rolü

| Nesne | Cevapladığı soru | Yanlış çıkarım |
|---|---|---|
| Browser'ın güvendiği Burp CA | Browser Burp'ün ürettiği host sertifikasını kabul ediyor mu? | Hedef sunucunun gerçek sertifikası doğrulandı |
| Upstream server sertifikası ve Burp trust | Burp hedef sunucuyla kurduğu TLS'i hangi güvene göre değerlendiriyor? | Browser'ın CA deposu bunu otomatik belirler |
| Client TLS sertifikası | Hedef Burp'ü hangi istemci kimliğiyle kabul ediyor? | Cookie silinince bu kimlik de kalkar |

Burp dış browser için kendi CA'sıyla host sertifikaları üretebilir; güvenilen kök eklemek bilinçli bir güven kararıdır. Yerel CA private key'inin korunması önemlidir. [CA açıklaması](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate).

## Upstream ve client ayarları

TLS negotiation hedef yönündeki protokol/cipher ve upstream verification davranışını; client certificate seçimi mTLS kimliğini belirler. Aynı host için eşleşen client certificate listesinde ilk öğe kullanılır. Custom CA, upstream doğrulaması için ek güven sağlar ve user ayarıdır; client certificate seçimi project override ile daraltılabilir. [TLS settings](https://portswigger.net/burp/documentation/desktop/settings/network/tls).

Özgün senaryo: iki lab hesabı A ve B aynı browser'da uygulama Cookie'leriyle deneniyor, fakat mTLS sertifikası hep A'yı temsil ediyor. Cookie=B iken alınan sonucun hangi katman kimliğine ait olduğu bilinmeden “B, A verisini okudu” denemez. Sunucu uygulama ve TLS kimliğini birleştirebilir veya birini önceliklendirebilir. Önce kimlik bileşimi sözleşmesi gerekir.

## TLS hatasına kontrollü yaklaşım

Browser uyarısını ve Burp→server handshake hatasını aynı ekran belirtisi altında toplama. CA download arayüzü bile açılmıyorsa ilk aday browser proxy/listener yönlendirmesidir. [CA troubleshooting](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/proxy-troubleshooting). Browser'ın yerel proxy'ye ulaşamaması hedef sertifikasının süresinin geçtiğini göstermez.

Başka temsilî durumda server adı yanlış SNI ile seçildiği için handshake reddediliyor. Genel Java TLS seçeneğini değiştirmek, yeni projelerde de etki doğurabilir ve yeniden başlatma gerektirebilir. Önce hedef adı, bağlantı yolu ve sertifika rolü belirlenir. Obsolete algoritma veya unsafe renegotiation seçeneklerinin varlığı bunları varsayılan düzeltme yapmayı gerektirmez.

Pozitif kontrol doğru yerel host/kimlik için beklenen bağlantı; negatif kontrol yanlış host veya yanlış istemci kimliği için beklenen reddir. Bağlantının kurulması yalnız taşıma/kimlik katmanı sonucudur; uygulama yetkilendirmesi ayrıca sınanır.

## Öğrenme kaydı

Bu derste “hangi CA, hangi tarafta, hangi kullanıcı/proje düzeyinde?” sorularını üç satırla yanıtla. Sertifika veya key içeriği yerine sentetik etiketler kullan: `BURP_CA_LAB`, `SERVER_CA_LAB`, `CLIENT_A`. Böylece güven ilişkisini öğretirken sır depolamazsın.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Browser'a Burp CA eklendi. Burp'ün özel upstream CA'ya güvenmesi otomatik mi? Hayır, güven depoları ve bağlantı ayakları ayrı.
2. Cookie yok ama mTLS var; anonim test mi? Uygulama sözleşmesine göre hâlâ kimliği doğrulanmış olabilir.
3. TLS hata raporuna dört alan ekle: hatanın ayağı, hedef adı/SNI, kullanılan sertifika rolü, user/project ayarı. “TLS bozuk” ifadesine göre daha küçük ve sınanabilir hipotez üretir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [TLS settings](https://portswigger.net/burp/documentation/desktop/settings/network/tls)
- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate)
- [Having trouble downloading Burp's CA certificate?](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/proxy-troubleshooting)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/network/tls)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate/proxy-troubleshooting)
