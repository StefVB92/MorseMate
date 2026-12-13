# MorseMate – ideeënregister

Vastgelegd op 14 december 2026 op verzoek van de gebruiker. De ideeën zijn opgenomen voor toekomstige ontwikkeling; opname is geen implementatie- of publicatieakkoord. Prioriteit, versie-indeling en concrete scope worden later besproken. Nummering is voorlopig gekozen om ideeën afzonderlijk te kunnen opvolgen.

| ID | Idee | Omschrijving | Status |
|---|---|---|---|
| I01 | Free Practice | Vrij oefenen met het oplichtende morseschema. | Basis aanwezig in v0.1.0 Build 1; praktijktests nog open. |
| I02 | Learn Morse | App geeft een letter die de gebruiker in morse invoert. | Idee |
| I03 | Decode Morse | App speelt morse af; gebruiker raadt de letter op gehoor. | Idee |
| I04 | Sound & Haptics | Instelbaar geluid en toonhoogte, trilling bij indrukken. | Geluid en toonhoogte aanwezig; haptics nog idee, platformondersteuning te onderzoeken. |
| I05 | Challenge Mode | Oefenen tegen de klok met scores en statistieken; persoonlijke records als mogelijke verfijning. | Idee |
| I06 | Flashlight | Ingevoerde morsecode via de zaklamp uitzenden, afhankelijk van toestel- en browserondersteuning. | Idee; haalbaarheid te onderzoeken. |
| I07 | Text to Morse | Gewone tekst naar morsecode omzetten. Mogelijke scope: letters, cijfers en ondersteunde leestekens, visuele weergave en kopiëren, afspelen met instelbare snelheid, actieve letter en morseschema laten oplichten, keuze tussen geluid of zaklamp (I06), met beide tegelijk en uitsluitend visuele weergave als voorgestelde aanvullende modi; afspelen/stoppen en instelbare snelheid. Gezamenlijke ontwikkeling I06/I07 voorgesteld, afhankelijk van platformondersteuning. Twee afzonderlijke afspeelmogelijkheden: (1) Alphabet: een volledig A–Z-overzicht met afzonderlijk aantikbare letters; een tik speelt onmiddellijk uitsluitend de morsecode van die letter af, zonder eerst tekst in te voeren. (2) Message: vrije tekst invoeren, de morsecode van het bericht zichtbaar weergeven (expliciet gewenst door gebruiker) en het volledige bericht in één keer afspelen met correcte teken- en woordpauzes. Beide gebruiken de gekozen uitvoermodus en snelheid. Uitbreiding van het alfabetoverzicht met cijfers en leestekens is nog te bespreken. | Idee; concrete scope nog te bespreken. |
| I08 | Morse Decoder | Werkelijke morseberichten uit de omgeving vastleggen via microfoon (Audio Decoder) of camera (Optical Decoder) en naar tekst decoderen. Voorgestelde scope: live herkenning, automatische seinsnelheid, instelbare gevoeligheid, weergave van morse en tekst, kopiëren en eventueel bewaren, decoderen van bestaande audio- en videobestanden. Samenwerking met I06/I07 voor communicatie tussen toestellen. | Idee; concrete scope, platformondersteuning, toestemmingen en betrouwbaarheid nog te onderzoeken. |

## Werkafspraken

De actuele IV Calculator Revisie 2 op de branch project-docs is van toepassing voor zover relevant voor MorseMate, inclusief B10 (geen TinyFish zonder afzonderlijk voorafgaand expliciet akkoord), B16/B17 en continuïteitsafspraak (preventief gesprekken splitsen, overdrachtspunten bijhouden), afzonderlijke testbranches, commitgebonden testlinks, gecontroleerde ZIP-back-ups en publicatiegoedkeuring. MorseMate heeft een afzonderlijke auditcyclus van tien functionele updates. Geen wijziging aan de live app door dit register.
