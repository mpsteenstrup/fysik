# Videoanalyse af et basketballkast

I denne øvelse skal I bruge **Vernier Video Analysis** til at analysere bevægelsen af en basketball, der kastes mod en kurv. 

---

## 1. Opsætning af skala og koordinatsystem

Før I kan måle på videoen, skal programmet vide, hvor stor en meter er på skærmen, og hvor nulpunktet er.

1. Åbn programmet og vælg eksempelvideoen med **Basketball** (eller upload jeres egen video).
2. Klik på værktøjet **SYSTEM** i menuen til venstre.
3. **Sæt længden (Skalering):** 
   * Vælg **SKALERING** (ikonet med `1.0`).
   * Træk i enderne af målestokken på videoen, så den passer med en kendt længde i billedet (f.eks. en meterstok på gulvet eller højden på kurven). 
   * Indtast den rigtige længde i meter i feltet øverst på skærmen.
4. **Sæt koordinatsystemet:** 
   * Vælg **OPRINDELIG** (ikonet med en cirkel og en prik i midten – står for *Origo*).
   * Træk koordinatsystemets nulpunkt $(0,0)$ hen til det sted, hvor bolden slipper skyttens hænder (eller et andet naturligt startpunkt, f.eks. gulvet).

---

## 2. Tracking af bolden

Nu skal I registrere boldens position billede for billede.

1. Spol videoen frem til det præcise billede, hvor bolden lige har forladt hænderne.
2. Klik på **TILFØJ** i menuen til venstre, og sørg for at **MANUEL** er valgt.
3. Placer sigtekornet præcist i **centrum af basketballen** og klik med musen. 
   * *Bemærk:* Videoen rykker automatisk et billede frem, hver gang du klikker.
4. Fortsæt med at klikke i midten af bolden, indtil den rammer kurven eller gulvet.

---

## 3. Analyse af graferne

Når I har tracket bolden, tegner programmet automatisk grafer over boldens bevægelse. Brug graferne til at besvare følgende spørgsmål:

### Position (Sted)
Kig på grafen for position som funktion af tiden ($x$ og $y$ hen ad $y$-aksen, tid $t$ hen ad $x$-aksen).

* **Horisontalt ($x$-position):** Hvordan ændrer boldens vandrette position sig over tid? Er grafen en ret linje, og hvad fortæller det om bevægelsen hen ad gulvet?
* **Vertikalt ($y$-position):** Hvordan ændrer boldens lodrette position sig over tid? Hvilken matematisk form har grafen (f.eks. en parabel), og hvor på grafen finder I boldens toppunkt?

### Hastighed
Skift grafvisningen, så den viser hastighed ($v_x$ og $v_y$) som funktion af tiden.

* **Horisontalt ($x$-hastighed):** Hvordan ændrer den vandrette hastighed sig under kastet? Er den konstant, stigende eller faldende? (Se bort fra eventuel luftmodstand).
* **Vertikalt ($y$-hastighed):** Hvordan ændrer den lodrette hastighed sig fra bolden slippes, til den rammer jorden? 
  * Hvad er den lodrette hastighed ($v_y$), når bolden er allerhøjest oppe (i toppunktet)?
  * Hvad betyder det, når hastigheden bliver negativ?