# NilsenSolution

Hovedsiden for **nilsensolution.no**: en prosjektvegg som viser til prosjektene NilsenSolution har laget.

Ren HTML og CSS. Ingen byggesteg og ingen avhengigheter utenom Google Fonts (Manrope).

## Filer

| Fil | Innhold |
| --- | --- |
| `index.html` | Hele siden: toppen, prosjektene, om og kontakt |
| `style.css` | Utseende, med lyst og mørkt tema etter systemet |
| `bilder/` | Bilder til prosjektkortene |
| `favicon.svg` | Ikonet i fanen |
| `404.html` | Siden som vises når en adresse ikke finnes |
| `robots.txt`, `sitemap.xml` | For søkemotorene |
| `.nojekyll` | Ber GitHub Pages publisere filene som de er |

## Legge til et prosjekt

1. Ta et skjermbilde av prosjektet (helst 1200 × 667) og legg det i `bilder/`.
2. I `index.html`: kopier hele `<article class="prosjekt">` og bytt bilde, type, tittel, tekst, merker og lenke.
3. Når det ikke lenger trengs, fjerner du kortet «Neste prosjekt er på tegnebrettet».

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
