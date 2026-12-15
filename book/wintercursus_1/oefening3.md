````{bronvermelding}

Deze oefening is aangepast de [les van 20 oktober](https://oit.tudelft.nl/CT1000/2025/week_8/session_1/intro.html) van {cite:ts}`CT1000`

````

# Begeleide oefening 3: Krachtenmethode en temperatuursinvloeden

Gegeven is de volgende constructie:

```{figure-start} ./oefening1_data/temp.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:figclass: sticky-margin
```

- $ EI = 320 \, \rm{MNm}^2$
- $ EA \gg EI$
- $\Delta T = 32 \, \degree \rm{C}$
- $\alpha = 10^{-5} \, \degree \rm{C}^{-1}$

```{figure-end}
```

::::{question-multiple-choice}
:variant: single-select
:showanswer:

Is de graad van uitwendige statisch onbepaaldheid gelijk aan de graad inwendige statisch onbepaaldheid?
---
[x] Ja, want de constructie is open
[ ] Nee, want de constructie is gesloten
---

::::

::::{question-short-answer}
:showanswer:

---
M[5]
M[0]
M[5]
^^^
? Splits de constructie in alle vormvaste delen die ten opzichte van elkaar kunnen roteren als je de opleggingen zou weghalen. Teken het vrijlichaamsschema van deze scharnierende delen.

Er zijn {gap} onbekende oplegreacties en {gap} onbekende verbindingskrachten. Dat zijn {gap} onbekende krachten in totaal.
---

::::

::::{uitwerking}

```{figure} oefening1_data/stat_onbepaaldheid.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
```

::::

::::{question-short-answer}
:showanswer:

---
M[3]
^^^
? Tel het evenwichtsvergelijkingen: 3 evenwichtsvergelijkingen per vormvaste deel van de constructie

Er zijn {gap} evenwichtsvergelijkingen
---

::::

::::{question-short-answer}
:showanswer:

---
M[2]
^^^
? De graad van statisch onbepaaldheid is het aantal oplegreacties + verbindingskrachten - aantal evenwichtsvergelijkingen

De constructie is {gap}ste/de graads uitwendig statisch onbepaald
---

::::

::::{question-multiple-choice}
:variant: multiple-select
:showanswer:
:columns: 1 2 3 3

Welke van de volgende is wel een optie om de constructie statisch bepaald te maken als je de constructie op wilt lossen? Sluit ook de gevallen uit waarvoor geen vergeet-me-nietjes zijn of de verplaatsingen relatief complex zijn.
---
[ ]
```{figure} ./oefening1_data/variant1.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Deze constructie is geen geldig statisch bepaald systeem want het is een mechanisme geworden.
[ ]
```{figure} ./oefening1_data/variant2.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Deze constructie is geen geldig statisch bepaald systeem om de constructie op te lossen met de krachtenmethode, want hoewel de constructie tweedegraads statisch onbepaald is zijn er zelfs drie statisch onbepaalde krachten toegevoegd. Daarmee is deze constructie sowieso een mechanisme geworden.
[x]
```{figure} ./oefening1_data/variant3.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
[ ]
```{figure} ./oefening1_data/variant4.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Deze constructie is een geldig statisch bepaald systeem om de constructie op te lossen met de krachtenmethode. Het is alleen geen hele handige constructie omdat we geen vergeet-me-nietjes hebben die de vervormingen van deze constructie beschrijven.
[ ]
```{figure} ./oefening1_data/variant5.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Deze constructie is een geldig statisch bepaald systeem om de constructie op te lossen met de krachtenmethode. Het is alleen geen hele handige constructie omdat we geen vergeet-me-nietjes hebben die de vervormingen van deze constructie beschrijven.
[x]
```{figure} ./oefening1_data/variant6.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
[x]
```{figure} ./oefening1_data/variant7.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
---

::::

Er wordt gekozen voor de volgende statisch bepaalde constructie:

```{figure-start} oefening1_data/stat_bepaald_temp.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:figclass: sticky-margin
```

- $ EI = 320 \, \rm{MNm}^2$
- $ EA \gg EI$
- $\Delta T = 32 \, \degree \rm{C}$
- $\alpha = 10^{-5} \, \degree \rm{C}^{-1}$

```{figure-end}
```

::::{question-multiple-choice}
:variant: single-select
:showanswer:
:columns: 1 2 2 2

Gegeven vier krommingsdiagrammen ten gevolge van temperatuursinvloeden.

Wat is de correcte kromming ten gevolge van de temperatuursinvloed in de statisch bepaalde constructie?
---
[x]
```{figure} ./oefening1_data/optie1.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Correct, hoewel de invloed van de extensie nog wel ontbreekt (die is niet zichtbaar in het krommingsdiagram)
[ ] 
```{figure} ./oefening1_data/optie2.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> Welke kant wordt warmer? Zet het materiaal dan uit of krimpt het? Welke krommingsrichting heeft dat tot gevolg?
[ ] 
```{figure} ./oefening1_data/optie3.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> De temperatuursinvloed is constant.
[ ] 
```{figure} ./oefening1_data/optie4.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:class: no-zoomies
```
> De temperatuursinvloed is constant.
---

::::

::::{question-short-answer}
:showanswer:

---
M[0.0016]
^^^
?
Wat is de kromming ten gevolge van de temperatuurverandering?

- $\kappa^{\rm{T}} = $ {gap} $\rm{m}^{-1}$

---
::::

::::{uitwerking}

$$\kappa^{\rm{T}} = \alpha \cfrac{\Delta T}{h} = 10^{-5} \cdot \cfrac{32}{0.2} = 0.0016 \, \rm{(1/m)}$$

::::

```{hide-sticky-margin}
```

Gekozen wordt voor de volgende statisch bepaalde constructie met een kinematisch equivalente belasting om de temperatuursinvloeden van buiging te modelleren:

```{figure-start} oefening1_data/kinem.svg
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:figclass: sticky-margin
```

- $ EI = 320 \, \rm{MNm}^2$
- $ EA \gg EI$

```{figure-end}
```

De zakking en rotatie van $\rm{C}$ zijn berekend:

$$
\begin{align*}
w_{\rm{C}} &= \cfrac{(111.6 - A_{\rm{v}}) \cdot 5^3}{3 \cdot 320000} + \cfrac{(446.4 - 4 \cdot A_{\rm{h}}) \cdot 5^2}{2 \cdot 320000} + \cfrac{512 \cdot 5^2}{2 \cdot 320000} \\
w_{\rm{C}} &=-\cfrac{A_{\rm{h}}}{6400} - \cfrac{A_{\rm{v}}}{7680} + \cfrac{1663}{32000} \left(↓\right)\\
\varphi_{\rm{C}} &= \cfrac{(111.6 - A_{\rm{v}}) \cdot 5^2}{2 \cdot 320000} + \cfrac{(446.4 - 4 \cdot A_{\rm{h}}) \cdot 5}{320000} + \cfrac{512 \cdot 5}{320000} \\
\varphi_{\rm{C}} &= -\cfrac{A_{\rm{h}}}{16000} - \cfrac{A_{\rm{v}}}{25600} + \cfrac{6187}{320000} \left( ↺ \right)
\end{align*}
$$

::::{question-short-answer}
:showanswer:

---
MRPE[-1/6400;0.025;5]
MRPE[-256003/12000;0.025;5]
MRPE[6123/80000;0.025;5]
MRPE[-1/7680;0.025;5]
MRPE[-1/6400;0.025;5]
MRPE[1663/32000;0.025;5]
^^^
? Bepaal de $w_{\rm{A,h}}$ en $w_{\rm{A}}^{\rm{v}}$ als functie van $A_{\rm{v}}$ en $A_{\rm{h}}$, met $A_{\rm{v}}$ en $A_{\rm{h}}$ in $\rm{kN}$ en $w$ in $\rm{m}$.

- $w_{\rm{A,h}} \left( A_{\rm{v}}, A_{\rm{h}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{v}} + $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{h}} + $ {gap} $\left(\rm{in} \, \rm{rad}\right)$
- $w_{\rm{A,v}} \left( A_{\rm{v}}, A_{\rm{h}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{v}} + $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{h}} + $ {gap} $\left(\rm{in} \, \rm{rad}\right)$

---

::::

::::{question-short-answer}
:showanswer:

---
MAP[400]
MAP[0]
^^^
? Los de vormveranderingsvoorwaardes op om $A_{\rm{v}}$ en $A_{\rm{h}}$ te vinden.

- $A_{\rm{v}} \approx $ {gap} $\rm{kN}$
- $A_{\rm{h}} \approx $ {gap} $\rm{kN}$

---

::::
