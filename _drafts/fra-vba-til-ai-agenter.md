---
layout: post
title: "Fra VBA til AI-agenter: 25 års automatisering af økonomifunktionen"
description: "Jeg har været med til flere bølger af automatisering i økonomifunktionen. Værktøjerne er skiftet hver gang. Det, der afgør, om det lykkes, har ikke ændret sig."
linkedin: ""   # indsæt link til LinkedIn-opslaget, når artiklen er delt
---

Omkring årtusindskiftet var jeg regionscontroller for Norden og Baltikum i et internationalt olieselskab. Et af mine projekter var at få rapporteringen til moderselskabet ned fra fire dage til to timer.

I dag, mere end 25 år senere, står jeg for en økonomifunktion, hvor AI udfører en stor del af arbejdet i månedsafslutningen. Imellem de to ligger to SAP-implementeringer, en del VBA, en EDI-løsning og et shopfloor-system.

Værktøjerne er skiftet hver gang. Men når jeg ser tilbage, er det de samme få ting, der har afgjort, om det lykkedes. Dem handler den her artikel om.

## Første bølge: ERP og løftet om én sandhed

Omkring 2000 hed svaret SAP R/3. Jeg har været med til at indføre det to gange, i to meget forskellige virksomheder.

Løftet var én sandhed: ét system, én kontoplan og ét sæt stamdata. Løftet holdt, når virksomheden var villig til at ændre sine arbejdsgange. Der, hvor man byggede de gamle vaner ind i det nye system, fik man de gamle problemer i en dyrere udgave.

Det, jeg tog med derfra, er, at et ERP-system er godt til det, der er ens hver gang: ordrer, fakturaer og lagerbevægelser. Det er dårligt til alt det, der ligger imellem. Afstemningen, forklaringen og undtagelsen blev ved med at ligge i regneark.

## Anden bølge: VBA og den uofficielle IT-afdeling

Så jeg lærte VBA, som mange andre controllere i de år.

VBA var fantastisk, fordi man kunne løse problemet selv, uden at stå i kø hos IT. Jeg har brugt det til dataudtræk i et CRM-projekt og til et ressource- og planlægningsværktøj. Begge dele var opgaver, hvor et rigtigt IT-projekt ville have taget for lang tid.

Men VBA havde en pris, som først viste sig senere. Løsningen boede i hovedet på den, der havde skrevet den. Når vedkommende fik nyt job, stod der en makro tilbage, som ingen turde røre, og som ingen kunne undvære.

De fleste økonomifunktioner har stadig mindst ét regneark af den slags.

## Tredje bølge: data fanget ved kilden

Den næste erkendelse kom med en EDI-løsning i en televirksomhed og senere med et shopfloor-system i vindmølleindustrien.

I begge tilfælde blev registreringen flyttet ud, hvor tingene skete. Data kom elektronisk ind i stedet for at blive tastet. Timeforbruget blev registreret elektronisk direkte på produktionsordren.

Det lyder som en teknisk detalje. Men det ændrede controllerens arbejde mere end noget regneark. Vi kunne bruge tiden på at forstå, hvad der var sket, i stedet for at rekonstruere det.

Læren var, at automatisering længere nede i kæden aldrig bliver bedre end registreringen i starten. Den lære er ikke blevet mindre vigtig med AI.

## Fjerde bølge: robotter, der klikkede

I slutningen af 2010'erne kom softwarerobotterne. RPA lovede at automatisere alt det, ERP-systemet ikke kunne, ved at lade en robot klikke sig igennem skærmbillederne som et menneske.

Idéen var god, men løsningerne var skrøbelige. En robot, der følger en fast række klik, går i stå, når en knap flytter sig. Risikoen var, at man endte med at vedligeholde robotter i stedet for at forbedre processer.

Jeg nævner det, fordi min egen første indskydelse med AI var præcis den samme: at få den til at gentage mine klik i ERP-systemet. Det var den forkerte vej. Det, der virkede, var at fjerne klikkene i stedet for at automatisere dem.

## Femte bølge: hvad er egentlig nyt ved AI?

Efter fire bølger er det fristende at sige, at AI bare er den næste. Det mener jeg ikke, den er. Tre ting er reelt nye.

**Den arbejder i mellemrummet.** Alt det, ERP-systemet aldrig fik fat i, er netop det, AI er god til: afstemningen mellem to udtræk, beregningen med undtagelser og bilaget til revisor. For første gang kan mellemleddet automatiseres, uden at nogen skal programmere det.

**Fagpersonen kan bygge selv.** Med VBA skulle man lære et programmeringssprog. Nu beskriver jeg rutinen på dansk: hvor data kommer fra, hvad reglen er, og hvad der skal gå i nul. Det flytter automatiseringen fra dem, der kan kode, til dem, der kender faget.

**Den kan forklare sig.** En makro giver et tal. En AI-kørsel kan også aflevere grundlaget, beregningen og afstemningen i et bilag og sige til, når noget ikke stemmer. Det gør det muligt at kontrollere arbejdet, og det er forudsætningen for at stole på det.

Hos os betyder det, at omkring 40 opgaver i månedsafslutningen i dag er sat i system. De er beskrevet, automatiseret, hvor det giver mening, og kontrolleret hver gang.

## Det, der ikke har ændret sig

Og så er der alt det, der er præcis som i 2000.

**Processen skal være beskrevet.** SAP krævede det, og de projekter, der sprang det over, betalte for det bagefter. AI kræver det samme. Forskellen er, at beskrivelsen nu er selve programmet.

**Data skal være rigtige ved kilden.** En AI, der afstemmer hurtigt på forkerte registreringer, giver forkerte svar hurtigt.

**Nogen skal have ansvaret.** I alle bølgerne har der været en fristelse til at lade systemet bestemme. Hos os bliver ingenting bogført, før et menneske har godkendt det. Det er ikke teknologien, der kræver det. Det er almindelig god intern kontrol.

**Viden må ikke bo hos én person.** Makroen, som kun én forstod, kan sagtens genopstå som en AI-opsætning, som kun én forstår. Derfor er vores rutiner skrevet ned med faste filnavne, versioner og kontroller, så en anden kan tage over.

Det sidste punkt er det, jeg selv skal minde mig om oftest. Det er sjovere at bygge den næste rutine end at dokumentere den forrige.

## Hvis jeg startede i dag

Hvis jeg skulle give ét råd til en CFO, der står foran sin første AI-opgave, er det at begynde med processen og ikke med værktøjet.

1. Skriv opgaverne i månedsafslutningen ned. Alle sammen.
2. Vælg den mest gentagne, ikke den mest imponerende.
3. Beskriv den, så en ny kollega kunne udføre den.
4. Byg kontrollen ind fra starten: Hvad skal gå i nul?
5. Lad AI udføre opgaven, og godkend selv resultatet.

Det er ikke anderledes end det, vi burde have gjort ved hvert eneste systemskifte de sidste 25 år. Forskellen er, at det denne gang kan gøres af dem, der kender faget, og at man kan starte med én opgave i stedet for et stort projekt.

Værktøjerne bliver ved med at skifte, og jeg regner med at opleve mindst én bølge mere. Men den, der har sine processer beskrevet og sine data i orden, står godt, når den kommer.

*Hvilken af bølgerne har ændret mest i jeres økonomifunktion, og hvad ligger stadig i et regneark, som kun én person forstår?*
