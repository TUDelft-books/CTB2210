````{margin}
```{attributiongrey} Bronvermelding
:class: attribution

Deze oefening is aangepast de [les van 20 oktober](https://oit.tudelft.nl/CT1000/2025/week_8/session_1/intro.html) van {cite:ts}`CT1000`


```
````

# Begeleide oefening 2: Temperatuursinvloeden

Gegeven is de volgende constructie:

```{figure-start} ./oefening1_data/temp.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:figclass: sticky-margin
```

- $ EI = 320 \, \rm{MNm}^2$
- $ EA \gg EI$
- $\Delta T = 32 \, \degree \rm{C}$
- $\alpha = 10^{-5} \, \degree \rm{C}^{-1}$

```{figure-end}
```

Welke wordt opgelost met de krachtenmethode met de volgende statisch bepaalde constructie:

```{figure-start} oefening1_data/stat_bepaald_temp.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:figclass: sticky-margin
:number:
```

- $ EI = 320 \, \rm{MNm}^2$
- $ EA \gg EI$
- $\Delta T = 32 \, \degree \rm{C}$
- $\alpha = 10^{-5} \, \degree \rm{C}^{-1}$

```{figure-end}
```

::::{question} Opgave
:variant: single-select
:admonition:
:class: exercise
:nocaption:
:showanswer:
:columns: 1 2 2 2

Gegeven vier krommingsdiagrammen ten gevolge van temperatuursinvloeden.

Wat is de correcte kromming ten gevolge van de temperatuursinvloed in de statisch bepaalde constructie?
---
[x]
```{figure} ./oefening1_data/optie1.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
```
> Correct, hoewel de invloed van de extensie nog wel ontbreekt (die is niet zichtbaar in het krommingsdiagram)
[ ] 
```{figure} ./oefening1_data/optie2.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
```
> Welke kant wordt warmer? Zet het materiaal dan uit of krimpt het? Welke krommingsrichting heeft dat tot gevolg?
[ ] 
```{figure} ./oefening1_data/optie3.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
```
> De temperatuursinvloed is constant.
[ ] 
```{figure} ./oefening1_data/optie4.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
:class: no-zoomies
```
> De temperatuursinvloed is constant.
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
M[0.0016]
^^^
?
Wat is de kromming ten gevolge van de temperatuurverandering?

- $\kappa^{\rm{T}} = $ {gap} $\rm{m}^{-1}$

---
::::

::::{admonition} Uitwerking
:class: solution, dropdown

$$\kappa^{\rm{T}} = \alpha \cfrac{\Delta T}{h} = 10^{-5} \cdot \cfrac{32}{0.2} = 0.0016 \, \rm{(1/m)}$$

::::

```{hide-sticky-margin}
```

Gekozen wordt voor de volgende statisch bepaalde constructie met een kinematisch equivalente belasting om de temperatuursinvloeden van buiging te modelleren:

```{figure-start} oefening1_data/kinem.svg
:align: center
:source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/steunpunt_temp_stijfheid2
:number:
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

::::{question} Opgave
:type: short-answer
:variant: gaps
:admonition:
:class: exercise
:nocaption:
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
- $w_{\rm{A,v}} \left( A_{\rm{v}}, A_{\rm{h}} \right) = $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{h}} + $ {gap} $ \left(\rm{in} \, \cfrac{\rm{rad}}{\rm{kN}}\right) \cdot A_{\rm{v}} + $ {gap} $\left(\rm{in} \, \rm{rad}\right)$

---

::::

::::{admonition} Uitwerking
:class: solution, dropdown

$$
\begin{align*}
w_{\rm{A_v}} &= w_{\rm{C}} \\
w_{\rm{A_v}} &=-\cfrac{A_{\rm{h}}}{6400} - \cfrac{A_{\rm{v}}}{7680} + \cfrac{1663}{32000} \\
w_{\rm{A_h}} &= \varphi_{\rm{C}} \cdot 4 - \cfrac{A_{\rm{h}} \cdot 4^3}{3 \cdot 320000} - \cfrac{1}{625} \\
w_{\rm{A_h}} &=-\cfrac{256003 \cdot A_{\rm{h}}}{12000} - \cfrac{A_{\rm{v}}}{6400} + \cfrac{6123}{80000}\\
\end{align*}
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
MAP[400]
MAP[0]
^^^
? Los de vormveranderingsvoorwaardes op om $A_{\rm{v}}$ en $A_{\rm{h}}$ te vinden.

- $A_{\rm{v}} \approx $ {gap} $\rm{kN}$
- $A_{\rm{h}} \approx $ {gap} $\rm{kN}$

---

::::

::::{admonition} Oplossing
:class: solution, dropdown

$$
\left\{
\begin{matrix}
{w_{\rm{A_v}}=0} \\
{w_{\rm{A_h}}=0}
\end{matrix}
\right.
\;\to\;
\begin{matrix}
{A_{\rm{v}} \approx 400 \ \rm{kN}} \\
{A_{\rm{h}} \approx 0 \ \rm{kN}}
\end{matrix}
$$

::::
