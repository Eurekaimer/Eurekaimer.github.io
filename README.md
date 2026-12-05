# Eurekaimer

[![Website](https://img.shields.io/badge/website-eurekaimer.icu-0055cc?style=flat-square)](https://www.eurekaimer.icu/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/Eurekaimer/Eurekaimer.github.io/deploy.yml?branch=main&style=flat-square&label=Pages)](https://github.com/Eurekaimer/Eurekaimer.github.io/actions/workflows/deploy.yml)

Minimalist personal homepage ([www.eurekaimer.icu](https://www.eurekaimer.icu/)) written in pure native HTML5 and CSS—zero frameworks, zero build steps, zero `node_modules`.

## Evolution: MkDocs → Zensical → Astro → Pure HTML

My personal site went through four stages before stripping away every unnecessary layer:

1. **MkDocs** — Where I started. Great for structured Markdown documentation, but awkward and heavy for a personal homepage.
2. **Zensical** — Split my study notes into a dedicated [Notes](https://www.eurekaimer.icu/notes/) site powered by [Zensical](https://zensical.org/), freeing the root domain to be a lightweight front door.
3. **Astro** — Adopted Astro (via AstroPaper) for component flexibility, yet a simple profile still dragged in 561 npm packages (`326 MB`), a TypeScript/Vite build pipeline, Tailwind CSS, and a client-side router script.
4. **Pure HTML & CSS** — Inspired by [Fabrice Bellard](https://bellard.org/) (FFmpeg, QEMU, TCC) and his philosophy of radical minimalism and software longevity, I replaced the entire Astro stack with hand-written semantic HTML5 and a single ~220-line stylesheet.

## Performance: Astro vs. Pure HTML

Measured locally against the compiled Astro `dist/` output on the same `ThreadingHTTPServer` (`127.0.0.1`, 5 warmup + 50 measured runs per route, gzip level 6):

| Metric | Astro (`dist/`) | Pure HTML | Improvement |
| :--- | :--- | :--- | :--- |
| Dependencies | 561 npm packages (`326 MB`) | **0** | **-100%** |
| Build time (`check && build`) | `5.68 s` | **0 s** | No build step |
| Site size on disk | `5.0 MB` (97 files) | **44 KB** (5 files) | **-99.1%** |
| `/` Local requests | 7 (3 waves) + 1 ext JS | **3** (2 waves) + 1 opt. font CSS | **-57% local reqs** |
| `/` Total payload (raw / gzip) | `558.2 KB` / `463.3 KB` | **`27.0 KB`** / **`15.7 KB`** | **-96.6% gzip (29.6× smaller)** |
| `/cv/` Total payload (raw / gzip) | `354.8 KB` / `271.0 KB` (`19.4 KB` JS) | **`10.6 KB`** / **`3.7 KB`** (**`0 B`** JS) | **-98.6% gzip (74.0× smaller)** |
| `/` Local full waterfall (P50 / P95) | `4.42 ms` / `4.86 ms` | **`1.90 ms`** / **`2.04 ms`** | **2.33× faster** |
| `/cv/` Local full waterfall (P50 / P95) | `3.74 ms` / `4.01 ms` | **`1.35 ms`** / **`1.44 ms`** | **2.77× faster** |
| `/` Fast 4G / Slow 4G / 3G (est.) | `499.5 ms` / `2.82 s` / `5.96 s` | **`92.8 ms`** / **`380.1 ms`** / **`771.0 ms`** | **5.4×–7.7× faster** |

> `assets/style.css` optionally imports `Kalam` headings from Google Fonts (with commented self-hosted `.woff2` rules for zero external requests); body text uses `Georgia, "Times New Roman", Times, serif` at 0-byte font cost.

## Structure

```text
index.html          Homepage
cv/index.html       Academic CV (0 B JS)
source/index.html   Live HTML & CSS source viewer
assets/style.css    Shared minimalist stylesheet
assets/xiaoju.webp  Avatar (256x256 WebP)
CNAME               Custom domain (www.eurekaimer.icu)
robots.txt          Crawler rules
```

## Local Preview

```bash
python3 -m http.server 8000
```

## License

Code is available under the [MIT License](LICENSE). Original writing and media remain the property of their respective authors.
