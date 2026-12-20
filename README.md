# NilsenSolution

Hovedsiden for **nilsensolution.no**: en prosjekttavle der hvert prosjekt er en «rute».

Ren HTML og CSS. Ingen byggesteg og ingen avhengigheter utenom Google Fonts (Bricolage Grotesque og Inter).

Utseendet heter Fjordlys. Fargene er hentet fra kveldsbildet øverst på siden og står som variabler øverst i `style.css`.

## Filer

| Fil | Innhold |
| --- | --- |
| `index.html` | Hele siden: toppbildet, rutene og kontakt |
| `style.css` | Utseende (Fjordlys, mørkt) |
| `bilder/` | Toppbildet (1200 og 2400 px), skjermbilder til rutene og bildet bak kontakt. Bildene er tatt av Marius Nilsen |
| `favicon.svg` | Ikonet i fanen |
| `404.html` | Siden som vises når en adresse ikke finnes |
| `robots.txt`, `sitemap.xml` | For søkemotorene |
| `.nojekyll` | Ber GitHub Pages publisere filene som de er |

## Legge til et prosjekt

1. Ta et skjermbilde av prosjektet (helst 1200 × 667) og legg det i `bilder/`.
2. I `index.html`: kopier en hel `<article class="rute">` og bytt nummer, status, bilde, tekst, fakta og lenke.
3. Status settes med klasser: `status-live` og `rute-merke-live` for prosjekter som er i bruk, `status-planlegges` og `rute-merke-planlegges` for prosjekter som er på vei. Et prosjekt uten skjermbilde kan bruke høydekurve-skissen fra Rute 02.
4. Oppdater tellingen over rutene, og flytt «Ledig»-feltet til neste nummer.

Etter endringer i `style.css`: øk versjonsnummeret (`?v=…`) i `index.html` og `404.html`, så nettleserne henter ny fil.

## Publisere med GitHub Pages

Repoet publiseres fra grenen `main` (roten). Hver push til `main` blir live etter et minutt eller to.

## Domenet nilsensolution.no

Gjør dette i rekkefølge, ellers sender github.io-adressen folk til en side som ikke virker ennå:

1. **DNS hos Domeneshop:** slå av parkeringen, slett A- og AAAA-postene som er der, og legg inn fire A-poster for `@`:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
   og en CNAME-post for `www` som peker til `nilsensolutions.github.io`.
2. **GitHub:** Settings → Pages → Custom domain: `nilsensolution.no` → Save. Slå på **Enforce HTTPS** når valget blir tilgjengelig.
3. **Google:** legg til `nilsensolution.no` i Google Search Console og send inn `https://nilsensolution.no/sitemap.xml`.
