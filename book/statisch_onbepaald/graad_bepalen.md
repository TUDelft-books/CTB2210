# Begeleide oefening 1

Gegeven is de volgende constructie:

```{figure} graad_bepalen_data/Oefening_6_2.svg
---
figclass: sticky-margin
source: graad_bepalen_data/Oefening_6_2.py
---

```

Bepaal de graad van uitwendig statisch onbepaaldheid.

::::{question-short-answer}
:showanswer:

---
M[7]
> De inklemming heeft $3$ oplegreacties, de rolopleggingen $1$ en de scharnieroplegging $2$ oplegreacties.
M[6]
> Zonder de opleggingen bestaat de constructie uit 4 vormvaste delen die ten opzichte van elkaar kunnen roteren met daartussen dus $2 \cdot 3 = 6$ verbindingskrachten.
M[13]
^^^
? Splits de constructie in alle vormvaste delen die ten opzichte van elkaar kunnen roteren als je de opleggingen zou weghalen. Teken het vrijlichaamsschema van deze scharnierende delen.

Er zijn {gap} onbekende oplegreacties en {gap} onbekende verbindingskrachten. Dat zijn {gap} onbekende krachten in totaal.
---

::::

::::{uitwerking}

```{figure} graad_bepalen_data/Oefening_8.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_2
---

```

::::

::::{question-short-answer}
:showanswer:

---
M[12]
^^^
? Tel het evenwichtsvergelijkingen: 3 evenwichtsvergelijkingen per vormvaste deel van de constructie

Er zijn {gap} evenwichtsvergelijkingen
---

::::

::::{uitwerking}

```{figure} graad_bepalen_data/Oefening_9.svg
---
source: https://github.com/Structural-Mechanics-CEG/mechanics-figures-source/tree/main/graad_statisch_2
---
```

::::

::::{question-short-answer}
:showanswer:

---
M[1]
^^^
? De graad van statisch onbepaaldheid is het aantal oplegreacties + verbindingskrachten - aantal evenwichtsvergelijkingen

De constructie is {gap}ste/de graads uitwendig statisch onbepaald
---

::::

::::{uitwerking}

$$13 - 12 = 1 $$

::::
