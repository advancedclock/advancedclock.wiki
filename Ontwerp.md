## Eisen en wensen
De opdrachtgever heeft uitsluitend ervaring met Atmel microcontrollers.
Om nieuwe mogelijkheden te verkennen moet het prototype gerealiseerd worden met een ARM Cortex-M microcontroller welke geprogrammeerd wordt in de taal C.

De klok geeft de datum en tijd op twee manieren weer:
1. De datum en tijd worden weergegeven op een display. Het formaat hiervan is HH:MM:SS en DD/MM/YYYY.
2. De datum en/of de tijd worden op een niet voor de hand liggende manier gepresenteerd. Het moet als het ware een ‘doordenker’ zijn. Je dient hierbij gebruik te maken van tenminste twee actuatoren, maar meer mag ook.

3. De datum en tijd worden bijgehouden middels een Unix timestamp1.
De Unix timestamp is een 32-bit unsigned integer die het aantal seconden telt sinds het verstrijken van de Unix epoch tijd (00:00:00 UTC op 1 januari 1970).
De timestamp wordt in een interrupt handler iedere seconde met één
opgehoogd.
Om de Unix tijd te converteren naar een leesbaar formaat en vice versa, stelt de opdrachtgever de library functies in Appendix A ter beschikking.

4. De datum en tijd wordt gesynchroniseerd via een UART (9600,8,n,1).
Er zijn veel verschillende manieren om dat te bewerkstelligen.
Bijvoorbeeld via een GPS sensor welke NMEA strings verstuurt of een PC applicatie (zoals een terminal programma) welke de Unix time in een ASCII string verstuurt.
Er is geen voorgeschreven formaat waarin de synchronisatie van de datum en tijd dient te worden verwerkt door de klok.
Je dient zelf een voorstel te doen.

5. Via een UART (9600,8,n,1) wordt er debug informatie getoond in een PC applicatie zoals een terminal programma.
Bij iedere significante systeemverandering is er een bericht te zien die iets zegt over de toestand van het systeem.

6. Een LED knippert iedere seconde.
Hoe de LED precies moet knipperen (hoe lang aan, uit, gedimd, etc.) is niet aangegeven door de opdrachtgever.

7. Er is een visuele indicator (een LED, op het display, of iets dergelijks) dat aangeeft dat de tijd (nog) niet gesynchroniseerd is.
Deze visuele indicator is uit op het moment dat er een geldig synchronisatiesignaal is ontvangen.

8. De klok geeft op het LCD de namen van de makers weer.
Welke naam er getoond wordt is afhankelijk van de waarde van een afstandssensor.
Bij verschillende afstanden wordt een andere naam getoond.
Nadat er geen object meer gedetecteerd wordt blijft de laatste naam voor vijf seconden in beeld en daarna wordt de datum en tijd weer weergegeven.

9. De klok meet de temperatuur.
Deze temperatuur wordt continu vergeleken met een referentietemperatuur. Deze referentietemperatuur is instelbaar tussen -10 en +90 °C met een precisie van 1 °C.
De manier waarop de referentietemperatuur ingesteld wordt is niet aangegeven door de opdrachtgever.
Te denken valt aan een potmeter, via dezelfde UART verbinding waarmee ook de tijd gesynchroniseerd wordt, of iets dergelijks.
Zolang de gemeten temperatuur boven de referentietemperatuur is, wordt er een waarschuwing op het LCD getoond.

10. De opdrachtgever wil graag een modulair systeem, waarbij code van het ene project eenvoudig over te dragen is naar een ander project.
Maak daarom zoveel mogelijk gebruik van een cyclic executive with interrupts scheduler.

## Functioneel ontwerp
|     ID    |     Prioriteit    |     Functionele Eis    |
|---|---|---|
|     FE01    |     M    |     De datum en tijd worden weergegeven op een display.    |
|     FE01.1    |     M    |     Het formaat van de tijdweergave is HH:MM:SS    |
|     FE01.2    |     M    |     Het formaat van de datumweergave is DD/MM/YYYY    |
|          |          |          |
|     FE02    |     M    |     Datum en   tijd worden gesynchroniseerd met een pc applicatie.    |
|          |          |          |
|     FE03    |     M    |     De klok   bedient een stift om de tijd op een whiteboard te schrijven.    |
|     FE03.1    |     M    |     Nadat de   tijd geschreven is wordt de tijd ook weer gewist.    |
|          |          |          |
|     FE04    |     M    |     De bedrijfsstatus   van de klok wordt weergegeven in een debug applicatie.    |
|     FE04.1    |     S    |     De klok   geeft in de debug applicatie aan of de tijd wel of niet gesynchroniseerd is.    |
|     FE04.2    |     S    |     De klok   geeft aan of een fout is opgetreden bij de synchronisatie van de tijd.    |
|     FE04.3    |     C    |     Wanneer de   klok bezig is met opstarten, wordt dit weergeven in de debug applicatie.     |
|          |          |          |
|     FE05    |     M    |     De klok   heeft een aantal visuele indicatoren    |
|     FE05.1    |     M    |     Een indicator laat zien wanneer de tijd niet gesynchroniseerd is.    |
|     FE05.2    |     M    |     Een LED laat zien wanneer een seconde is verstreken.    |
|     FE05.3    |     M    |     Een   indicator op het display laat zien wanneer de gemeten temperatuur boven een   ingestelde referentie temperatuur komt.    |
|     FE05.3.1    |     C    |     De   referentie temperatuur kan door middel van de pc-applicatie ingesteld worden.    |
|          |          |          |
|     FE06    |     M    |     Namen van de   ontwikkelaars worden weergegeven op het display van de klok.    |
|     FE06.1    |     M    |     Namen van de   ontwikkelaars veranderen op basis van de meting van de afstand sensor.    |
|     FE06.2    |     M    |     Geen namen   worden weergegeven wanneer afstandssensor geen object detecteert voor 5   seconden.    |