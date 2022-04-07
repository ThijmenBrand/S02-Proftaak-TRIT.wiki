Binnen het project worden verschillende software keuzes gemaakt. Deze keuzes zullen hier worden gedocumenteerd.

# Files en images
Er zijn meerdere manieren om bestanden op te slaan en te gebruiken in een web applicatie. Er zijn vier veel gebruikte manieren.

De eerste manier is het gebruik van lokale storage op de server. Op deze manier worden bestanden gewoon opgeslagen in een lokale map en gebruikt voor het pad naar het bestand te specificeren. Dit is in ons geval niet mogelijk omdat we gebruik maken van twee verschillende systemen die communiceren doormiddel van een REST api. De bestanden zijn nodig op beide systemen en kunnen niet op deze manier uitgewisseld worden.

De tweede manier het om zetten van bestanden in binaire of andere encryptie vorm deze op te slaan in de database. Dan kan je gemakkelijk via de REST api deze data sturen en hoef je alleen maar de encryptie om te zetten in een afbeelding in de front-end. Echter is dit ook geen ideale optie om meerdere redenen. Zo is de READ/WRITE snelheid van een database vele malen trager dan die van de file system, Het vergroot de opslag waardoor back-ups ook groter worden en ten derde moet je weten wat het bestandstype is, en dit ook opslaan om het correct in de front-end weer te geven.

Een derde manier en ook de beste manier is een third party file storage te gebruiken. Dit kan van AWS, google of azure zijn. Azure bied een aantal mogelijkheden aan om bestanden op te slaan. Zo kan je blob storage, file storage, table storage, queue storage en disk.

Het voordeel van deze optie is dat je geen zorgen hoeft te maken over het hosten of opslag. Ook is het vanuit overal bereikbaar waardoor de verschillende applicaties gemakkelijk bij de bestanden kunnen. Ten derde speelt de betrouwbaarheid van azure een rol. Zo worden bestanden altijd in meerdere azure datacenters opgeslagen waardoor je bijna 100% zeker kan zijn dat je bij je bestanden kan. En ten slotte bied Microsoft een gemakkelijke api om de bestanden te manipuleren, op te slaan of op te vragen. 

Toch zitten er ook een aantal nadelen aan het gebruik van azure storage. Zo moet je een securty key gebruiken om bij de bestanden te kunnen, dit houdt in dat je deze key aan je client applicaties moet geven wat zwakheden met zich mee kan brengen.

Het verschil tussen file- en blobstorage is de manier waarop data word verwerkt en opgeslagen. Zo worden bestanden in file storage gestructureerd opgeslagen en geordend opgeslagen waar bestanden in blob storage ongestructureerd en in raw vorm wordt opgeslagen. Dit is handig wanneer je veel verschillende ongestructureerde data typen hebt zoals foto's, video's of muziek. Om deze reden is het ook een betere optie om blob storage te gebruiken voor het opslaan van afbeeldingen.