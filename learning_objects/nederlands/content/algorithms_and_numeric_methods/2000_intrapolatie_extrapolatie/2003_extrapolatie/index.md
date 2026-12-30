---
hruid: anm_2003
version: 1
language: nl
title: "Lineaire extrapolatie"
description: "Uitleg over lineaire extrapolatie"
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

# Lineaire extrapolatie

Lineaire extrapolatie kan interessant zijn als je een voorspelling wil maken naar de toekomst toe bijvoorbeeld van hoe eem bepaalde trend zal evolueren, op voorwaarde dat de trend een lineair verloop kent en je er redelijk zeker van kan zijn dat die lineariteit zal aanhouden.

Ik verwijs hierbij graag naar [dit leerpad](https://dwengo.org/learning-path.html?hruid=maths_lineaireregressie&language=nl&te=true&source_page=%2Fmath_with_python%2F&source_title=%20Python%20in%20de%20Wiskundeles#pn_inleiding_lineaireregressie;nl;3) waarin tal van voorbeelden staan over lineaire regressie.


<img width="461" height="295" alt="extrapolating_xkcd" src="https://github.com/user-attachments/assets/5dfa8e99-e151-483e-a6a0-124082f70b03" />
<br>
[Bron](https://xkcd.com/605/) (CC BY-NC 2.5)

De volgende voorbeelden gaan over fenomenen die voldoen aan een fysische wetmatigheid en waarbij andere parameters niet gewijzigd worden. 

## Voorbeeld: wet van Ohm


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

Hoe groot is de lichtintensiteit op 1,5 m van de lamp? Schat deze waarde met extrapolatie.<br>
(Omdat er geen lineair verband is tussen de grootheden, is lineaire extrapolatie hier geen goed idee.  Je zal moeten werken met een machtsfunctie. Intensity = 1.15*distance^-1.686.)

## Voorbeeld: afkoelingswet van Newton
