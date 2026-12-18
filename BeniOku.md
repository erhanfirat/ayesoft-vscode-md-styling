# VS Code Markdown Açık Tema Stili

**Doküman dili:** [English / İngilizce](README.md)

## İçindekiler

- [Amaç](#amaç)
- [Çözülen Sorun](#çözülen-sorun)
- [Beklenen Görünüm](#beklenen-görünüm)
- [Dosyalar](#dosyalar)
- [VS Code Kullanımı](#vs-code-kullanımı)
  - [Tüm VS Code Çalışma Alanları İçin Kurulum](#tüm-vs-code-çalışma-alanları-i̇çin-kurulum)
  - [jsDelivr CDN ile Kullanıcı Ayarları](#jsdelivr-cdn-ile-kullanıcı-ayarları)
- [Geliştirme](#geliştirme)
- [HTML Önizleme Sayfası](preview.html)

## Amaç

Bu depo, Visual Studio Code Markdown önizlemesi için açık tema biçimlendirmesi sağlar. Visual Studio Code koyu temayı kullanırken Markdown belgelerinin geleneksel, okunabilir ve açık görünmesini amaçlar.

Bu biçimlendirme uygulandığında belgenin içeriği ve çevresindeki tüm boş kenarlar beyaz görünür. Böylece editör ile Markdown önizleme teması uyumlu olmadığında oluşan siyah veya koyu renkli kenarlar engellenir.

## Çözülen Sorun

Visual Studio Code editör arayüzü için koyu tema kullanırken Markdown önizlemesini ayrı bir stil sistemiyle işleyebilir. Mevcut bir Markdown stili içeriği doğru biçimlendirse bile, sol, sağ, üst veya alt kenarlardaki boş bölgeler koyu kalabilir.

Bu stil dosyası HTML ve Markdown gövdesi için beyaz arka plan tanımlayarak bu sunum sorununu giderir. Metin, bağlantılar, kenarlıklar, tablolar, kod blokları, uyarılar, görev listeleri ve diğer Markdown öğeleri için de tutarlı açık tema renkleri uygular.

## Beklenen Görünüm

Önizleme aşağıdaki özelliklere sahip olmalıdır:

- Belge alanı ve çevresindeki boşluklar beyazdır.
- Markdown içeriği koyu, okunabilir metinlerle gösterilir.
- Başlıklar, listeler, tablolar, alıntılar, kod blokları ve görev listeleri tutarlı açık tema görünümündedir.
- Markdown belgesinin çevresinde koyu kenar boşlukları kalmaz.
- Visual Studio Code koyu editör temasını kullanırken görünüm kararlı kalır.

## Dosyalar

### `github-markdown-light.css`

Değişiklik yapılırken düzenlenmesi gereken kaynak stil dosyasıdır.

### `github-markdown-light.min.css`

Kaynak CSS'nin küçültülmüş dağıtım sürümüdür. Daha küçük bir CSS çıktısı gerektiğinde kullanılabilir.

Kaynak dosya ile küçültülmüş dosyanın davranışı birbirine eşit olmalıdır. Minify edilmiş dosya doğrudan düzenlenmemelidir.

## VS Code Kullanımı

Visual Studio Code, özel Markdown önizleme stillerini `markdown.styles` ayarıyla yükleyebilir.

Çalışma alanı `.vscode/settings.json` dosyasına kaynak dosya eklenebilir:

```json
{
  "markdown.styles": [
    "./github-markdown-light.css"
  ]
}
```

Yol çalışma alanına göre çözülür. Alternatif olarak küçültülmüş dosya kullanılabilir:

```json
{
  "markdown.styles": [
    "./github-markdown-light.min.css"
  ]
}
```

Ayar güncellendikten sonra Markdown önizlemesini tekrar açın veya **Markdown: Open Preview** komutunu kullanın.

### Tüm VS Code Çalışma Alanları İçin Kurulum

1. macOS'ta `Cmd + Shift + P`, Windows veya Linux'ta `Ctrl + Shift + P` tuşlarına basın.
2. **Preferences: Open User Settings (JSON)** seçeneğini açın.
3. Açılan `settings.json` dosyasına `markdown.styles` dizisini ekleyin veya güncelleyin.
4. Dosyayı kaydedip Markdown önizlemesini yeniden açın veya yenileyin.

CDN üzerinden barındırılan küçültülmüş stil için:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

`markdown.styles` ayarı zaten varsa mevcut dizi öğelerini koruyup CDN adresini ekleyin:

```json
{
  "markdown.styles": [
    "./mevcut-markdown-stili.css",
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### jsDelivr CDN ile Kullanıcı Ayarları

Minify edilmiş stil dosyası, yerel bir kopya tutmadan jsDelivr CDN üzerinden yüklenebilir:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

#### CDN önbelleği ve güncellemeler

`@main` adresi değişebilen bir dalı gösterir. Commit sonrası jsDelivr veya VS Code önizlemesi bir süre önceki dosyayı önbellekten gösterebilir. Daha öngörülebilir kullanım için commit hash'ine bağlı URL önerilir:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@<commit-hash>/github-markdown-light.min.css"
  ]
}
```

`<commit-hash>` yerine istenen stil dosyasını içeren commit'in tam hash'ini yazın. Commit hash'leri değişmez olduğu için URL aynı sürümü gösterir.

Dal adresi kullanırken belirli dosyanın yenilenmesi şu endpoint üzerinden istenebilir:

```text
https://purge.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css
```

Bu yapılandırma VS Code Kullanıcı Ayarı olarak kaydedilir ve tüm çalışma alanlarındaki Markdown önizlemelerine uygulanır.

## Geliştirme

Proje pnpm ve CSSO minifier kullanır.

### Bağımlılıkların Kurulması

```sh
pnpm install
```

### Minify Edilmiş Stil Dosyasının Oluşturulması

```sh
pnpm run minify
```

Bu komut `github-markdown-light.css` dosyasını okuyarak çıktıyı `github-markdown-light.min.css` dosyasına yazar.

### Değişiklikleri Yerel Ortamda Önizleme

Commit atmadan veya VS Code ayarını değiştirmeden stil değişikliklerini incelemek için [preview.html](preview.html) dosyasını açın. Sayfa depodaki `github-markdown-light.css` dosyasını yükler; CSS güncellendikten sonra tarayıcı yenilenir.

Yerel HTTP sunucusu için:

```sh
python3 -m http.server 4173
```

Ardından `http://localhost:4173/preview.html` adresini açın.

### Commit Öncesi Otomatik Minify

Git pre-commit hook'u `.githooks/pre-commit` içinde bulunur. Commit oluşturulmadan önce şu işlemleri yapar:

1. `pnpm run minify` komutunu çalıştırır.
2. `github-markdown-light.min.css` dosyasını commit'e ekler.

Hook'u etkinleştirmek için:

```sh
git config core.hooksPath .githooks
```
