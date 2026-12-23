# Instruktioner for hjemmesiden mugar.dk

Læs denne fil, før du ændrer noget i repositoriet. Skriv altid til ejeren på dansk.

## Formål

Personlig hjemmeside og blog for Claus S. Ransborg, CFO i en mellemstor dansk B2B-produktionsvirksomhed. Siden skal tiltrække headhuntere og styrke hans faglige profil gennem artikler, som også deles på LinkedIn.

## Diskretion (vigtigt)

- Siden må aldrig sige, at Claus søger nyt job. Tonen er faglig "thought leadership".
- Arbejdsgiveren nævnes ikke ved navn. Skriv "en mellemstor dansk B2B-virksomhed inden for industriel produktion".
- Ingen interne tal, kundenavne, medarbejdernavne eller fortrolige forhold fra arbejdsgiveren i artikler.
- Claus' private mailadresse må ikke stå på siden. Kontakt sker via LinkedIn.
- Opfind aldrig erfaring, titler, uddannelser eller resultater. Spørg hellere.

## Teknik

- Jekyll-site, bygget automatisk af GitHub Pages fra grenen `main` (build type: legacy). Der er ingen GitHub Actions-workflow.
- Plugins: jekyll-seo-tag, jekyll-feed, jekyll-sitemap. Kun plugins, som GitHub Pages understøtter, må bruges.
- Domæne: mugar.dk via filen `CNAME`. DNS ligger hos Simply.com: fire A-poster til 185.199.108.153, .109, .110 og .111 samt CNAME `www` til `cransborg.github.io`. Domænet har ingen mail.
- `_config.yml` styrer navn, titel, LinkedIn-link (`author.linkedin`) og mail (`author.email`, skal være tom).
- Design: `assets/css/style.css`. Farver som CSS-variabler i `:root` med mørk tilstand. Skrifttyper Fraunces (overskrifter) og Inter (brødtekst).
- Forsiden (`index.html`) er bygget som et magasin: en stor flise med overskriften ved siden af de tre seneste artikler (`_includes/artikelraekke.html`), et citatbånd, fire temafliser, "Flere artikler" (artikel 4 til 6) og "Om mig".
- Billeder hentes direkte fra Unsplash (`images.unsplash.com`, fri licens) og ligger ikke i repositoriet. Adresserne står i `index.html` og i artiklernes `foto`-felt.
- En artikel får billede på forsiden med `foto: "https://images.unsplash.com/photo-..."` i front matter (adressen uden parametre). Uden `foto` vises et felt med CR-mærket. Feltet hedder ikke `image`, fordi det styrer delingsbilledet.
- Logo: CR-monogrammet og navnet i sidens skrifttype (sidehoved, `assets/img/favicon.svg` og delingsbilledet). Den tegnede avatar `assets/img/avatar.jpg` er Claus' signatur i forfatterboksen under artikler (`_layouts/post.html`). Den bruges ikke som logo eller ikon.
- Portræt: `assets/img/portraet.jpg` vises på `om/index.md` (felterne `foto` og `foto_alt`) og i "Om mig" på forsiden. Det er et udsnit. Originalen viser en skærm med resultat, cash flow og en risikoliste i baggrunden, og den del må ikke komme på siden (se Diskretion).
- Delingsbillede til LinkedIn: `assets/img/deling.png` (1200 x 630), sat som standard via `defaults` i `_config.yml`.
- Artikler med `foto` har også `image` med samme Unsplash-billede beskåret til 1200 x 630 (`?auto=format&fit=crop&w=1200&h=630&q=80`), så hvert LinkedIn-opslag får sit eget billede. Uden `image` bruges standardbilledet. Sæt begge felter, når en artikel udgives.
- Datoer vises på dansk via `_includes/dato.html`. Læsetid beregnes ved 180 ord pr. minut.

## Artikler

- Udgivne artikler: `_posts/ÅÅÅÅ-MM-DD-kort-titel.md`. Udkast: `_drafts/kort-titel.md` (vises ikke på siden).
- Front matter:

  ```
  ---
  layout: post
  title: "Titel"
  description: "En til to sætninger til oversigt og deling."
  linkedin: ""   # link til LinkedIn-opslaget, når artiklen er delt
  ---
  ```

- Sprog: dansk, i første person, menneskelig og konkret tone. Korte afsnit, mellemrubrikker med `##`, gerne en afsluttende spørgsmål til læseren.
- Beløb står i danske kroner. Dollarbeløb fra kilderne omregnes med kurs 6,40 (Claus' valg 23. december 2026), og artiklen slutter med linjen "Beløbene er omregnet fra dollars til kroner med kurs 6,40." Filnavn og adresse på en udgivet artikel ændres ikke, selv om titlen gør.
- Brug skillen `danish-cfo-linkedin-content`, hvis den findes, når Claus beder om nye artikler eller LinkedIn-opslag.
- Udgiv aldrig et udkast uden Claus' udtrykkelige godkendelse.
- Flere artikler på samme dag: styr rækkefølgen med `date: ÅÅÅÅ-MM-DD TT:MM:SS +0100` i front matter. Seneste klokkeslæt står øverst på forsiden. Klokkeslættet må ikke ligge i fremtiden, for så springer Jekyll artiklen over.
- Arbejdsgang: udgiv på hjemmesiden først, del derefter på LinkedIn med link, og indsæt LinkedIn-linket i artiklens `linkedin`-felt bagefter.
- Korte adresser til LinkedIn: LinkedIn laver alle link over 26 tegn om til `lnkd.in`. Derfor har artikler, der deles, en kort adresse i mappen `kort/`, fx `kort/satser.md` med `permalink: /satser/` og `til: /artikler/2026/satser-og-datoer-2027/` (layout `videresend`, som sender læseren videre og låner artiklens titel, tekst og billede til LinkedIns kort). Navnet må højst være 9 tegn, så `https://mugar.dk/navn` holder sig på 26 tegn. I opslaget skrives adressen uden skråstreg til sidst. Findes: satser, natten, platform, ai-nu, fastpris, planen, tempo.

## Arbejdsgang ved ændringer

1. Byg og test lokalt: `jekyll build --drafts -d <scratchpad>/site` (gem `jekyll` med `gem install 'jekyll:~>3.10' jekyll-seo-tag jekyll-feed jekyll-sitemap kramdown-parser-gfm webrick`, hvis det mangler).
2. Tjek siden i browseren på computer og mobil (bredde 390) og i mørk tilstand. Ingen vandret scroll.
3. Commit og push direkte til `main`. Det er sådan siden udgives.
4. Følg byggeriet med `gh api repos/CRansborg/hjemmeside/actions/runs` til "pages build and deployment" er `completed success`.
5. Sessionen kan ikke selv åbne mugar.dk eller GitHub Pages-indstillingerne. Bed Claus tjekke resultatet i browseren.

## Åbne punkter

- LinkedIn-link mangler i `_config.yml`.
- Nyhedsbrev og søgning fra designudkastet er ikke bygget, fordi de kræver en mailtjeneste og en søgefunktion.
- Nye artikler bør have et `foto`, når de udgives, så de får billede på forsiden.
- Udkastet `_drafts/cfo-rollen-er-ikke-en-tal-rolle.md` afventer Claus' godkendelse.
- LinkedIn-opslagene til de syv artikler fra 22. og 23. december 2026 er planlagt i Claus' LinkedIn: 23. december 2026 (satser) og 5., 7., 12., 14., 19. og 21. januar 2027 (natten, platform, ai-nu, fastpris, planen, tempo), alle kl. 15.30 og med de korte adresser. Teksterne står i Claude-dokumentet "LinkedIn-plan for mugar.dk: syv opslag". Indsæt opslagets link i artiklens `linkedin`-felt, når det er gået ud, og tjek tal og modelnavne i artiklen før hvert opslag i januar.
- Artiklen om satser og datoer 2027 (udgivet 23. december 2026) blev delt på LinkedIn samme dag kl. 15.30, og linket står i `linkedin`-feltet. Opslagets link findes på Claus' aktivitetsside (`/in/ransborg/recent-activity/all/`) i adressen bag "Vis nøgletal" og har formen `https://www.linkedin.com/feed/update/urn:li:activity:<nummer>/`. Satserne er slået op 23. december. Selskabsskatten på 21,5 % var kun aftalt og ikke vedtaget, så ret artiklen, når lovforslaget er behandlet.
- De seks artikler om AI-modellerne fra 22. december 2026 mangler link i `linkedin`-feltet, indtil Claus har delt dem på LinkedIn. Tal og modelnavne i dem bliver hurtigt gamle.
- Teksten på `om/index.md` afventer Claus' gennemlæsning.
- Overvej på sigt et domæne med Claus' navn, som headhuntere lettere finder.
