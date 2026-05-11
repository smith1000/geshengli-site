# GeShengLi Static Site

This folder is the Cloudflare Pages publish directory for `geshengli.com`.

## Local preview

```bash
python3 -m http.server 4180 --bind 127.0.0.1 --directory site
```

Open:

```text
http://127.0.0.1:4180/
```

## Cloudflare Pages

Recommended settings:

```text
Framework preset: None
Build command: Leave empty
Build output directory: site
```

Production URLs to use in Chrome Web Store:

```text
Homepage URL: https://geshengli.com/products/dataclipper/
Privacy policy URL: https://geshengli.com/products/dataclipper/privacy/
```

## Locale structure

```text
/                              English home
/zh/                           Simplified Chinese home
/products/dataclipper/         English DataClipper page
/zh/products/dataclipper/      Chinese DataClipper page
```
