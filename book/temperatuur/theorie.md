# Instructie

Elementen verlengen onder uniforme belasting met een extra rek van $\epsilon^{\rm{T}} = \alpha \ \Delta T$, waarbij $\alpha$ de lineaire uitzettingscoëfficiënt is. Wanneer een temperatuurverandering over de hoogte van een element optreedt, verlengen de vezels individueel, wat leidt tot buiging van elementen met een extra kromming van $\kappa^{\rm{T}} = \alpha \ \cfrac{\Delta T}{h}$, waarbij $h$ de hoogte van het element is. In statisch bepaalde constructies leidt dit tot extra spanningsloze rekken (en dus vervormingen) zonder invloed op de krachtverdeling, omdat de krachtverdeling onafhankelijk is van de vervormingen.

De vervorming kan worden gevonden door de spanningsloze rekken te integreren met behulp van de differentiaalvergelijkingen. Er verandert daarbij niks aan de aanpak zoals die voor statisch bepaalde constructies is toegepast.

Alternatief kan een equivalente belasting worden gebruikt die tot dezelfde kromming leidt, zodat de vergeet-me-nietjes toegepast kunnen worden. Dit vereist een kinematisch equivalente belasting die geen invloed heeft op reactiekrachten en interne krachten:

```{figure} ./theorie_data/kin_eq_load_SB.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/temperatuur
:number:
```

In statisch onbepaalde constructies zijn de vervorming en krachtverdeling gekoppeld, wat leidt tot reactiekrachten en interne spanningen door de (tegengehouden) vervormingen als gevolg van de temperatuurverandering. Deze krachten kunnen opnieuw worden gevonden door de rekken (zowel de spanningsveroorzakende rekken als spanningsloze temperatuurrekken) te integreren met behulp van de differentiaalvergelijkingen. Alternatief kan een kinematisch equivalente belasting, zoals bij statisch bepaalde constructies, worden toegepast in combinatie met de krachtmethode: de verplaatsingen door temperatuur worden meegenomen in de vormveranderingsvoorwaarden.

```{figure} ./theorie_data/kin_eq_load_SO.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/temperatuur
:number:
```

De temperatuursinvloeden kunnen worden meegenomen in de krachtenmethode met de volgende stappen, waarbij stappen 1 en 4 zijn toegevoegd aan de standaard krachtenmethode:

::::::{prf:algorithm} Temperatuursinvloeden en krachtenmethode
:nonumber: true
:label: krachtenmethode_temperatuur

1. **Bepaal de kromming en rek als gevolg van de temperatuursinvloed los van alle opleggingen.**
2. Bepaal de graad van statische bepaaldheid.
3. Transformeer de constructie in een statisch bepaald systeem door opleggingen weg te nemen, de constructie te splitsen bij pendelstaven of scharnieren toe te voegen.
4. **Stel kinematisch equivalente belastingen op die dezelfde vervorming veroorzaken als de temperatuursinvloed.**
5. Los de verplaatsing op in termen van de onbekende onbepaalde krachten.
6. Gebruik je vervormingsvoorwaarden om de statisch onbepaalde krachten op te lossen.

::::::

De toepassing van temperatuursinvloeden op een statisch onbepaalde constructie wordt in een voorbeeld getoond met de krachtenmethode.


````{margin}
```{attributiongrey} Bronvermelding
:class: attribution

Deze oefening is aangepast van de [les van 18 oktober van het vak CTS1000](https://oit.tudelft.nl/CT1000/2024/week_7/session_3/intro.html) van {cite:ts}`CT1000_2024`

```
````


::::::{prf:example}
:nonumber: true
:label: temp_0

```{figure-start} ./theorie_data/structure2.svg
---
align: center
figclass: sticky-margin
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
number:
---

```

- $EI = 6 \ \rm{MNm^2}$
- $EA \gg EI$
- $\Delta T = 20 \ ^{\circ} \rm{C}$
- $h = 0.2 \ \rm{m}$
- $\alpha = 10^{-5} \ ^{\circ} \rm{C}^{-1}$

```{figure-end}
```

Het temperatuurverschil over de hoogte van de balk geeft de kromming $\kappa^{\rm{T}} = 10^{-3} \ \rm{m}^{-1}$ over de gehele lengte van de balk:

```{figure} ./theorie_data/curv_sun.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
:number:
```

Om de kinematisch equivalente kracht te vinden moeten we de constructie eerst statisch bepaald maken. Dit is een eerstegraads statisch onbepaalde constructie, dus we moeten de constructie op één plek aanpassen. Dat kan bijvoorbeeld met het volgende statisch bepaalde systeem:

```{figure-start} ./theorie_data/structure_deter2.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
:number:
```

- $EI = 6 \ \rm{MNm^2}$
- $EA \gg EI$
- $\Delta T = 20 \ ^{\circ} \rm{C}$
- $h = 0.2 \ \rm{m}$
- $\alpha = 10^{-5} \ ^{\circ} \rm{C}^{-1}$

```{figure-end}
```

Voor dit systeem krijgen we met een koppel (↻) op het uiteinde van de balk dezelfde vorm van de krommingslijn. De waarde van dat koppel moet $M = \kappa \cdot EI = 6 \ \rm{kNm}$ zijn voor dezelfde kromming. Dat geeft het volgende statisch bepaalde systeem:

```{figure-start} ./theorie_data/structure_deter3.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
:number:
:figclass: sticky-margin
```

- $EI = 6 \ \rm{MNm^2}$
- $EA \gg EI$

```{figure-end}
```

Nu kunnen we verder met de krachtenmethode zoals we die gewend zijn. De verplaatsingen van de krachten kunnen we eerst schetsen:

:::::{grid}
:class-container: center-grid

::::{grid-item}
:columns: auto

```{figure} ./theorie_data/verplaats_1.svg
:align: center
:number:
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
```

::::

::::{grid-item}
:columns: auto

```{figure} ./theorie_data/verplaats_2.svg
:align: center
:number:
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
```
::::

:::::


De verplaatsing van $\rm{B}$ kan gevonden worden met vergeet-me-nietjes:

$$
\begin{align*}
w_{\rm{B}} &= 0 \\
- \cfrac{6 \cdot 6 ^2}{2 \cdot 6000} + \cfrac{B_{\rm{v}} \cdot 6^3}{3 \cdot 6000}&= 0 \\
-0.018 + \cfrac{3}{250}B_{\rm{v}} &= 0 \\
B_{\rm{v}} &= 1.5 \ \rm{kN}
\end{align*}$$

De momentenlijn en verplaatsingen kunnen nu gevonden worden. Voor de momentenlijn dient de kinematisch equivalente belasting van $6 \ \rm{kNm}$ niet te worden meegenomen, maar voor de verplaatsingen wel. Dit geeft:

:::::{grid}
:class-container: center-grid

::::{grid-item}
:columns: auto

```{figure} theorie_data/M-line.svg
:align: center
:number:
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
```

::::

::::{grid-item}
:columns: auto

```{figure} theorie_data/disp_total.svg
:align: center
:number:
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid
```
::::

:::::

::::::

## Afleiding en meer voorbeelden
In hoofdstuk 4.12 van het boek Mechanica: spanningen, vervormingen en verplaatsingen {cite:p}`Hartsuijker2013` wordt de afleiding van temperatuursinvloeden behandeld. In hoofdstuk 6.2.1 van het boek Mechanica, Statisch onbepaalde constructies en bezwijkanalyse {cite:p}`Hartsuijker2016` is deze versimpeld herhaald voor statisch bepaalde constucties. De aanpak met de momentenvlakstelling wordt niet behandeld in dit vak. Daarnaast worden de standaardgevallen voor een ligger op twee steunpunten en een ingeklemde ligger niet gebruikt. In hoofdstuk 6.2.2 worden statisch onbepaalde constructies behandeld. Ook hier geldt dat de momentenvlakstelling geen onderdeel is van dit vak

## Zelfde instructies in collegevorm

Dit onderwerp is [in les 12](https://collegerama.tudelft.nl/Mediasite/Channel/public-ceg-ctb2210/watch/319e6b623c2e48a4be53ba74023ab4901d?sortBy=most-recent) gepresenteerd van 0:04:25 tot 0:33:00.

## Extra opgaves

````{margin}
```{attributiongrey} Bronvermelding
:class: attribution

De opgaves zijn geen onderdeel van de CC BY licentie van dit boek. Op deze opgaves zijn alle rechten voorbehouden of geldt de licentie zoals genoemd op de betreffende websites.

```
````

- Opgaves 6.25 - 6.30, 3.32 - 6.39, 6.41 - 6.43 in hoofdstuk 6.3 van het boek Mechanica, Statisch onbepaalde constructies en bezwijkanalyse {cite:p}`Hartsuijker2016`. Er zijn helaas geen antwoorden beschikbaar.
- Vraagstuk 1 van [het tentamen van constructiemechanica 3 in 2012](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/Opgaven_Jan2012.pdf). De uitwerkingen zijn [hier](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/Uitwerkingen_Jan2012.pdf) beschikbaar {cite:p}`Exam_jan_2012`.
- Onderdeel 3 van vraagstuk 1 van [het tentamen van constructiemechanica 3 in 2013](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/Opgaven_Jan_2013.pdf). De uitwerkingen zijn [hier](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/Uitwerkingen_Jan2013.pdf) beschikbaar {cite:p}`Exam_jan_2013`.
- Opgave 1 van [de herkansing van constructiemechanica 3 in 2018](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3april_2018_tentamenopgaven.pdf). De uitwerkingen zijn [hier](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3_2018_05_18_Uitwerkingen.pdf) beschikbaar {cite:p}`Resit_2018`.
- Opgave 1 van [het tentamen van constructiemechanica 3 in 2019](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3_januari2019_tentamenopgaven.pdf). De uitwerkingen zijn [hier](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3_januari2019_uitwerkingen.pdf) beschikbaar {cite:p}`Exam_2019`.
- Opgave 2 van [het tentamen van constructiemechanica 3 in 2025](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3_29januari_2025_tentamenopgaven.pdf). De uitwerkingen zijn [hier](https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/raw/refs/heads/main/old_exams_CM3/CM3_29januari2025_uitwerkingen.pdf) beschikbaar {cite:p}`Exam_2025`.
- Exam assignment 1 van statisch onbepaalde constructies van [het tentamen van Structural Mechanics in 2025](https://oit.tudelft.nl/CT1000/2025/week_10/session/intro.html#exam-assignment). De uitwerkingen zijn op dezelfde pagina beschikbaar {cite:p}`CT1000`.
- Vraag 3 van exam assignment 2 van statisch onbepaalde constructies van [Structural Mechanics in 2026](https://oit.tudelft.nl/CT1000/2026/week_15/session_1/intro.html#exam-assignment-2-statically-indeterminate-structures). De uitwerkingen zijn op dezelfde pagina beschikbaar {cite:p}`CT1000_2026`.
