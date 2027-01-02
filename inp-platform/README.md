# InP Platform — Interactive Website Prototype

AI Platform for IP Business · KR / EN / 中文

Live: https://hazelee2626-lang.github.io/Hazel/inp-platform/

- Screen 1: Language selector (English / Korean (한국어) / Mandarin (中文))
- Screen 2: User registration (account type, mobile number, password rules, verification code captcha)
- Screen 3: Business platform — 5 services with glowing orbs + dropdown list + detail card

## v4 — drill-down flow (from `중국 IP법무서비스`)

Selecting **중국 IP법무서비스** (list row, orb 1, or overview dot 1) opens the drill-down screens:

- Screen 4: IP type — 4 transparent blue PNG buttons (`특허` · `실용신안` · `의장` · `상표`)
- Screen 5: Legal service — 5 PNG buttons (`조사` · `출원` · `이의신청` · `심판청구` · `침해대응`), breadcrumb `중국 IP법무서비스 > {IP 유형}`
- Screen 6: CNIPA notice (exact Korean text from the client). `lnip@daum.net` is a `mailto:` link; bold on `중국 국가 지식산권국(CNIPA)의 상표검색시스템(中国商标网)`.

Every drill-down screen has a `←` back button; Screen 6 also has a button back to `비즈니스 플랫폼`.
Services 2–5 keep the v3 behaviour (detail card + single CTA).

Button images live in `assets/buttons/` (`01-search.png` … `09-trademark.png`, ASCII names so GitHub Pages URLs need no encoding). All PNGs are 310px tall; the page scales them to one shared CSS height so every pill is the same height.

HTML with inline CSS/JS/SVG plus the local button PNGs (no external requests).
Demo prototype — no data is stored or sent.
