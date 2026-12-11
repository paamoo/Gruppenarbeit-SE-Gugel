# CI/CD Pipeline

GitHub Actions Workflow, der die Quarkus-Anwendung `math-formulas` baut, testet und als
Docker-Image in die private Registry `container-registry.gugel.dev` pusht.

- **Workflow-Datei:** `.github/workflows/build.yml`
- **Image:** `container-registry.gugel.dev/group8/math-formulas`
- **Runner:** GitHub-hosted `ubuntu-latest`
- **Build-Typ:** Quarkus JVM-Mode (JAR auf JRE), Dockerfile `src/main/docker/Dockerfile.jvm`

## Inhalt

- [Glossar](#glossar)
- [Trigger](#trigger)
- [Ausführungsmodell](#ausführungsmodell)
- [Umgebungsvariablen](#umgebungsvariablen)
- [Job und Steps](#job-und-steps)
- [Tag-Strategie](#tag-strategie)
- [Secrets](#secrets)
- [Dockerfile](#dockerfile)
- [Lokale Reproduktion](#lokale-reproduktion)
- [Fehlerbilder](#fehlerbilder)
- [Referenz: vollständiger Workflow](#referenz-vollständiger-workflow)

---

## Glossar

| Kürzel | Bedeutung |
|---|---|
| CI | Continuous Integration — automatisches Bauen/Testen bei jeder Änderung |
| CD | Continuous Delivery — automatische Bereitstellung des Artefakts (Image-Push) |
| Workflow | YAML-Definition unter `.github/workflows/`, durch Events ausgelöst |
| Job | Ausführungseinheit auf einem Runner; dieser Workflow hat einen Job (`build`) |
| Step | Einzelner Schritt im Job (`run`-Kommando oder `uses`-Action) |
| Runner | VM, auf der der Job läuft (`ubuntu-latest`, GitHub-hosted) |
| Action | Wiederverwendbarer Baustein, referenziert über `uses: owner/name@ref` |
| Event | Auslöser (`push`, `pull_request`) |
| `GITHUB_SHA` | Vordefinierte Runner-Variable: 40-stelliger Commit-Hash des auslösenden Commits |
| `github.event_name` | Context-Feld mit dem Namen des auslösenden Events (`push` / `pull_request`) |
| Secret | Verschlüsselter Wert aus den Repo-Settings, im Log maskiert |
| Registry | Image-Speicher (hier privat, HTTPS, Auth erforderlich) |
| Namespace | Gruppen-Scope in der Registry: `group8` |
| JVM-Mode | Quarkus-Paketierung als `quarkus-run.jar` + Layer, Ausführung auf einer JRE |
| UBI8 | Red Hat Universal Base Image 8 (Container-Basis) |

---

## Trigger

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

| Event | Bedingung | Scope |
|---|---|---|
| `push` | Commit landet auf `main` (Merge oder Direkt-Push) | voller Lauf inkl. Registry-Push |
| `pull_request` | PR mit Zielbranch `main`, bei `opened`/`synchronize`/`reopened` | Build + Test + Image-Build, ohne Push |

Pushes auf andere Branches (z. B. `ci/build-pipeline`) lösen den Workflow nicht aus. Erst
ein PR gegen `main` bzw. der Merge auf `main` triggert einen Lauf.

---

## Ausführungsmodell

Login und Push sind über `if: github.event_name == 'push'` an den jeweiligen Steps
konditioniert. Daraus ergeben sich zwei Pfade mit identischem Build, aber
unterschiedlichem Endzustand:

```
pull_request → main   checkout → setup-java → mvn package → docker build        (Stop)
push          → main   checkout → setup-java → mvn package → docker build → login → push
```

Begründung: PR-Läufe validieren den Stand (Build + Tests), veröffentlichen aber kein
Image. Der Push auf `main` ist der freigegebene Stand und wird publiziert. Zusätzlich
liefert GitHub Secrets bei PRs aus Forks grundsätzlich nicht aus; da Login/Push nur im
`push`-Pfad laufen, ist dieser Fall ohnehin ausgeschlossen.

Fail-fast: Jeder Step bricht bei Exit-Code ≠ 0 den gesamten Job ab. Ein fehlgeschlagener
Test in `mvn package` verhindert damit `docker build`, `login` und `push`.

---

## Umgebungsvariablen

```yaml
env:
  REGISTRY: container-registry.gugel.dev
  IMAGE: container-registry.gugel.dev/group8/math-formulas
  VERSION: v1.0
```

| Variable | Verwendung |
|---|---|
| `REGISTRY` | Host-Argument für `docker/login-action` |
| `IMAGE` | Basis-Referenz `<registry>/<namespace>/<name>` für alle `-t`/`push`-Aufrufe |
| `VERSION` | Semantischer Image-Tag; korrespondiert mit `<version>1.0</version>` in `pom.xml` |

Scope ist der gesamte Workflow. `VERSION` ist die einzige Stelle, die für eine neue
Release-Version geändert wird.

---

## Job und Steps

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

`ubuntu-latest` liefert `docker`, `mvn` und `git` vorinstalliert; keine zusätzliche
Toolchain-Installation nötig.

### checkout

```yaml
- uses: actions/checkout@v4
```

Klont das Repository in den Workspace (`$GITHUB_WORKSPACE`). Default: Single-Commit-Checkout
(`fetch-depth: 1`) des auslösenden Refs. Voraussetzung für alle folgenden Steps, da sonst
`pom.xml` und Dockerfile fehlen.

### setup-java

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: 21
    cache: maven
```

| Parameter | Wirkung |
|---|---|
| `distribution: temurin` | Installiert Eclipse Temurin JDK |
| `java-version: 21` | Erforderlich durch `maven.compiler.source/target = 21` in `pom.xml` |
| `cache: maven` | Cached `~/.m2/repository`, Cache-Key aus Hash der `pom.xml`; spart Dependency-Downloads bei Folgeläufen |

### Maven build & test

```yaml
- name: Maven build & test
  run: mvn -B package
```

`package` durchläuft `validate → compile → test → package`. Dabei:

- Kompilierung mit `-parameters` (aus `maven-compiler-plugin`-Config).
- Testausführung über Surefire (`quarkus-junit5`, `rest-assured`); Testklassen unter
  `src/test/java/...`.
- Quarkus-Augmentation via `quarkus-maven-plugin` (`build`, `generate-code`,
  `generate-code-tests`) erzeugt das Layout `target/quarkus-app/`
  (`quarkus-run.jar`, `lib/`, `app/`, `quarkus/`).

`-B` (batch mode) deaktiviert interaktive Prompts und ANSI-Fortschritt → deterministisches
Log. Native-Build ist nicht aktiv (`-Dnative` nicht gesetzt; `skipITs=true`).

### Build image

```yaml
- name: Build image
  run: docker build -f src/main/docker/Dockerfile.jvm -t $IMAGE:$VERSION -t $IMAGE:${GITHUB_SHA::7} -t $IMAGE:latest .
```

| Element | Bedeutung |
|---|---|
| `-f .../Dockerfile.jvm` | JVM-Dockerfile (nicht `native`, `native-micro`, `legacy-jar`) |
| `-t $IMAGE:$VERSION` | Tag `v1.0` |
| `-t $IMAGE:${GITHUB_SHA::7}` | Bash-Substring: erste 7 Zeichen des Commit-Hash → Rückverfolgbarkeit Image → Commit |
| `-t $IMAGE:latest` | beweglicher Tag auf den jeweils letzten Build |
| `.` | Build-Context = Repo-Wurzel; das Dockerfile kopiert daraus `target/quarkus-app/` |

Ein `docker build`, drei Tags auf dieselbe Image-ID (kein Mehrfachbau). Läuft nach
`mvn package`, da das Dockerfile die Maven-Artefakte voraussetzt.

### Login registry

```yaml
- name: Login registry
  if: github.event_name == 'push'
  uses: docker/login-action@v3
  with:
    registry: ${{ env.REGISTRY }}
    username: ${{ secrets.REGISTRY_USER }}
    password: ${{ secrets.REGISTRY_PASSWORD }}
```

Schreibt Credentials in die Docker-Config des Runners (`~/.docker/config.json`), sodass die
folgenden `docker push` gegen `container-registry.gugel.dev` authentifiziert sind. Nur im
`push`-Pfad aktiv.

### Push image

```yaml
- name: Push image
  if: github.event_name == 'push'
  run: |
    docker push $IMAGE:$VERSION
    docker push $IMAGE:${GITHUB_SHA::7}
    docker push $IMAGE:latest
```

Lädt alle drei Tags hoch. Da sie auf dieselbe Image-ID zeigen, werden die Layer nur einmal
übertragen; die weiteren Tags sind Referenzen.

---

## Tag-Strategie

| Tag | Eigenschaft | Zweck |
|---|---|---|
| `v1.0` | unveränderlich | Release-/Abgabeversion, an `pom.xml` gekoppelt |
| `<sha7>` | unveränderlich, eindeutig pro Commit | exakte Rückverfolgbarkeit Image → Quellstand |
| `latest` | beweglich | Zugriff auf den jeweils letzten Push |

Version bump: `VERSION` in `env` ändern (z. B. `v1.1`), parallel `pom.xml` anpassen.

---

## Secrets

| Name | Verwendung |
|---|---|
| `REGISTRY_USER` | Benutzer für `docker/login-action` |
| `REGISTRY_PASSWORD` | Passwort/Token für `docker/login-action` |

Hinterlegt unter **Settings → Secrets and variables → Actions** (Repository Secrets),
verschlüsselt gespeichert, im Log maskiert. Nicht an Fork-PRs ausgeliefert.

---

## Dockerfile

`src/main/docker/Dockerfile.jvm` (relevante Zeilen):

```dockerfile
FROM registry.access.redhat.com/ubi8/openjdk-21:1.23-4
COPY --chown=185 target/quarkus-app/lib/      /deployments/lib/
COPY --chown=185 target/quarkus-app/*.jar     /deployments/
COPY --chown=185 target/quarkus-app/app/      /deployments/app/
COPY --chown=185 target/quarkus-app/quarkus/  /deployments/quarkus/
EXPOSE 8082
USER 185
ENV JAVA_OPTS="-Dquarkus.http.host=0.0.0.0 -Djava.util.logging.manager=org.jboss.logmanager.LogManager"
ENV JAVA_APP_JAR="/deployments/quarkus-run.jar"
```

- **Basis:** UBI8 mit OpenJDK 21, passend zur Java-21-Kompilierung.
- **Vier `COPY`-Layer:** Quarkus trennt `lib/` (Dependencies), `*.jar` (Launcher), `app/`
  (Anwendungsklassen) und `quarkus/` (generierter Runtime-Code). Bei reinen Code-Änderungen
  bleibt der große `lib/`-Layer im Cache unverändert.
- **`USER 185`:** Ausführung als Nicht-Root.
- **`JAVA_OPTS`:** bindet an `0.0.0.0` (Container-extern erreichbar) und setzt den
  JBoss-LogManager.
- **Port:** Die Anwendung lauscht laut `src/main/resources/application.properties` auf
  `quarkus.http.port=8888`. `EXPOSE 8082` ist reine Metadata (Deklaration, kein
  Port-Binding) und beeinflusst den Laufzeit-Port nicht. Mapping daher `-p 8888:8888`.

---

## Lokale Reproduktion

```bash
mvn -B package
docker build -f src/main/docker/Dockerfile.jvm -t math-formulas:v1.0 .
docker run -i --rm -p 8888:8888 math-formulas:v1.0
# HTTP: http://localhost:8888
```

Registry-Push manuell:

```bash
docker login container-registry.gugel.dev
docker tag math-formulas:v1.0 container-registry.gugel.dev/group8/math-formulas:v1.0
docker push container-registry.gugel.dev/group8/math-formulas:v1.0
```

---

## Fehlerbilder

| Symptom | Ursache | Behebung |
|---|---|---|
| `mvn package` schlägt fehl | Test rot oder Java ≠ 21 | Surefire-Log prüfen; `java-version: 21` |
| `docker build`: `target/quarkus-app` fehlt | Maven-Step nicht gelaufen/fehlgeschlagen | Reihenfolge; Maven-Step muss grün sein |
| `login`/`push`: `unauthorized` / `denied` | Secrets falsch oder fehlende Rechte im Namespace | `REGISTRY_USER`/`REGISTRY_PASSWORD`; Namespace `group8` |
| Kein Lauf gestartet | Commit nicht auf `main` und kein PR gegen `main` | PR öffnen bzw. nach `main` mergen |
| Push-Steps übersprungen | Lauf stammt aus `pull_request`, nicht `push` | erwartet — Push nur auf `main` |

---

## Referenz: vollständiger Workflow

```yaml
name: Build & Push

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: container-registry.gugel.dev
  IMAGE: container-registry.gugel.dev/group8/math-formulas
  VERSION: v1.0

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
          cache: maven

      - name: Maven build & test
        run: mvn -B package

      - name: Build image
        run: docker build -f src/main/docker/Dockerfile.jvm -t $IMAGE:$VERSION -t $IMAGE:${GITHUB_SHA::7} -t $IMAGE:latest .

      - name: Login registry
        if: github.event_name == 'push'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ secrets.REGISTRY_USER }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

      - name: Push image
        if: github.event_name == 'push'
        run: |
          docker push $IMAGE:$VERSION
          docker push $IMAGE:${GITHUB_SHA::7}
          docker push $IMAGE:latest
```
