## Requirements
The client has exclusively worked with Atmel microcontrollers.
To explore new possibilities, the prototype must be realized with an ARM Cortex-M microcontroller programmed in the C language.

The clock displays the date and time in two ways:

    The date and time are displayed on a display in the format of HH:MM:SS and DD/MM/YYYY.

    The date and/or time are presented in a non-obvious way. It should be a bit of a brain teaser. You must use at least two actuators, but more can also be used.

    The date and time are kept using a Unix timestamp1.
    The Unix timestamp is a 32-bit unsigned integer that counts the number of seconds since the Unix epoch time (00:00:00 UTC on January 1, 1970).
    The timestamp is incremented by one every second in an interrupt handler.
    To convert Unix time to a readable format and vice versa, the client provides the library functions in Appendix A.

    The date and time are synchronized via a UART (9600,8,n,1).
    There are many different ways to achieve this, such as using a GPS sensor that sends NMEA strings or a PC application (such as a terminal program) that sends the Unix time in an ASCII string.
    There is no prescribed format in which the synchronization of the date and time should be processed by the clock.
    You must propose your own solution.

    Debug information is displayed in a PC application such as a terminal program via a UART (9600,8,n,1).
    There is a message displayed at every significant system change that indicates something about the system state.

    An LED blinks every second.
    The exact blinking pattern of the LED (how long it is on, off, dimmed, etc.) is not specified by the client.

    There is a visual indicator (an LED, on the display, or something similar) that indicates that the time is not (yet) synchronized.
    This visual indicator is turned off once a valid synchronization signal is received.

    The clock displays the names of the creators on the LCD.
    The name displayed depends on the value of a distance sensor.
    Different names are displayed at different distances.
    After no object is detected, the last name remains on the screen for five seconds, after which the date and time are displayed again.

    The clock measures temperature.
    This temperature is continuously compared to a reference temperature. This reference temperature can be set between -10 and +90 °C with a precision of 1 °C.
    The way in which the reference temperature is set is not specified by the client.
    For example, it could be set using a potentiometer, via the same UART connection used to synchronize the time, or something similar.
    As long as the measured temperature is above the reference temperature, a warning is displayed on the LCD.

    The client would like a modular system in which code from one project can easily be transferred to another project.
    Therefore, make as much use as possible of a cyclic executive with interrupts scheduler.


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