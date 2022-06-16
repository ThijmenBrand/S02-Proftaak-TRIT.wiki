Michon vragen: Hoe wil je precies het rockstar on demand process en hoe wil je het commenten zonder rockstar. Moet er een apparte login komen of kan dit ook dmv die UUID

Binnen het project worden verschillende software keuzes gemaakt. Deze keuzes zullen hier worden gedocumenteerd.

# Files en images
Er zijn meerdere manieren om bestanden op te slaan en te gebruiken in een web applicatie. Er zijn vier veel gebruikte manieren.

De eerste manier is het gebruik van lokale storage op de server. Op deze manier worden bestanden gewoon opgeslagen in een lokale map en gebruikt voor het pad naar het bestand te specificeren. Dit is in ons geval niet mogelijk omdat we gebruik maken van twee verschillende systemen die communiceren doormiddel van een REST api. De bestanden zijn nodig op beide systemen en kunnen niet op deze manier uitgewisseld worden.

De tweede manier het om zetten van bestanden in binaire of andere encryptie vorm deze op te slaan in de database. Dan kan je gemakkelijk via de REST api deze data sturen en hoef je alleen maar de encryptie om te zetten in een afbeelding in de front-end. Echter is dit ook geen ideale optie om meerdere redenen. Zo is de READ/WRITE snelheid van een database vele malen trager dan die van de file system, Het vergroot de opslag waardoor back-ups ook groter worden en ten derde moet je weten wat het bestandstype is, en dit ook opslaan om het correct in de front-end weer te geven.

Een derde manier en ook de beste manier is een third party file storage te gebruiken. Dit kan van AWS, google of azure zijn. Azure bied een aantal mogelijkheden aan om bestanden op te slaan. Zo kan je blob storage, file storage, table storage, queue storage en disk.

Het voordeel van deze optie is dat je geen zorgen hoeft te maken over het hosten of opslag. Ook is het vanuit overal bereikbaar waardoor de verschillende applicaties gemakkelijk bij de bestanden kunnen. Ten derde speelt de betrouwbaarheid van azure een rol. Zo worden bestanden altijd in meerdere azure datacenters opgeslagen waardoor je bijna 100% zeker kan zijn dat je bij je bestanden kan. En ten slotte bied Microsoft een gemakkelijke api om de bestanden te manipuleren, op te slaan of op te vragen. 

Toch zitten er ook een aantal nadelen aan het gebruik van azure storage. Zo moet je een securty key gebruiken om bij de bestanden te kunnen, dit houdt in dat je deze key aan je client applicaties moet geven wat zwakheden met zich mee kan brengen.

Het verschil tussen file- en blobstorage is de manier waarop data word verwerkt en opgeslagen. Zo worden bestanden in file storage gestructureerd opgeslagen en geordend opgeslagen waar bestanden in blob storage ongestructureerd en in raw vorm wordt opgeslagen. Dit is handig wanneer je veel verschillende ongestructureerde data typen hebt zoals foto's, video's of muziek. Om deze reden is het ook een betere optie om blob storage te gebruiken voor het opslaan van afbeeldingen.

Azure storage account
Voor het opslaan van foto’s maken we gebruik van een azure storage account. Hierin kunnen makkelijk alle soorten bestanden opgeslagen wordt. Een azure storage account werkt door middel van containers en een container bevat dan de bestanden. (foto’s in ons geval). We hebben drie containers. Een profilepictures container waar alle profiel foto’s van de rockstars worden opgeslagen. Een tribepictures waar alle tribe foto’s worden opgeslagen en een overig waar alle foto’s voor artikelen worden opgeslagen.
Een bestand in de storage account kan je gemakkelijk door middel van een api request ophalen. Je kan de url opmaken met drie gegevens. De storage account, de container en de file naam. 
https://<storageaccountnaam>.blob.core.windows.net/<containernaam>/<filenaam>
De storageaccount naam is: tritkdpstorageaccount
De namen van de containers zijn: profilepictures en tribepictures.
De rest van de gegevens is te vinden in de azure.

Meer info
https://docs.microsoft.com/nl-nl/azure/storage/blobs/storage-quickstart-blobs-portal
https://docs.microsoft.com/nl-nl/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=environment-variable-windows

# Internationalisatie
## Tekstvertalingen

Voor het vertalen van al onze statische text binnen Vue.js is er een bekende plugin beschikbaar: [vue-i18n](https://vue-i18n.intlify.dev/).

Er zijn twee strategieën om massavertalingen te doen. Semi-automatisch met een programma als [BabelEdit](https://www.codeandweb.com/babeledit), of handmatig. Voor de kleiene scope van het project is het voldoende om het handmatig te doen. Er is immers maar een klein aantal statische strings aanwezig, denk bijvoorbeeld aan menu's en headers.

De BabelEdit optie kost [40 euro per jaar](https://www.codeandweb.com/store/babeledit) en heeft een quotum. Niet ideaal, en te duur voor onze use-case.

i18n wordt gebruikt om de vertalingen te weergeven. Door een standaardtaal en fallbacktaal te gebruiken, is het systeem privacybestendig. Het achterhalen van de locale door het op te vragen van de browser van de gebruiker wordt hierdoor vermeden. De gebruiker zal de site in de hoofdtaal Nederlands zien, en heeft de keuze om te switchen naar het Engels. Als er vraag naar is, dan is het mogelijk om extra talen toe te voegen aan de applicatie, echter zal dit wel vertaaltijd kosten.

## Datum en tijd
De publicatiedatum van artikelen wordt weergegeven in het formaat van de taal die de gebruiker hebt ingesteld in zijn browser.

Als de gebruiker zijn browser op Nederlands heeft staan, wordt de datum weergeven als `21-4-2022`. Bij Amerikaans-Engels ziet hij `4/21/2022`.

In een volgend statium wordt er een globale variable aangemaakt voor de locale. De gebruiker kan dan zelf zijn voorkeur instellen. Zo wordt ook de privacy van de gebruiker beter waargeborgen.

# Login feature
Er zijn een aantal manier om in te loggen. Zo kan je gebruik maken van een SSO of een eigen login systeem opzetten met gebruikers. Om rockstars toegang te geven tot bepaalde features binnen de applicatie kan er gebruik worden gemaakt van de Microsoft SSO. Dit werkt met OAuth 2.0 en het laat het autorisatie process aan microsoft over. 

# Unieke gebruikers identificeren
Het identificeren van unieke gebruiker is een af en toe gevaarlijke klus. Vooral wanneer je geen gebruik wil maken van cookies. En binnen traditionele website architecturen zijn neer nog wel manieren voor. Zoals een ETAG of canvas scanning. Maar dit werkt allemaal met individuele server request welke niet opgaan voor onze single page vue applicatie. Dus moeten we iets anders bedenken. We zouden kunnen kijken naar browser fingerprinting, er is namelijk door middel van javascript een heleboel openbare informatie te verkrijgen over de gebruiker. Zo kunnen we de browser info zien, maar ook de hardware van een gebruiker en op deze manier kunnen we met 99% accuraatheid weten of en dat een gebruiker al een pagina heeft bezocht. Maar de meest belovende optie die ik tot nu toe heb gevonden is gebruik maken van localstorage. In de local storage kunnen we van alles op slaan. Dus we zouden ook voor iedere nieuwe gebruiker een uniek ID kunnen genereren en iedere keer dat een gebruiker een artikel pagina bezoekt het id van dat artikel opslaan in de local storage. Op deze manier weten we absoluut niks over de gebruiker zelf, gebruiken we geen cookies maar wanneer we deze data naar de api sturen wel of een gebruiker al een pagina heeft bezocht. Dit is handig voor bijvoorbeeld een viewcount.

# Spotify  cookies
https://cookiedatabase.org/cookie/spotify/sp_landing/ = (Marketing/tracking)
https://cookiedatabase.org/cookie/spotify/sp_t/ = (Marketing/tracking)

https://www.sustainalize.com/cookie-policy/#:~:text=The%20sp_t%20cookie%20is%20set,related%20to%20the%20audio%20content.&text=The%20cookie%20is%20set%20by%20the%20GDPR%20Cookie%20Consent%20plugin,to%20the%20use%20of%20cookies.

# Azure AD
Azure AD is de cloud omgeving waarin bijna ieder bedrijf zijn applicaties en data heeft staan. Hier staat dan ook alle informatie over iedere medewerker binnen een bedrijf en in dit geval RockstarsIT. Het doel van dit project is de mogelijkheid dat rockstars artikelen kunnen schrijven en publiceren op een platform. De manier waarop we dit nu aanpakken is niet schaalbaar en vergt een boel extra werk. Op dit moment moet een rockstar handmatig worden toegevoegd aan de database waarna deze artikelen kan schrijven. Wat we eigenlijk zouden willen is de mogelijkheid om azure ad accounts te gebruiken. Deze kunnen dan worden toegevoegd aan tribes en artikelen. Op deze manier hoef je niks anders op te slaan dan een Azure User Id. 
Deze User id wordt opgeslagen en meegestuurd naar de front-end wanneer nodig. En in de front-end kan dan een API request naar de zogenaamde Azure Graph api gestuurd worden die de informatie over die specifieke rockstar verschaft.

## Implementatie voorstel
Ik weet niet exact hoe het zit met de azure AD van rockstars IT. Maar ik verwacht dat er een RBAC (Role-based access controll) hebben waarin de rockstars hun rollen staan. (rockstar, special agent of tribe lead). Op basis van deze RBAC kunnen we permissies toekennen. Daarnaast moet een rockstar aan een tribe toegevoegd kunnen worden. Dit kan een tribe lead doen met zijn rol.

Twee opties: 
1: We slaan de azure AD data op in onze database en geven die met onze api terug. (en in de front-end sturen we een request voor de PF)
2: We slaan alleen de azure user id op en maken aan de hand daarvan requests naar de graph api om de bijbehorende info te krijgen. (backend)

# Azure AD calender
Doormiddel van de eerder genoemde techniek kunnen we ook een request sturen naar de Azure graph api om een agenda op te vragen of een item toe te voegen. Op de manier waarop we nu users behandelen is dit niet mogelijk omdat we geen azure data gebruiken.


https://www.syncfusion.com/blogs/post/how-to-access-microsoft-graph-calendar-events-with-syncfusion-blazor-scheduler.aspx
https://docs.microsoft.com/en-us/graph/api/calendar-getschedule?view=graph-rest-1.0&tabs=http

https://docs.microsoft.com/en-us/graph/auth-v2-service