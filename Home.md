# Deploy Pipeline
## Trigger:
- **Push**: Die Pipeline wird ausgelöst, wenn Änderungen in den `main`-Branch gepusht werden.

## Job:
- **build**: Ein Job, der auf einem Ubuntu-Host (`ubuntu-latest`) ausgeführt wird.

## Schritte (Steps):

### 1. Checkout des Repositories:
- **Action**: `actions/checkout@v3`
- **Beschreibung**: Dieser Schritt sorgt dafür, dass der Code aus dem GitHub-Repository auf den Runner heruntergeladen wird, sodass er in den folgenden Schritten verwendet werden kann.

### 2. Erstellen des Docker-Images:
- **Name**: `Build the Docker image`
- **Befehl**: `docker build -t lgleeson123/biztrips-2023-testing .`
- **Beschreibung**: Dieser Schritt baut das Docker-Image aus dem aktuellen Verzeichnis (`.`) und taggt es als `lgleeson123/biztrips-2023-testing`. Es verwendet dabei die im Repository enthaltene `Dockerfile`, um das Image zu erstellen.

### 3. Login bei Docker Hub:
- **Name**: `Log in to Docker Hub`
- **Befehl**: `docker login -u lgleeson123 -p ${{ secrets.DOCKER_ACCESS_TOKEN }}`
- **Beschreibung**: In diesem Schritt meldet sich die Pipeline bei Docker Hub mit dem Benutzernamen `lgleeson123` und einem geheimen Zugangstoken (`DOCKER_ACCESS_TOKEN`), das sicher aus den GitHub Secrets geladen wird, an. Dies ermöglicht es der Pipeline, auf Docker Hub zuzugreifen und das Image zu pushen.

### 4. Pushen des Docker-Images:
- **Name**: `Push the Docker image`
- **Befehl**: `docker push lgleeson123/biztrips-2023-testing`
- **Beschreibung**: Nachdem das Docker-Image erfolgreich gebaut und das Login bei Docker Hub durchgeführt wurde, wird das Image `lgleeson123/biztrips-2023-testing` auf Docker Hub hochgeladen. Dadurch wird das Image im Docker Hub für die weitere Nutzung verfügbar.

## Jobs:
- **deploy**: Ein Job, der auf einem Ubuntu-Host (`ubuntu-latest`) ausgeführt wird.
- **deploy**: Build Stage muss fertig sein um augeführt zu werden.

## Schritte (Steps):

### 1. Checkout des Repositories:
- **Name**: `Checkout repository`
- **Action**: `actions/checkout@v4`
- **Beschreibung**: Dieser Schritt sorgt dafür, dass der Code aus dem GitHub-Repository auf den Runner heruntergeladen wird, sodass er in den folgenden Schritten verwendet werden kann.

### 2. Set up Docker:
- **Name**: `Set up Docker`
- **Action**: `docker/setup-buildx-action@v3`
- **Beschreibung**: In diesem Schritt wird Docker auf dem Runner eingerichtet, um Docker-Container zu verwenden. Die `buildx`-Funktion wird aktiviert, um erweiterte Build-Optionen zu ermöglichen.

### 3. Pull des Docker-Images:
- **Name**: `Pull the Docker image`
- **Befehl**: `docker pull lgleeson123/biztrips-2023-testing:latest`
- **Beschreibung**: In diesem Schritt wird das Docker-Image `lgleeson123/biztrips-2023-testing` mit dem Tag `latest` von Docker Hub heruntergeladen.

### 4. Extrahieren der App-Dateien aus dem Container:
- **Name**: `Extract app files from the container`
- **Befehl**: 
  ```bash
  container_id=$(docker create lgleeson123/biztrips-2023-testing:latest)
  mkdir -p ./app/build
  docker cp $container_id:/app/build ./app/
  docker rm $container_id
- **Beschreibung**: Dieser Schritt erstellt einen Container aus dem heruntergeladenen Docker-Image, extrahiert die Build-Dateien der App aus dem Container und speichert sie im lokalen Verzeichnis ./app/build. Anschließend wird der Container entfernt.
### 5. Installieren des Netlify CLI:
- **Name**: `Install Netlify CLI`
- **Befehl**: `npm install -g netlify-cli`
- **Beschreibung**: In diesem Schritt wird das Netlify CLI (Command Line Interface) global auf dem Runner installiert, um die Bereitstellung auf Netlify zu ermöglichen.
### 6. Deployment auf Netlify:
- **Name**: `Deploy to Netlify`
- **Befehl**: `netlify deploy --dir=./app/build --prod`
- **Umgebungsvariablen**:
`NETLIFY_AUTH_TOKEN`: Das geheime Token für die Netlify-Authentifizierung aus den GitHub Secrets.
`NETLIFY_SITE_ID`: Die Site-ID für die Netlify-Webseite aus den GitHub Secrets.
- **Beschreibung**: In diesem Schritt wird die App mithilfe des Netlify CLI auf Netlify bereitgestellt. Das Verzeichnis ./app/build enthält die bereitgestellten Dateien, und der --prod-Schalter sorgt dafür, dass die Bereitstellung auf der Produktionsumgebung von Netlify erfolgt.
### 7. Verifizierung der Bereitstellung:
- **Name**:`Verify Deployment`
- **Befehl**: `echo "Deployment to Netlify complete. You can check the site at your Netlify URL."`
- **Beschreibung**: Nachdem die Bereitstellung abgeschlossen ist, wird eine Bestätigung ausgegeben, die darauf hinweist, dass das Deployment erfolgreich war. Die URL der Netlify-Site kann überprüft werden.

## GitHub Actions Pipeline: Testing

### Übersicht

Diese Pipeline wird automatisch bei jedem Push ausgeführt, außer auf dem main-Branch. Sie dient dazu, eine Node.js-Anwendung zu testen. Die Pipeline installiert alle benötigten Abhängigkeiten und führt die definierten Tests aus.

### Trigger

Die Pipeline wird durch einen push-Event gestartet, wobei der Branch main ausgeschlossen ist. Das bedeutet, dass Änderungen auf anderen Branches automatisch die Pipeline auslösen.

Jobs

### Job: test

Der Job läuft auf einem Ubuntu-Host (ubuntu-latest) und besteht aus den folgenden Schritten:

1.  **Checkout des Repositorys** Der Quellcode des Repositorys wird mit der GitHub Action actions/checkout@v4 überprüft.
    
2.  **Node.js einrichten** Node.js in der Version 20 wird mit der Action actions/setup-node@v4 eingerichtet.
    
3.  **Abhängigkeiten installieren** Mit dem Befehl npm install werden alle in der Anwendung definierten Abhängigkeiten installiert.
    
4.  **Tests ausführen** Mit dem Befehl npm run test werden die Tests der Anwendung ausgeführt.
    

### Zweck

Die Pipeline dient dazu, die Qualität des Codes zu sichern, indem sie:

1.  Den aktuellen Code aus dem Repository herunterlädt.
    
2.  Die passende Node.js-Umgebung mit Version 20 einrichtet.
    
3.  Die Abhängigkeiten der Anwendung installiert.
    
4.  Die Tests der Anwendung ausführt.

# Rollen und Verantwortlichkeiten
@Martin | End-to-End Tests
@Jack | Unit Tests
@Liam | CI/CD Pipelines

# Testumgebung
**Unit Testing:** Jest
**Component Testing:** Cypress
**E2E Testing:**Cypress

# Test Cases
| **TestID** | **User Story**                                                        | **Erwartetes Ergebnis**                                                                                       |
|------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 1          | Ich als Benutzer kann alle Business Trips sehen                       | Es werden mir alle 3 Business Trips angezeigt.                                                               |
| 2          | Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern | Im Februar werden alle 2 Business Trips angezeigt.                                                           |
| 3          | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen. | Wenn auf den "Add to Wishlist"-Button gedrückt wird, wird der Business Trip auf der Wishlist ersichtlich.    |
| 4          | Ich als Benutzer kann einen Business Trip aus meiner Wishlist entfernen. | Wenn der "delete Item"-Button gedrückt wird, dann wird der Business Trip aus der Wishlist entfernt.          |
| 5          | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen. | Wenn der "empty wishlist"-Button gedrückt wird, dann werden alle Business Trips aus der Wishlist entfernt.   |
| 6          | Ich als Benutzer kann jeden Business Trip nur einmal in die Wishlist packen. | Wenn ein Business Trip bereits auf der Wishlist enthalten ist, dann wird bei erneutem Drücken des "Add to Wishlist"-Buttons eine Fehlermeldung angezeigt. |
| 7          | Ich als Benutzer kann jeden Business Trip favoritisieren. | Wenn ein trip favorisiert wird, ist das Herz ausgefüllt. |

## Reflexion über das Lernen von GitHub Actions-Pipelines von Liam Gleeson

In den letzten Wochen habe ich mich intensiv mit GitHub Actions-Pipelines auseinandergesetzt und dabei vieles gelernt. Es war eine spannende und herausfordernde Erfahrung, die mir neue Perspektiven auf die Automatisierung von Entwicklungsprozessen eröffnet hat.

### Der Anfang: Komplex, aber lohnenswert

Am Anfang war es ein wenig überwältigend, die YAML-Syntax zu verstehen und die vielen verschiedenen Möglichkeiten zu entdecken, die GitHub Actions bietet. Aber mit jeder neuen Pipeline, die ich geschrieben oder angepasst habe, wurde es klarer, wie mächtig und flexibel dieses Tool ist. Ich habe gelernt, dass eine klare Struktur und ein gutes Verständnis der Grundlagen entscheidend sind, um effektive Pipelines zu erstellen.

### Das Gelernte im Überblick

1.  **Trigger verstehen:**Ich habe gelernt, wie man Pipelines so konfiguriert, dass sie nur bei bestimmten Ereignissen ausgeführt werden, z. B. bei einem Push auf einen bestimmten Branch. Besonders spannend fand ich, wie man bestimmte Branches wie main von der Ausführung ausschließen kann.
    
2.  **Jobs und Schritte:**Ein großer Fortschritt war für mich, zu verstehen, wie man Jobs in einzelne Schritte aufteilt. Dadurch konnte ich besser nachvollziehen, wie GitHub Actions intern arbeitet und wie die verschiedenen Teile zusammenwirken.
    
3.  **Abhängigkeiten und Umgebungen:**Es war lehrreich zu sehen, wie man mit Actions wie actions/setup-node spezifische Entwicklungsumgebungen einrichtet. Besonders nützlich fand ich die Möglichkeit, die Node.js-Version explizit anzugeben.
    
4.  **Automatisierung und Tests:**Der vielleicht größte Aha-Moment war, wie einfach sich wiederkehrende Aufgaben wie das Installieren von Abhängigkeiten oder das Ausführen von Tests automatisieren lassen. Das hat mir gezeigt, wie viel Zeit durch solche Workflows eingespart werden kann.
    

### Herausforderungen und Erkenntnisse

Eine der größten Herausforderungen war es, Fehler in der Pipeline zu debuggen. Besonders, wenn die Ausgaben in der GitHub Actions-Oberfläche nicht sofort klar waren, musste ich tief recherchieren und manchmal sogar den Code anpassen, um die Ursache zu finden. Dadurch habe ich aber auch gelernt, wie wichtig Logging und klare Fehlermeldungen sind.

Ich habe auch verstanden, dass eine gute Dokumentation unerlässlich ist. Nur so können Teams Pipelines nachvollziehen, warten und weiterentwickeln. Das Schreiben von Kommentaren und Anleitungen in den YAML-Dateien war dabei ein hilfreicher Schritt.

### Ausblick: Wohin geht die Reise?

Das Erstellen von GitHub Actions-Pipelines hat mein Interesse an CI/CD insgesamt geweckt. Ich möchte mein Wissen in diesem Bereich weiter vertiefen und auch komplexere Workflows ausprobieren, z. B. das Deployment in verschiedene Umgebungen oder das Einbinden von Sicherheits-Checks.

Zusätzlich möchte ich lernen, wie man eigene GitHub Actions erstellt, um noch mehr Kontrolle über die Workflows zu haben und sie besser an spezifische Anforderungen anzupassen.

### Fazit

Das Arbeiten mit GitHub Actions hat mir nicht nur technische Fähigkeiten vermittelt, sondern auch gezeigt, wie wichtig Automatisierung im modernen Entwicklungsprozess ist. Es war eine lohnenswerte Erfahrung, die ich in zukünftigen Projekten sicherlich intensiv nutzen werde. Ich bin stolz auf das, was ich bisher gelernt habe, und freue mich darauf, dieses Wissen weiter auszubauen.