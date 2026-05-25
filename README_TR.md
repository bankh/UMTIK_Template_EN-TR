# UMTIK 2026 Bildiri LaTeX Şablonu (İngilizce / Türkçe)

🇬🇧 **English**: [README.md](README.md)

UMTIK 2026 — **21. Uluslararası Makina Tasarım ve İmalat Konferansı** (19–21 Ağustos
2026, İstanbul, Türkiye) bildirilerini hazırlamak için bir LaTeX şablonu. Resmi
UMTIK 2026 MS-Word şablonunun (`Templateumtik2026_English.docx`) biçimini birebir
yeniden üretir ve hem **İngilizce** hem de **Türkçe** sürümleri sağlar.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Hızlı Bağlantılar

- **[Overleaf'te Aç](https://www.overleaf.com/read/trbsdcsffhxn#ea3aa9)** — kurulum gerektirmeden şablonu hemen kullanmaya başlayın
- **[GitHub Reposu](https://github.com/bankh/UMTIK_Template_EN-TR)** — indirin ve yerelde özelleştirin

> Overleaf'te, derlemek istediğiniz dile göre `umtik2026_English.tex` veya
> `umtik2026_Turkish.tex` dosyasını ana belge olarak ayarlayın
> (Menü → Main document).

## Özellikler

- **Sadık** — resmi UMTIK 2026 bildiri kurallarına (sayfa düzeni, yazı tipleri, üst bilgi, satır aralığı)
- **İki dilli** — tek bir biçim (style) dosyasını paylaşan, kullanıma hazır İngilizce ve Türkçe belgeler
- **Yürüyen üst bilgi** — her sayfada konferans logosu ve adı; sayfa numarası yok
- **Tam Türkçe karakter desteği** (İ, ı, ş, ğ, ç, ö, ü) `pdflatex` ile
- **İyi belgelenmiş** — biçim dosyası ve belgeler boyunca açık yorumlar

## Hızlı Başlangıç

Bir LaTeX dağıtımına (TeX Live, MiKTeX veya MacTeX) ihtiyacınız vardır. **pdfLaTeX**
ile, üst bilgi yerine oturana kadar iki kez derleyin:

```bash
# İngilizce
pdflatex umtik2026_English
pdflatex umtik2026_English

# Türkçe
pdflatex umtik2026_Turkish
pdflatex umtik2026_Turkish
```

## Dosya Yapısı

```
UMTIK_Template/
├── umtik2026.sty            # Biçim paketi — tüm UMTIK biçimlendirmesi ve makrolar
├── umtik2026_English.tex    # İngilizce bildiri (İngilizce makaleler için buradan başlayın)
├── umtik2026_Turkish.tex    # Türkçe bildiri (Türkçe makaleler için buradan başlayın)
├── umtik_logo.jpeg          # Üst bilgide kullanılan konferans logosu
├── umtik2026_English.pdf    # Örnek çıktı (İngilizce)
├── umtik2026_Turkish.pdf    # Örnek çıktı (Türkçe)
├── README.md                # İngilizce benioku
├── README_TR.md             # Bu dosya
├── LICENSE                  # CC BY 4.0
└── .gitignore               # LaTeX yok sayma kuralları
```

## Belge Yapısı (UMTIK biçimi)

### Sayfa Düzeni
- **Sayfa boyutu**: A4 (210 × 297 mm)
- **Kenar boşlukları**: her yönde 2,5 cm
- **Sayfa sınırı**: 15 sayfa (tam bildiri)
- **Satır aralığı**: 1,5 satır aralığı, iki yana yaslı
- **Paragraflar**: girinti yok; her paragraftan sonra 6 pt boşluk
- **Üst/Alt bilgi**: her sayfada yürüyen üst bilgide konferans logosu + adı; **sayfa numarası yok**

### Başlık ve Yazarlar
- **Başlık** (`\umtiktitle`): 12 pt, Arial, kalın, büyük harf, sola hizalı
- **Yazarlar** (`\umtikauthor{Ad SOYAD}{e-posta}{Kurum, Posta Kodu, Şehir, Ülke}`):
  kalın ad (soyad büyük harf), italik e-posta, ardından kurum

### Özet ve Anahtar Kelimeler
- **Özet**: `ABSTRACT` / `ÖZET` ana başlığının altında, en fazla 100 kelime
- **Anahtar Kelimeler**: kalın satır içi etiket, numaralandırılmamış

### Başlıklar
- **Ana başlıklar** (`\umtikheading`): kalın büyük harf, numaralı, üstünde bir boş satır
- **İkincil başlıklar** (`\umtiksecondary`): kalın, sözcüklerin ilk harfi büyük
- **Alt başlıklar** (`\umtiksub`): altı çizili satır içi sözcük; metin iki noktadan sonra devam eder

### Tablolar, Şekiller, Denklemler
- **Tablolar**: başlık **üstte**, ortalanmış, "Tablo N. ..." (`\captionsetup` ile yapılandırılmış)
- **Şekiller**: başlık **altta**, ortalanmış, "Şekil N. ..."
- **Denklemler**: sola hizalı, denklem numarası sağ kenara yaslı parantez içinde (`fleqn`)

> `\caption{}` kullanırken Türkçe etiketler için önsözünüze
> `\renewcommand{\tablename}{Tablo}` ve `\renewcommand{\figurename}{Şekil}` ekleyin.

### Kaynaklar
- **Metin içinde**: `[Yazar_Soyadı, Yıl]`
- **Liste**: numaralı, yazar/yıl kalın (dergi makaleleri, kitaplar, tezler, bildiriler)

## Yazı Tipleri

Resmi şablon **Arial** (gövde) ve **Times New Roman** (üst bilgi) kullanır.
`pdflatex` ile bunlar standart, görsel olarak yakın eşdeğerlerine eşlenir —
**Helvetica** (`helvet`) ve **Times** (`mathptmx`). Tam Arial / Times New Roman
yazı tiplerine ihtiyacınız varsa, `fontspec` ile LuaLaTeX/XeLaTeX'e geçin ve kurulu
yazı tipi dosyalarını gösterin.

## Üst Bilgi Dilini Değiştirme

Yürüyen üst bilgi metni varsayılan olarak İngilizcedir. Değiştirmek için (Türkçe
belgede zaten yapılmıştır), önsözünüzde (preamble) iki satırı geçersiz kılın:

```latex
\renewcommand{\umtikheaderlineone}{21.\ Uluslararası Makina Tasarım ve İmalat Konferansı}
\renewcommand{\umtikheaderlinetwo}{19--21 Ağustos 2026, İstanbul, Türkiye}
```

## Gereksinimler

Tam dağıtımlarda bulunan standart LaTeX paketleri: `geometry`, `mathptmx`,
`helvet`, `fancyhdr`, `graphicx`, `amsmath`, `enumitem`, `caption`, `setspace`,
`hyperref`, `microtype`.

## Sürüm Geçmişi

- **v1.0** (2026-05-22)
  - İlk sürüm
  - İngilizce ve Türkçe sürümler
  - Resmi UMTIK 2026 MS-Word şablonunun birebir yeniden üretimi

## Lisans

[Creative Commons Atıf 4.0 Uluslararası Lisansı (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
altında yayımlanmıştır. Bkz. [LICENSE](LICENSE). Konferans adı, logosu ve resmi
kuralları ilgili sahiplerinin mülkiyetinde kalır.

## İletişim

**Hazırlayan**: Hasan Sinan Bank
**E-posta**: sinan.bank@colostate.edu
**Kurum**: Colorado State University
**Depo**: https://github.com/bankh/UMTIK_Template_EN-TR

## Teşekkür

Bu şablon, resmi UMTIK 2026 bildiri hazırlama kurallarına
(`Templateumtik2026_English.docx`) dayanmaktadır. Özgün şablon için UMTIK düzenleme
kuruluna teşekkür ederiz.

---

**Mutlu yayınlar!**
