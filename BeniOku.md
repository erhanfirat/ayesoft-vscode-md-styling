# VS Code Markdown Açık Tema Stili

**Doküman dili:** [English / İngilizce](README.md)

## Amaç

Bu depo, Visual Studio Code Markdown önizlemesi için açık tema biçimlendirmesi sağlayan bir CSS dosyası sunar. Visual Studio Code'un koyu tema kullanmasına rağmen, Markdown belgelerinin açık ve okunabilir bir belge görünümünde kalmasını amaçlar.

Bu biçimlendirme uygulandığında Markdown önizlemesinde belge alanı ve belgenin çevresindeki boş kenarların tamamı beyaz görünür. Böylece editör teması ile önizleme biçimlendirmesi uyumlu olmadığı için ortaya çıkan siyah veya koyu renkli kenarlar oluşmaz.

## Çözülen Sorun

Visual Studio Code'da editör koyu tema kullanıyorken Markdown önizlemesi ayrı bir stil mantığıyla görüntülenebilir. Mevcut Markdown stillerinden biri içeriği doğru biçimlendirse bile, önizleme ekranının kenarlarındaki boş alanlar editör temasından etkilenebilir. Bu durum belgenin solunda, sağında, üstünde veya altında koyu renkli boşlukların kalmasına neden olabilir.

Bu stil dosyası HTML ve Markdown gövdesi için açıkta beyaz arka plan tanımlayarak söz konusu sorunu giderir. Ayrıca metin, bağlantılar, kenarlıklar, tablolar, kod blokları, uyarılar, görev listeleri ve diğer Markdown öğeleri için açık tema renklerini uygular.

## Beklenen Görünüm

Bu dosya kullanıldığında önizleme ekranında şunlar beklenir:

- Belge alanı ve çevresindeki boşluklar beyaz görünür.
- Markdown içeriği koyu ve okunabilir metinlerle gösterilir.
- Başlıklar, listeler, tablolar, alıntılar, kod blokları ve görev listeleri tutarlı bir açık tema ile görüntülenir.
- Markdown belgesinin çevresinde koyu kenar boşlukları kalmaz.
- Visual Studio Code koyu editör temasını kullanırken görünüm değişmez.

Bu nedenle bu biçimlendirme, koyu editör çalışma alanını tercih eden ancak Markdown belgelerini standart açık belgeler olarak okumayı isteyen kullanıcılar için uygundur.

## Dosyalar

### `github-markdown-light.css`

Kaynak stil dosyasıdır. Değişiklik yapılırken düzenlenmesi gereken dosyadır.

### `github-markdown-light.min.css`

CSS'nin minify edilmiş, küçültülmüş sürümüdür. Daha küçük bir CSS çıktısı gerektiğinde kullanılabilir.

Kaynak dosya ile minify edilmiş dosya davranış olarak uyumlu olmalıdır. Minify edilmiş dosya doğrudan düzenlenmemelidir.

## Biçimlendirilmiş Öğe Örnekleri

Aşağıdaki örnekler, stil dosyasının desteklediği temel Markdown öğelerinin görsel düzenini gösterir.

### Başlıklar

# Birinci Başlık
## İkinci Başlık
### Üçüncü Başlık

### Paragraf ve Vurgular

Bu paragraf normal metni, **kalın vurguyu**, *italik vurguyu* ve [satır içi bağlantıyı](https://code.visualstudio.com) gösterir.

### Sıralı ve Sırasız Listeler

- Modern ve okunabilir liste aralığı
- Açık görsel ayrım
- Tutarlı iç içe liste davranışı

1. Bir Markdown belgesi oluşturun veya açın.
2. VS Code Markdown önizlemesini açın.
3. `markdown.styles` ayarıyla stil dosyasını uygulayın.

### Görev Listesi

- [x] Açık Markdown arka planı kullanıldı
- [x] Okunabilir metin rengi seçildi
- [ ] Özel stil uzantısı eklenebilir

### Alıntı

> Sakin, ölçülü ve yeterli kontrasta sahip bir alıntı bloğu.

### Kod

Satır içi kod örneği: `markdown.styles`. Daha uzun örnekler için üçlü tırnak bloğu kullanılır:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### Tablo

| Öğe | Görünüm | Amaç |
|---|---|---|
| Başlıklar | Lacivert metin | Hiyerarşi oluşturmak |
| Bağlantılar | Modern mavi | Etkileşimli metni belirtmek |
| Kod | Yumuşak nötr yüzey | Teknik içeriği ayırmak |
| Tablolar | Alternatif satırlar | Yatay taramayı kolaylaştırmak |

### Markdown Uyarısı

> [!NOTE]
> Bu stil, VS Code koyu editör temasını kullanırken tüm Markdown önizleme yüzeyinin açık kalmasını sağlar.

### Yatay Çizgi

---

## Visual Studio Code'da Kullanım

Visual Studio Code, özel Markdown önizleme stillerini `markdown.styles` ayarıyla yükleyebilir. Çalışma alanı `.vscode/settings.json` dosyasına aşağıdaki ayar eklenebilir:

```json
{
  "markdown.styles": [
    "./github-markdown-light.css"
  ]
}
```

Bu yol çalışma alanına göre çözülür. İsterseniz küçültülmüş dosya da kullanılabilir:

```json
{
  "markdown.styles": [
    "./github-markdown-light.min.css"
  ]
}
```

Ayar güncellendikten sonra Markdown önizlemesi tekrar açılmalıdır.

### Tüm VS Code Çalışma Alanları İçin Kurulum

Bu biçimlendirmeyi VS Code'daki tüm Markdown önizlemelerine uygulamak için:

1. macOS'ta `Cmd + Shift + P`, Windows veya Linux'ta `Ctrl + Shift + P` tuşlarına basın.
2. **Preferences: Open User Settings (JSON)** seçeneğini açın.
3. Açılan `settings.json` dosyasında `markdown.styles` dizisini ekleyin veya güncelleyin.
4. Dosyayı kaydedip Markdown önizlemesini yeniden açın veya yenileyin.

jsDelivr üzerinde barındırılan küçültülmüş stil için aşağıdaki satır eklenebilir:

```json
"markdown.styles": [
  "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
]
```

Tam bir `settings.json` örneği:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### Kullanıcı Ayarlarına jsDelivr CDN Üzerinden Ekleme

Minify edilmiş stil dosyası, yerel bir kopya tutmadan jsDelivr CDN üzerinden de yüklenebilir. VS Code Komut Paleti'nde **Preferences: Open User Settings (JSON)** seçeneğini açarak `markdown.styles` ayarına aşağıdaki CDN adresini ekleyin:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

#### CDN önbelleği ve güncellemeler

`@main` adresi değişebilen bir dalı gösterir. Bir commit sonrası jsDelivr veya VS Code önizlemesi bir süre önceki stil dosyasını önbellekten gösterebilir. Daha öngörülebilir davranış için commit hash'ine bağlı URL kullanılması önerilir:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@<commit-hash>/github-markdown-light.min.css"
  ]
}
```

`<commit-hash>` yerine istenen stil dosyasını içeren commit'in tam hash'ini yazın. Commit hash'leri değişmez olduğu için bu URL daha sonra beklenmedik biçimde değişmez. Dal adresi kullanırken jsDelivr'ın belirli dosyayı yenilemesini isteyebilirsiniz:

```text
https://purge.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css
```

`markdown.styles` ayarı zaten varsa mevcut dizi öğelerini koruyup CDN adresini ekleyin:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css",
    "./mevcut-markdown-stili.css"
  ]
}
```

Bu yapılandırma VS Code Kullanıcı Ayarı olarak kaydedilir ve tüm çalışma alanlarındaki Markdown önizlemelerine uygulanır. Ayarı kaydettikten sonra Markdown önizlemesini yeniden açın. `@main` kısmı stil dosyasını depodaki `main` dalından yükler.

## Geliştirme

Proje pnpm ve CSSO minifier kullanır.

### Bağımlılıkların kurulması

```sh
pnpm install
```

### Minify işlemi

```sh
pnpm run minify
```

Bu komut `github-markdown-light.css` dosyasını okuyarak çıktıyı `github-markdown-light.min.css` dosyasına yazar.

### Commit Öncesi Otomatik Minify

Git pre-commit hook'u `.githooks/pre-commit` konumunda bulunur. Commit oluşturulmadan önce pnpm minify komutunu çalıştırır ve minify edilmiş dosyayı commit'e ekler.

Hook'u etkinleştirmek için:

```sh
git config core.hooksPath .githooks
```
