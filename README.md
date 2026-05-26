# taigi-dictionary

Support and Privacy Policy pages for the「台語辭典 / Taigi」iOS dictionary app, hosted on GitHub Pages.

iOS アプリ「台語辭典 / Taigi」のサポートページとプライバシーポリシーを公開するためのリポジトリ。

## Structure / 構成

```
.
├── index.html                       # language picker / 言語ピッカー
├── style.css                        # shared stylesheet
├── .nojekyll                        # disable Jekyll on GitHub Pages
├── zh-Hant/{privacy,support}/index.html  # 繁體中文
├── ja/{privacy,support}/index.html       # 日本語
└── en/{privacy,support}/index.html       # English
```

No build step. Plain HTML + CSS only.

## Deployment

GitHub repository → Settings → Pages → Source: `main`, Folder: `/ (root)`.

Published URLs:

- `https://<owner>.github.io/taigi-dictionary/`
- `https://<owner>.github.io/taigi-dictionary/{ja|en|zh-Hant}/{privacy|support}/`

## App

「台語辭典 / Taigi」on the App Store: link TBD until first release.

Source dictionary data: 教育部《臺灣台語常用詞辭典》 ([sutian.moe.edu.tw](https://sutian.moe.edu.tw/)) / CC BY-ND 3.0 Taiwan.
