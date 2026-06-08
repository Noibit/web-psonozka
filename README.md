# Psonožka s.r.o. — webové stránky

Statický web (HTML + CSS + JS) bez závislostí, připravený k hostování na **GitHub Pages**.

## Struktura
```
psonozka-web/
├── index.html        # celý obsah stránky
├── css/style.css     # styly (paleta + responzivita)
├── js/main.js        # menu, FAQ, animace
├── assets/
│   ├── logo.png      # logo s průhledným pozadím
│   └── favicon.png   # ikona do záložky
├── .nojekyll         # vypne zpracování přes Jekyll
└── README.md
```

## Spuštění na GitHub Pages
1. Vytvořte nový repozitář na GitHubu a nahrajte do něj **obsah této složky** (soubor `index.html` musí být v kořeni repozitáře).
2. V repozitáři jděte do **Settings → Pages**.
3. V sekci *Build and deployment* zvolte **Source: Deploy from a branch**, branch `main` a složku `/ (root)`. Uložte.
4. Za chvíli web poběží na `https://<vase-jmeno>.github.io/<nazev-repozitare>/`.

## Lokální náhled
Stačí otevřít `index.html` v prohlížeči. Pro plnou funkčnost (cesty k souborům) můžete spustit jednoduchý server:
```
python3 -m http.server
```
a otevřít `http://localhost:8000`.

## Úpravy
- **Texty a produkty:** `index.html`
- **Barvy:** proměnné na začátku `css/style.css` (`--yellow`, `--ink`, `--cream` …)
- **Kontaktní e-mail:** info@psonozky.com (hledejte `mailto:` v `index.html`)
