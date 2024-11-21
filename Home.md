# Dokumentation der Pipelines
## CI Pipeline
## Trigger:
- **Push**: Die Pipeline wird ausgelöst, wenn Änderungen in den `main`-Branch gepusht werden.

## Jobs:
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

## Netlify-deploy Pipeline