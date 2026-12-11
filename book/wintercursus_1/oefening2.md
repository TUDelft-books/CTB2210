````{margin}
```{attributiongrey} Bronvermelding
:class: attribution

Deze oefening is aangepast de [les van 20 oktober](https://oit.tudelft.nl/CT1000/2025/week_8/session_1/intro.html) van {cite:ts}`CT1000`

```
````

# Begeleide oefening 2: Verplaatsingenmethode en stijfheidsinvloeden

Gegeven is de volgende constructie:

```{figure-start} ./oefening1_data/temp_infl.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
```

- $EI = 320 \, \rm{MNm}^2$
- $EA \gg EI$

```{figure-end}
```

## Vermenigvuldigingsfactor

Voor de toepassing van de vermenigvuldigingsfactor gebruiken we de verplaatsingenmethode met vrijheidsgraden, andere opties zijn ook mogelijk:

```{figure} ./oefening1_data/phi_C.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:figclass: sticky-margin
```

::::{question} Opgave
:variant: multiple-select
:admonition:
:class: exercise
:nocaption:
:showanswer:
:columns: 1 2 3 3

Welke van de volgende vergeet-me-nietjes zijn er nodig om de construtie op te lossen met de verplaatsingenmethode?
---
[ ]
```{figure} ./lesoefening1_data/vmn-1.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
> Punt $\rm{C}$ blijft op z'n plek, dus kan gezien worden als oplegging
[ ]
```{figure} ./lesoefening1_data/vmn-2.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
> Punt $\rm{C}$ blijft op z'n plek, dus kan gezien worden als oplegging
[x]
```{figure} ./lesoefening1_data/vmn-3.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
[x]
```{figure} ./lesoefening1_data/vmn-4.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
[ ]
```{figure} ./lesoefening1_data/vmn-5.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
> Punt $\rm{C}$ blijft op z'n plek, dus zal ook niet dwars op de assen verplaatsen
[ ]
```{figure} ./lesoefening1_data/vmn-6.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_vrijheidsgraden
:number:
:class: no-zoomies
```
> Punt $\rm{C}$ blijft op z'n plek, dus zal ook niet dwars op de assen verplaatsen

---

::::

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
M[240000]
M[0]
M[256000]
M[0]
^^^
? Bepaal $M_{\rm{C}}^{\rm{AC}}$ en $M_{\rm{C}}^{\rm{BC}}$ als functie $\varphi_{\rm{C}}$ en $n$ met $\varphi_{\rm{C}}$ in $\rm{rad}$ en de momenten in $\rm{kNm}$.

- $M_{\rm{C}}^{\rm{AC}} \left( \varphi_{\rm{C}}, n \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kNm}}\right) \cdot n \cdot \varphi_{\rm{C}} + $ {gap} $ \left(\rm{in} \, \rm{kNm}\right) \cdot n$
- $M_{\rm{C}}^{\rm{BC}} \left( \varphi_{\rm{C}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot \varphi_{\rm{C}} + $ {gap} $\left(\rm{in} \, \rm{kNm}\right)$

---

::::

::::{admonition} Uitwerking
:class: solution, dropdown

Voor $\rm{AC}$ kan een statisch bepaald vergeet-me-nietje worden toegepast

```{figure-start} oefening1_data/AC.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
```
:::{div}
$EI_{\rm{AC}} =n \cdot 320 \, \rm{MNm}^2$
:::
```{figure-end}
```

$$\varphi_{\rm{C}} = \cfrac{M_{\rm{AC}} \cdot 4}{3 \cdot n \cdot 320000} \to M_{\rm{AC}} = 240000 \cdot n \cdot \varphi_{\rm{C}}$$

Voor $\rm{BC}$ kan een statisch onbepaald vergeet-me-nietje worden toegepast:

```{figure-start} oefening1_data/BC.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
```
:::{div}
$EI_{\rm{AC}} = 320 \, \rm{MNm}^2$
:::
```{figure-end}
```

$$\varphi_{\rm{C}} = \cfrac{M_{\rm{AC}} \cdot 5}{4 \cdot 320000} \to M_{\rm{AC}} = 256000 \varphi_{\rm{C}}$$

::::

:::::{exercise}
:nonumber: true

Los $\varphi_{\rm{C}}$ op als functie van $n$.

```{h5p} https://tudelft.h5p.com/content/1292772355640589157/embed
```

:::::

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
MAPE[538;0.5;3]
MAPE[573;0.5;3]
^^^
? Bepaal $\varphi_{\rm{C}}$ als functie van $n$ met $\varphi_{\rm{C}}$ in $\rm{rad}$.

$\varphi_{\rm{C}} \left( n \right) \approx 1 / ( $ {gap} $ \cdot n + $ {gap} $)$

---

::::

::::{admonition} Uitwerking
:class: solution, dropdown

$\varphi_{\rm{C}}$ kan bepaald worden aan de hand van het vrijlichaamsschema van $\rm{DC}$:

```{figure} oefening1_data/Meven.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
```

$$
\sum \left. T \right|_{\rm{C}}^{\rm{DC}} = 0 \to \varphi_{\rm{C}} = \cfrac{279}{10000 \cdot \left( 15 \cdot n + 16 \right)}
$$

::::

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
M[4000]
M[7.44]
M[0]
^^^
? Bepaal $w_{\rm{D}}$ als functie van $n$ met $\varphi_{\rm{C}}$ in $\rm{rad}$ en $w_{\rm{D}}$ in $\rm{mm}$.

$w_{\rm{D}} \left( n \right) = \varphi_{\rm{C}} \left( n \right) \cdot $ {gap} $ + $ {gap} $ + $ {gap} $ \cdot n$

---

::::

::::{admonition} Uitwerking
:class: solution, dropdown

De verplaatsing van $\rm{D}$ kan worden bepaald door de rotatie van $\varphi_{\rm{C}}$ over ligger $\rm{CD}$ te verlengen en de verticale verplaatsing door de belasting erbij op te tellen:

```{figure-start} oefening1_data/CD.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
```
:::{div}
$EI = 320 \, \rm{MNm}^2$
:::
```{figure-end}
```

$$
\begin{align*}
w_{\rm{D}} &= \varphi_{\rm{C}} \cdot 4 + \cfrac{111.6 \cdot 4^3}{3 \cdot 320000} \\
w_{\rm{D}} & = \cfrac{93}{12500} + \cfrac{279}{2500 \cdot \left( 15 \cdot n + 16 \right)} \\
w_{\rm{D}} & = 0.00744 + \cfrac{0.1116}{15 \cdot n + 16}
\end{align*}
$$

::::

::::{question} Opgave
:type: no-input
:admonition:
:class: exercise
:nocaption:
:showanswer:

Teken $w_{\rm{D}}$ als functie van $n$ voor $n$ variërend van 0 tot $\infty$.
---
=

```{figure} oefening1_data/plot.svg
:align: center
:source: https://github.com/TUDelft-books/CT1000/blob/2025/book/week_8/session_1/intro_data/berekeningen.py
:number:
```

---

::::

## Extreme gevallen

Voor het analyseren van de extreme gevallen analyseren we eerst de constructie zonder de methode voor de statisch onbepaaldheid direct toe te passen.

::::{question} Opgave
:variant: single-select
:admonition:
:class: exercise
:nocaption:
:showanswer:
:columns: 1 2 2 2

Gegeven zijn 6 varianten van de constructie. Welke van de varianten is een geldige optie voor $n \to 0$?
---
[ ]
```{figure-start} ./oefening1_data/stat_1.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-1
```
- $EI = 320 \, \rm{MNm}^2$
- $EA \gg EI$
```{figure-end}
```
[ ]
```{figure-start} ./oefening1_data/stat_2.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-2
```
- $EI = 320 \, \rm{MNm}^2$
- $EA \gg EI$
```{figure-end}
```
> $\rm{AC}$ levert nog steeds weerstand tegen rotatie
[ ]
```{figure-start} ./oefening1_data/stat_3.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-3
```
$EI = 320 \, \rm{MNm}^2$
```{figure-end}
```
[ ]
```{figure-start} ./oefening1_data/stat_4.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-4
```
$EI = 320 \, \rm{MNm}^2$
```{figure-end}
```
[x]
```{figure-start} ./oefening1_data/stat_5.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-5
```
$EI = 320 \, \rm{MNm}^2$
```{figure-end}
```
[ ]
```{figure-start} ./oefening1_data/stat_6.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
:name: stat-6
```
$EI = 320 \, \rm{MNm}^2$
```{figure-end}
```
---

::::

::::{question} Opgave
:variant: single-select
:admonition:
:class: exercise
:nocaption:
:showanswer:
:columns: 1 2 2 2

Gegeven zijn 6 varianten van de constructie. Welke van de varianten is een geldige optie voor $n \to \infty$?
---
[ ]
:::{fetch} {ref}`stat-1`
:::
[ ]
:::{fetch} {ref}`stat-2`
:::
[x]
:::{fetch} {ref}`stat-3`
:::
[ ]
:::{fetch} {ref}`stat-4`
:::
[ ]
:::{fetch} {ref}`stat-5`
:::
[ ]
:::{fetch} {ref}`stat-6`
:::
---

::::

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
M[7.44]
MAPE[\cfrac{279}{160000};0.025;3]
MAPE[14.415;0.025;1]
^^^
? Bepaal $w_{\rm{D}}$ voor de extreme gevallen.
Bepaal $M_{\rm{C}}^{\rm{AC}}$ en $M_{\rm{C}}^{\rm{BC}}$ als functie $\varphi_{\rm{C}}$ en $n$ met $\varphi_{\rm{C}}$ in $\rm{rad}$ en de momenten in $\rm{kNm}$.

- $w_{\rm{D}} \left( n \to \infty \right) = $ {gap} $ \, \rm{mm}$
- $\varphi_{\rm{C}} \left( n \to 0 \right) = $ {gap} $ \, \rm{rad}$
- $w_{\rm{D}} \left( n \to 0 \right) = $ {gap} $\, \rm{mm}$

---

::::

::::{admonition} Uitwerking
:class: solution, dropdown

Met een vergeet-me-nietje geeft $n \to \infty$ dit:

$$
\begin{align*}
w_{\rm{D}} &= \cfrac{111.6 \cdot 4^3}{3 \cdot 320000} \\
w_{\rm{D}} & = \cfrac{279}{2500 \cdot \left( 15 \cdot n + 16 \right)} \\
w_{\rm{D}} & = 0.00744
\end{align*}
$$

Dit kan ook worden afgeleid door de limiet te nemen van de eerder gevonden $w_{\rm{D}}$ als functie van $n$:

$$
\begin{align*}
\lim_{n \to \infty} w_{\rm{D}} &= \lim_{n \to \infty} \left( 0.00744 + \cfrac{0.1116}{15 \cdot n + 16} \right) \\
\lim_{n \to \infty} w_{\rm{D}}&= 0.00744 + 0 \\
\lim_{n \to \infty} w_{\rm{D}}&= 0.00744
\end{align*}
$$

Voor $n \to 0$, dit is een statisch bepaalde structuur welke kan worden opgelost met een methode naar keuze. Dit leidt tot:

$$
w_{\rm{D}} = 0.0144
$$

Dit kan ook worden afgeleid door de limiet te nemen van de eerder gevonden $w_{\rm{D}}$ als functie van $n$:

$$
\begin{align*}
\lim_{n \to 0} w_{\rm{D}} &= \lim_{n \to 0} \left( 0.00744 + \cfrac{0.1116}{15 \cdot n + 16} \right) \\
\lim_{n \to 0} w_{\rm{D}}&= 0.00744 + \cfrac{0.1116}{16} \\
\lim_{n \to 0} w_{\rm{D}}&= 0.0144
\end{align*}
$$

::::
