<img width="987" height="489" alt="image" src="https://github.com/user-attachments/assets/b008000c-7a43-4162-9520-0717af6d623e" />

Lighthouse is een gesimuleerde momentopname die jij zelf triggert op jouw eigen machine. CWV-data in PageSpeed Insights komt van echte Chrome-gebruikers over de afgelopen 28 dagen, op echte apparaten en verbindingen. Daardoor zijn de scores anders — en vaak slechter in CWV, omdat echte gebruikers op tragere telefoons en verbindingen zitten dan wat Lighthouse simuleert.

Dit verklaart ook waarom CLS zo anders is: in Lighthouse was het 0.003 (groen), in CWV is het 0.23 (bijna rood). Echte gebruikers laden de pagina onder slechtere omstandigheden, waardoor afbeeldingen en fonts later binnenkomen en meer layout shifts veroorzaken.

De TTFB van 1.9s is iets wat Lighthouse niet direct rapporteert maar CWV wel, dit wijst op een serverprobleem dat los staat van alles aan de frontend-kant.

- CLS was in Lighthouse 0.003 (groen), maar in PageSpeed 0.23 (bijna rood). Groot verschil.

- LCP was in Lighthouse 2.3s, in PageSpeed 2.8s — beide matig maar PageSpeed is slechter.

- FCP was in Lighthouse 1.9s, in PageSpeed 2.1s — vergelijkbaar, beide matig.

- TTFB staat alleen in PageSpeed (1.9s, rood) — Lighthouse rapporteerde dit niet.

- INP staat alleen in PageSpeed (102ms, groen) — Lighthouse test dit niet.