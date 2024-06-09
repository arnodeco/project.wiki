# Wat is MongoDB?
MongoDB (uitgebracht in 2009) is een database systeem dat gebruik maakt van het **document model** oftewel NoSQL om gegevens op te slaan. 

Het **document model** is een database dat voornamelijk gegevens opslaagt in documenten en collecties in plaats van dit te doen in vaste rijen en kolommen. De data die in deze documenten opgeslagen wordt is gewoonlijk opgeslagen in hiërarchische structuren zoals JSON, BSON en YAML. Document model databases zijn het meest populaire alternatief voor de standaard relationele databases die gebruik maken van tabellen. 

MongoDB is ideaal voor moderne applicaties die goede prestaties en schaalbaarheid nodig hebben. Het is een krachtige en flexibele database die gebruik maakt van een gebruiksvriendelijke querytaal, waardoor het voor veel mensen een beter alternatief zou kunnen zijn voor de traditionele SQL databases die we gewoon zijn.

<img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*QJnvahq_EBdUGjYQUYrhvA.png">

# De geschiedenis van MongoDB
Sinds hun release in 2009, is er veel veranderd aan MongoDB. De naam werd afgeleid van het woord "humongous", wat "gigantisch" betekend in het Engels. De ontwikkeling van MongoDB startte in 2007 en werd geschreven in C++. Oorspronkelijk heette het bedrijf eigenlijk "10gen", maar in 2013 besloten ze om hun bedrijf te hernoemen naar MongoDB, omdat ze dit meer toepasselijk vonden voor het open-source databaseproject. 

De eerste versie die in 2009 werd uitgebracht was ontworpen om ontwikkelaars meer flexibiliteit te bieden in de manier waarop ze gegevens konden beheren en opslaan. De ontwikkelaars van dit project vonden dat de traditionele SQL databases toch wel wat limieten hadden en daarom kwamen ze op het idee om een document georiënteerde database te ontwikkelen die de schaalbaarheid en prestaties van hedendaagse databases zou kunnen verbeteren. Sinds hun oorspornkelijke release van MongoDB 1.0, zijn de ontwikkelaars het steeds meer gaan uitbreiden en optimaliseren. 

## Enkele belangrijke releases
* **2024 - MongoDB 8.0 (Preview)**
* **2023 - MongoDB 7.0**
* **2022 - MongoDB 6.0**
* **2021 - MongoDB 5.0**
* **2018 - MongoDB 4.0**
* **2015 - MongoDB 3.0**
* **2011 - MongoDB 2.0**
* **2009 - MongoDB 1.0**

Dit zijn allemaal Major Releases van MongoDB, tussen deze Major Releases zijn er ook altijd wat Rapid Releases die wat minder significant zijn en gewoonlijk wat kleine aanpassingen of toevoegingen met zich meebrengen. 

<img src="https://dl-harmonyos.51cto.com/images/202212/625c4a08787d285046e5281e607f5da2af4a51.png">

<br>
<br>

Ondertussen is MongoDB uitgegroeid tot één van de populairste NoSQL-database modellen ter wereld. Het wordt gebruikt door tienduizenden organisaties en veel ontwikkelaars zijn er een grote fan van. MongoDB zal dus zeker nog heel lang blijven bestaan en dankzij de consistente releases, alsmaar beter worden.

<br>

## Enkele bedrijven die MongoDB gebruiken
<img src="https://1000logos.net/wp-content/uploads/2018/10/Ebay-Logo-1-500x313.png" height="100">
<img src="https://1000logos.net/wp-content/uploads/2018/02/toyota-emblem-500x282.png" height="100">
<img src="https://1000logos.net/wp-content/uploads/2019/05/Electronic-Arts-logo.png" height="100">
<img src="https://magioni.com/wp-content/uploads/2019/10/Albert-Heijn-Logo-1.png" height="80">
<img src="https://webimages.mongodb.com/_com_assets/cms/ltd6mykjv19wugwdy-SEGA_logo.svg?auto=format%252Ccompress" height="60">

<br>

# MongoDB - Opdracht
## 1. Directory aanmaken
We beginnen met het aanmaken van een directory (mapje) waar we het project zullen starten. Je kan dit doen in de File Explorer (Windows) of in de Finder (Mac) op een locatie naar keuze. We kunnen dit ook handmatig doen via de Terminal/PowerShell met volgende commando's:
```
mkdir MongoDB_opdracht
cd MongoDB_opdracht
```
![image](https://github.com/arnodeco/project/assets/161699545/b024cb9e-137b-47ba-8402-3c96a682d19e)

> [!NOTE]  
> `mkdir MongoDB_opdracht` maakt een directory aan op huidige locatie. <br>
> `cd MongoDB_opdracht` navigeert naar deze directory, zodat je er in verder kan werken.

<br>

## 2. **'docker-compose.yml'** aanmaken in directory

Nu dat je een directory hebt aangemaakt, ga je het essentiële 'docker-compose.yml' bestand aanmaken in deze directory. Dit kan je doen door de directory te openen in een editor zoals Visual Studio Code en een nieuw bestand aan te maken. We kunnen dit ook doen via de terminal waarmee je de directory aanmaakte en opende. Dit kan aan de hand van volgend commando:
```
code docker-compose.yml
```
![image](https://github.com/arnodeco/project/assets/161699545/3b830f57-aa93-44ce-b615-7af8e99c1063)
> [!NOTE]  
> `code docker-compose.yml` maakt een bestand aan met de naam 'docker-compose.yml'.

<br>

Als je dit bestand via de terminal aanmaakte in Visual Studio Code zoals ik deed, dan zal het automatisch geopend worden. Zo niet, kan je het bestand handmatig openen in je directory binnen Visual Studio Code.
 
Nu dat we ons **'docker-compose.yml'** bestand hebben aangemaakt en geopend, gaan we volgende code toevoegen aan dit bestand:


```yaml
# Use root/example as user/password credentials
version: '3.1'

services:

  mongo:
    image: mongo
    container_name: my_mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: example

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongo:27017/
      ME_CONFIG_BASICAUTH: false
```

[Bron van de code](https://hub.docker.com/_/mongo)

<br>

## 3. MongoDB container aanmaken en opstarten

We hebben nu ons configuratiebestand 'docker-compose.yml' correct aangemaakt. Deze bevat de instructies en eigenschappen voor de MongoDB container op te starten. Zorg ervoor dat je Docker applicatie aan het draaien is (open staat) op je computer. Dit is nodig om de container te kunnen aanmaken. De container kan je simpelweg aanmaken en opstarten door volgende commando uit te voeren in de terminal in bijvoorbeeld Visual Studio Code:
```
docker-compose up -d
```
<img width="620" alt="image" src="https://github.com/arnodeco/project/assets/161699545/8d9e3c0b-5a72-4584-a6ce-878079420dd9">

<br>
<br>

Je kan nu dubbel checken in de Docker applicatie om te zien of de nieuwe MongoDB container correct werd aangemaakt en gestart.

<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/494cbbf8-7c07-4e0a-8bd5-e2aea751be4e">

<br>

## 4. MongoDB beheren via de MongoDB UI

Nu dat je MongoDB container is opgestart kan je deze ook gaan bekijken en beheren. Je kan dit doen door te surfen naar de localhost port die je definieerde in je docker-compose.yml bestand. In mijn geval is dat dus <a>http://localhost:8081/</a>. Je kan dit ook doen door in je Docker app op de port te klikken.

<br>

<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/2e0281cc-c68c-42cc-bda4-4f1a82e184e6">

<br>
<br>

1. Als je naar de port van je MongoDB container gaat op je localhost, zou je deze pagina moeten zien:

<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/a657154c-9626-4ec0-83b8-7385c2edb135">

<br>
<br>

2. Hier kan je een nieuwe database aanmaken aan de hand van de create database knop:

<img width="600" alt="image" src="https://github.com/arnodeco/project/assets/161699545/59f28144-1d46-463e-8219-2340b61d259c">

<br>
<br>

3. Als je links van deze aangemaakte database op View klikt kan je nieuwe collecties toevoegen:
<img width="600" alt="image" src="https://github.com/arnodeco/project/assets/161699545/28f71d9d-d802-4303-9f69-dc4338a22b49">

<br>
<br>

4. Op dit volgende scherm krijg je je nieuwe collectie te zien:
<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/83bfae41-6b96-4128-8967-b4c59aa47e9d">

<br>
<br>

5. Hier kan je dan een nieuw document of nieuwe index plaatsen:
<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/b049cf58-73d0-4c0a-841e-6705bb935845">
<img width="800" alt="image" src="https://github.com/arnodeco/project/assets/161699545/45f43bf6-89de-428e-bc53-b35451d0bdcb">

[Voorbeeld gevens invoeren](https://www.mongodb.com/docs/manual/core/document/)

## 5. MongoDB beheren via MongoDB Shell
Natuurlijk kan je je aangemaakte MongoDB ook beheren via commando's in je terminal. Hiervoor moet je eerst verbinden met de MongoDB shell aan de hand van dit commando:

```bash
docker exec -it my_mongo mongo -u root -p example
```
 <br>

Eens je verbonden bent met deze MongoDB Shell, kan je allerlei verschillende commando's gaan uitvoeren.

### CRUD Commando's

Invoegen van data in de databank. In dit geval Arno met leeftijd 21:

```javascript
db.collection.insert({ name: "Arno", age: 21 })
```

<br>

Opzoeken van data in de databank:

```javascript
db.collection.find({ name: "Arno" })
```

<br>

Bewerken/updaten van data in de databank. In dit geval wordt leeftijd van `Arno` ingesteld op `22`:

```javascript
db.collection.update({ name: "Arno" }, { $set: { age: 22 } })
```

<br>

Verwijderen van data uit de databank. Hier wordt de pas toegevoegde `Arno` collectie verwijderd samen met de bijhorende data:

```javascript
db.collection.remove({ name: "Arno" })
```

<br>

### Backups

Je kan ook backups gaan maken aan de hand van deze MongoDB Shell. Dat doe je met dit commando:

```bash
docker exec -it my_mongo mongodump --username=root --password=example --out=/data/backup
```

> [!NOTE]  
> De back-up wordt hier opgeslagen in de `/data/backup` directory in de container.

<br>

Naast backups te maken moet je ze natuurlijk ook kunnen herstellen, hiervoor gebruik je het `mongorestore` commando:

```bash
docker exec -it my_mongo mongorestore --username=root --password=example /data/backup
```

