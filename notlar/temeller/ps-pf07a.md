---
id: ps-pf07a
title: Dosya Yolu ve Program Argümanının Yorumlanması
tur: ders
seviye: orta
on_kosullar:
- PF02
- PF03
kaynaklar:
- https://docs.python.org/3.14/library/pathlib.html
- https://docs.python.org/3.14/library/subprocess.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; SQLite 3.54.0; Jinja2 3.1.6 (kullanıldığı yerde)
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](ps-pf02.md), [PF03](ps-pf03.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; SQLite 3.54.0; Jinja2 3.1.6 (kullanıldığı yerde)  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Dosya Yolu ve Program Argümanının Yorumlanması

## Amaç ve iki farklı sınır

Bir dosyanın gösterilen adı, uygulama nesnesinin kimliği, işletim sistemindeki yolu ve bir programın argv elemanı birbirinden farklıdır. Bu ders aynı `Mavi Salon` metninin farklı bağlamlarda nasıl ele alındığını gösterir. PF02 decoding sırasını, PF03 nesne erişim kararını ön koşul olarak kullanır.

Mevcut Dosya Yükleme Path Traversal ve Yerel Dosya Erişimi (bu derleme dışında) ileri notuna hazırlıktır. Normal yerel dosya ve sabit argv örneği vardır; gerçek sistem dosyalarını okuma, komut payload'ı veya uzak hedef yoktur.

## Yol metni ile çözümlenen dosya

[pathlib](https://docs.python.org/3.14/library/pathlib.html) salt hesaplama yapan `PurePath` ailesini, işletim sistemiyle çalışan `Path` sınıfından ayırır. Bir yol nesnesi yazmak dosyanın mevcut veya erişilebilir olduğunu kanıtlamaz. `resolve(strict=True)` sembolik bağları ve gerçek yol ilişkisini çözümler; çözülemeyen yol hata verir. `absolute()` aynı işlem değildir.

| Değer | Bu dersin anlamı |
|---|---|
| `docs/mavi.txt` | Başlangıç dizinine göre göreli yol |
| `/store/mavi.txt` | POSIX kökünden mutlak yol |
| `C:/docs/mavi.txt` | Windows sürücüsüne bağlı mutlak yol |
| `C:docs/mavi.txt` | Windows sürücü bağlamına göreli yol |
| `d01` | Uygulamanın belge kimliği; dosya yolu değildir |

Bu tablo yol dilini öğretir; Windows üzerinde dosya erişimi yapılmadı. Linux'ta `PureWindowsPath` yalnız Windows biçiminin özelliklerini hesapladı. POSIX ve Windows ayırıcı, sürücü ve büyük/küçük harf davranışlarını tek “temizle” fonksiyonunda varsaymak doğru değildir.

Kök `/store` için `/store-copy/a.txt` metni `startswith('/store')` kontrolünü geçer, ama bir alt yol değildir. Test bu karşı örneği yalnız salt yol hesaplamasıyla gösterir. Kök sınırı karakter önekiyle değil yol bileşenleriyle değerlendirilmelidir.

Bir sembolik bağ, görünen dizinin altından başka bir yere yöneltebilir. Dolayısıyla `PurePath.is_relative_to` gibi sözcüksel bir hesap gerçek dosya çözümlemesinin yerine geçmez. Ayrıca çözümledikten sonra dosyayı açana kadar başka bir süreç yolu değiştirebiliyorsa iki adım arasında yarış vardır. Bu dersin `resolve → is_relative_to → read` sırası **genel yarışsız dosya sandbox'ı değildir**; yalnız sahip olduğumuz, dış yazar bulunmayan küçük fixture için kullanılır. Gerçek serviste dizin yetkisi, handle/descriptor tabanlı erişim ve platforma uygun atomik kontroller ayrıca gerekir.

## Nesne kimliğinden depolamaya

Örneğimiz kullanıcıdan dosya yolu almak yerine `d01` gibi bir nesne kimliği alır. Güvenilir eşleme `d01 → owner=ayla, storage_name=mavi.txt` der. İşlem sırası:

~~~mermaid
flowchart LR
    I["Belge kimliği"] --> M["Güvenilir metadata"]
    M --> A["Sahiplik denetimi"]
    A --> P["Kontrollü depolama adı"]
    P --> R["Fixture kökü içinde çözümleme"]
    R --> F["Dosya okuma"]
~~~

Ayla kendi fixture belgesini okuyabilir; Boran'ın aynı nesneye isteği PermissionError üretir. Bilinmeyen nesne kimliği KeyError verir ve dosya yoluna çevrilmez. Bunlar Python modelinin istisnalarıdır; HTTP 403/404 politikasını bu kod belirlemez.

URL'deki percent encoding'i işletim sistemi otomatik çözmez. Web katmanı bir kez decode etmişse depolama katmanı ikinci bir rastgele decode aşaması eklememelidir. Hangi aşamada byte→text→nesne kimliği dönüşümü yapıldığı sözleşmede yazmalıdır. Dosya adı gösterimi ile dosya yolu seçimini ayrı tutmak, bu modeli daha anlaşılır kılar.

## Shell dili ile argv dizisi

[subprocess](https://docs.python.org/3.14/library/subprocess.html#security-considerations), açıkça istenmediği sürece shell başlatmaz. `shell=False` ve bir argüman listesiyle Python çocuğuna iki değer geçiriyoruz: `Mavi Salon` ve `$etiket`. İlki boşluk içerdiği hâlde bir argv elemanı olarak kalır; ikincisi shell değişkeni olarak genişletilmez. Kod `-c` bölümüne yalnız geliştiricinin sabit programını koyar; dış veriyi o Python koduna eklemez.

| Katman | Görevi | Örnekteki güven sınırı |
|---|---|---|
| Çalıştırılabilir dosya | Hangi program başlayacak? | Güvenilir `sys.executable` |
| Sabit program | Çocuğun davranışı | Yalnız argv'yi JSON yazdırma |
| argv elemanları | Programa iletilen ayrı değerler | Kısa metin listesi |
| Çocuk programın kendi parser'ı | Argümanları yorumlama | Bu örnekte seçenek yorumlamıyor |

Shell kullanmamak bütün programları güvenli yapmaz. Çağrılan programın kendi seçenekleri, dosya açma davranışı veya mini dili olabilir. Argüman listesi yalnız shell ayrıştırma katmanını kaldırır. `--` işareti de ancak hedef programın sözleşmesi bunu destekliyorsa seçenek sonu anlamına gelir. Dosya adı, seçenek ve program kodu arasında açık seçim gerekir.

Platform sınırı önemlidir: Python belgeleri Windows `.bat`/`.cmd` dosyalarının işletim sistemi tarafından shell üzerinden başlatılabileceğini ayrıca belirtir. Buradaki sabit Python executable örneğini bütün Windows süreçlerine genellemiyoruz. `shlex` tabanlı POSIX tırnaklama da evrensel Windows escaping çözümü değildir.

## Çalıştırma ve gerçek gözlem

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Gözlenen içerik `Mavi plan`, argv çıktısı `['Mavi Salon', '$etiket']` oldu. Geçici dizin oluşturuldu ve context kapanırken kaldırıldı. Mevcut kasa veya kullanıcının başka dosyaları okunmadı. Dört ortak test; sahiplik, bilinmeyen nesne, yol bileşeni/Windows biçimi ve gerçek çocuk süreçte argüman sınırını kontrol etti.

Çocuk süreçte `check=True` sıfır dışı çıkışı hata yapar; `timeout=3` beklemeyi sınırlar; stdout/stderr yakalanır. Bu küçük sabit çıktı örneğidir. Genel amaçlı komut çalıştırıcı, işlem ağacı sandbox'ı veya sınırsız çıktı için kaynak yönetimi çözümü değildir.

## Kontrol ve yanlış yorumlar

“Dosya bulunamadı” yetkilendirme başarı kanıtı değildir. “Argüman boşluk içerdi ve hata olmadı” shell kullanılmadığını tek başına göstermez; çağrı kodu ve gerçek çocuk argv gözlemi birlikte değerlendirilir. `resolve` sonucunun kök içinde olması, o dosyanın doğru kullanıcıya ait olduğunu göstermez; sahiplik metadata kontrolü ayrıdır.

Yeniden testte izinli nesne okunmalı, yanlış sahip reddedilmeli, bilinmeyen nesne dosya erişimine dönüşmemeli ve iki kelimeli tek argüman bir eleman olarak kalmalıdır. Sembolik bağ yarışı bu paketle test edilmedi ve çözülmüş sayılmadı.

## Alıştırmalar ve gerekçeli çözümler

1. `d01` kullanıcıdan geliyor diye neden `root / d01` açılmıyor?
2. Yolun metni `/store` ile başlıyorsa root içinde olduğuna karar verebilir misin?
3. `shell=False`, hedef programın kendi `--output` seçeneğini etkisizleştirir mi?
4. Dosya çözümlemesinden sonra dizini başka biri değiştirirse bu örnek hangi garantiyi veremez?

> **Success:** Çözümler
> 1. Uygulama kimliği, depolama yolu değildir. Önce metadata ve aktör izni değerlendirilir; storage_name güvenilir eşlemeden gelir.
> 2. Hayır; `/store-copy` karşı örneği bileşen sınırını gösterir. Gerçek dosyada sembolik bağ çözümlemesi de ayrı önem taşır.
> 3. Hayır. Shell parser'ı yoktur, fakat hedef program kendi seçenek dilini yorumlamaya devam eder.
> 4. Kontrol edilen dosya ile sonradan açılan dosyanın aynı kalacağını garanti edemez. Bu fixture'ın dış yazar yok varsayımını gerçek serviste koruyacak ayrı tasarım gerekir.


## Tam çalışan örnek


```python
"""Kendi geçici fixture'ı dışında dosya okumaz; sabit Python çocuğu yalnız argv yazar."""
from pathlib import Path, PurePosixPath, PureWindowsPath
import json
import subprocess
import sys
import tempfile

# Uygulamanın güvenilir nesne→depolama eşlemesi; kullanıcı dosya yolu vermez.
ARTIFACTS = {'d01': ('ayla', 'mavi.txt'), 'd02': ('boran', 'yesil.txt')}


def read_artifact(root: Path, document_id: str, actor: str) -> str:
    owner, storage_name = ARTIFACTS[document_id]
    if actor != owner:
        raise PermissionError('Belge sahibi gerekli')
    base = root.resolve(strict=True)
    candidate = (base / storage_name).resolve(strict=True)
    if not candidate.is_relative_to(base):
        raise ValueError('Depolama kökü dışında')
    # Yalnız bu fixture'da dizin başka yazarlarca değiştirilmiyor.
    # resolve→read arasındaki yarışı genel dosya servisinde engellemez.
    return candidate.read_text(encoding='utf-8')


def echo_arguments(values: list[str]) -> list[str]:
    if not isinstance(values, list) or len(values) > 4 or not all(
            isinstance(x, str) and len(x) <= 80 and '\x00' not in x for x in values):
        raise ValueError('En çok 4 kısa metin argümanı gerekli')
    fixed_program = 'import json,sys; print(json.dumps(sys.argv[1:]))'
    argv = [sys.executable, '-I', '-B', '-c', fixed_program, *values]
    result = subprocess.run(argv, shell=False, check=True, capture_output=True,
                            text=True, timeout=3)
    return json.loads(result.stdout)


def demo():
    with tempfile.TemporaryDirectory(prefix='ps-pf07-') as temporary:
        root = Path(temporary)
        (root / 'mavi.txt').write_text('Mavi plan', encoding='utf-8')
        content = read_artifact(root, 'd01', 'ayla')
    return {'content': content, 'argv': echo_arguments(['Mavi Salon', '$etiket']),
            'posix_absolute': PurePosixPath('docs/a.txt').is_absolute(),
            'windows_drive_relative': PureWindowsPath('C:docs/a.txt').is_absolute()}


if __name__ == '__main__':
    print(demo())
```

## İlgili temel dersler

[PF07](ps-pf07.md) · [PF07B](ps-pf07b.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [docs.python.org](https://docs.python.org/3.14/library/pathlib.html)
- [docs.python.org](https://docs.python.org/3.14/library/subprocess.html)
