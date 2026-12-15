<link rel="stylesheet" href="style.css">
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']],
      processEscapes: true
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# Analyse af mekanisk energi i Vernier Video Analysis

I dette ark skal I analysere jeres grafer for kinetisk energi ($E_{\text{kin}}$), potentiel energi ($E_{\text{pot}}$) og mekanisk energi ($E_{\text{mek}}$) for jeres hoppende bold.

> **Tip til Vernier Video Analysis:** 
> * Brug **Examine-værktøjet** (den lodrette linje, der følger markøren) til at aflæse præcise værdier på grafen og se det tilsvarende billede i videoen samtidig.
> * Klik på **y-aksens label** (til venstre for grafen) for at slå enkelte dataserier til og fra.

---

## Øvelse 1: "Frys billedet" (Kobl video og graf)
Formålet med denne øvelse er at koble det, I ser på videoen, direkte sammen med tallene på jeres grafer.

1. Sørg for, at alle tre energier ($E_{\text{pot}}$, $E_{\text{kin}}$ og $E_{\text{mek}}$) vises i samme graf.
2. Træk i tidslinjen under videoen (eller brug Examine-værktøjet på grafen) for at finde de **4 nedslagspunkter**, der er beskrevet i tabellen herunder.
3. Aflæs tidspunktet ($t$) samt de tre energiværdier i hvert punkt, og skriv dem ind i skemaet.

| Hændelse i videoen | Tid $t$ ($\text{s}$) | $E_{\text{pot}}$ ($\text{J}$) | $E_{\text{kin}}$ ($\text{J}$) | $E_{\text{mek}}$ ($\text{J}$) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Bolden slippes** (lige i starten af faldet) | | | | |
| **2. Lige før nedslag** (lige før bolden rører gulvet 1. gang) | | | | |
| **3. Vendepunktet** (bolden er helt i bund på gulvet) | | | | |
| **4. Toppunktet** (højeste punkt efter 1. hop) | | | | |

**Spørgsmål til jeres data:**
* Hvornår er $E_{\text{kin}}$ tættest på $0\text{ J}$, og hvad laver bolden på videoen præcis i de øjeblikke?
  * *Svar:* 

---

## Øvelse 2: Energibyttelegen (Kun $E_{\text{pot}}$ og $E_{\text{kin}}$)
Nu skal vi se på, hvordan energien skifter form undervejs i bevægelsen.

1. Klik på y-aksens label i grafvinduet og **slå $E_{\text{mek}}$ fra**, så I kun kigger på $E_{\text{pot}}$ og $E_{\text{kin}}$.
2. **Symmetri:** Find et tidsrum på grafen, hvor $E_{\text{pot}}$ falder. Hvad sker der med $E_{\text{kin}}$ i præcis samme tidsrum?
   * *Svar:* 
3. **Krydsningspunkterne:** Brug Examine-værktøjet til at finde et sted på grafen, hvor de to kurver krydser hinanden. 
   * Kig på videoen ved dette tidspunkt: Hvor højt oppe er bolden i forhold til sit toppunkt?
   * *Svar:* 
   * Hvordan er energien fordelt mellem $E_{\text{pot}}$ og $E_{\text{kin}}$ præcis i krydsningspunktet?
   * *Svar:* 

---

## Øvelse 3: Trappetrinnet (Forstå energitabet)
Nu skal vi undersøge, om den mekaniske energi er bevaret under hele forsøget.

1. Klik på y-aksens label igen, **slå $E_{\text{mek}}$ til**, og slå eventuelt $E_{\text{pot}}$ og $E_{\text{kin}}$ fra, så $E_{\text{mek}}$-kurven står helt alene.
2. **Kurvens form:** Mange beskriver formen på $E_{\text{mek}}$-grafen som en *trappe* eller et *vandfald*. 
   * **På trinene (mens bolden er i luften):** Hvorfor er grafen næsten vandret her? Hvad siger det om luftmodstanden på bolden?
   * *Svar:* 
   * **Ved faldet ned til næste trin:** Hvad sker der på videoen præcis i det øjeblik, kurven dykker ned til et lavere trin?
   * *Svar:* 
3. **Beregn energitabet:** Brug jeres aflæsninger fra Øvelse 1 (eller aflæs igen med Examine-værktøjet) til at finde $E_{\text{mek}}$ lige før og lige efter det første hop.
   * $E_{\text{mek, før}}$ = ________ $\text{J}$
   * $E_{\text{mek, efter}}$ = ________ $\text{J}$
   * Hvor mange procent af den mekaniske energi er forsvundet i første hop? *(Tip: $\frac{E_{\text{mek, før}} - E_{\text{mek, efter}}}{E_{\text{mek, før}}} \cdot 100\%$)*
   * *Beregning:* 
   * Hvor er den "forsvundne" energi blevet af?
   * *Svar:* 

---

## Øvelse 4: "Hvad nu hvis..." (Skitseøvelse)
Tænk jer om uden at kigge på jeres data. Forestil jer, at I gentager forsøget fra præcis samme starthøjde, men med to andre genstande:

1. **En super-hoppebold** (der hopper næsten helt op til starthøjden igen).
2. **En klump tung modellervoks** (der klasker fladt ned på gulvet uden at hoppe).

**Opgave:** Tegn på et stykke papir (eller i jeres noter) en hurtig skitse af, hvordan **$E_{\text{mek}}$-grafen** vil se ud som funktion af tiden for de to genstande. Forklar kort forskellen på de to grafer med jeres egne ord.

---

> **Bonusinfo om støj i data:** Hvis jeres $E_{\text{mek}}$-kurve "hakker" lidt op og ned, mens bolden er i luften, skyldes det ikke, at I har regnet forkert. Når Vernier Video Analysis beregner hastigheden (og dermed $E_{\text{kin}}$), bruger programmet positionen fra billedet lige før og lige efter. Små unøjagtigheder i, hvor man har klikket på bolden, bliver derfor forstørret en smule.