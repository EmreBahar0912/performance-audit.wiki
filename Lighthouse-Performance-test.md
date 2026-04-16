# Testresultaten
<img width="968" height="388" alt="image" src="https://github.com/user-attachments/assets/339861d7-4b7d-4183-908f-5c0442ada35a" />
<img width="959" height="300" alt="image" src="https://github.com/user-attachments/assets/bd133c7f-07c1-44f6-9ed4-d0fecae401dc" />

## Diagnostics
<img width="968" height="465" alt="image" src="https://github.com/user-attachments/assets/f14979b4-add8-49dd-b264-a80d1f8ff21a" />

### Wat is het?
Dit is het Diagnostics-gedeelte van een Lighthouse performance-rapport. Lighthouse is een geautomatiseerd tool van Google (ingebouwd in Chrome DevTools) dat websites analyseert op snelheid, toegankelijkheid en best practices.

## Mobile test
**1. Minimize main-thread work - _15.4 s_**

De main thread is de kern van de browser die verantwoordelijk is voor het verwerken van JavaScript, het renderen van de pagina en het afhandelen van gebruikersinteracties. Als deze thread overbelast is, dan bevriest de pagina en reageert niet op klikken of scrolls.

**Oorzaken**

- Zware JavaScript-verwerking
- Complexe CSS-berekeningen
- Veel DOM-manipulaties

**Oplossingen**

- Splits grote JavaScript-taken op in kleinere stukken (code splitting)
- Gebruik `Web Workers` voor zware berekeningen buiten de main thread

**2. Reduce unused JavaScript - _Est savings of 181 KiB_**

Er wordt 181 KiB aan JavaScript geladen die nooit daadwerkelijk gebruikt wordt op de pagina. De browser downloadt, parsed en compileert al deze code, voor niets.

**Oorzaken**

- Grote JavaScript libraries waarvan maar een klein deel wordt gebruikt (bijv. hele jQuery laden terwijl maar 10% nodig is)
- Plugins of frameworks met veel onnodige functies
- Dead code die nooit wordt aangeroepen

**Oplossingen**

- Gebruik tree shaking (bijv. via Webpack of Vite) om ongebruikte code automatisch te verwijderen
- Laad scripts lazy (alleen als ze nodig zijn)
- Analyseer welke scripts het zwaarst zijn met de Coverage-tab in Chrome DevTools

**3. Reduce JavaScript execution time - _5.3 s_**

Het uitvoeren (niet alleen laden) van alle JavaScript duurt 5.3 seconden. Dit is de tijd die de browser nodig heeft om alle scripts te verwerken en uit te voeren.

**Verschil met punt 2**

- Punt 2 gaat over onnodige code die geladen wordt
- Punt 3 gaat over de uitvoeringstijd van alle code, inclusief de noodzakelijke

**Oorzaken**

- Te veel DOM-manipulaties
- Zware initialisatie bij het laden van de pagina

**Oplossingen**

- Minimaliseer JavaScript (verminderen door spaties/commentaar te verwijderen)
- Overweeg minder JavaScript-zware alternatieven voor bepaalde functionaliteiten

**4. Reduce unused CSS - _Est savings of 46 KiB_**

Er wordt 46 KiB aan CSS geladen die nergens op de pagina wordt toegepast. Net als bij JavaScript betekent dit onnodige downloadtijd en verwerkingstijd.

**Oorzaken**

- Grote CSS-frameworks laden (bijvoorbeeld alle klassen van Bootstrap of Tailwind, terwijl maar een fractie wordt gebruikt)
- Meerdere stylesheets samenvoegen zonder opschoning

**Oplossingen**

- Gebruik tools als `PurgeCSS` of `UnCSS`om ongebruikte CSS-regels automatisch te verwijderen

**5. Page prevented back/forward cache restoration - _1 failure reason_**

De back/forward cache is een browser-optimalisatie waarbij pagina's worden opgeslagen in het geheugen zodat de gebruiker bij het klikken op de "Terug"-knop de pagina vrijwel onmiddellijk ziet, zonder opnieuw te laden.
1 failure reason betekent dat de pagina door een technische reden niet in de back/forward cache opgeslagen kan worden.

**Oorzaken**

- Gebruik van unload-eventlisteners (inmiddels verouderd)
- Bepaalde HTTP-headers (bijvoorbeeld Cache-Control: no-store)

**Oplossingen**

- Verwijder unload event handlers; gebruik pagehide of visibilitychange in plaats daarvan
- Test specifiek welke failure reason het is via de back/forward cache-tab in Chrome DevTools

**6. Image elements do not have explicit width and height**

Afbeeldingen op de pagina missen de width- en height-attributen in de HTML. Dit veroorzaakt Cumulative Layout Shift (CLS): de pagina "springt" terwijl afbeeldingen laden, omdat de browser de ruimte niet reserveert voordat de afbeelding geladen is.

**Oplossingen**

- Voeg altijd `width` en `height`attributen toe aan `img`-elementen
- Of gebruik CSS aspect-ratio om de ruimte te reserveren

**7. Avoid long main-thread tasks - _20 long tasks found_**

Er zijn 20 taken gevonden die langer dan 50 milliseconden duren op de main thread. Taken langer dan 50ms worden als "long tasks" beschouwd en blokkeren de browser van het reageren op gebruikersinput.

**Verband met punt 1**

Dit is de detailuitwerking van het "Minimize main-thread work"-probleem. De 15.4 seconden totale main-thread tijd bestaat onder andere uit deze 20 lange taken.

**Oplossingen**

- Splits lange taken op in kleinere stukken via setTimeout bijvoorbeeld
- Gebruik de Performance-tab in Chrome DevTools om te identificeren welke specifieke taken het langst duren

## Desktop test
<img width="969" height="380" alt="image" src="https://github.com/user-attachments/assets/fe6a6172-01df-4b94-a10a-63b2da4a4159" />
<img width="961" height="289" alt="image" src="https://github.com/user-attachments/assets/35437cd0-c000-4132-aa1e-192028850c78" />

### Verschil mobile & desktop
