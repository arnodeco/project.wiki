# Docker

* ## Inleiding tot Docker
**Docker** is een **open source platform / computerprogramma** dat men gebruikt voor het ontwikkelen, verzenden en uitvoeren van applicaties die gebruik maken van **container-technologie**. 
Met Docker kunnen ontwikkelaars eenvoudig applicaties bouwen, verpakken, verzenden en uitvoeren als lichtgewicht, draagbare, onafhankelijke containers, die vrijwel overal kunnen worden uitgevoerd.

![](https://upload.wikimedia.org/wikipedia/commons/4/4e/Docker_%28container_engine%29_logo.svg)

* ## Voordelen van Docker

### - Consistentie en portabiliteit:
De inkapseling van applicaties en hun afhankelijkheid binnen Docker-containers zorgt voor consistente prestaties in verschillende omgevingen. Dit vorkomt het vaak voorkomende probleem dat software perfect functioneert op één machine, maar problemen ondervindt bij de overdracht naar andere ontwikkel-, test- of productieomgevingen.

### - Isolatie en veiligheid:
Docker zorgt voor isolatie en veiligheid door de implementatie van applicatie-isolatie. Elke container opereert binnen zijn eigen specifieke omgeving, waardoor de potentiële gevolgen van eventuele problemen binnen één enkele container, tot een minimum worden beperkt. Bovendien kunnen containers werken met aangepaste beveiligingsconfiguraties, waardoor de algemene systeembeveiliging word versterkt.

### - Efficiëntie en snelheid:
De inzet van containers biedt zowel efficiëntie als snelheid voordelen. Door de hostkernel te delen en licht van gewicht te zijn, hebben containers minder bronnen nodig in vergelijking met traditionele virtuele machines (VM's). Als gevolg hiervan kan een groter aantal containers op dezelfde hardware worden uitgevoerd, wat dan weer zorgt voor snellere opstarttijden.

### - **CI/CD** (Continuous Integration/Continuous Deployment):
Docker kan goed integreren met CI/CD tools. Dit kan helpen bij het bouwen, testen en uitvoeren van applicaties. Hierdoor wordt het softwareleveringsproces versnelt en zijn frequente en betrouwbare releases mogelijk.

### - Goede deelbaarheid:
De mogelijkheid om Docker-images makkelijk te delen via Docker Hub of andere containerregisters stimuleert samenwerking en vergemakkelijkt het hergebruik van bestaande images. Dit helpt bij het samenwerken binnen en tussen teams, waardoor afbeeldingen eenvoudig kunnen worden aangepast en hergebruikt.

* ## Installatie-instructies

### Docker installeren op Windows
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.pentagram.com%2Fwork%2Fwindows%2Fstory&psig=AOvVaw0d8Lbxp1hRtXR-hIe60cDi&ust=1716733101937000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqFwoTCPjSxKj_qIYDFQAAAAAdAAAAABAE)
1. Ga naar de Docker website voor Windows (https://docs.docker.com/docker-for-windows/install/) en download de Docker Desktop installer voor Windows.

2. Voer de Docker Desktop installer.exe uit door hierop te dubbelklikken.

3. In deze installer kan je er voor kiezen om WSL 2 te gebruiken in plaats van de Hyper-V optie indien gewenst.

4. Voer de verdere instructies van het installatie-programma uit om de installatie te voltooien.

5. Eens de installatie succesvol is, kan je het installatie-programma sluiten.

### Docker installeren op Mac
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.flaticon.com%2Ffree-icon%2Fmac-os-logo_2235&psig=AOvVaw3ARrCClVSPjml6cZd-WqLD&ust=1716733125745000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqFwoTCIDLhrT_qIYDFQAAAAAdAAAAABAE)
1. Ga naar de Docker website voor Mac (https://docs.docker.com/desktop/install/mac-install/) en download de Docker Desktop installer voor Mac.

2. Dubbelklik op de Docker.dmg bestand om hem te openen.

3. Sleep het Docker bestand naar het Applicaties mapje.

4. Ga naar het Applicaties mapje en dubbelklik op de Docker.app om deze te openen.

* ## Basiscommando's

* ## Dockerfile

* ## Docker Compose

