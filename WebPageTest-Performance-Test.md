<img width="1265" height="506" alt="image" src="https://github.com/user-attachments/assets/26390b18-e220-4405-b8f4-61388d889c18" />

- FCP is hier 2005ms, Lighthouse gaf 1.9s, PageSpeed 2.1s - allemaal vergelijkbaar, consistent beeld.

- CLS is hier 0.009 (groen), Lighthouse was ook 0.003 (groen), maar PageSpeed zat op 0.23 (bijna rood). WebPageTest en Lighthouse komen overeen - het CLS-probleem is dus specifiek voor echte gebruikers op tragere verbindingen, niet reproduceerbaar in labomstandigheden.

- TBT is hier 277ms, Lighthouse gaf 820ms - groot verschil. WebPageTest test vanaf een server in Iowa (VS) op een snelle WiFi-verbinding, Lighthouse simuleert een trager apparaat. De 820ms is dus realistischer voor gemiddelde gebruikers.

- LCP is hier 2910ms, Lighthouse gaf 2300ms, PageSpeed 2800ms — WebPageTest en PageSpeed komen dicht bij elkaar, Lighthouse was optimistischer.

- Document Complete op 3038ms en Speed Index op 3181ms zijn metrics die Lighthouse en PageSpeed niet direct rapporteren.

- Testlocatie is een belangrijk verschil: WebPageTest draaide vanuit Iowa, VS. De server staat in Nederland, dus de extra afstand (latency) verklaart deels waarom sommige waarden hoger zijn dan bij Lighthouse dat lokaal test.