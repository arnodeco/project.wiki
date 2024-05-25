# Docker

## Inleiding tot Docker
**Docker** is een **open source platform / computerprogramma** dat men gebruikt voor het ontwikkelen, verzenden en uitvoeren van applicaties die gebruik maken van **container-technologie**. 
Met Docker kunnen ontwikkelaars eenvoudig applicaties bouwen, verpakken, verzenden en uitvoeren als lichtgewicht, draagbare, onafhankelijke containers, die vrijwel overal kunnen worden uitgevoerd.

![](https://upload.wikimedia.org/wikipedia/commons/4/4e/Docker_%28container_engine%29_logo.svg)

## Voordelen van Docker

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

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fa/Apple_logo_black.svg/195px-Apple_logo_black.svg.png)
### Docker installeren op Mac
1. Ga naar de Docker website voor Mac (https://docs.docker.com/desktop/install/mac-install/) en download de Docker Desktop installer voor Mac.

2. Dubbelklik op de Docker.dmg bestand om hem te openen.

3. Sleep het Docker bestand naar het Applicaties mapje.

4. Ga naar het Applicaties mapje en dubbelklik op de Docker.app om deze te openen.

## Basiscommando's
* ### Docker run

Wordt gebruikt om een nieuwe container aan te maken en te starten gebaseerd op een zelfgekozen Docker-image.

```
docker run <image>
```

***

* ### Docker build

Met deze commando kan je Docker images bouwen vanuit een Dockerfile adhv een context. Deze context is een directory van bestanden.
```
docker build <image>
```

***

* ### Docker ps

Met dit commando kan je alle containers die op dat moment actief zijn weergeven in een lijst.

```
docker ps
```

***

* ### Docker images

Dit commando geeft een lijst van de beschikbare Docker-images op het huidige Docker-systeem.

```
docker images
```

***

* ### Docker stop

Met Docker stop kan je een actieve container stopzetten. Hiervoor moet je de container die je wil stopzetten specifiëren.

```
docker stop <container>
```

***

* ### Docker rm

Docker rm (rm staat voor remove) verwijdert een container naar keuze. Hiervoor moet je eerst de container stopzetten met de 'docker stop' commando.

```
docker rm <container>
```
## Dockerfile

## Docker Compose

