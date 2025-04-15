* [Inleiding tot Docker](https://github.com/Mark-van-B/IT-Landscape-UCLL-/wiki/Inleiding-tot-Docker)
* Installatie
* Basiscommando's
* Dockerfile
* Docker Compose 

# Inleiding tot Docker

## Wat is Docker?

### "Hoezo problemen? Het werkt op _mijn_ computer..."

Elke computer, van elk formaat, is uniek. Hierdoor is de werking van software ook uniek, en is er altijd een kleine kans dat er zich unieke problemen voordoen bij een individu, die eerder de schuld zal krijgen dan hulp te vinden om het op te lossen. 

### Virtualisatie

De oplossing? Virtualisatie. Als software werkt op mijn systeem, in mijn eigen digitale omgeving, dan werkt de software overal als ik mijn digitale omgeving mee geef in het pakket.

Het resultaat is een virtuele machine, een computer _in_ jouw computer, met zijn eigen besturingssysteem en drivers en instellingen en noem maar op, waarin de software even goed zal werken als bij de ontwikkelaar.

### Optimalisatie

Het nadeel van zulke virtuele machines is dat ze erg intensief zijn, want er wordt een volledige computer gesimuleerd in een computer die zichzelf ook nog draaiend moet zien te houden.

Daarom heeft met een veel lichtere en snellere versie ontwikkeld, genaamd **"containers"**, waarbij enkel de nodige details van een werkende virtuele omgeving inbegrepen zitten in het pakket, en er veel meer gebruik wordt gemaakt van de computer van de gebruiker.

Deze containers zijn nog steeds geïsoleerd, maar kunnen desondanks nog steeds communiceren met elkaar, waardoor er gemakkelijk met heel veel mensen samen gewerkt kan worden aan één project. 

## Distributie

Hier komen wij uiteindelijk bij Docker terecht. Kortom: het is een online platform voor de distributie van software-containers. Iedereen met toestemming kan hun eigen containers downloaden en installeren, en zo aan de slag gaan met software die hetzelfde zal werken voor iedereen. 

