# Hjemmeside for mugar.dk

Personlig hjemmeside og blog for Claus S. Ransborg. Siden bygges automatisk af GitHub Pages med Jekyll, hver gang der gemmes en ændring på `main`.

## Sådan er siden bygget

| Fil eller mappe | Indhold |
|---|---|
| `_config.yml` | Navn, titel, LinkedIn-link og domæne |
| `index.html` | Forsiden |
| `om/index.md` | Om mig |
| `_posts/` | Offentliggjorte artikler |
| `_drafts/` | Udkast, som ikke vises på siden |
| `assets/` | Design, ikon og billede til deling på LinkedIn |

## Sådan tilføjes en artikel

1. Opret en fil i `_posts/` med navnet `ÅÅÅÅ-MM-DD-kort-titel.md`, fx `2026-12-05-likviditet-i-praksis.md`.
2. Start filen med:

   ```
   ---
   layout: post
   title: "Titel på artiklen"
   description: "En til to sætninger, der vises i oversigten og ved deling."
   linkedin: ""
   ---
   ```

   Vil du have et billede til artiklen på forsiden, så tilføj linjen `foto: "https://images.unsplash.com/photo-..."` under `linkedin`. Uden linjen vises et felt med CR-mærket.

3. Skriv artiklen nedenunder i almindelig tekst. `## Overskrift` giver en mellemrubrik, og `- punkt` giver en punktliste.
4. Gem ændringen. Siden er opdateret efter et par minutter.

Et udkast flyttes fra `_drafts/` til `_posts/` og får dato foran navnet, når det skal offentliggøres.

## Domæne

Siden ligger på https://mugar.dk. Domænet er registreret hos Simply.com, hvor DNS peger på GitHub Pages med fire A-poster til 185.199.108-111.153 og en CNAME-post fra www til cransborg.github.io. Filen `CNAME` fortæller GitHub, hvilket domæne siden hører til.
