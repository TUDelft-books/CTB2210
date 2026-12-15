# Begeleide oefening 3

Gegeven is de volgende constructie:

```{figure} graad_bepalen_data/Oefening_10.svg
---
figclass: sticky-margin
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

Bepaal de graad van uitwendig en inwendig statisch onbepaaldheid.

## Uitwendig statisch onbepaaldheid

::::{question-short-answer}
:showanswer:

---
M[3]
M[0]
> Hoewel de constructie uit twee delen bestaat verbonden met scharnieren, kunnen deze twee delen niet ten opzichte van elkaar roteren.
M[3]
^^^
? Splits de constructie in alle vormvaste delen die ten opzichte van elkaar kunnen roteren als je de opleggingen zou weghalen. Teken het vrijlichaamsschema van deze scharnierende delen.

Er zijn {gap} onbekende oplegreacties en {gap} onbekende verbindingskrachten. Dat zijn {gap} onbekende krachten in totaal.
---

::::

::::{uitwerking}

```{figure} graad_bepalen_data/Oefening_11.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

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

::::{uitwerking}

```{figure} graad_bepalen_data/Oefening_12.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

::::

::::{question-short-answer}
:showanswer:

---
M[0]
^^^
? De graad van statisch onbepaaldheid is het aantal oplegreacties + verbindingskrachten - aantal evenwichtsvergelijkingen

De constructie is {gap}ste/de graads uitwendig statisch onbepaald
---

::::

::::{uitwerking}

$3 - 3 = 0$

::::

## Inwendig statisch onbepaaldheid

::::{question-short-answer}
:showanswer:

---
M[3]
M[20]
> Bij de staafaansluitingen rondom $\rm{A}$, boven $\rm{D}$ en links van $\rm{C}$ zijn er geen momenten vanwege de scharnierende verbindingen. De andere aansluitingen hebben wel momenten.
M[23]
^^^
? Splits de constructie in alle losse knopen en staven, en teken het vrijlichaamsschema voor mogelijke krachten op de knopen. Houd daarbij rekening houdend met welke staven en opleggingen er aan de knopen verbonden zijn.

Er zijn {gap} onbekende oplegreacties en {gap} onbekende staafkrachten. Dat zijn {gap} onbekende krachten in totaal.
---

::::

::::{uitwerking}

Er zijn *3* onbekende oplegreacties en *19* onbekende staafkrachten. Dat zijn *22* onbekende krachten in totaal.

```{figure} graad_bepalen_data/Oefening_13.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

```{figure} graad_bepalen_data/Oefening_15.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

::::

::::{question-short-answer}
:showanswer:

---
M[10]
> Voor elke knoop waar momenten op werken zijn er $3$ evenwichtsvergelijkingen, voor de andere $2$.
M[12]
> Voor elke staaf zijn er $3$ evenwichtsvergelijkingen.
M[22]
^^^
? Splits de constructie in alle losse knopen en staven, en teken het vrijlichaamsschema voor mogelijke krachten op de knopen. Houd daarbij rekening houdend met welke staven en opleggingen er aan de knopen verbonden zijn.

Er zijn {gap} evenwichtsvergelijkingen vanuit knopen en {gap} vanuit staven. Dat zijn {gap} evenwichtsvergelijkingen in totaal.
---

::::

::::{uitwerking}

```{figure} graad_bepalen_data/Oefening_14.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

```{figure} graad_bepalen_data/Oefening_16.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_3
---

```

::::

::::{question-short-answer}
:showanswer:

---
M[1]
^^^
? De graad van statisch onbepaaldheid is het aantal oplegreacties + verbindingskrachten - aantal evenwichtsvergelijkingen

De constructie is {gap}ste/de graads uitwendig statisch onbepaald.
---

::::

::::{uitwerking}

$23 - 22 = 1 $

::::
