# Next.js 15/16 App Router Technical SEO & AI Visibility Checklist (2026)

A practical, copy-and-paste reference for configuring **Next.js App Router (`Metadata` API)**, **JSON-LD structured data**, **AI crawler `robots.txt` rules (`OAI-SearchBot` vs `GPTBot`)**, **`/llms.txt` markdown indexes**, and **Google Search Console RE2 regex filters**.

> **Live Web Reference Sheet:** [https://faizan2152.github.io/nextjs-seo-metadata-checklist/](https://faizan2152.github.io/nextjs-seo-metadata-checklist/)

## Live Interactive Generators (Free, No Signup)

- **[Free ChatGPT Visibility Checker & AI Search Scanner](https://www.nitroserp.com/tools/chatgpt-visibility-checker)**: Live scanner for `OAI-SearchBot`, `PerplexityBot`, `/llms.txt`, and JSON-LD entity signals.
- **[Next.js Metadata API Code Generator](https://www.nitroserp.com/tools/nextjs-metadata-generator)**: Generate typed `export const metadata: Metadata` and `generateMetadata()` TypeScript snippets.
- **[Free `/llms.txt` Generator for AI Search](https://www.nitroserp.com/tools/llms-txt-generator)**: Create a spec-compliant `/llms.txt` file for ChatGPT, Claude, and Perplexity discovery.
- **[Google Search Console (GSC) RE2 Regex Generator](https://www.nitroserp.com/tools/gsc-regex-generator)**: Build RE2 regular expressions for question queries, 4+ word long-tail keywords, and brand exclusions.
- **[JSON-LD Schema Markup Generator](https://www.nitroserp.com/tools/schema-markup-generator)**: Generate validated `FAQPage`, `BreadcrumbList`, `Article`, `Organization`, `SoftwareApplication`, and `LocalBusiness` JSON-LD scripts.
- **[Canonical URL Generator & Normalizer](https://www.nitroserp.com/tools/canonical-url-generator)**: Strip `utm_*` / `fbclid` / `gclid` parameters and output HTML `<link rel="canonical">`, Next.js `Metadata`, and HTTP `Link:` headers.
- **[Open Graph (`og:*`) & Social Card Generator](https://www.nitroserp.com/tools/open-graph-tag-generator)**: Create Open Graph & X/Twitter Card tags with live LinkedIn, X, and Discord previews.
- **[AI Crawler `robots.txt` Generator](https://www.nitroserp.com/tools/robots-txt-generator)**: Configure `Googlebot`, `OAI-SearchBot`, `PerplexityBot`, and `GPTBot`.
- **[Google SERP Snippet Simulator & Pixel Checker](https://www.nitroserp.com/tools/serp-preview)**: Preview `600px` desktop & mobile truncation, SERP pixel height, and H1 alignment.
- **[Keyword & Phrase N-Gram Density Checker](https://www.nitroserp.com/tools/keyword-density-checker)**: Analyze 1-word, 2-word, and 3-word phrase frequency with stop-word filtering.
- **[HTML & Live HTTP Status Link Checker](https://www.nitroserp.com/tools/broken-link-finder)**: Audit `<a href>` attributes and check live 200/301/404 responses.

---

## 1. Next.js App Router `Metadata` Boilerplate (`app/page.tsx`)

Use the [Next.js Metadata Generator](https://www.nitroserp.com/tools/nextjs-metadata-generator) to customize this block:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://www.nitroserp.com"),
  title: "Free Next.js Metadata Generator | NitroSERP",
  description:
    "Generate strongly-typed Next.js App Router Metadata objects with canonical URLs, Open Graph images, and Twitter cards.",
  alternates: {
    canonical: "/tools/nextjs-metadata-generator",
  },
  openGraph: {
    title: "Free Next.js Metadata Generator | NitroSERP",
    description:
      "Generate strongly-typed Next.js App Router Metadata objects with canonical URLs, Open Graph images, and Twitter cards.",
    url: "https://www.nitroserp.com/tools/nextjs-metadata-generator",
    siteName: "NitroSERP",
    type: "website",
  },
  twitter: {
    card: "summary_large_image",
    title: "Free Next.js Metadata Generator | NitroSERP",
  },
};
```

---

## 2. Allow ChatGPT Search (`OAI-SearchBot`) While Blocking AI Training (`GPTBot`)

Read the full [OAI-SearchBot vs. GPTBot guide](https://www.nitroserp.com/blog/oai-searchbot-vs-gptbot-robots-txt) or build your file in the [robots.txt generator](https://www.nitroserp.com/tools/robots-txt-generator):

```txt
User-agent: *
Disallow: /api/

User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: GPTBot
Disallow: /

User-agent: Google-Extended
Disallow: /

Sitemap: https://www.nitroserp.com/sitemap.xml
```

---

## 3. Useful Google Search Console RE2 Regex Filters

Generate custom filters in the [GSC Regex Generator](https://www.nitroserp.com/tools/gsc-regex-generator):

| Filter Goal | RE2 Pattern |
|---|---|
| **Question Queries** | `(?i)^(who|what|where|when|why|how|can|does|is|are|should)\b` |
| **4+ Word Long-Tail Queries** | `^(\S+\s+){3,}\S+$` |
| **Commercial & Tool Intent** | `(?i)\b(best|vs|alternative|review|pricing|free|tool|generator|checker)\b` |

---

## More Technical SEO Guides

- [YouTube SEO Checklist 2026: Titles, Descriptions & Tags](https://www.nitroserp.com/blog/youtube-seo-titles-descriptions-tags-2026)
- [FAQ Schema in 2026: What Still Works](https://www.nitroserp.com/blog/faq-schema-2026-what-still-works)
- [Fix Breadcrumb Schema Missing Field `item` Error](https://www.nitroserp.com/blog/breadcrumb-schema-missing-field-item)
- [ChatGPT Brand Visibility Audit Guide](https://www.nitroserp.com/blog/ai-visibility-checker-chatgpt-2026)
- [Fix "Sitemap Could Not Be Read" & "Couldn't Fetch" in GSC](https://www.nitroserp.com/blog/fix-sitemap-could-not-be-read-gsc): Next.js `app/sitemap.ts`, Cloudflare Bot Fight Mode, and XML namespace debugging
- [Next.js App Router Metadata API, OpenGraph & JSON-LD Guide (2026)](https://www.nitroserp.com/blog/nextjs-app-router-metadata-guide-2026)
- [12 Google Search Console Regex Filters (RE2 Copy-Paste Guide 2026)](https://www.nitroserp.com/blog/google-search-console-regex-filters-2026)
- [Google SERP Pixel Width, Height & Character Limits (2026 Cheat Sheet)](https://www.nitroserp.com/blog/serp-pixel-width-height-character-limits-2026)
- [Fix "Duplicate, Google Chose Different Canonical Than User" in GSC (2026)](https://www.nitroserp.com/blog/canonical-tags-duplicate-google-chose-different-canonical-2026)

- **Free Browser Extension (Chrome, Firefox & Edge):** [Chrome Web Store](https://chromewebstore.google.com/detail/komlmacjndhafjfjnfnmpkcdpfoodolc) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/nitroserp-seo-inspector/) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/eapfbjdjfnkfmpkhkpinfhephjcadckj)

## Multilingual SEO Tool Editions (6 Languages)

- **Deutsch:** [Kostenlose SEO- & SERP-Tools](https://www.nitroserp.com/de) · [JSON-LD Schema Validator](https://www.nitroserp.com/de/tools/schema-markup-validator) · [Next.js Metadata Generator](https://www.nitroserp.com/de/tools/nextjs-metadata-generator)
- **Español:** [Herramientas SEO y SERP Gratis](https://www.nitroserp.com/es) · [Validador Schema JSON-LD](https://www.nitroserp.com/es/tools/schema-markup-validator) · [Generador Metadata Next.js](https://www.nitroserp.com/es/tools/nextjs-metadata-generator)
- **Português:** [Ferramentas de SEO e SERP Grátis](https://www.nitroserp.com/pt) · [Validador Schema JSON-LD](https://www.nitroserp.com/pt/tools/schema-markup-validator) · [Gerador Metadata Next.js](https://www.nitroserp.com/pt/tools/nextjs-metadata-generator)
- **Français:** [Outils SEO & SERP Gratuits](https://www.nitroserp.com/fr) · [Validateur Schema JSON-LD](https://www.nitroserp.com/fr/tools/schema-markup-validator) · [Générateur Metadata Next.js](https://www.nitroserp.com/fr/tools/nextjs-metadata-generator)
- **العربية:** [أدوات السيو ومعاينة جوجل المجانية](https://www.nitroserp.com/ar) · [فاحص Schema JSON-LD](https://www.nitroserp.com/ar/tools/schema-markup-validator) · [مولد Next.js Metadata](https://www.nitroserp.com/ar/tools/nextjs-metadata-generator)
