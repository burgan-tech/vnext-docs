# vnext-docs

[vNext Platform](https://github.com/burgan-tech) için dokümantasyon sitesi.

🌐 **Live**: https://burgan-tech.github.io/vnext-docs/

Bu site 4 bölümden oluşur:

- **Technical** — Developer dokümantasyonu (local dev, kavramlar, components, API)
- **Architecture** — Mimari dokümantasyon (domain, runtime, veri, altyapı, ADR)
- **Business** — İş değeri dokümantasyonu (manifesto, capabilities, value)
- **Product** — Ürün dokümantasyonu (vizyon, features, roadmap, personas)

## Local Development

```bash
npm install
npm run start
```

`http://localhost:3000/vnext-docs/` adresinde açılır.

## Yayın (Deploy)

`main`'e yapılan her merge, [Deploy to GitHub Pages](.github/workflows/deploy.yml) iş akışıyla siteyi otomatik yayınlar.

### Toplu yayın: `[skip ci]`

Birden fazla PR'ı biriktirip tek seferde yayınlamak için:

1. Ara PR'ların **açıklamasına** (veya başlığına) `[skip ci]` ekleyin. Bu PR'lar merge edildiğinde build ve deploy atlanır. Büyük/küçük harf fark etmez.
2. Yayını şu yollardan biriyle yapın:
   - Son PR'ı `[skip ci]` **olmadan** merge edin; o ana kadar biriken tüm değişiklikler yayınlanır.
   - Ya da Actions → **Deploy to GitHub Pages** → **Run workflow** ile elle tetikleyin. Elle tetikleme bu etiketi dikkate almaz, her zaman yayınlar.

> **Not:** `[skip ci]` ifadesini commit mesajına yazmayın. GitHub bu durumda PR Build Check dahil tüm iş akışlarını atlar. Etiketin yeri PR açıklamasıdır.

## Daha Fazla Bilgi

- [CONTRIBUTING.md](CONTRIBUTING.md) — katkı rehberi
- [docs/superpowers/specs/](docs/superpowers/specs/) — design spec'leri
- [docs/superpowers/plans/](docs/superpowers/plans/) — phase implementation plan'ları

## Tech Stack

- [Docusaurus 3.x](https://docusaurus.io/) — static site generator
- TypeScript
- GitHub Pages — hosting
- GitHub Actions — CI/CD
