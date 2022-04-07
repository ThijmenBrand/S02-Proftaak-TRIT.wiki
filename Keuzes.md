Binnen het project worden verschillende software keuzes gemaakt. Deze keuzes zullen hier worden gedocumenteerd.

# Files en images
Er zijn meerdere manieren om bestanden op te slaan en te gebruiken in een web applicatie. Er zijn vier veel gebruikte manieren.

De eerste manier is het gebruik van lokale storage op de server. Op deze manier worden bestanden gewoon opgeslagen in een lokale map en gebruikt voor het pad naar het bestand te specificeren. Dit is in ons geval niet mogelijk omdat we gebruik maken van twee verschillende systemen die communiceren doormiddel van een REST api. De bestanden zijn nodig op beide systemen en kunnen niet op deze manier uitgewisseld worden.

De tweede manier het om zetten van bestanden in binaire of andere encryptie vorm deze op te slaan in de database. Dan kan je gemakkelijk via de REST api deze data sturen en hoef je alleen maar de encryptie om te zetten in een afbeelding in de front-end. Echter is dit ook geen ideale optie om meerdere redenen. Zo is de READ/WRITE snelheid van een database vele malen trager dan die van de file system, Het vergroot de opslag waardoor back-ups ook groter worden en ten derde moet je weten wat het bestandstype is, en dit ook opslaan om het correct in de front-end weer te geven.

Een derde manier en ook de beste manier is een third party file storage te gebruiken. Dit kan van AWS, google of azure zijn. Azure bied een aantal mogelijkheden aan om bestanden op te slaan. Zo kan je blob storage, file storage, table storage, queue storage en disk.

Het voordeel van deze optie is dat je geen zorgen hoeft te maken over het hosten of opslag. Ook is het vanuit overal bereikbaar waardoor de verschillende applicaties gemakkelijk bij de bestanden kunnen. Ten derde speelt de betrouwbaarheid van azure een rol. Zo worden bestanden altijd in meerdere azure datacenters opgeslagen waardoor je bijna 100% zeker kan zijn dat je bij je bestanden kan. En ten slotte bied Microsoft een gemakkelijke api om de bestanden te manipuleren, op te slaan of op te vragen. 

Toch zitten er ook een aantal nadelen aan het gebruik van azure storage. Zo moet je een securty key gebruiken om bij de bestanden te kunnen, dit houdt in dat je deze key aan je client applicaties moet geven wat zwakheden met zich mee kan brengen.

Het verschil tussen file- en blobstorage is de manier waarop data word verwerkt en opgeslagen. Zo worden bestanden in file storage gestructureerd opgeslagen en geordend opgeslagen waar bestanden in blob storage ongestructureerd en in raw vorm wordt opgeslagen. Dit is handig wanneer je veel verschillende ongestructureerde data typen hebt zoals foto's, video's of muziek. Om deze reden is het ook een betere optie om blob storage te gebruiken voor het opslaan van afbeeldingen.

# Internationalisatie
## Tekstvertalingen

Voor het vertalen van al onze statische text binnen Vue.js is er eigenlijk een bekende plugin beschikbaar: [vue-i18n](https://vue-i18n.intlify.dev/).

Vervolgens hebben we de keuze om handmatig de strings te vertalen, of om massavertalingen te doen met een programma als [BabelEdit](https://www.codeandweb.com/babeledit). Vooralsnog is het voldoende voor ons om alleen de statische strings te vertalen, dus neigen we naar het handmatig vertalen van de strings met i18n. Relatief gezien hebben we niet al te veel statische strings, denk hierbij aan de menu's en headers.

De BabelEdit optie kost overigens ook nog [40 euro per jaar](https://www.codeandweb.com/store/babeledit) en heeft een bepaald quotum. Niet ideaal, en zeer waarschijnlijk te duur voor onze use-case.

Voor deze vertalingen maak ik gebruik van i18n. Ik gebruik [deze tutorial](https://betterprogramming.pub/vue-i18n-ultimate-guide-fb3d9db48c94). In de tutorial spreekt men over het ophalen van de locale van de browser. Dit wil ik voorkomen door als standaardtaal Nederlands te gebruiken, en als fallbacktaal Engels. De gebruiker zal kunnen kiezen tussen Nederlands en Engels. Er zijn uitbreidingsmogelijkheden als er vraag naar is.

## Datum en tijd
De publicatiedatum van artikelen geven we weer in het format van de taal die je hebt ingesteld in je browser.
Dit betekend dus dat de gebruiker zijn browser op Nederlands heeft staan dat een datum bijvoorbeeld wordt weergeven als 21-4-2022, terwijl iemand die zijn browser taal op USA heeft staan de datum weergeven krijgt als 4-21-2022.
Dit betekend dat de datum bijvoorbeeld staat op 21-4-2022 als de gebruiker zijn browser taal op Nederlands heeft staan. Als de browser op Amerikaans-Engels staat, wordt de datum weergeven als 4-21-2022.
Later willen we misschien nog kijken of we ook een globale variabele voor de taal kunnen aanmaken zodat de gebruiker zijn preferentie kan instellen.