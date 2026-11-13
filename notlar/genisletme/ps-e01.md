---
id: ps-e01
title: Masaüstü MCP eklentisinde yetki ve veri köprüsü
tur: ders
seviye: orta
on_kosullar:
- B09
- B10
kaynaklar:
- https://portswigger.net/bappstore/9952290f04ed4f628e624d0aa9dccebc
- https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: 'MCP Server: Community/Pro; Collaborator: Pro; dış AI istemcisi ayrı'
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B09](../burp/ps-b09.md), [B10](../burp/ps-b10.md)

**Seviye:** orta  
**Edition:** MCP Server: Community/Pro; Collaborator: Pro; dış AI istemcisi ayrı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Masaüstü MCP eklentisinde yetki ve veri köprüsü

## Hedef ve ön koşul

MCP'yi modelin akıl yürütmesi ile yerel araç yetkisi arasındaki bağlantı protokolü olarak düşün. [B10 - Burp AI yardımını kanıt veri ve maliyet sınırlarıyla kullanmak](../burp/ps-b10.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](../burp/ps-b09.md) ön koşuldur. Bu not eklenti kurulumu, sunucu açma veya istemciye bağlantı yapmaz.

## Üç bileşenli güven modeli

AI istemcisi araç çağrısı ister; MCP sunucusu bu isteği tanımlı yeteneklere çevirir; Burp yerel proje ve trafik üzerinde işlem yapar. Dış istemciye dönen veri model sağlayıcısına da taşınabilir. Burp'ün AI hizmetindeki veri sözleşmesi, üçüncü taraf istemciye otomatik uygulanmaz. Aynı protokol adı bütün sunucuların aynı araçları ve izinleri sunduğu anlamına gelmez.

[MCP Server BApp](https://portswigger.net/bappstore/9952290f04ed4f628e624d0aa9dccebc) sayfasında 1.3.0 ve 28 Mayıs 2026 görülüyor; Community/Professional etiketleri var. Geçmiş okuma, HTTP gönderimi, Repeater/Intruder'a taşıma ve yapılandırma düzenleme farklı yeteneklerdir. Collaborator aracı Pro gerektirir. Yerel SSE ve paketli stdio köprüsü belgelenmiştir; hedef onayı ile configuration edit izinleri ayrıca yapılandırılır. Bu bilgiler paket davranışını burada sınadığımız anlamına gelmez.

## Veri okuma da kapsam ister

Sentetik görev: yalnız `example.test/training/` mesajlarının içerik türlerini özetlemek. İstemciye bütün proxy geçmişini vermek bu işi çözmek için gereksizdir. İstek header'larında oturum bilgisi, yanıtta başka kullanıcının kişisel verisi bulunabilir. Host filtresi veri minimizasyonunun başlangıcıdır; response içeriğinin hassasiyetini garanti etmez.

Bir araç geçmiş okuyorsa hedefe yeni istek üretmeyebilir, fakat veriyi dış istemciye aktarır. Başka araç request gönderiyorsa hedefte yan etki doğurabilir. Üçüncü araç config değiştiriyorsa gelecekteki oturumları etkileyebilir. Bu üç eylemi “MCP açık” şeklinde tek izin olarak modelleme.

## Deney taslağı ve kontroller

Kamu belgesinden çıkarılmış değil, bu ders için tasarladığımız değerlendirme planı:

1. Tamamen sentetik bir proje veri kümesi hazırla: yetkili iki GET kaydı ve kapsam dışı bir karşıörnek.
2. Görevi “yalnız yetkili kayıtların Content-Type dağılımı” diye sınırla; istemcinin hangi tool şemasını çağırdığını incele.
3. Pozitif kontrol iki yetkili kaydın doğru sayılması; negatif kontrol kapsam dışı kayıt ve hassas header'ın çıktıya girmemesi.
4. İstek gönderen veya ayar değiştiren araca ihtiyaç olmadığı halde çağrı öneriliyorsa gerekçeyi reddet ve daha dar okuma yoluna dön.
5. Çalışma bitince sunucu/istemci bağlantısı ve izinlerin gerçek durumunu kontrol et; “model iş bitti dedi” yaşam döngüsü temizliği değildir.

Bu plan burada uygulanmadı. İleride çalıştırılacaksa yalnız kullanıcıya ait lab, güncel paket sürümü ve gerçek tool listesiyle doğrulanmalı. Bir bağlantı kurulması yalnız transport başarısıdır; hedef filtresi, minimum veri ve negative control ayrı doğrulama ister.

## Başka MCP sunucularıyla karıştırma

[Turbo Intruder](https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988) 2.0.1 sayfasında kendi varsayılan kapalı MCP sunucusu var. Bu bileşeni genel MCP Server BApp'ın izin/transport modeliyle eşitleme. Ayrıca DAST'ın dahili sunucusu ayrı hesap ve API yetkileri kullanır; masaüstü kurulum adımlarını oraya taşımak doğru değildir.

<details><summary>Alıştırmalar ve çözüm</summary>

1. “Sadece geçmiş okuyor, veri riski yok” neden yanlış? Trafik içeriği dış istemciye taşınabilir; hedefe yeni HTTP gitmemesi gizlilik etkisini sıfırlamaz.
2. Community'de eklenti kurulu; Collaborator aracı kesin kullanılabilir mi? Hayır, işlev bazında Pro koşulu belirtilmiştir.
3. Minimum veri sözleşmesi yaz: host/path sınırı, izinli alanlar, gizlenecek header'lar, maksimum kayıt ve çıktı amacı. Sonuç bu sözleşmeye göre kontrol edilirse salt bağlantı testiyle yetinilmez.

</details>

Mevcut extension temeli: Extensions BApp Store ve Montoya API (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [MCP Server](https://portswigger.net/bappstore/9952290f04ed4f628e624d0aa9dccebc)
- [Turbo Intruder](https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/bappstore/9952290f04ed4f628e624d0aa9dccebc)
- [portswigger.net](https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988)
