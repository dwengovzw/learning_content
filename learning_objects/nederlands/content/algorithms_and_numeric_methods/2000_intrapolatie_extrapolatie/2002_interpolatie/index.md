---
hruid: anm_2002
version: 1
language: nl
title: "Lineaire interpolatie"
description: "Uitleg lineaire interpolatie"
keywords: [""]
copyright: dwengo
licence: dwengo
content_type: text/markdown
available: true
target_ages: [16, 17, 18]
difficulty: 3
estimated_time: 20
skos_concepts: [
    'http://ilearn.ilabt.imec.be/vocab/curr1/s-computers-en-systemen'
]
teacher_exclusive: false
---

# Lineaire Interpolatie

*Dit leerpad is in opbouw!*

In de volgende voorbeelden wordt lineire interpolatie gebeurt om een gezochte waarde te benaderen. 

## Voorbeeld: het schatten van het waterniveau in een cilinder 
Gebaseerd op [bron](https://k12.libretexts.org/Bookshelves/Mathematics/Algebra/04%3A_Graphs_and_Functions/07%3A_The_Equation_of_a_Line/7.07%3A_Applications_of_Linear_Interpolation_and_Extrapolation) (CC BY-NC)

Een cilindrische tank wordt tot een hoogte van 73 centimeter met water gevuld. Het water wordt via een opening in de bodem van de cilinder afgetapt en er worden met tussenpozen van twee seconden metingen verricht. In de onderstaande tabel staat de hoogte van het waterpeil in de tank op verschillende tijdstippen.
| **Tijd (seconden)** | **Waterniveau (cm)** |
| :--- | :--- |
| 0.0 | 73.0 |
| 2.0 | 63.9 |
| 4.0 | 55.5 |
| 6.0 | 47.2 |
| 8.0 | 40.0 |
| 10.0 | 33.4 |
| 12.0 | 27.4 |
| 14.0 | 21.9 |
| 16.0 | 17.1 |
| 18.0 | 12.9 |
| 20.0 | 9.4 |
| 22.0 | 6.3 |
| 24.0 | 3.9 |
| 26.0 | 2.0 |
| 28.0 | 0.7 |
| 30.0 | 0.1 |

Teken de grafiek. <br>
Schat m.b.v. lineaire interpolatie hoeveel centimeter water er nog in de tank zat na 15 seconden.

(Antwoord: 19,5 cm)

## Voorbeeld: het schatten van het equivalentiepunt bij titratie
Gebaseerd op [bron](https://labvakhandel.nl/informatie/kennisbank/wetenswaardigheden/equivalentiepunt/)

Het betreft een titratie van 25 ml zuur, 0,11 mol/l getitreerd met natronloog van 0,100 mol/l
Van een titratiekromme is dit geweten:
| Toegevoegd volume natronloog (ml) | pH |
| :--- | :--- |
| 24,70 | 5,10 |
| 24,80 | 5,19 |
| 24,90 | 5,43 |
| 25,00 | 6,04 |
| 25,10 | 6,36 |
| 25,20 | 6,47 |

Schat het equivalentiepunt. (In het evaluatiepunt is de tweede afgeleide nul.)

## Voorbeeld: vrije val van een stalen kogel
Gebaseerd op [bron](https://www.3bscientific.com/medialibrary/experiments/en/UE103030_E.pdf)
Een stalen kogel wordt vanaf verschillende hoogtes losgelaten. Een elektronische timer meet telkens de valtijd.

| Valhoogte (cm) | Valtijd (ms) |
| :--- | :--- |
| 0 | 0 |
| 5 | 104 |
| 10 | 144 |
| 15 | 176 |
| 20 | 204 |
| 25 | 228 |
| 30 | 249 |
| 35 | 270 |
| 40 | 289 |
| 45 | 308 |
| 50 | 324 |
| 55 | 336 |
| 60 | 354 |
| 65 | 369 |

Schat m.b.v. lineaire interpolatie hoe lang de kogel er zou over doen om 43 cm te vallen. 

## Voorbeeld
Gebaseerd op [bron](https://ecampusontario.pressbooks.pub/app/uploads/sites/3611/2023/10/CHEM-1010-Experiment-3-ReportTemplate-Remote-2022.pdf) 

In dit experiment reageert de paarse kleurstof kristalviolet met natriumhydroxide (NaOH). Tijdens de reactie verdwijnt geleidelijk de paarse kleur.
Met een spectrofotometer wordt om de 20 seconden de absorbantie gemeten, een maat voor hoeveel licht de oplossing absorbeert.
De metingen werden volgens het verslag uitgevoerd bij een golflengte van 590 nm en een reactietemperatuur van 19,8 °C.

| Tijd (s) | Absorbantie |
| :--- | :--- |
| 0 | 0,415 |
| 20 | 0,381 |
| 40 | 0,345 |
| 60 | 0,313 |
| 80 | 0,282 |
| 100 | 0,256 |
| 120 | 0,232 |
| 140 | 0,210 |
| 160 | 0,188 |
| 180 | 0,171 |
| 200 | 0,154 |
| 220 | 0,141 |
| 240 | 0,126 |
| 260 | 0,113 |
| 280 | 0,102 |
| 300 | 0,092 |

Welke absorbantie verwacht je na 150 seconden?

## Voorbeeld: lichtintensiteit
Gebaseerd op [bron](https://www.nyserda.ny.gov/-/media/Project/Nyserda/Files/EEWD/Schools/Solar-Lessons-For-Students/SUN-k12-L25-pvinversesquare-fs-1-v1.pdf)

Een onderzoeker meet met een lichtsensor de lichtintensiteit op verschillende afstanden van een lamp.

| Afstand tot de lamp (m) | Lichtintensiteit (W/m²) |
| :--- | :--- |
| 0,4 | 4,5265 |
| 0,5 | 4,4366 |
| 0,6 | 2,7715 |
| 0,7 | 2,2618 |
| 0,8 | 1,7302 |
| 0,9 | 1,3297 |
| 1,0 | 1,0554 |

Hoe groot is de lichtintensiteit op 0,77 m van de lamp? Schat deze waarde met lineaire interpolatie.<br>
