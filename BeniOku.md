# VS Code Markdown Önizleme Stilleri

**Doküman dili:** [English / İngilizce](README.md)

**Canlı önizleme:** [https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html](https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html)

## İçindekiler

- [Amaç](#amaç)
- [Temalar](#temalar)
- [Beklenen Görünüm](#beklenen-görünüm)
- [Dosyalar](#dosyalar)
- [VS Code Kullanımı](#vs-code-kullanımı)
  - [Tüm VS Code Çalışma Alanları İçin Kurulum](#tüm-vs-code-çalışma-alanları-i̇çin-kurulum)
  - [jsDelivr CDN Üzerinden Yükleme](#jsdelivr-cdn-üzerinden-yükleme)
- [Geliştirme](#geliştirme)
- [Canlı Önizleme](https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html)

## Amaç

Bu depo, Visual Studio Code Markdown önizlemesi için bir stil dosyası seti sunar. Amacı, Markdown belgelerini kolay okunabilir, modern görünümlü ve ayrıntılarında özenli bir biçimde sunmak; böylece dokümantasyon, not ve teknik metinlerin uzun süre rahatça okunabilmesini sağlamaktır.

Biçimlendirme aşağıdaki ilkelere dayanır:

- **Okunabilirlik:** rahat bir satır uzunluğu ve satır aralığı, belirgin bir başlık hiyerarşisi ve gövde metni ile kod için erişilebilirlik yönergelerini karşılayan renk kontrastı.
- **Modern sunum:** dengeli boşluklar, yuvarlatılmış köşeler, ince kenarlıklar ve gölgeler; tablolar, kod blokları, alıntılar ve uyarılar için tutarlı bir görünüm.
- **Tutarlılık:** tüm temalar aynı yapıyı paylaşır, yalnızca renk paleti değişir; bu nedenle bir belge renkleri dışında her temada aynı görünür.
- **Editör temasından bağımsızlık:** önizleme, Visual Studio Code açık ya da koyu renk teması kullansa da kendi görünümünü korur.

> **Çözülen sorun:** Visual Studio Code, Markdown önizlemesini editör temasından türetilen renklerle oluşturur. Koyu editör teması kullanıldığında mevcut bir Markdown stili içeriği doğru biçimlendirse bile çevredeki kenar boşlukları koyu kalabilir ve sözdizimi renklendirilmiş kod blokları koyu zemin için tasarlanmış soluk renkler alabilir. Bu stil dosyaları sayfa arka planını, metin renklerini ve kod renklendirmesini açıkça tanımlar; böylece önizleme her editör temasında tutarlı ve okunaklı kalır.

## Temalar

Aynı biçimlendirme üç farklı renk paletiyle sunulur. Aynı anda tek bir tema kullanın.

| Tema | Dosya | Açıklama |
| --- | --- | --- |
| Light | `github-markdown-light.css` | Beyaz sayfa üzerinde koyu metin; geleneksel ve yüksek kontrastlı belge görünümü. |
| Soft | `github-markdown-soft.css` | Sıcak, kırık beyaz sayfa üzerinde koyu gri metin; kenarlık, kod ve vurgu tonları yumuşatılmıştır. Okunaklılıktan ödün vermeden uzun okumalarda parlamayı ve göz yorgunluğunu azaltmak için tasarlanmıştır. |
| Dark | `github-markdown-dark.css` | Koyu arduvaz tonlu sayfa üzerinde açık renkli metin ve buna uygun bir sözdizimi renk paleti. |

Her temanın `.min.css` uzantılı küçültülmüş bir sürümü de bulunur.

## Beklenen Görünüm

Önizleme aşağıdaki özelliklere sahip olmalıdır:

- Temanın sayfa rengi belgeyi ve önizlemenin çevresindeki tüm boşlukları doldurur; koyu veya uyumsuz kenarlar kalmaz.
- Metin okunaklıdır; başlıklar, listeler, tablolar, alıntılar, kod blokları, uyarılar ve görev listeleri tutarlı biçimde görünür.
- Tablolar ve kod blokları yuvarlatılmış köşelere ve ince kenarlıklara sahiptir.
- Sözdizimi renklendirilmiş kod blokları, editör temasından gelen renkleri değil temanın kendi renklerini kullanır.
- Visual Studio Code editör teması değiştiğinde görünüm kararlı kalır.

## Dosyalar

| Yol | Açıklama |
| --- | --- |
| `src/base.css` | Tüm temaların ortak yapısı, yerleşimi ve tipografisi. Renklere yalnızca `--md-*` CSS değişkenleri üzerinden başvurulur. |
| `src/themes/*.css` | Her tema (`light`, `soft`, `dark`) için `--md-*` renk değişkenlerinin değerlerini tanımlayan birer dosya. |
| `github-markdown-<tema>.css` | Bir tema için üretilen okunabilir stil dosyası: temanın değişkenleri ve ardından ortak kurallar. |
| `github-markdown-<tema>.min.css` | İlgili stil dosyasının dağıtım için üretilen küçültülmüş sürümü. |
| `scripts/build.mjs` | Tema stil dosyalarını `src` dizininden üreten betik. |
| `preview.html` | Tema değiştiricisi bulunan yerel önizleme sayfası. |

Değişiklikler `src` dizininde yapılmalıdır. Depo kök dizinindeki `github-markdown-*.css` dosyaları otomatik üretilir ve doğrudan düzenlenmemelidir.

## VS Code Kullanımı

Visual Studio Code, özel Markdown önizleme stillerini `markdown.styles` ayarıyla yükler. Tek bir çalışma alanı için istenen temayı çalışma alanındaki `.vscode/settings.json` dosyasına ekleyin:

```json
{
  "markdown.styles": [
    "./github-markdown-light.css"
  ]
}
```

Yol çalışma alanına göre çözülür. Başka bir tema seçmek için `light` yerine `soft` veya `dark` yazın ya da ilgili `.min.css` dosyasını kullanın.

Ayar güncellendikten sonra Markdown önizlemesini yeniden açın veya **Markdown: Open Preview** komutunu çalıştırın.

### Tüm VS Code Çalışma Alanları İçin Kurulum

Biçimlendirmeyi VS Code'daki tüm Markdown önizlemelerine uygulamak için:

1. macOS'ta `Cmd + Shift + P`, Windows veya Linux'ta `Ctrl + Shift + P` tuşlarına basın.
2. **Preferences: Open User Settings (JSON)** yazıp Enter tuşuna basın.
3. `settings.json` dosyasındaki `markdown.styles` dizisini, aşağıda açıklanan CDN adresiyle ekleyin veya güncelleyin.
4. Dosyayı kaydedip Markdown önizlemesini yeniden açın veya yenileyin.

`markdown.styles` dizisinde başka stil dosyaları zaten varsa bunları silmeden yeni adresi mevcut dizinin sonuna ekleyin:

```json
{
  "markdown.styles": [
    "./mevcut-markdown-stili.css",
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### jsDelivr CDN Üzerinden Yükleme

Küçültülmüş stil dosyaları jsDelivr CDN üzerinden yüklenebilir; böylece VS Code yerel bir kopyaya ihtiyaç duymadan bunları kullanabilir. İstenen temanın adresini `markdown.styles` ayarına ekleyin:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

| Tema | CDN adresi |
| --- | --- |
| Light | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css` |
| Soft | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-soft.min.css` |
| Dark | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-dark.min.css` |

Kullanıcı Ayarlarına eklendiğinde bu yapılandırma tüm çalışma alanlarındaki Markdown önizlemelerine uygulanır. `@main` referansı stil dosyasını deponun `main` dalından yükler.

#### CDN önbelleği ve güncellemeler

`@main` adresi değişebilen bir dalı gösterdiği için jsDelivr ve VS Code önizlemesi bir commit'ten sonra bir süre önbellekteki eski stil dosyasını sunmaya devam edebilir. Daha öngörülebilir bir kullanım için bir commit'e sabitlenmiş adres tercih edin:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@<commit-hash>/github-markdown-light.min.css"
  ]
}
```

`<commit-hash>` yerine istenen stil dosyasını içeren commit'in tam hash değerini yazın. Commit hash'i değişmez olduğundan adres her zaman aynı sürümü gösterir.

Dal adresi kullanıldığında, belirli bir dosyanın yenilenmesi jsDelivr'in purge endpoint'i üzerinden istenebilir:

```text
https://purge.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css
```

## Geliştirme

Proje pnpm ve CSSO minifier kullanır.

### Bağımlılıkların Kurulması

```sh
pnpm install
```

### Stil Dosyalarının Üretilmesi

```sh
pnpm run build
```

Bu komut `src/themes` altındaki her dosya için temanın değişkenlerini `src/base.css` ile birleştirerek `github-markdown-<tema>.css` dosyasını üretir, ardından küçültülmüş `github-markdown-<tema>.min.css` dosyalarını yazar. Yalnızca küçültülmüş dosyaları yeniden üretmek için `pnpm run minify` komutunu çalıştırın.

### Tema Ekleme veya Değiştirme

Bir paleti düzenlemek için `src/themes/<tema>.css` dosyasındaki değişken değerlerini değiştirin. Yeni bir tema eklemek için mevcut bir tema dosyasını yeni bir adla kopyalayın, değerlerini değiştirin ve yeni adı `package.json` içindeki `minify` betiğinin tema listesine ve `.githooks/pre-commit` içindeki dosya listesine ekleyin.

### Değişiklikleri Yerel Ortamda Önizleme

Commit atmadan veya VS Code ayarlarını değiştirmeden başlıkları, paragrafları, listeleri, tabloları, kod bloklarını, uyarıları, alıntıları, görev listelerini ve diğer öğeleri incelemek için [preview.html](preview.html) dosyasını tarayıcıda açın. Sağ üst köşedeki tema düğmeleri light, soft ve dark temaları arasında geçiş yapar. Sayfa üretilen stil dosyalarını yüklediği için `src` altındaki dosyaları düzenledikten sonra `pnpm run build` komutunu çalıştırıp tarayıcıyı yenileyin.

Yerel HTTP sunucusu için:

```sh
python3 -m http.server 4173
```

Ardından `http://localhost:4173/preview.html` adresini açın.

### Commit Öncesi Otomatik Derleme

Git pre-commit hook'u `.githooks/pre-commit` içinde bulunur. Commit oluşturulmadan önce şu işlemleri yapar:

1. Tüm tema stil dosyalarını ve küçültülmüş sürümlerini yeniden üreten `pnpm run build` komutunu çalıştırır.
2. Üretilen `github-markdown-*.css` ve `github-markdown-*.min.css` dosyalarını commit'e ekler.

Hook, Git'in yerel `core.hooksPath` ayarıyla etkinleştirilir:

```sh
git config core.hooksPath .githooks
```

`prepare` pnpm betiği de bağımlılıklar kurulduktan sonra bu ayarı otomatik olarak yapar.
