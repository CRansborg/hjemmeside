---
layout: post
title: "Sådan beskriver man en rutine, så AI kan køre den"
description: "Før AI kan overtage en opgave i månedsafslutningen, skal den være beskrevet bedre, end de fleste af os nogensinde har beskrevet den for en ny kollega."
linkedin: ""   # indsæt link til LinkedIn-opslaget, når artiklen er delt
---

Når jeg fortæller, at AI kører en stor del af vores månedsafslutning, spørger folk tit, hvilket værktøj vi bruger.

Det er det forkerte spørgsmål. Værktøjet er den mindste del. Det svære er at beskrive opgaven så præcist, at nogen andre kan udføre den. Det gælder, uanset om det er en maskine eller en ny kollega.

## En rutine er mere end en formel

Tag hensættelsen til afspadsering. I regnearket er det en formel: timer gange timeløn. Men i virkeligheden er der flere beslutninger gemt i den:

- Hvor kommer timesaldoen fra, og hvilken dato gælder den?
- Hvad gør man med en medarbejder, der er ny siden sidste måned?
- Hvilken timeløn bruges, og hvad med feriepenge og pension oven i?
- Hvilke konti bogføres der på, og med hvilken tekst?
- Hvad skal revisor kunne se bagefter?

Alt det vidste jeg. Men det stod ingen steder.

## Det, en god beskrivelse indeholder

Efter at have beskrevet en lang række rutiner har jeg fundet et mønster. En god beskrivelse har de samme dele hver gang:

1. **Formål.** Hvad skal rutinen svare på, og hvornår skal den køres?
2. **Input.** Præcis hvilke filer og udtræk, med faste navne.
3. **Regler.** Beregningen skridt for skridt, inklusive undtagelserne.
4. **Spørgsmål.** Hvornår skal rutinen stoppe og spørge, fx ved en ny medarbejder eller et tal uden for det normale?
5. **Output.** Filnavn, versionsnummer, posteringsark og bilag i et fast format.
6. **Kontrol.** Hvad skal gå i nul, og hvad skal forklares?

Punkt 4 er det, de fleste glemmer. En rutine, der aldrig spørger, gætter. Og en rutine, der gætter, er farligere end ingen rutine.

## Faste navne og versioner

Det lyder banalt, men faste filnavne har betydet mere end noget andet. Hver kørsel laver en ny version, og den gamle bliver aldrig overskrevet. Så kan man altid gå tilbage og se, hvad der blev beregnet, og på hvilket grundlag.

Det er også det, revisor spørger efter.

## Beskrivelsen er det egentlige aktiv

Det overraskede mig, at beskrivelsen blev mere værd end automatiseringen. Den kan bruges til oplæring og til revisor, og den er klar, når nogen er på ferie. Den tvinger også én til at tage stilling til regler, der er opstået ved et tilfælde.

Flere gange har jeg under beskrivelsen opdaget, at vi gjorde noget forskelligt fra måned til måned uden at vide det.

## Start med den kedeligste opgave

Mit råd er at starte med den opgave, I glæder jer mindst til hver måned. Ikke den mest komplekse, men den mest gentagne. Beskriv den, som om I skulle overlade den til en ny medarbejder i morgen.

Når den beskrivelse er god nok, er automatiseringen den lette del.

*Hvilken opgave i jeres månedsafslutning ville I helst slippe for?*
