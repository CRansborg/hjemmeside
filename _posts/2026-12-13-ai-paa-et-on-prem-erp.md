---
layout: post
title: "AI på et ERP-system, der ikke er bygget til det"
description: "Alle AI-demoer kører på moderne cloud-systemer. Vi kører klassisk Navision on-prem. Her er hvad der faktisk virker, og hvad der ikke gør."
linkedin: ""   # indsæt link til LinkedIn-opslaget, når artiklen er delt
---

Alle AI-demoer, jeg ser, kører på moderne cloud-systemer med åbne API'er og færdige integrationer.

Vi kører klassisk Navision on-prem.

Siden foråret har jeg testet, hvad AI faktisk kan gøre i en økonomifunktion, hvor systemet ikke er bygget til det. Her er det, jeg har lært.

## Automatisér ikke klikkene

Min første idé var den oplagte. Jeg ville optage mine klik i Navision og lade AI gentage dem ved månedsafslutningen.

Det kan godt lade sig gøre. Men det er langsomt, og det er skrøbeligt. En uventet dialogboks eller en kolonne, der har flyttet sig, og så går processen i stå. Man ender med at sidde og se på, at maskinen gør det, man selv kunne have gjort hurtigere.

## Fjern klikkene i stedet

Det, der virker, er at vende det om. Vi trækker data ud af systemet til Excel med faste rapporter. AI står for det, der ligger imellem: afstemning, beregning og posteringsark i et fast format.

Tilbage i Navision er der kun tre trin: indsæt, kontrollér og bogfør.

Det lyder mindre imponerende end en robot, der klikker rundt i ERP-systemet. Men det er robust. Det går ikke i stykker, fordi en skærm ser lidt anderledes ud end sidste måned.

## AI er stærkest i det kedelige mellemled

De største gevinster har ikke været analyser eller prognoser. Det har været de faste afstemninger, der hver måned tager tid uden at give ny indsigt:

- lager mod finans
- feriepengeforpligtelse og afspadsering
- igangværende arbejde
- hensættelser, der følger en fast regel

De kommer nu med bilag, som er klar til revisor. Tiden, jeg sparer, går til det, der kræver en vurdering.

## Kontrollen bliver vigtigere, ikke mindre

Ingenting bliver bogført, før jeg har godkendt det. Hvis en afstemning ikke går i nul, stopper processen og fortæller hvorfor. Den gætter ikke.

Det er det vigtigste designvalg, vi har truffet. En AI, der laver en fejl hurtigt, er værre end et menneske, der laver den langsomt. Derfor skal hver kørsel kunne efterprøves af en, der ikke var med til at lave den.

## Flaskehalsen er sjældent systemet

Min konklusion er, at man ikke behøver et nyt ERP-system for at komme i gang med AI i økonomifunktionen.

Flaskehalsen er, om processen er beskrevet godt nok til, at en anden kan udføre den. Det gælder, uanset om den anden er en ny kollega eller en maskine. Den beskrivelse har de fleste af os udskudt i årevis, fordi den der kendte processen bare gjorde det.

AI har tvunget mig til at skrive den. Det er måske den største gevinst af det hele.

*Hvor står I selv? Venter I på det nye system, eller er I gået i gang med det, I har?*
