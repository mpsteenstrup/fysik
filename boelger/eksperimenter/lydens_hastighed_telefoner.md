<script src="../../js-setup.js" defer></script>
<link rel="stylesheet" href="../../style.css">
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
# Eksperiment: måling af lydens hastighed med Phyphox og to telefoner

## Formål
Formålet er at bestemme lydens hastighed i atmosfærisk luft.

## Teori 

Eksperimentet er fint forklaret i denne video, [Speed of Sound using Phyphox](https://www.youtube.com/watch?v=X5j_punYrUQ).



Første klap er ved telefon nummer 1 og billedet viser hvordan uret starter først ved telefon 1 og derefter ved telefon 2. Telefon 2 starter senere fordi lyden skal bruge noget tid til at bevæge sig hen til telefon 2. 

![Første klap](../billeder/klap1.png)

Andet klap sker ved telefon 2. Da lyden rammer telefon 2 først er det uret på telefon 2 som stopper først. Det tager noget tid for lyden at bevæge sig hen til telefon 1 som derfor stopper senere.

![Andet klap](../billeder/klap2.png)

Resultatet er at uret i telefon 1 har kørt i længere tid. Den længere tid er tiden lyden har brugt til at bevæge sig fra telefon 1 til telefon 2 og tilbage igen. 

Lyden har bevæget sig to gange afstanden mellem telefonerne.

$$
\text{strækning} = 2\cdot \text{afstand mellem telefoner}.
$$

Den ekstra tid det har taget er forskellen mellem tiden for telefon 1 og telefon 2:

$$
\text{tid} = \text{telefon 1 } - \text{telefon 2}
$$

Lydens hastighed kan findes ved at tage strækningen og dividere med tiden:

$$

\text{hastighed} = \frac{\text{strækning}}{\text{tid}}
$$

skrevet med bogstaver, $v$ for hastighed, $s$ for strækning og $t$ for tid:

$$
v = \frac{s}{t}
$$


## Udførsel

I skal bruge appen **Phyphox** hvor der er et værktøj **Acustic Stopwatch**. Det starter og stopper ved lyd.

* Placer to telefoner i en kendt afstand ( eks. 2 meter).
* Mål afstanden præcist.
* Start målinger i appen.
* klap ved telefon nummer 1 og derefter ved telefon nummer 2.

### Databehandling

Beregn hastigheden ud fra formlen

$$
v = \frac{s}{t}
$$

Vi skal nu sammenligne med lydens hastighed ved 20 grader celcius, $v = 343\frac{\text{m}}{\text{s}}$.

* Beregn en procentvis afvigelse ved at bruge formlen

$$
\text{\% afvigelse} = \frac{v_{målt} - v}{v}\cdot 100 \%
$$