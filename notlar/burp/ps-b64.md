---
id: ps-b64
title: Intruder capture ve view filtrelerinde gözlem kaybını yönetmek
tur: ders
seviye: orta
on_kosullar:
- B63
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/filtering-results
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B63](ps-b63.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder capture ve view filtrelerinde gözlem kaybını yönetmek

## Hedef ve ön koşul

[B63 - Intruder sonuçlarında sınıflandırma çıkarma ve kanıtı ayırmak](ps-b63.md) sonrasında bir satırın görünmemesiyle hiç yakalanmaması arasındaki farkı açıklayabil. Logger ve Organizer'da görünüm seçimi işlenmişti; Intruder'daki ayrı capture filtresi sonuçların elde tutulma sınırına etki eder. İki masaüstü edition'a ait belge bu iki filtreyi ayrı tanımlar. Bu derste yalnız sentetik bir tabloyu elle filtreliyoruz; Burp sonucu üretilmedi.

## Capture filtresi gelecekte tutulacak öğeleri seçer

Capture filtresi uygulanmasından sonraki öğelerin yakalanmasını kontrol eder; view filtresi ise mevcut öğelerin görünümünü değiştirir. View ile gizlenen kayıtlar silinmez ve filtre sıfırlanınca geri görünür. [İki filtre](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/filtering-results). Capture uygulamasını kapatmak geçmişte tutulmayan öğeleri geri getiren bir zaman makinesi değildir.

Kendi beş öğelik fixture'ımızda sırayla 200, 404, timeout, 200 ve 503 olsun. İkinci öğeden sonra capture yalnız 200 yanıtlarını tutacak şekilde ayarlanırsa ilk iki öğe zaten yakalanmış olarak kalır; sonraki üçten yalnız dördüncü tutulur. Görünen tablonun bütün koşu boyunca aynı politikayla üretildiğini varsaymak yanlıştır. Filtrenin devreye girdiği an deneyin parçasıdır.

## Görünüm alt kümesi toplam örnek değildir

Aynı fixture'ın bütün öğeleri yakalanmışken view filtresi yalnız 200 gösterirse ekranda iki satır kalır. “Başarı oranı yüzde yüz” hesaplamak görünüm seçiminden doğan yanılgıdır; başlangıçta beş olay vardı. Öte yandan 200 yanıt da gerçek işlev başarısını tek başına ifade etmez. Pay ve paydanın hangi tanımla seçildiği birlikte yazılmalıdır.

Özgün tablo çalışmasında ham küme H, yakalanmış küme C, görünen küme V olsun. Görünümdeki her öğe C içindedir; C de bu modelde H'nin seçilmiş alt kümesidir. V'nin boş olması H'nin boş olduğunu göstermez. Bu basit küme ilişkisi, “araç hiçbir şey bulmadı” ifadesinden önce hangi katmanın boş olduğunu sormayı öğretir.

## Hata yokluğu filtre sonucu olabilir

Capture ayarları yanıtsız öğeleri dışlama, arama, durum ve annotation ölçütleri içerir; view tarafında arama/durum/annotation seçimi vardır. [Capture ayarları](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/filtering-results#capture-filter-settings). Bir hata incelemesinde yanıtsızları dışlamak, tam araştırmak istediğimiz kanıt sınıfını görünmez yapabilir.

Kendi senaryomuzda üç timeout'u “gürültü” sayıp baştan atarsak sonradan hangi değerlerin ağ hatasıyla ilişkili olduğunu çıkaramayız. Başarıları ayrıntılı saklayıp hataları hiç tutmamak, olumlu sonuçları olduğundan baskın gösterir. Tersi de mümkündür: yalnız hataları göstermek normal davranışın sıklığını saklar. Kural yanlış değildir; yanlış olan seçilmiş örnekten bütün koşu için iddia üretmektir.

## Filtre değişikliği de sürümlenebilir

Deney kaydı, filtre tanımını ve etkinleşme sınırını saklar. Regex ile literal arama, büyük-küçük harf ve ters eşleşme farklı kümeler doğurur. Önce küçük sentetik yanıtlar üstünde beklenen üyelik listesi yazılır; ardından ayarın gerçekten bu listeyi temsil ettiği kontrol edilir. Burada kullanıcı ortamında bu ikinci arayüz kontrolü yapılmadı.

Özgün kayıtta `F0=tüm öğeler`, `F1=yalnız 200`, `F1 başlangıcı=öğe3 öncesi` gibi etiketler yeterlidir. Yalnız son filtre ekranını almak geçmişteki seçimleri açıklamaz. Geriye dönük inceleme gerekiyorsa yakalama politikası baştan yeterli veriyi tutacak biçimde tasarlanır; görünüm temizliği daha sonra yapılabilir. Depolama sınırları ve veri hassasiyeti ayrıca gözetilir; büyük miktarda veri saklamak burada başarı ölçütü değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. View filtresini sıfırlamak capture ile hiç tutulmamış kaydı getirir mi? Hayır; görüntüleme ile yakalama farklı katmanlardır.
2. Fixture'da filtre öğe3 öncesinde yalnız 200'e geçti. Hangi öğeler tutulur? 1, 2 ve 4. İkinci öğe, kural değişmeden önce tutulmuştur.
3. Aynı beş öğe için üç sütunlu H/C/V tablosu çiz: capture tümünü tutsun, view yalnız 200 göstersin. C'de beş, V'de 1 ve 4 bulunur. Rapor iki görünür satırın beş olaydan seçildiğini belirtmelidir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Filtering attack results](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/filtering-results)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/filtering-results)
