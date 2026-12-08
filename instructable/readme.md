Instructable
Dit stappenplan beschrijft hoe het Plan-B-prototype van de snelle line-following robot kan worden opgebouwd.

Voor de gebruikte componenten wordt verwezen naar de Bill of Materials. Het elektronische schema en de mechanische tekeningen zijn terug te vinden in de map technische tekeningen.

Stap 1 – Verzamel de componenten
Verzamel de componenten uit de Bill of Materials.

De belangrijkste onderdelen zijn:

STM32F103C8T6 development board
TB6612FNG dubbele H-brug
6 × TCRT5000-reflectiesensor
2 × GA12-N20 6 V 300 rpm DC-motor
2 × robotwiel van 44 mm
2S LiPo-batterij van 7,4 V
XT60-connector
2 × MP1584EN buckconverter
tuimelschakelaar
prototypeprintplaat
PVC-chassis
Dupont jumperdraden
LEGO-gezichtje als glijsteun
Optioneel – voorzien in het elektronische ontwerp, maar niet gebruikt door de finale lijnvolgsoftware en niet nodig om de lijn te volgen:

HM-10 Bluetoothmodule
24LC256 EEPROM
Het LEGO-gezichtje was reeds thuis beschikbaar en wordt gebruikt als derde steunpunt van de robot. Het glijdt tijdens het rijden over het parcours.

Stap 2 – Bouw het chassis
Maak het chassis uit een PVC-plaat van 4 mm dik.

Monteer vervolgens:

beide GA12-N20 motoren;
beide aandrijfwielen;
het LEGO-gezichtje als glijsteun en derde steunpunt;
de sensoropstelling aan de voorzijde;
de elektronische componenten op het chassis.
Gebruik de mechanische tekeningen in de repository als referentie voor de afmetingen en plaatsing van de onderdelen.

Stap 3 – Monteer de lijnsensoren
Monteer zes TCRT5000-sensoren naast elkaar aan de voorzijde van de robot.

De sensoren moeten naar de ondergrond gericht zijn en voldoende dicht boven het parcours geplaatst worden om een duidelijk verschil tussen zwart en wit te meten.

Van iedere TCRT5000-module wordt de analoge uitgang A0 gebruikt.

De digitale uitgang D0 wordt niet gebruikt.

Stap 4 – Bouw de voeding
Sluit de 2S LiPo-batterij via de XT60-connector en de tuimelschakelaar aan op de voedingsverdeling.

Gebruik twee MP1584EN buckconverters.

Stel vóór het aansluiten van de elektronica de uitgangsspanningen met een multimeter af:

buckconverter 1: 3,3 V
buckconverter 2: 5 V
De 3,3 V-buckconverter voedt de 3,3 V-logica.

De 5 V-buckconverter voedt de STM32 en de motorvoeding van de TB6612FNG.

De zes TCRT5000-sensoren worden gevoed via de 3,3 V-uitgang van de STM32.

Alle onderdelen moeten een gemeenschappelijke GND hebben.

Stap 5 – Sluit de STM32 en sensoren aan
Verbind de analoge uitgangen van de zes TCRT5000-sensoren met de STM32:

sensor S0 → PA0
sensor S1 → PA1
sensor S2 → PA4
sensor S3 → PA5
sensor S4 → PA6
sensor S5 → PA7
Verbind de voedingsaansluitingen van de sensoren met de 3,3 V-uitgang van de STM32 en met GND.

Stap 6 – Sluit de TB6612FNG aan
Sluit de TB6612FNG aan op de STM32.

De gebruikte stuursignalen zijn:

PWMA → PA8
AIN1 → PB13
AIN2 → PB12
STBY → PB14
PWMB → PB3
BIN1 → PB15
BIN2 → PA9
Sluit:

VCC aan op 3,3 V van de 3,3 V-buckconverter;
VM aan op 5 V van de 5 V-buckconverter;
GND aan op de gemeenschappelijke massa.
Sluit vervolgens beide GA12-N20 motoren aan op de motoruitgangen van de TB6612FNG.

Stap 7 – Controleer de bedrading
Controleer vóór het inschakelen:

polariteit van de LiPo-batterij;
uitgangsspanning van beide buckconverters;
gemeenschappelijke GND;
aansluiting van de STM32;
aansluiting van de TB6612FNG;
aansluiting van de zes lijnsensoren;
aansluiting van beide motoren.
Gebruik hiervoor ook het elektronische schema in de repository.

Stap 8 – Programmeer de STM32
De repository bevat geen volledig STM32CubeIDE-project, enkel de eigen broncode. De code is bare-metal: ze stuurt de registers rechtstreeks aan en gebruikt geen HAL en geen CubeMX-configuratie (.ioc). Je maakt daarom zelf een leeg CubeIDE-project aan. Dat project levert automatisch de startupcode en het linkerscript, waarna je de eigen bestanden toevoegt.

8.1 – Benodigdheden
STM32CubeIDE (gratis te downloaden bij STMicroelectronics)
ST-LINK V2-programmer
4 draadjes tussen ST-LINK en de SWD-header van het STM32-bord:
SWDIO → PA13 (SWDIO)
SWCLK → PA14 (SWCLK)
GND → GND
3,3 V → 3,3 V (enkel als de robot zelf niet gevoed is)
8.2 – Leeg project aanmaken
Start STM32CubeIDE en kies een workspace.
Kies File → New → STM32 Project.
Typ in het tabblad MCU/MPU Selector bij Commercial Part Number STM32F103C8 en selecteer STM32F103C8Tx. Klik op Next.
Geef het project een naam, bijvoorbeeld Linefollower.
Laat Targeted Language op C staan en kies bij Targeted Project Type voor Empty (niet STM32Cube). Klik op Finish.
CubeIDE maakt nu een project aan met onder andere:

Startup/startup_stm32f103c8tx.s – startupcode en interrupttabel
STM32F103C8TX_FLASH.ld – linkerscript
Src/main.c, Src/syscalls.c, Src/sysmem.c
een lege map Inc die al als include-pad is ingesteld
8.3 – Eigen bestanden toevoegen
Download de repository (knop Code → Download ZIP op GitHub) en pak ze uit.
Kopieer uit code/finaal/Src de bestanden main.c, sensors.c en motors.c naar de map Src van het project. Overschrijf daarbij de main.c die CubeIDE aanmaakte.
Kopieer uit code/finaal/Inc de bestanden sensors.h en motors.h naar de map Inc van het project.
De bestanden bluetooth.c/.h en eeprom.c/.h zijn leeg en hoef je niet te kopiëren.
Klik in CubeIDE met de rechtermuisknop op het project en kies Refresh (F5), zodat de nieuwe bestanden zichtbaar worden.
Er hoeft niets ingesteld te worden: de software gebruikt de interne 8 MHz-oscillator (HSI) waarmee de STM32 standaard opstart, en alle GPIO-, ADC- en PWM-instellingen staan in sensors.c en motors.c.

8.4 – Compileren
Kies Project → Build Project (of de hamer-knop).
In de Console moet Build Finished. 0 errors verschijnen.
Krijg je de foutmelding undefined reference to 'SystemInit', voeg dan onderaan main.c de volgende lege functie toe en compileer opnieuw:

void SystemInit(void) {}
8.5 – Programmeren
Sluit de ST-LINK aan op de computer en op de SWD-pinnen van het STM32-bord (zie 8.1).
Klik met de rechtermuisknop op het project en kies Debug As → STM32 C/C++ Application. Bevestig het venster met de standaardinstellingen (ST-LINK GDB server, interface SWD).
CubeIDE programmeert de STM32 en pauzeert aan het begin van main(). Klik op Resume (F8) om het programma te starten, of stop de debugsessie: het programma blijft in het flashgeheugen staan.
Koppel de ST-LINK los. Bij elke volgende inschakeling start het lijnvolgprogramma automatisch.
De proof of concepts sensor_test.c en hbridge_test.c in code/proof of concepts worden op dezelfde manier geprogrammeerd: maak telkens een nieuw leeg project aan en vervang main.c door het betreffende .c-bestand. Er zijn geen extra bestanden nodig.

Stap 9 – Test de sensoren
Plaats de sensoren eerst boven een witte en daarna boven een zwarte ondergrond.

Controleer of alle zes sensoren een duidelijk verschil in ADC-waarde geven.

De uitgevoerde sensortest is terug te vinden bij:

code/proof of concepts/sensor/sensor_test.c

Programmeer dit bestand volgens stap 8 (in een apart leeg project, als main.c) en bekijk de waarden sensor[0] tot en met sensor[5] in het venster Live Expressions van de CubeIDE-debugger.

Stap 10 – Test de motoren
Controleer afzonderlijk of beide motoren:

vooruit kunnen draaien;
afzonderlijk kunnen worden aangestuurd;
regelbaar zijn in snelheid via PWM.
De uitgevoerde motortest is terug te vinden bij:

code/proof of concepts/hbridge/hbridge_test.c

Programmeer dit bestand volgens stap 8 (in een apart leeg project, als main.c). Beide motoren doorlopen dan na elkaar: vooruit, stop, achteruit, enkel motor A, enkel motor B en verschillende snelheden.

Stap 11 – Test de lijnvolger
Plaats de robot met de sensoren boven de zwarte lijn.

Schakel de robot in met de tuimelschakelaar.

De STM32 start het programma automatisch en de robot begint de zwarte lijn te volgen.

De software:

bepaalt de positie van de zwarte lijn;
corrigeert de snelheid van beide motoren;
verlaagt de snelheid in bochten;
detecteert brede zwarte zones als kruispunt;
probeert op een kruispunt rechtdoor te rijden.
Stap 12 – Uitschakelen
Schakel de robot na gebruik uit met de tuimelschakelaar.

Koppel de LiPo-batterij los wanneer de robot langere tijd niet gebruikt wordt.

Opmerking
Het huidige Plan-B-prototype heeft geen afzonderlijke START/STOP-drukknop en geen Power-on LED.

Als derde steunpunt wordt een LEGO-gezichtje gebruikt dat reeds thuis beschikbaar was. Dit onderdeel dient als eenvoudige glijsteun onder het chassis.

De HM-10 Bluetoothmodule en 24LC256 EEPROM zijn voorzien in het elektronische ontwerp, maar zijn niet geïntegreerd in de huidige finale lijnvolgsoftware.

