# andreaskoller.de

Statische Website auf GitHub Pages (Branch `main`, Domain aus `CNAME`). GitHub baut sie bei jedem Push
automatisch mit **Jekyll** – es gibt keinen eigenen Build-Schritt. Kopf, Fuß, App-Umschalter und
Produktseiten gibt es nur einmal als Vorlage.

## Wo was gepflegt wird

| Was | Datei |
| --- | --- |
| Programme (Name, Farbe, **Icon**, Texte DE/EN, **Screenshots**) | `_data/products.yml` |
| Apps (Mail Archive) | `_data/apps.yml` |
| Texte der Startseite | `_data/home.yml` |
| Texte der Oberfläche (Menü, Fußzeile …) | `_data/t.yml` |
| Seitenrahmen, Sprachumschalter, App-Umschalter | `_layouts/base.html`, `_includes/switcher.html` |
| Aussehen | `assets/style.css` |

**Icon hinterlegen:** Datei nach `assets/icons/<name>.svg` (oder .png) legen und in `_data/products.yml`
bei `icon:` eintragen. Bis dahin erscheint eine farbige Kachel mit Anfangsbuchstabe.

**Screenshots:** Bilder nach `assets/screenshots/` legen und bei `screenshots:` eintragen, z. B.
`- { src: /assets/screenshots/werner-1.png, de: "Volltextsuche", en: "Full-text search" }`.

**Neues Programm:** Eintrag in `_data/products.yml` und je eine Datei `produkte/<id>/index.html` und
`en/products/<id>/index.html` mit nur dem Kopf (siehe die vorhandenen).

## Sprachen

Deutsch liegt im Wurzelverzeichnis, Englisch unter `/en/`. Jede Seite trägt im Kopf `alt:` = Adresse der
Seite in der anderen Sprache; daraus baut der Umschalter DE/EN oben rechts seine Links.

| Deutsch | Englisch |
| --- | --- |
| `/` | `/en/` |
| `/produkte/<id>/` | `/en/products/<id>/` |
| `/apps/mail-archive/` (Support) | `/en/apps/mail-archive/` |
| `/apps/mail-archive/datenschutz/` | `/en/apps/mail-archive/privacy/` |
| `/impressum/` | `/en/legal-notice/` |
| `/datenschutz/` | `/en/privacy/` |

## Lokal ansehen

Mit einem Gemfile mit `gem "github-pages", group: :jekyll_plugins`:

```
bundle exec jekyll serve
```

Bewusst ohne Cookies, Tracking und externe Ressourcen – sonst muss die Datenschutzerklärung angepasst werden.
