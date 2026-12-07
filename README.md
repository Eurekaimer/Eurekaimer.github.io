# Eurekaimer

[![Website](https://img.shields.io/badge/website-eurekaimer.icu-0055cc?style=flat-square)](https://www.eurekaimer.icu/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/Eurekaimer/Eurekaimer.github.io/deploy.yml?branch=main&style=flat-square&label=Pages)](https://github.com/Eurekaimer/Eurekaimer.github.io/actions/workflows/deploy.yml)

My little corner of the web: [www.eurekaimer.icu](https://www.eurekaimer.icu/).

Just hand-written HTML and one CSS file. No frameworks, no build step, no `node_modules`.

![Lighthouse: 100 / 100 / 100 / 100](assets/images/lighthouse.png)

## How it got here

MkDocs → Zensical → Astro → plain HTML.

Astro was nice, but a one-page profile pulled in 561 npm packages (326 MB). Inspired by [Fabrice Bellard](https://bellard.org/), I threw it all away and kept only what the browser actually needs. My notes still live on their own [Zensical site](https://www.eurekaimer.icu/notes/).

## The difference

| | Astro | Plain HTML |
| :--- | :--- | :--- |
| Dependencies | 561 packages | **0** |
| Build time | 5.68 s | **0 s** |
| Homepage (gzip) | 463 KB | **~16 KB** |
| Fast 4G load (est.) | 500 ms | **~93 ms** |

*Measured locally at migration time.*

## What's inside

```text
index.html     Home
about/         About me
cv/            CV
admire/        People I admire
like/          People I like
source/        View this site's source in the browser
assets/        Stylesheet, avatar, images
```

## Run it locally

```bash
python3 -m http.server 8000
```

## License

Code: [MIT](LICENSE). Writing and images belong to their respective authors.
