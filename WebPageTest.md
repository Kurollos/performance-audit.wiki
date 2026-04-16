<img width="958" height="440" alt="image" src="https://github.com/user-attachments/assets/94dc8172-e77e-4f48-a17a-e98feebc933e" />

**WebPageTest – Performance test (Formosa Argentina)**
Werkwijze

Na het uitvoeren van de Lighthouse en PageSpeed Insights tests ben ik naar https://www.webpagetest.org/
gegaan.
Daarna heb ik een performance test gestart voor de website van Formosa Argentina. Ik heb gekozen voor een desktop test met Chrome browser en een WiFi verbinding.
Na het uitvoeren van de test heb ik de resultaten bekeken. Vervolgens ben ik naar het tabblad Waterfall gegaan.
Van deze Waterfall chart heb ik een screenshot gemaakt en deze toegevoegd aan mijn Wiki.

**Resultaten**
Uit de test blijkt dat de website redelijk presteert, maar dat het laden van de pagina toch best lang duurt.

Wat opvalt is dat:

de eerste content pas na een tijdje zichtbaar wordt
de pagina pas volledig geladen is na meerdere seconden
het visueel laden van de pagina vrij langzaam gaat

De layout van de website blijft wel stabiel tijdens het laden, wat positief is.

**Analyse van de Waterfall**

In de Waterfall chart is goed te zien welke bestanden worden geladen en hoe lang dit duurt.
Wat hier vooral opvalt is dat er heel veel bestanden tegelijk geladen worden, zoals:

veel CSS bestanden
veel JavaScript bestanden
veel afbeeldingen
externe scripts van plugins

Deze grote hoeveelheid requests zorgt ervoor dat de website trager wordt.

Daarnaast is te zien dat:

sommige bestanden elkaar blokkeren (render-blocking)
veel JavaScript bestanden pas laat worden uitgevoerd
afbeeldingen groot zijn en lang nodig hebben om te laden

Ook wordt duidelijk dat de website gebruik maakt van veel plugins en scripts, wat zorgt voor extra belasting van de browser.

**Problemen die zichtbaar zijn**

Aan de hand van de Waterfall chart kun je de volgende problemen verklaren:

Er worden te veel bestanden geladen, wat zorgt voor vertraging
Er is veel JavaScript, waardoor de browser lang bezig is
Afbeeldingen zijn groot en niet geoptimaliseerd
Er zijn render-blocking resources die het laden tegenhouden
De totale grootte van de pagina is hoog

**Conclusie**
De WebPageTest bevestigt de eerdere tests. De website heeft vooral problemen met:

te veel en zware bestanden
veel JavaScript en CSS
grote afbeeldingen

Hierdoor duurt het laden van de website lang, vooral voor gebruikers met een tragere verbinding of minder krachtig apparaat.

**Verbeterpunten**
Minder bestanden laden (bundelen van CSS en JavaScript)
Afbeeldingen optimaliseren en verkleinen
Onnodige plugins en scripts verwijderen
Render-blocking resources verminderen