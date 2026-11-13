---
id: ps-ap07
title: Pasif Metin Atölyesi Montoya Extension Uygulaması
tur: uygulama
seviye: orta
on_kosullar:
- E03
- E05
- E08
- B08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup
- https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/ui/UserInterface.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html
- https://github.com/PortSwigger/burp-extensions-montoya-api/blob/main/LICENSE
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Montoya API 2026.7; Java release 21; yerel JDK 27.0.1.0.3
edition: Community / Professional hedefi; gerçek Burp hostunda denenmedi
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E03](../genisletme/ps-e03.md), [E05](../genisletme/ps-e05.md), [E08](../genisletme/ps-e08.md), [B08](../burp/ps-b08.md)

**Seviye:** orta  
**Edition:** Community / Professional hedefi; gerçek Burp hostunda denenmedi  
**Ürün sürümü:** Montoya API 2026.7; Java release 21; yerel JDK 27.0.1.0.3  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Pasif Metin Atölyesi Montoya Extension Uygulaması

## Amaç ve doğrulama sınırı

Bu küçük Java/Montoya extension'ı kullanıcı tarafından yapıştırılmış metni yerelde inceler. Bir işlev CRLF ile ayrılmış HTTP benzeri metinde header sayılarını ve UTF-8 body boyutunu çıkarır; diğeri ASCII percent girdisini **bir kez** decode eder. Extension HTTP, Scanner, AI, shell, clipboard veya dosya yazma API'si kullanmaz. Öğrenme ön koşulları [E03 - Montoya başlangıcı Java hedefi ve extension yaşam döngüsü](../genisletme/ps-e03.md), [E05 - Custom action içinde seçim dönüşüm ve editör durumunu ayırmak](../genisletme/ps-e05.md) ve [E08 - Derleme fake test ve Burp çalışma doğrulamasını ayırmak](../genisletme/ps-e08.md) notlarıdır.

Yerel derleme, çekirdek ve sahte Montoya/EDT testleri yapıldı. Burp yüklenmedi; edition/runtime/tema entegrasyonu doğrulanmadı. Community/Professional suite-tab API'si hedeflenir; Scanner lisansı gerektiren özellik kullanılmaz. Bu uygulama bir güvenlik scanner'ı, gerçek HTTP parser'ı veya secret redaction aracı değildir.

## Sözleşmeyi önce oku

- Girdi en çok 16384 Java UTF-16 code unit olabilir. UI ve çekirdek aynı sınırı uygular.
- Mesaj sayacı CRLF header/body ayıracı bekler; obs-fold, bozuk ad ve header kontrol karakterlerini reddeder. Header değerlerini ve başlangıç satırını çıktılamaz.
- Body boyutu verilen **metnin UTF-8 gösterimidir**; sıkıştırılmış, binary veya HTTP/2 wire boyutu değildir. Content-Length doğrulaması yapılmaz.
- Percent decoder ASCII girdi, geçerli hex ve geçerli UTF-8 ister. Plus varsayılan olarak artıdır; form seçeneğinde boşluk olur. İç içe encoding kendiliğinden tekrar çözülmez.
- Dönüşüm sonucu yerel panelde görünür. Secret girilirse decoded secret da görünür; temizleyici olduğu iddia edilmez. Unload görünür alanları temizler, adli bellek silme garantisi vermez.

Bu sınırlar bilinçli öğretim tasarımıdır. Örneğin HTTP/2 mesajını CRLF parser'ına uydurmak özgün protokol bilgisini kaybedebilir; B08'deki temsil/bayt ayrımı burada da geçerlidir.

## Dosyalar ve bağımlılık

Ayrıntılı çalışma kılavuzu (bu derleme dışında) build komutunu ve hata durumlarını içerir. Kaynaklar `src/main/java/lordms/passive`, testler `src/test/java/lordms/passive`, sabit örnekler `fixtures/percent.tsv` altındadır. `verify.py` hiçbir bağımlılık indirmez.

Montoya API **2026.7**, resmi Maven Central POM ve repo ile doğrulandı. Derleme için kullanılan JAR yalnız çalışma cache'inde tutulur; çıktı JAR'ına paketlenmez. POM lisans adı **Burp Suite Professional Licence Agreement** olarak kayıtlıdır; MIT/Apache varsayılmaz. [Resmî POM](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7), [lisans metni](https://github.com/PortSwigger/burp-extensions-montoya-api/blob/main/LICENSE).

Yerel `javac 27.0.1.0.3`, `--release 21 -Xlint:all -Werror` ile derlendi. Bütün üretilen sınıflarda class major **65** kontrol edildi. [Resmî Java hedefi](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup#step-1-create-a-new-project) ve [suite-tab başlangıcı](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension#step-4-add-a-custom-tab).

## Çalışma adımı ve beklenen gözlem

Kılavuzdaki verify komutu gerçek Montoya arayüzüne derler, sonra Burp yerine sahte API nesneleriyle panel eylemlerini headless Swing'de çalıştırır. Beklenen iki sonuç satırı: **174 çekirdek kontrolü PASS** ve **19 Montoya fake/EDT kontrolü PASS**. JAR ve `verification.json` kasa dışı build dizinine yazılır. Görsel UI ekran görüntüsü veya gerçek host doğrulaması yapılmadı.

Fixture `%252F` için `%2F`, `%C5%9F` için `ş`, form modunda `A+B` için `A B` bekler. `%FF` geçersiz UTF-8 olduğu için reddedilir. Kontrol karakterleri görünür `\u000D` benzeri gösterimle sunulur; dönüştürülmüş metin otomatik request'e yazılmaz veya gönderilmez.

## Mimari ve nedenleri

`MessageCore` Montoya'dan bağımsızdır; küçük immutable Summary döndürür. `PassivePanel` sınırı uygular ve iki işlemi UI'ye bağlar. `PassiveExtension` yalnız host kayıtlarını yapar. Fake API, beklenmeyen herhangi bir Montoya çağrısını test hatasına dönüştürür. Böylece gelecekte yanlışlıkla `http()` eklenmesi mevcut adaptör testinde yakalanır.

API imzasına uyumun kanıtı derlemedir; davranışın kanıtı fixture sonuçlarıdır; gerçek Burp host uyumluluğu ayrı, açık kalan doğrulamadır. Bu üç cümle birbirinin yerine kullanılmaz.

## Çözümlü uygulama alıştırmaları

<details><summary>Üç görev ve gerekçeli çözüm</summary>

1. `%252F` girdisini iki kez decode eden bir değişiklik önerildi. Kabul edilir mi? Hayır; tek katman sözleşmesini bozar. Mevcut fixture beklenen `%2F` ile regresyonu yakalar.
2. Özet çıktısına ilk satır eklensin deniyor. Neden düşünülmeli? Query'de token bulunabilir. `FAKE_SECRET` fixture'ı çıktı minimizasyonunu sınar; yalnız gerekli bilgi eklenmeli, secret ayıklama garantisi uydurulmamalıdır.
3. Yeni bir dönüşüm eklemek için en dar değişiklik planı yaz. Önce bağımsız core fonksiyonu ve olumlu/olumsuz fixture, ardından panel eylemi; Montoya/network yetkisini artırmak gerekmez. Headless testin yanına gerçek host testi yapılırsa ayrı durum kaydı eklenir.

</details>

## Çekirdeğin tam kaynağı

Bu blok gerçek dosyayla birebir eşleştirilir; diğer sınıflar çalışma kılavuzundan açılabilir.


```java
package lordms.passive;

import java.io.ByteArrayOutputStream;
import java.nio.ByteBuffer;
import java.nio.CharBuffer;
import java.nio.charset.CharacterCodingException;
import java.nio.charset.CodingErrorAction;
import java.nio.charset.StandardCharsets;
import java.util.HashMap;
import java.util.Locale;
import java.util.Map;
import java.util.Objects;

/** Ağ, dosya, Burp ve UI erişimi olmayan sınırlı metin modeli. */
public final class MessageCore {
    public static final int MAX_CHARS = 16_384;
    private MessageCore() {}

    public record Summary(int headerFields, int duplicateNameGroups, int bodyUtf8Bytes,
                          boolean authorizationPresent, boolean cookiePresent) {
        public String display() {
            return "Header alanı: " + headerFields + "\nTekrarlanan header adı: "
                + duplicateNameGroups + "\nMetin gövdesinin UTF-8 baytı: " + bodyUtf8Bytes
                + "\nAuthorization var: " + authorizationPresent
                + "\nCookie var: " + cookiePresent
                + "\nDeğerler, başlangıç satırı ve gövde çıktıya alınmadı.";
        }
    }

    private static void bounded(String input) {
        Objects.requireNonNull(input, "Girdi eksik");
        if (input.length() > MAX_CHARS) throw new IllegalArgumentException("Girdi 16384 karakter sınırını aşıyor");
    }

    /** Yalnız CRLF ile ayrılmış HTTP benzeri metni sayar; wire parser değildir. */
    public static Summary summarize(String message) {
        bounded(message);
        int split = message.indexOf("\r\n\r\n");
        if (split < 0) throw new IllegalArgumentException("CRLF header/body ayıracı gerekli");
        String[] lines = message.substring(0, split).split("\r\n", -1);
        if (lines[0].isBlank() || lines[0].indexOf('\n') >= 0 || lines[0].indexOf('\r') >= 0)
            throw new IllegalArgumentException("Başlangıç satırı geçersiz");
        Map<String,Integer> names = new HashMap<>();
        for (int i = 1; i < lines.length; i++) {
            int colon = lines[i].indexOf(':');
            if (colon <= 0 || !lines[i].substring(0, colon).matches("[!#$%&'*+.^_`|~0-9A-Za-z-]+"))
                throw new IllegalArgumentException("Header adı geçersiz; folded alan desteklenmiyor");
            String value = lines[i].substring(colon + 1);
            for (int j = 0; j < value.length(); j++) {
                char ch = value.charAt(j);
                if ((ch < 32 && ch != '\t') || ch == 127)
                    throw new IllegalArgumentException("Header değerinde kontrol karakteri");
            }
            names.merge(lines[i].substring(0, colon).toLowerCase(Locale.ROOT), 1, Integer::sum);
        }
        int bodyBytes = utf8Length(message.substring(split + 4));
        return new Summary(lines.length - 1, (int) names.values().stream().filter(n -> n > 1).count(),
            bodyBytes, names.containsKey("authorization"), names.containsKey("cookie"));
    }

    /** Hatalı surrogate sessiz '?' dönüşümüne uğramasın. */
    public static int utf8Length(String text) {
        bounded(text);
        try {
            return StandardCharsets.UTF_8.newEncoder().onMalformedInput(CodingErrorAction.REPORT)
                .onUnmappableCharacter(CodingErrorAction.REPORT).encode(CharBuffer.wrap(text)).remaining();
        } catch (CharacterCodingException error) {
            throw new IllegalArgumentException("Geçersiz Unicode metni", error);
        }
    }

    /** Tek katman percent decode; form=true olunca '+' boşluktur. */
    public static String decodeOnce(String text, boolean form) {
        bounded(text);
        ByteArrayOutputStream bytes = new ByteArrayOutputStream(text.length());
        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);
            if (ch > 127) throw new IllegalArgumentException("Percent girdi ASCII olmalı");
            if (ch == '%') {
                if (i + 2 >= text.length()) throw new IllegalArgumentException("Eksik percent üçlüsü");
                if (text.charAt(i + 1) > 127 || text.charAt(i + 2) > 127)
                    throw new IllegalArgumentException("Percent girdi ASCII olmalı");
                int hi = Character.digit(text.charAt(i + 1), 16);
                int lo = Character.digit(text.charAt(i + 2), 16);
                if (hi < 0 || lo < 0) throw new IllegalArgumentException("Geçersiz hex basamağı");
                bytes.write((hi << 4) | lo);
                i += 2;
            } else bytes.write(ch == '+' && form ? ' ' : ch);
        }
        try {
            return StandardCharsets.UTF_8.newDecoder().onMalformedInput(CodingErrorAction.REPORT)
                .onUnmappableCharacter(CodingErrorAction.REPORT).decode(ByteBuffer.wrap(bytes.toByteArray())).toString();
        } catch (CharacterCodingException error) {
            throw new IllegalArgumentException("Decoded baytlar geçerli UTF-8 değil", error);
        }
    }

    /** Çıktıdaki kontrol karakterleri yeni satır veya terminal kontrolü olmasın. */
    public static String visible(String text) {
        bounded(text);
        StringBuilder out = new StringBuilder();
        text.codePoints().forEach(cp -> {
            if (cp < 32 || cp == 127) out.append(String.format(Locale.ROOT, "\\u%04X", cp));
            else out.appendCodePoint(cp);
        });
        return out.toString();
    }
}
```

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup)
- [central.sonatype.com](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/ui/UserInterface.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html)
- [github.com](https://github.com/PortSwigger/burp-extensions-montoya-api/blob/main/LICENSE)
