---
id: ps-pf07
title: SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF02
- PF03
kaynaklar:
- https://www.postgresql.org/docs/18/tutorial-concepts.html
- https://www.postgresql.org/docs/18/tutorial-select.html
- https://www.postgresql.org/docs/18/tutorial-join.html
- https://docs.python.org/3.14/library/sqlite3.html
- https://www.postgresql.org/docs/18/tutorial-transactions.html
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

# SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak

## Amaç ve ön koşul

HTTP'den gelen bir başlığın veya JSON alanının, veritabanı sorgusunda nasıl **değer** hâline geldiğini izleyebilmelisin. Bu ders tablo, satır, kolon, filtre, join ve transaction kavramlarını küçük bir kitap kataloğunda birleştirir. Önce PF02'de metin/encoding ve PF03'te kimlik/yetki ayrımını bil. SQL injection dersine geçmeden önce normal sorgunun hangi satırları niçin döndürdüğünü açıklamak hedefimizdir.

Mevcut ileri not SQL ve NoSQL Injection (bu derleme dışında) ile bağlantılıdır. Burada zafiyet payload'ı veya veri çıkarma yöntemi yoktur; örnek yalnız kendi belleğinde oluşturduğu üç kitabı kullanır. Gerçek veritabanı hesabına bağlanmaz.

## İlişkisel model ve küçük katalog

[PostgreSQL Concepts](https://www.postgresql.org/docs/18/tutorial-concepts.html), tabloyu adı olan satırlar ve adlandırılmış kolonlarla açıklar; satırların doğal bir sunum sırası garanti edilmez. Bizim tasarımımızda `books.id` kitabın anahtarı, `team` erişim alanı, `title` metin ve `pages` pozitif sayıdır. `teams` ayrı tabloda takım adını tutar.

| books.id | team | title | pages |
|---:|---|---|---:|
| 1 | blue | Ada'nın Defteri | 80 |
| 2 | blue | Göl Atlası | 120 |
| 3 | green | Ada'nın Defteri | 200 |

Aynı başlığın iki takımda bulunması hata değildir. Başlık bir kimlik veya yetki kanıtı sayılmamalıdır. `PRIMARY KEY` aynı id'nin tekrarını engeller; `NOT NULL` alanın yokluğunu, `CHECK(pages > 0)` bu fixture'ın sayı kuralını denetler. Bu örnek iki tablo arasına foreign key kısıtı eklemez; JOIN'in ilişkili veriyi birleştirmesi, ilişkinin bütünlüğünü otomatik olarak zorunlu kılmaz.

JSON şemasında `title` metin olması ile veri tabanında hangi kolon tipinin kullanıldığı farklı katmanlardır. SQLite ve PostgreSQL aynı motor değildir; tip dönüştürme, fonksiyon, placeholder ve transaction ayrıntıları sürücü/motor üzerinden doğrulanmalıdır. Buradaki çalışan motor SQLite 3.54.0'dır; PostgreSQL 18 belgeleri ilişkisel kavramlar için kullanıldı, PostgreSQL sunucusu çalıştırılmadı.

## SELECT işlemini adım adım okumak

[Querying a Table](https://www.postgresql.org/docs/18/tutorial-select.html) seçilen kolon, kaynak tablo, WHERE filtresi ve ORDER BY'ı ayırır. Aşağıdaki sorgu bu dersin kendi verisine aittir:

~~~sql
SELECT b.id, b.title, t.name
FROM books AS b
JOIN teams AS t ON b.team = t.id
WHERE b.team = ? AND b.title = ?
ORDER BY b.id
~~~

Öğrenme için şu **mantıksal iz** yeterlidir; fiziksel query planner'ın çalıştırma sırası olduğunu iddia etmez:

1. `books` satırı ile team anahtarı eşleşen `teams` satırı eşleştirilir.
2. Güvenilir takım `blue` ise green satırı elenir.
3. Başlık `Ada'nın Defteri` ise blue içindeki yalnız id=1 kalır.
4. Yalnız üç çıktı kolonu seçilir; sonuç id ile sıralanır.

[Joins Between Tables](https://www.postgresql.org/docs/18/tutorial-join.html) eşleşen satır çiftlerinin birleşmesini açıklar. Bizim inner join'imizde karşılığı olmayan takım satırı sonuçtan düşer. Birden fazla sağ satır eşleşse sonuç çoğalabilir; JOIN her zaman “bir satır getir” demek değildir. Üretimde ilişki kardinalitesi ve kısıtları tasarlanmalıdır.

`WHERE` koşulunun bulunması yetkinin doğru olduğu anlamına gelmez. `trusted_team` testte sabit bir güvenilir bağlamdır. Gerçek istemcinin istediği team değerini kontrolsüz geçirmek, parametreli sorgu kullanılmasına rağmen erişim politikasını bozar. Veri/dil ayrımı ve nesne/tenant yetkisi iki bağımsız sorudur.

## Parametre bağlama ve sorgu yapısı

[sqlite3 placeholder rehberi](https://docs.python.org/3.14/library/sqlite3.html#how-to-use-placeholders-to-bind-values-in-sql-queries), değerlerin sorgu metninden ayrı tuple/dict ile bağlanmasını tanımlar. Kodumuzda başlıktaki kesme işareti normal veridir; geliştirici onu elle SQL tırnaklama işlemiyle birleştirmez. Placeholder sayısı ile değer sayısı uyuşmazsa bu bir sürücü sözleşme hatasıdır.

| Parça | Bu örnekte kim belirler? | Nasıl taşınır? |
|---|---|---|
| Tablo, kolon ve JOIN yapısı | Uygulama kodu | Sabit SQL |
| title | Kullanıcı verisinin şema denetimli karşılığı | Bound value |
| team | Güvenilir kimlik bağlamı | Bound value + politika |
| Sıralama seçimi | Ürün politikası | Gerekirse sabit ad→kolon eşlemesi |

`SELECT ? FROM books WHERE id=1`, `('title',)` parametresiyle **title kolonunu seçmez**; her eşleşen satır için literal `title` metnini üretir. Bu davranış yerel testte gözlendi. Veri placeholder'ını kolon/table adı gibi düşünme. Kullanıcı bir sıralama seçiyorsa, izinli seçenekleri geliştirici kontrollü SQL parçalarına map etmek ayrı bir tasarımdır; ham seçeneği sorguya eklemek bu dersteki model değildir.

ORM kullanıldığında da bu ayrım kaybolmaz. Nesne alanları üzerinden API kullanmak okunurluk sağlayabilir; hangi çağrının değer bağladığı, hangisinin raw ifade kabul ettiği kendi sürüm belgesinden incelenir. ORM varlığı, filtrelerin veya yetki koşullarının doğruluğunu tek başına göstermez.

## Transaction ve görünür sonuç

[PostgreSQL transaction girişi](https://www.postgresql.org/docs/18/tutorial-transactions.html), ilişkili adımları birlikte başarılı ya da başarısız kılma fikrini açıklar. Bu dersin SQLite bağlantısı `autocommit=False` seçimini açıkça yapar. Başlangıç fixture'ı commit edilir; sonra id=1'in pages değeri 81 olur ve aynı bağlantı içinde okunur. Rollback'ten sonra değer 80'dir.

`during_transaction=81` ile `after_rollback=80` gözlemi, bu bağlantıda geri almayı gösterir. Başka bir bağlantının hangi anda ne gördüğünü veya dağıtık transaction'ı kanıtlamaz. Kalıcı disk dayanıklılığı da `:memory:` örneğinin kapsamı dışındadır. Context manager'ın transaction yönetmesi ile bağlantının kapanması farklı yaşam döngüleridir; kod `finally` içinde `close()` çağırır. Yarış ve atomiklik için PF11/AP06'ya geç.

## Çalıştırma ve kontroller

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Gözlenen sorgu sonucu `[(1, "Ada'nın Defteri", 'Mavi')]`, transaction içi değer 81, rollback sonrası 80'dir. Ortak test paketindeki dört SQL testi kesme işaretini literal saklama, takım ayrımı, bulunmayan başlık için boş sonuç, rollback ve değer/identifier ayrımını denetler. Toplam 12 testin kalanı PF07A/PF07B örneklerine aittir.

Boş sonuç hata değildir; yanlış takım, bulunmayan başlık veya filtre sonucu olabilir. SQL hatası da otomatik olarak bir güvenlik açığı değildir; kolon adı, yanlış parametre sayısı veya tip uyumsuzluğu aynı hata katmanını tetikleyebilir. Kaynakta gözlenen gerçek mekanizma ile sadece hata mesajını ayır.

Python ortamı 3.14.8'dir. Okunan `/3.14` belgeleri kontrol tarihinde 3.14.10 başlığı taşıyordu; burada kullanılan API'ler yerel 3.14.8 üzerinde çalıştırıldı. Yeni paket kurulmadı.

## Alıştırmalar ve gerekçeli çözümler

1. `team` filtresi çıkarılırsa normal başlık araması hangi satırları döndürür? Bu neden parametre bağlamadan farklı bir sorun alanıdır?
2. `ORDER BY b.id` olmadan id=1'in önce gelmesine güvenebilir misin?
3. JOIN'e rağmen kitapta bilinmeyen team değeri varsa bu örnekte ne olur?
4. UPDATE ardından exception ve rollback varsa “81 okudum” kalıcı değişiklik kanıtı mıdır?

> **Success:** Çözümler
> 1. Aynı başlıklı id=1 ve id=3 eşleşir. Değer hâlâ veri olarak bağlıdır; eksik olan erişim alanı filtresidir.
> 2. Hayır. Gözlenen mevcut sıra, sıralama sözleşmesi yerine geçmez. Deterministik sıra isteniyorsa tam bir sıralama anahtarı kullanılır.
> 3. Inner join karşılık bulamadığı satırı çıkarır. Bunun hiç oluşmamasını istiyorsan ayrıca ilişki bütünlüğü kısıtı tasarlamalısın.
> 4. Hayır. Aynı transaction içindeki ara görünüm ile commit edilmiş iş sonucu ayrıdır; örnek rollback sonrası 80'i denetler.


## Tam çalışan örnek


```python
"""Yalnız :memory: SQLite; sentetik katalog ve açık transaction seçimi."""
import sqlite3


def create_catalog():
    db = sqlite3.connect(':memory:', autocommit=False)
    db.execute('CREATE TABLE teams (id TEXT PRIMARY KEY, name TEXT NOT NULL)')
    db.execute('CREATE TABLE books (id INTEGER PRIMARY KEY, team TEXT NOT NULL, '
               'title TEXT NOT NULL, pages INTEGER NOT NULL CHECK(pages > 0))')
    db.executemany('INSERT INTO teams VALUES (?, ?)', [('blue', 'Mavi'), ('green', 'Yeşil')])
    db.executemany('INSERT INTO books VALUES (?, ?, ?, ?)', [
        (1, 'blue', "Ada'nın Defteri", 80), (2, 'blue', 'Göl Atlası', 120),
        (3, 'green', "Ada'nın Defteri", 200)])
    db.commit()
    return db


def find_books(db, trusted_team, title):
    # trusted_team HTTP body'den değil, güvenilir kimlik bağlamından gelmelidir.
    if not isinstance(title, str) or len(title) > 100:
        raise ValueError('Başlık en çok 100 karakterlik metin olmalı')
    return db.execute(
        'SELECT b.id, b.title, t.name FROM books AS b '
        'JOIN teams AS t ON b.team = t.id '
        'WHERE b.team = ? AND b.title = ? ORDER BY b.id',
        (trusted_team, title)).fetchall()


def demo():
    db = create_catalog()
    try:
        found = find_books(db, 'blue', "Ada'nın Defteri")
        db.execute('UPDATE books SET pages = ? WHERE id = ?', (81, 1))
        during = db.execute('SELECT pages FROM books WHERE id = ?', (1,)).fetchone()[0]
        db.rollback()
        after = db.execute('SELECT pages FROM books WHERE id = ?', (1,)).fetchone()[0]
        return {'found': found, 'during_transaction': during, 'after_rollback': after,
                'sqlite': sqlite3.sqlite_version}
    finally:
        db.close()


if __name__ == '__main__':
    print(demo())
```

## İlgili temel dersler

[PF07A](ps-pf07a.md) · [PF07B](ps-pf07b.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.postgresql.org](https://www.postgresql.org/docs/18/tutorial-concepts.html)
- [www.postgresql.org](https://www.postgresql.org/docs/18/tutorial-select.html)
- [www.postgresql.org](https://www.postgresql.org/docs/18/tutorial-join.html)
- [docs.python.org](https://docs.python.org/3.14/library/sqlite3.html)
- [www.postgresql.org](https://www.postgresql.org/docs/18/tutorial-transactions.html)
