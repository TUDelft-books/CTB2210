````{margin}
```{attributiongrey} Bronvermelding
:class: attribution

Deze oefening is aangepast de [les van 19 oktober](https://oit.tudelft.nl/CT1000/2025/week_7/session_1/intro.html) van {cite:ts}`CT1000`


```
````

# Begeleide oefening 1: Krachtenmethode

Gegeven is de volgende constructie:

```{figure} ./lesoefening1_data/constructie.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:figclass: sticky-margin
```

::::{question} Opgave
:type: multiple-choice
:variant: single-select
:admonition:
:class: exercise
:nocaption:
:showanswer:

Is de graad van uitwendige statisch onbepaaldheid gelijk aan de graad inwendige statisch onbepaaldheid?
---
[x] Ja, want de constructie is open
[ ] Ja, want de constructie bevat een scharnier
> Het wel of niet hebben van scharnieren beïnvloedt niet het verschil tussen uitwendige en inwendige statisch onbepaaldheid
[ ] Nee, want de constructie is gesloten
> De constructie is open
[ ] Nee, want de constructie bevat een scharnier
> Het wel of niet hebben van scharnieren beïnvloedt niet het verschil tussen uitwendige en inwendige statisch onbepaaldheid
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
M[5]
M[2]
M[7]
^^^
? Splits de constructie in alle vormvaste delen die ten opzichte van elkaar kunnen roteren als je de opleggingen zou weghalen. Teken het vrijlichaamsschema van deze scharnierende delen. Houd geen rekening met reductie van het aantal onbekenden en evenwichtsvergelijkingen van pendelstaven.

Er zijn {gap} onbekende oplegreacties en {gap} onbekende verbindingskrachten. Dat zijn {gap} onbekende krachten in totaal.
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
M[6]
^^^
? Tel het evenwichtsvergelijkingen: 3 evenwichtsvergelijkingen per vormvaste deel van de constructie

Er zijn {gap} evenwichtsvergelijkingen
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
M[1]
^^^
? De graad van statisch onbepaaldheid is het aantal oplegreacties + verbindingskrachten - aantal evenwichtsvergelijkingen

De constructie is {gap}ste/de graads uitwendig statisch onbepaald
---

::::

::::{question} Opgave
:variant: multiple-select
:admonition:
:class: exercise
:nocaption:
:showanswer:
:columns: 1 2 3 3

Welke van de volgende is geen optie om de constructie statisch bepaald te maken als je de constructie op wilt lossen? Sluit ook de gevallen uit waarvoor geen vergeet-me-nietjes zijn of de verplaatsingen relatief complex zijn.
---
[ ]
```{figure} ./lesoefening1_data/optie1.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
> Dit is een statisch bepaalde constructie
[x] 
```{figure} ./lesoefening1_data/optie2.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
[ ] 
```{figure} ./lesoefening1_data/optie3.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
> Dit is een statisch bepaalde constructie
[x] 
```{figure} ./lesoefening1_data/optie4.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
[x] 
```{figure} ./lesoefening1_data/optie5.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
[ ] 
```{figure} ./lesoefening1_data/optie6.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
> Dit is een statisch bepaalde constructie
[ ] 
```{figure} ./lesoefening1_data/optie7.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
> Dit is een statisch bepaalde constructie
[x] 
```{figure} ./lesoefening1_data/optie8.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:class: no-zoomies
```
---

::::

```{hide-sticky-margin}
```

## Krachtenmethode

Er wordt gekozen voor het volgende statisch bepaalde systeem:

```{figure-start} ./lesoefening1_data/statisch_onbepaald_krachtenmethode.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
:figclass: sticky-margin
```

- $EA = 1250 \, \rm{kN}$
- $EI = 42 \, \rm{MNm^2}$

```{figure-end}
```

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
M[0.0005]
M[-0.018]
M[-0.004]
M[0]
^^^
? Bepaal de $w_{\rm{C}}^{\rm{BC}}$ en $w_{\rm{C}}^{\rm{CD}}$ als functie van $N_{\rm{CD}}$, met $N_{\rm{CD}}$ in $\rm{kN}$ en $w$ in $\rm{m}$.

- $w_{\rm{C}}^{\rm{BC}} \left( N_{\rm{CD}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{m}}{\rm{kN}}\right) \cdot N_{\rm{CD}} + $ {gap} $\left(\rm{in} \, \rm{rad}\right)$
- $w_{\rm{C}}^{\rm{CD}} \left( N_{\rm{CD}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{m}}{\rm{kN}}\right) \cdot N_{\rm{CD}} + $ {gap} $\left(\rm{in} \, \rm{rad}\right)$

---

::::

:::::::{admonition} Uitwerking
:class: solution, dropdown

Het moment in $\rm{B}$ kan worden gevonden met behulp van evenwicht:

```{figure} lesoefening1_data/MB.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
```

$$
\sum \left. T \right|_{\rm{B}}^{\rm{BC}} = 0 \to M_{\rm{B}} = 3 \cdot N_{\rm{CD}}
$$

Met vergeet-me-nietjes kan de rotatie van $\rm{B}$ worden gevonden:

```{figure} lesoefening1_data/AB.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
```

$$
\varphi_{\rm{B}} = \cfrac{94.5 \cdot 4^3}{24 \cdot 42000} - \cfrac{N_{\rm{CD}} \cdot 3 \cdot 4}{3 \cdot 42000} = \cfrac{3}{500} - \cfrac{N_{\rm{CD}}}{10500} \approx 0.006 - 9.52 \cdot 10^{-5} \cdot N_{\rm{CD}}
$$

De verplaatsing van $\rm{C}$ kan worden gevonden door de rotatie van $\rm{B}$ over de lengte van ligger $\rm{BC}$ door te trekken en daar nog extra doorbuiging door een vergeet-me-nietje bij op te tellen:

```{figure} lesoefening1_data/BCw.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
```

$$
w_{\rm{C}}^{\rm{BC}} = -\varphi_{\rm{B}} \cdot 3 + \cfrac{N_{\rm{CD}} \cdot 3^3}{3 \cdot 42000} = \cfrac{-9}{500} + \cfrac{1}{3500} \cdot N_{\rm{CD}} + \cfrac{3}{14000} \cdot N_{\rm{CD}} = -0.018 + 5 \cdot 10^{-4} \cdot N_{\rm{CD}}
$$

Voor het andere deel kan de verplaatsing van $\rm{C}$ worden gevonden met behulp van de relaties voor een staaf onder trek:

```{figure} lesoefening1_data/CD.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/verplaatsingenmethode_2
:number:
```

$$
w_{\rm{C}}^{\rm{CD}} = -\cfrac{N_{\rm{CD}} \cdot 5}{1250} = -{1}{250} \cdot N_{\rm{CD}} = 0.004 \cdot N_{\rm{CD}}
$$

:::::::

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
:showanswer:

---
M[4]
^^^
? Los de vormveranderingsvoorwaarde op om $N_{\rm{BC}}$ te vinden.

$N_{\rm{BC}}= $ {gap} $\rm{kN}$

---

::::

:::::::{admonition} Uitwerking
:class: solution, dropdown

$$
\begin{align*}
w_{\rm{C}}^{\rm{BC}} \left( N_{\rm{CD}} \right) &= w_{\rm{C}}^{\rm{CD}} \left( N_{\rm{CD}} \right) \\
-0.018 + 5 \cdot 10^{-4} \cdot N_{\rm{CD}} &= -0.004 \cdot N_{\rm{CD}} \\
 N_{\rm{CD}} &= 4 \, \rm{kN}
\end{align*}
$$

:::::::
