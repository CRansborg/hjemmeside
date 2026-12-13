---
layout: post
title: "Kontrol før automatisering"
description: "En AI, der laver en fejl hurtigt, er værre end et menneske, der laver den langsomt. Derfor har jeg bygget kontrollen ind fra starten."
linkedin: ""   # indsæt link til LinkedIn-opslaget, når artiklen er delt
---

Det første, revisor spurgte om, da jeg fortalte, at AI laver en del af vores afstemninger, var ikke, hvilket værktøj vi bruger. Det var: Hvordan ved du, at det er rigtigt?

Det er det rigtige spørgsmål. Og det er det, jeg har brugt mest tid på at svare på.

## Afstemningen skal gå i nul

Den vigtigste regel er enkel. Hver afstemning skal gå i nul, eller også skal forskellen forklares post for post.

Hvis lageret i lagermodulet ikke stemmer med finansbogholderiet, stopper rutinen. Den viser forskellen, men den bogfører ikke en regulering, bare for at få tallene til at passe.

Det lyder selvfølgeligt. Men det er præcis den fejl, man laver, når der er travlt den sidste dag i måneden.

## Ingenting bogføres uden godkendelse

AI laver posteringsarket. Et menneske godkender det, før det kommer ind i ERP-systemet.

Det er ikke et udtryk for mistillid til teknologien. Det er det samme princip, vi bruger alle andre steder i økonomifunktionen: funktionsadskillelse. Den, der laver bilaget, er ikke den, der godkender det.

## En uafhængig second opinion

Jeg har også gjort noget, som jeg ikke havde forventet at gøre. Jeg bruger AI til at kontrollere AI.

Når en model eller et regneark er færdigt, bliver det gennemgået af en separat kontrol. Den har ikke været med til at bygge det, og den har én opgave: at finde fejl. Den kigger efter formler, der peger forkert, beløb, der ikke hænger sammen, og antagelser, der ikke står skrevet.

Fundene bliver klassificeret efter alvor, ligesom i en revision. Det kritiske rettes før brug, og det mindre vigtige kommer på en liste.

Det fanger ikke alt. Men det fanger mere, end jeg gør selv, når jeg har siddet med den samme model i tre timer.

## Bilaget er en del af resultatet

Hver kørsel ender med et bilag, der kan lægges direkte i revisionsmappen. Det viser grundlaget, beregningen, afstemningen og posteringen.

Det har ændret samtalen med revisor. I stedet for at spørge efter dokumentation kan vi tale om de vurderinger, der faktisk kræver en vurdering.

## Det rigtige spørgsmål til AI

Mange spørger, hvor meget AI kan automatisere. Jeg synes, det bedre spørgsmål er, hvor meget AI kan dokumentere.

En automatisering, man ikke kan efterprøve, er en risiko. En automatisering med indbygget kontrol er en forbedring af den interne kontrol. Det er forskellen på, om økonomifunktionen bliver hurtigere eller bare mere sårbar.

*Hvordan dokumenterer I jeres afstemninger i dag, og ville jeres revisor kunne følge dem uden jeres hjælp?*
