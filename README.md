# ShotKit Studio

Google Play ve App Store için ücretsiz, reklamsız ve filigransız çoklu dil ekran görüntüsü (mockup) oluşturucu. Tüm işlemler doğrudan tarayıcınızda çalışır; görselleriniz hiçbir sunucuya yüklenmez.

**[Canlı Siteyi Aç →](https://kenanergun35-spec.github.io/shotkit-studio/)**

---

## Öne Çıkan Özellikler

- **Tamamen ücretsiz ve filigransız:** Reklam, üyelik, kilitli özellik veya `"Made with ShotKit"` filigranı yoktur.
- **Türkçe / İngilizce arayüz:** Sağ üstteki düğmeyle uygulama arayüzü anında Türkçe ↔ İngilizce değiştirilebilir.
- **Çoklu dil matrisi:** Varsayılan `EN / TR / ES` desteğine ek olarak istediğiniz dil kodunu (`de`, `pt-br` vb.) ekleyebilir, boş alanları tek tıkla İngilizceden kopyalayabilir ve dile özel ekran görüntüsü yükleyebilirsiniz.
- **Hazır mağaza boyutları:** Google Play (`1080×1920`), App Store (`1320×2868`, `1290×2796`, `1242×2688`), Tablet (`1600×2560`), Feature Graphic (`1024×500`), Kare (`1080×1080`) ve Özel boyut (`200–4000 px`).
- **Esnek tasarım araçları:** 5 çerçeve stili, `Telefon / Tablet / Otomatik` seçimi, sürükle-bırak konumlandırma, eğim, gölge, cam yansıması, 6 renk teması, 4 yazı tipi ve **Stili Tüm Slaytlara Uygula**.
- **Dışa aktarma ve yedekleme:** Tek slayt PNG, aktif dil ZIP veya tüm diller klasörlü ZIP çıktısı; 20 adımlık Geri/İleri (`Ctrl+Z` / `Ctrl+Y`), otomatik tarayıcı kaydı ve `JSON` proje yedekleme (`Ctrl+S`).

## Kısayollar

| Kısayol | İşlev |
| --- | --- |
| `Ctrl + Z` | Geri al |
| `Ctrl + Y` / `Ctrl + Shift + Z` | İleri al |
| `Ctrl + S` | Projeyi JSON olarak indir |
| `←` / `→` | Önceki / sonraki slayta geç |
| `Esc` | Açık pencereyi veya menüyü kapat |

## GitHub Pages ile Yayınlama

1. Bu klasördeki tüm dosyaları (`.nojekyll`, `index.html`, `README.md`, `LICENSE`, `robots.txt`, `sitemap.xml`, `.gitignore`) deponuzun ana dizinine yükleyin.
2. GitHub deponuzda **Settings → Pages** bölümünü açın.
3. **Source** seçeneğini **Deploy from a branch**, dalı **`main`**, klasörü **`/ (root)`** seçip **Save** butonuna basın.
4. Birkaç dakika içinde siteniz `https://KULLANICI_ADINIZ.github.io/DEPO_ADINIZ/` adresinde yayına alınır.

> **Not:** Yazı tipleri (Google Fonts) ve toplu ZIP oluşturma (JSZip) çevrimiçi CDN üzerinden yüklenir. İnternet bağlantısı olmadığında sistem yazı tipleri kullanılır ve ZIP yerine PNG dosyaları tek tek indirilir.

## English

**ShotKit Studio** is a free, ad-free, watermark-free browser-based screenshot mockup builder for Google Play and the App Store. All rendering happens locally inside your browser — no uploads, no accounts, no paywalls.

- Bilingual UI (**English / Türkçe**) independent of slide content locales
- Multi-language localization matrix with per-language screenshot overrides and EN copy-fill
- Presets for Google Play, App Store (6.9", 6.7", 6.5"), Tablet, Feature Graphic, Square, and Custom sizes
- 5 frame styles, drag-to-position canvas, 6 color themes, safe-zone guide, 20-step undo/redo, JSON save/load
- Watermark-free PNG and bulk ZIP export (powered by JSZip with individual PNG offline fallback)

## Geliştirici ve Lisans

- **Geliştirici:** [KenLabs](https://github.com/kenanergun35-spec)
- **Lisans:** [MIT](LICENSE)
