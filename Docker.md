# Docker

## Inleiding tot Docker
**Docker** is een **open source platform / computerprogramma** dat men gebruikt voor het ontwikkelen, verzenden en uitvoeren van applicaties die gebruik maken van **container-technologie**. 
Met Docker kunnen we eenvoudig applicaties bouwen, verpakken, verzenden en uitvoeren als lichtgewichte, draagbare, onafhankelijke containers, die vrijwel overal kunnen worden uitgevoerd. 


**Docker** zorgt ervoor dat je applicatie in gecontaineriseerde omgevingen gebouwt wordt en dat maakt dat je je ontwikkelingen gemakkelijker en efficiënter kan gaan bouwen en beheren. Het concept van containers bestaat al sinds **1979**, maar Docker heeft het gebruik ervan veel meer toegankelijk gemaakt. De release van Docker in **2014** heeft het gebruik van containers ook meer een standaard gemaakt voor ontwikkelaars en dat is te zien doordat het meer als **20 miljoen** gebruikers heeft, waaronder enkele grote bedrijven die je vast wel kent zoals: **Netflix, Target en Adobe.**



![](https://logz.io/wp-content/uploads/2016/01/docker-facebook.png)

## Waarom Docker gebruiken?

* ### Consistentie en portabiliteit:
De inkapseling van applicaties en hun afhankelijkheid binnen Docker-containers zorgt voor consistente prestaties in verschillende omgevingen. Dit vorkomt het vaak voorkomende probleem dat software perfect functioneert op één machine, maar problemen ondervindt bij de overdracht naar andere ontwikkel-, test- of productieomgevingen.

* ### Isolatie en veiligheid:
Docker zorgt voor isolatie en veiligheid door de implementatie van applicatie-isolatie. Elke container opereert binnen zijn eigen specifieke omgeving, waardoor de potentiële gevolgen van eventuele problemen binnen één enkele container, tot een minimum worden beperkt. Bovendien kunnen containers werken met aangepaste beveiligingsconfiguraties, waardoor de algemene systeembeveiliging word versterkt.

* ### Efficiëntie en snelheid:
De inzet van containers biedt zowel efficiëntie als snelheid voordelen. Door de hostkernel te delen en licht van gewicht te zijn, hebben containers minder bronnen nodig in vergelijking met traditionele virtuele machines (VM's). Als gevolg hiervan kan een groter aantal containers op dezelfde hardware worden uitgevoerd, wat dan weer zorgt voor snellere opstarttijden.

* ### **CI/CD** (Continuous Integration/Continuous Deployment):
Docker kan goed integreren met CI/CD tools. Dit kan helpen bij het bouwen, testen en uitvoeren van applicaties. Hierdoor wordt het softwareleveringsproces versnelt en zijn frequente en betrouwbare releases mogelijk.

* ### Goede deelbaarheid:
De mogelijkheid om Docker-images makkelijk te delen via Docker Hub of andere containerregisters stimuleert samenwerking en vergemakkelijkt het hergebruik van bestaande images. Dit helpt bij het samenwerken binnen en tussen teams, waardoor afbeeldingen eenvoudig kunnen worden aangepast en hergebruikt.

## Installatie-instructies

![](https://upload.wikimedia.org/wikipedia/commons/5/5f/Windows_logo_-_2012.svg)
### Docker installeren op Windows
1. Ga naar de Docker website voor Windows (https://docs.docker.com/docker-for-windows/install/) en download de Docker Desktop installer voor Windows.

2. Voer de Docker Desktop installer.exe uit door hierop te dubbelklikken.

3. In deze installer kan je er voor kiezen om WSL 2 te gebruiken in plaats van de Hyper-V optie indien gewenst.

4. Voer de verdere instructies van het installatie-programma uit om de installatie te voltooien.

5. Eens de installatie succesvol is, kan je het installatie-programma sluiten.

<IMG src="https://substackcdn.com/image/fetch/w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8ed3d547-94ff-48e1-9f20-8c14a7030a02_2000x2000.jpeg" height="200">

### Docker installeren op Mac
1. Ga naar de Docker website voor Mac (https://docs.docker.com/desktop/install/mac-install/) en download de Docker Desktop installer voor Mac.

2. Dubbelklik op de Docker.dmg bestand om hem te openen.

3. Sleep het Docker bestand naar het Applicaties mapje.

4. Ga naar het Applicaties mapje en dubbelklik op de Docker.app om deze te openen.

## Basiscommando's
* ### Docker run

Docker run wordt gebruikt om een nieuwe container aan te maken en te starten. Dit wordt gedaan voor een Docker image die je zelf kiest. Je kan bijvoorbeeld extra opties toevoegen om poorten te mappen of omgevingsvariabelen in te stellen.

```
docker run <image>
```

***

* ### Docker build

Met deze commando kan je Docker images bouwen vanuit een Dockerfile adhv een context. Deze context is een directory van bestanden. Je kan een tag toevoegen om de image ook een naam te geven.
```
docker build <image-naam>
```

***

* ### Docker ps

Met dit commando kan je alle containers die op dat moment actief zijn weergeven in een lijst. Door extra opties toe te voegen aan het commando kan je ook alle containers weergeven, inclusief de conatiners die gestopt zijn.

```
docker ps of docker ps -a (voor alle conatiners weer te geven)
```

***

* ### Docker images

Dit commando geeft een lijst van de beschikbare Docker-images op het huidige Docker-systeem. Je ziet dan de repository naam, tag, image ID, de aanmaakdatum en de grootte van elke image.

```
docker images
```

***

* ### Docker stop

Met Docker stop kan je een actieve container stopzetten. Hiervoor moet je de container die je wil stopzetten specifiëren aan de hand van de container ID of naam.

```
docker stop <container>
```

***

* ### Docker rm

Docker rm (rm staat voor remove) verwijdert een container naar keuze. Hiervoor moet je eerst de container stopzetten met de 'docker stop' commando. Je kunt meerdere containers in één keer verwijderen door meerdere container ID's of namen op te geven.

```
docker rm <container>
```

## Dockerfile
Een Dockerfile is een tekstbestand dat commando's/instructies bevat die gebruikt worden om een Docker-image te kunnen bouwen. Het bevat eigenlijk stap voor stap de instructies van hoe de Docker-image moet worden opgebouwd. Verder vind je hier ook de basisimage, de vereiste software, configuraties en de eventuele benodigde bestanden die nodig zijn. Met het gebruik van een Dockerfile kan je je applicatieomgeving zelf definiëren en builds creëren waardoor je je software makkelijk in verschillende omgevingen kan implementeren.

![](https://lh5.googleusercontent.com/9p9MuzvetBV-bRxLg7VlJM1v6UbD5zf2wTYbzJ-Ts8ksglwnOLHgpATH_E-X7Mb_yWzEgWM56xO5kvO0ZvRi7McE_3OTNzAg4-lFyJckFn4X1eAkFPzpUgEyh52gHT-bJqhBAvAYFZ76vfWICJgyERSUTFM_XTmL20oKXJI7vzQYthxF8vmxzYHD1CXx1Q)

### Voorbeeld van een Dockerfile:
In dit geval een voorbeeld hoe een Dockerfile er kan uitzien voor een node.js applicatie:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```
<sub>[Bron voorbeeld code](https://docs.docker.com/get-started/02_our_app/#start-an-app-container)</sub>


## Docker Compose
Docker Compose is de tool die gebruikt wordt om multi-container Docker-applicvaties te bouwen, definiëren en uit te voeren. Het maakt gebruik van een YAML-configuratiebestand om eenvoudig de services te specifiëren die je applicatie nodig heeft. Deze YAML-bestand voer je met één enkele opdracht uit en het maakt het beheren van applicaties die uit meerdere containers bestaan eenvoudiger.  

Het concept van Docker blijft hetzelfde bij Docker Compose, alleen kan je nu verschillende containers gaan combineren tot 1 stack. Deze stack bestaat dus uit verschillende containers die we **services** noemen. Elke service oftewel container staat in voor een specifieke taak binnen je applicatie. Denk bijvoorbeeld aan webservers, databases, etc. Je kan dus meerdere services definiëren die dan samen in een geheel je applicatie zullen vormen.

Docker Compose vergemakkelijkt het aanmaken van applicaties door standaard een netwerk aan te maken voor je services, waardoor ze eenvoudig met elkaar kunnen gaan communiceren. Ook kan je zelf volumes gaan definiëren om data te gaan opslaan buiten je docker containers.

![](https://media.licdn.com/dms/image/D4D12AQHyejiPAN-Paw/article-cover_image-shrink_720_1280/0/1707453517262?e=1722470400&v=beta&t=8gXxDuy2KgYtXnLGSQhYt2hhzJaiIi7f9J-x-RYH2J0)

### Voorbeeld Docker Compose
Hier zie je hoe een docker-compose.yml bestand er zou kunnen uitzien:

```yaml
version: '3'
services:
  app:
    image: node:latest
    container_name: app_main
    restart: always
    command: sh -c "yarn install && yarn start"
    ports:
      - 8000:8000
    working_dir: /app
    volumes:
      - ./:/app
    environment:
      MYSQL_HOST: localhost
      MYSQL_USER: root
      MYSQL_PASSWORD: 
      MYSQL_DB: test
  mongo:
    image: mongo
    container_name: app_mongo
    restart: always
    ports:
      - 27017:27017
    volumes:
      - ~/mongo:/data/db
volumes:
  mongodb:
```