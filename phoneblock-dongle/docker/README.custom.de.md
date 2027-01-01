# Answerbot2 für Lausbua/phoneblock – Amtskennziffer im Docker-Container

**Basis:** Der Fork basiert auf Upstream-Commit
`de4a7d94d6a3c98c46b385be299b0d0b297c48ce` (28.12.2026).
Diese Überarbeitung integriert den Review zu PR #963 in den Fork mit
Testnummern und SIP-BYE-Digest-Authentifizierung.
Für den Testbranch `feature/pbx-review-test` veröffentlicht der Workflow
das Image mit dem Tag `pbx-review-test` statt `latest`.

## 1. Was geändert wird

Ausschließlich Answerbot2, also der native Linux-Port der Dongle-Firmware;
kein Java-Answerbot, keine Änderung an PhoneHash.java, keine Datenbank.

`firmware/core/sip_parse.c` enthält `normalize_e164()`, aufgerufen von
`firmware/main/sip_register.c` vor der lokalen Sperrlisten-/Whitelist-Abfrage
und der Serverabfrage. Im Linux-Build aktiviert eine nichtleere numerische
Umgebungsvariable `PHONEBLOCK_ADDITIONAL_NUMBER_PREFIX` den TK-Anlagen-Modus.
Der Linux-Einstiegspunkt `main_linux.c` liest und validiert die Variable
beim Start, auch unter Debian ohne Docker. Ungültige Werte werden mit
Fehlermeldung und Exitcode 1 abgelehnt. Die SIP-Logik entfernt die
Amtskennziffer vor der unveränderten `normalize_e164()`-Funktion.
Eine Änderung in Unraid erfordert das Neuerstellen des Containers.
Standard: leer (bisheriger Codepfad). Auf ESP32 ist die Einstellung deaktiviert.
Die Landesvorwahl stammt weiterhin aus der Konfiguration (Deutschland: +49).

| Eingehende SIP-ID | Ausgabe bei ENV=0, Land +49 |
| --- | --- |
| 0017612345678 | +4917612345678 |
| 00031123456789 | +31123456789 |
| 00031612345678 | +31612345678 |
| 0004917612345678 | +4917612345678 |
| 100 | 100 (interne Nebenstelle, keine Rufnummernabfrage) |
| +31612345678 | +31612345678 |
| 0+31612345678 | +31612345678 |
| 0 (030) 123-456 | +4930123456 |
| 000031612345678 | 000031612345678 (ungültig, keine Rufnummernabfrage) |
| +4912345678901234 | +4912345678901234 (zu lang, keine Rufnummernabfrage) |
| **622 | **622 (interne Kennung, nicht E.164) |

Die aktivierte Funktion entfernt höchstens ein konfiguriertes Präfix und
wendet dann den vorhandenen Länder-Wählplan (`dial_rules_for()`) an:
internationale Zugangskennzahl vor nationaler Verkehrsausscheidungsziffer.
Bereits mit Plus beginnende Nummern werden nicht von der Amtskennziffer
befreit, wohl aber von üblichen Trennzeichen. Externe Ergebnisse müssen
mit '+' beginnen, danach 2–15 ASCII-Ziffern enthalten und dürfen nicht mit
'+0' beginnen. Bei ungültigem Ergebnis wird die ursprüngliche SIP-ID (innerhalb der
vorhandenen Puffergrenzen) im Anrufprotokoll angezeigt, ohne Rufnummernabfrage.
Nicht mit '+' beginnende Nummern ohne Amtskennziffer gelten als interne
Nebenstellen. Das ist eine **syntaktische E.164-Prüfung**, keine Prüfung
real vergebener Landes- und Teilnehmerrufnummern. Anonyme Identitäten behalten
die bisherige Behandlung. Die separate Normalisierung handgetippter Fritz!Box-Sperreinträge
und CardDAV-Kontakte (`phone_norm.c`) bleibt bewusst unverändert.
Bekannte Kontakte können weiterhin ohne Serverabfrage mit der rohen ID
protokolliert werden (Upstream-Verhalten).

**Wichtig: Mehrdeutigkeit.** Aktiviert gilt die Annahme der OpenScape-Anlage:
nicht mit '+' beginnende externe Rufnummern sind mit einer zusätzlichen 0
signalisiert. Eine *nicht* mit Amtskennziffer versehene internationale
Nummer wie 0031612345678 ist nicht zuverlässig von einer deutschen Nummer
mit Amtskennziffer zu unterscheiden und würde in diesem Modus falsch als
deutsche Nummer interpretiert. Ein Fallback nach Fehlschlag ist ungeeignet:
00176... wäre im alten Code bereits als +176... interpretiert worden.
Wenn externe Anrufe gemischt mit und ohne Amtskennziffer eintreffen, muss
zunächst die Telefonanlage/SIP-Quelle vereinheitlicht werden. Keine
Ländercode-Heuristik oder geratenen Sonderfälle.

### Zusätzliche Testnummern

Optional in Unraid oder Docker Compose setzen:

```yaml
environment:
  PHONEBLOCK_ADDITIONAL_NUMBER_PREFIX: "0"
  PHONEBLOCK_TEST_NUMBERS: "776,123,456"
```

**Die Webinterface-Option „Lokale Testanrufe annehmen“ muss aktiv sein.**
Ist sie ausgeschaltet, werden sowohl die konfigurierte ENV-Liste als auch
die bisherigen Sternchen-Testanrufe ignoriert. Die Option wird weiterhin
über das Webinterface gesteuert; die ENV-Liste aktiviert sie nicht automatisch.

- Kommagetrennte Liste mit 1–15 ASCII-Ziffern je Testnummer; optional
  Leerzeichen/Tabulatoren um die Einträge. Leere/ungültige Einträge
  matchen nicht. Leere/nicht gesetzte Variable lässt nur den
  bisherigen Sternchen-Modus bei aktivierter Option zu.
- Exakter Vergleich der SIP-From-Anruferkennung **vor** der
  Amtskennziffer- und E.164-Normalisierung; 776 entspricht nicht 0776,
  +49776 oder 7760. Führende Nullen bleiben beim Vergleich erhalten.
- Der Testpfad läuft weiterhin vor der Spam-Abfrage, markiert
  `PB_ASSESS_TEST`, zählt nicht als normaler Spam-Anruf und ruft
  keine PhoneBlock-Spam-Meldung auf.
- Keine IP-/SIP-Authentifizierungsprüfung zusätzlich zur bestehenden
  Anrufverarbeitung. Der Testmodus ist keine Sicherheitsgrenze:
  Anruferkennungen können gefälscht sein. Nur vertrauenswürdige
  SIP-Anlagen nutzen und die Option nach dem Test wieder ausschalten.
- Die neue Liste gilt nur auf Linux (Answerbot2); ESP32 bleibt unverändert.

| SIP-From | Weboption an | Weboption aus |
| --- | --- | --- |
| 776 | Test | normaler Prüfpfad |
| 123 | Test | normaler Prüfpfad |
| 7760 | normaler Prüfpfad | normaler Prüfpfad |
| **622 | Test | normaler Prüfpfad |

Im PBX-Modus bleibt eine nicht als Test ausgewählte interne Nebenstelle
ohne Amtskennziffer im Anrufprotokoll sichtbar, ohne Rufnummernabfrage.

### Ältere Installationsschritte (historisch)

Wenn der frühere Amtskennziffer-Patch bereits eingespielt wurde, verwende
nur `answerbot2-testnummern-update.patch`. Andernfalls verwende den
kombinierten `answerbot2-amtskennziffer-testnummern.patch` oder das
gleichnamige ZIP mit allen geänderten Dateien. Nie beide Patches auf
demselben Ausgangsstand anwenden.

## 2. Patch auf deinen Fork anwenden (Git Bash, Linux)

Falls noch nicht ausgecheckt:
```bash
git clone https://github.com/Lausbua/phoneblock.git
cd phoneblock
git remote add upstream https://github.com/haumacher/phoneblock.git
git fetch upstream --tags
git switch -c feature/amtskennziffer
```

Wenn die Branch bereits existiert, statt des letzten Befehls
`git switch feature/amtskennziffer`. Bei einem vorhandenen Checkout
zuerst `git status` und `git pull --ff-only` prüfen; den Remote nur
hinzufügen, falls er noch nicht existiert.

Den heruntergeladenen Patch neben den Checkout legen:
```bash
git apply --check ../answerbot2-amtskennziffer-testnummern.patch
git apply ../answerbot2-amtskennziffer-testnummern.patch
git diff --check
git status
```

Alternativ das ZIP im Repository-Wurzelverzeichnis entpacken (enthält nur
geänderte/neue Dateien inklusive verstecktem Workflow-Verzeichnis).
**Nur eine der beiden Varianten anwenden.** Beim ZIP-Überschreiben auf
lokale Änderungen achten; der Patch ist wegen seiner Kontextprüfung zu
bevorzugen. Im ZIP arbeitet der Entrypoint weiterhin mit Modus 755;
die Dockerfile erzwingt zusätzlich den Ausführungsmodus beim COPY.

```bash
git add phoneblock-dongle/firmware/main/sip_register.c phoneblock-dongle/firmware/test/test_invite_linux.c phoneblock-dongle/firmware/core/sip_parse.c phoneblock-dongle/firmware/core/sip_parse.h phoneblock-dongle/firmware/test/test_sip_parse.c phoneblock-dongle/docker/entrypoint.sh phoneblock-dongle/docker/Dockerfile.custom phoneblock-dongle/docker/Dockerfile.custom.dockerignore phoneblock-dongle/docker/README.custom.de.md .github/workflows/answerbot2-custom.yml
git commit -m "Answerbot2: optional PBX prefix and custom AMD64 Docker build"
git push -u origin feature/amtskennziffer
```

## 3. Automatisierter Build auf GitHub (ohne Docker Hub Token)

Der Workflow `.github/workflows/answerbot2-custom.yml` ist getrennt von
der offiziellen Release-Pipeline. Die Original-Workflow-Dateien und die
offizielle Dockerfile bleiben unverändert.

Der Branch `feature/pbx-review-test` baut und veröffentlicht separat
`ghcr.io/lausbua/phoneblock-answerbot2:pbx-review-test` und den Commit-Tag.
Der Tag `latest` bleibt beim Test unverändert. Nach erfolgreicher Überprüfung
kann ein normaler Build von `feature/amtskennziffer` den stabilen Tag aktualisieren.

1. Auf GitHub im Fork **Actions** öffnen und Workflows bei Bedarf aktivieren.
2. **Answerbot2 custom (AMD64)** auswählen. Der Push auf
   `feature/amtskennziffer` (oder master mit den neuen Dateien) löst den Build aus.
   Für manuelles Starten muss der Workflow auch auf der Default-Branch
   vorhanden sein; nach Merge in master ist **Run workflow** verfügbar.
3. Der Job testet zuerst die C-Normalisierung auf dem Runner. Danach baut
   er in einem AMD64-Debian-Trixie-Container mit dem vorhandenen
   `debian/ci-build.sh --test` das echte Debian-Paket aus deinem Checkout.
   `fetch-depth: 0` und die Tag-Prüfung sind erforderlich, weil
   `build-deb.sh` die Version aus einem erreichbaren `dongle-v*` Tag ableitet.
4. Das fertige amd64-DEB steht als Actions-Artefakt
   **answerbot2-debian-amd64** bereit.
5. Die neue Dockerfile installiert dieses lokale DEB samt Laufzeitabhängigkeiten
   über Debian APT; sie lädt nie das unveränderte PhoneBlock-DEB aus dem
   offiziellen PhoneBlock-APT-Repository. Sie behält UID 100/GID 101,
   Entrypoint, Gesundheitsprüfung und dauerhaften Datenpfad bei.
6. Ein Smoke-Test prüft den Start, /health und die ENV-Einstellung.
7. Nur bei Erfolg publiziert der Workflow mittels eingebautem GITHUB_TOKEN
   das Image `ghcr.io/lausbua/phoneblock-answerbot2:latest` und einen
   zusätzlichen Tag mit dem vollständigen Commit-Hash.

Das Paket kann beim ersten Publish privat sein. Für den einfachen Pull:
GitHub-Profil -> Packages -> phoneblock-answerbot2 -> Package settings ->
Change visibility -> Public. Veröffentliche nur deinen Quellcode/Fork
und Build-Artefakte, keine persönliche dongle.conf, Zugangsdaten oder Token.
Wenn das Repository oder die Organisationsregeln das Publishing untersagen,
müssen die Actions-/Package-Berechtigungen angepasst werden. Die
Workflow-Berechtigungen enthalten contents:read und packages:write.
Prüfe bei einer Veröffentlichung die upstream GPL-Lizenzpflichten;
der öffentliche Fork enthält den korrespondierenden geänderten Quellcode.

## 4. Alternativ: lokaler Docker-Build

Im sauberen Git-Checkout mit Docker (Linux oder Git Bash; unter Windows
ggf. Pfad-Mapping von Docker Desktop beachten):

```bash
rm -rf phoneblock-dongle/dist
docker run --rm --platform linux/amd64 -v "$PWD":/src -w /src/phoneblock-dongle debian:trixie debian/ci-build.sh --test
docker build --platform linux/amd64 -f phoneblock-dongle/docker/Dockerfile.custom -t answerbot2-custom:local phoneblock-dongle
```

Voraussetzungen aus `debian/control`: debhelper-compat (=13), pkgconf,
libcjson-dev, libsrtp2-dev, libcurl4-openssl-dev, libssl-dev,
libmicrohttpd-dev, python3; Git, dpkg-dev und die Build-Werkzeuge werden vom
bestehenden CI-Skript bzw. APT bereitgestellt. Kein Maven, keine ESP-IDF.
Für den Docker-Build muss genau ein `phoneblock-dongle_*_amd64.deb` in
`dist/` liegen (kein dbgsym). Die Dockerfile nimmt die zur Trixie-ABI
passenden Laufzeitabhängigkeiten aus dem DEB.

## 5. Unraid

Bei einem bestehenden Answerbot2 zuerst dessen Datenverzeichnis sichern und
den alten Container stoppen, um Port-/SIP-Registrierungskonflikte zu vermeiden.
Nach erfolgreichem GitHub-Workflow: Docker -> Add Container (oder vorhandenen
Answerbot2-Container bearbeiten).

| Feld | Wert |
| --- | --- |
| Name | phoneblock-answerbot2 |
| Repository | ghcr.io/lausbua/phoneblock-answerbot2:latest |
| Network Type | Host |
| Host Path | /mnt/user/appdata/phoneblock-answerbot2 |
| Container Path | /var/lib/phoneblock |
| Variable | PHONEBLOCK_ADDITIONAL_NUMBER_PREFIX = 0 |
| Variable (optional) | PHONEBLOCK_TEST_NUMBERS = 776,123,456 |
| Variable | TZ = Europe/Berlin |
| Variable | PHONEBLOCK_WEB_PORT = 8090 (Beispiel, freien Port wählen) |
| Optional, kurzzeitig zum Test | PHONEBLOCK_LOG_LEVEL = info |

Alternativ auf dem Unraid-Terminal:
```bash
docker run -d --name phoneblock-answerbot2 --network host --restart unless-stopped -v /mnt/user/appdata/phoneblock-answerbot2:/var/lib/phoneblock -e TZ=Europe/Berlin -e PHONEBLOCK_WEB_PORT=8090 -e PHONEBLOCK_ADDITIONAL_NUMBER_PREFIX=0 -e PHONEBLOCK_TEST_NUMBERS=776,123,456 ghcr.io/lausbua/phoneblock-answerbot2:latest
```

Den Web-Port auf dem Host direkt aufrufen: http://UNRAID-IP:8090/.
SIP- und RTP-Ports sind standardmäßig UDP 15060 und UDP 16000, bei
Host-Netzwerk ohne Docker-Port-Mapping. Prüfe, dass sie frei sind und
die Telefonanlage den Host erreicht. Für die OpenScape Business
(192.168.0.250 aus deinem früheren Setup) manuelle SIP-Einrichtung
statt Fritz!Box-Autoprovisionierung verwenden; SIP-Benutzer und Kennwort
für die vorgesehene Nebenstelle eintragen. Im Webinterface das Land
Deutschland (+49) und das PhoneBlock-Konto konfigurieren.
Die alte Java-Answerbot-ENV-Konfiguration ist nicht kompatibel.

Zum Test (für kurze Zeit Log-Level info setzen):
```bash
docker logs -f phoneblock-answerbot2
```
Bei echten Anrufen nach `caller URI=... raw=... normalized=...` suchen.
Erwartet: raw=0017612345678 normalized=+4917612345678 sowie
raw=00031... normalized=+31... . Info protokolliert SIP-Nachrichten
mit Rufnummern, daher anschließend wieder auf warn stellen.
Bei Bedarf das alte Image und die gesicherte Konfiguration als Rollback nutzen.

## 6. Verifikation und Grenzen

Historische Prüfung der ersten Fork-Version aus dem bereitgestellten Archiv:
- `make -C phoneblock-dongle/firmware/test test_sip_parse test_phone_norm`
  (GCC, -Wall -Wextra -Werror).
- test_sip_parse: 321 Tests, 0 Fehler (PBX-Fälle und Testnummern).
- test_phone_norm: alle Tests bestanden (unveränderte Sperrlisten-Logik).
- Docker-Entrypoint: Shell-Syntaxprüfung; ungültige ENV 'abc' Exitcode 1.
- Workflow als YAML geparst, Patch gegen den Archivstand geprüft.

Nicht lokal ausgeführt: Debian-Paketbuild, vollständige Linux-Tests, Docker-Build,
Container-Smoke-Test, GHCR-Publish, Installation auf Unraid, Registrierung an
der tatsächlichen OpenScape und realer Spam-Abgleich. Docker sowie
libcjson/libsrtp2/libmicrohttpd-Entwicklungsbibliotheken sind in der
Bearbeitungsumgebung nicht verfügbar. Der erweiterte test_invite_linux
(SIP-Integrationstest mit Testnummern und PB_ASSESS_TEST) konnte deshalb
nicht kompiliert/ausgeführt werden; er läuft im CI-Linux-Testziel.
GitHub Actions soll diese
Build-Schritte prüfen. Es wurde kein Image veröffentlicht und kein Commit
in den GitHub-Fork geschrieben. Es wird keine tatsächliche Rufnummernvergabe
oder Kompatibilität aller TK-Anlagen garantiert.
