# CI/CD

## Inleiding tot CI/CD

**CI/CD** staat voor **Continuous Integration** en **Continuous Deployment**. Deze softwareontwikkeling methoden richten zich op het automatiseren en verbeteren van het proces van softwarelevering. Dankzij CI/CD kunnen ontwikkelaars snel en betrouwbaar nieuwe code integreren, testen en uitrollen naar productieomgevingen.

![](https://mlops-guide.github.io/MLOps/CICDML/ci-cd.png)

## Voordelen van CI/CD

* ### Snellere feedback en iteratie

CI/CD stelt ontwikkelaars in staat om continu code te integreren en te testen, wat snelle feedback mogelijk maakt. Hierdoor kunnen problemen sneller worden opgespoord en opgelost, wat de ontwikkelcyclus versnelt en de kwaliteit van de software verbetert.

* ### Automatisering en betrouwbaarheid

Door bouw-, test- en implementatieprocessen te automatiseren, zorgt CI/CD voor een betrouwbare en consistente softwarelevering. Automatisering vermindert de kans op menselijke fouten en zorgt voor herhaalbare processen, wat de betrouwbaarheid verhoogt.

* ### Verbeterde samenwerking

CI/CD bevordert de samenwerking tussen ontwikkelaars via versiebeheer en geautomatiseerde integratie. Dit maakt het voor teams gemakkelijker om samen te werken en codewijzigingen te integreren, ongeacht hun locatie.

* ### Verhoogde release-frequentie

Met CI/CD kunnen organisaties vaker en betrouwbaarder nieuwe versies uitbrengen. Hierdoor komen nieuwe functies en verbeteringen sneller bij de eindgebruikers, wat de gebruikerservaring verbetert en een concurrentievoordeel oplevert.

* ### Continue monitoring en feedback

CI/CD omvat ook voortdurende monitoring van applicatieprestaties en gebruikersfeedback. Dit helpt om problemen in productie te identificeren en snel verbeteringen door te voeren op basis van de gebruikerservaringen.

## CI/CD Pipeline Componenten

![](https://assets-global.website-files.com/63be581d2ba7e2379349ddfa/63c401971a14158af72d51a0_ci-cd-pipeline-main.png)

### Source Code Management (SCM)

SCM-systemen zoals Git worden gebruikt voor het beheren van broncode en versiebeheer. Ontwikkelaars checken code in en uit SCM-repositories om samen te werken en wijzigingen bij te houden.

### Continuous Integration (CI)

CI-servers zoals Jenkins, GitLab en CircleCI bouwen en testen automatisch codewijzigingen. CI stelt ontwikkelaars in staat om hun code continu te integreren en te valideren via geautomatiseerde tests.

### Continuous Deployment (CD)

CD-tools sturen applicaties automatisch naar verschillende omgevingen (review, staging, productie).

## Basiscommando's voor CI/CD Tools

### Git Clone

Gebruik dit om een repository naar je lokale machine te klonen.

```
git clone <repository_url>
```

### Git Commit

Met dit commando leg je wijzigingen vast in de lokale repository.

```
git commit -m "Commit boodschap"
```

### Git Push

Stuur je lokale commits naar een remote repository.

```
git push origin <branch_name>
```

### Docker Build

Bouw Docker images vanuit een Dockerfile.

```
docker build <image>
```

### Docker Push

Stuur een Docker image naar een Docker registry.

```
docker push <image>
```

## YAML Configuratie voor CI/CD

### Voorbeeld van een eenvoudige CI/CD-configuratie in GitLab CI/CD:

```yaml
stages:
  - build
  - test
  - deploy

build_job:
  stage: build
  script:
    - echo "Building the application..."

test_job:
  stage: test
  script:
    - echo "Running tests..."

deploy_job:
  stage: deploy
  script:
    - echo "Deploying to production..."
```
<sub>[Bron voorbeeld code](https://delta-dev-software.fr/gitlab-ci-cd-with-example)</sub>

![](https://miro.medium.com/max/3840/1*5YnlTgYQrRExQUzSwR4Opg.png)
