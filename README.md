<img align="right" src="phoneblock/src/main/webapp/assets/img/app-logo.svg"/>

# PhoneBlock
Der Spam-Filter für dein Telefon (FRITZ!Box oder Mobil) - keine Kosten, keine Zusatzhardware

* [PhoneBlock-Homepage](https://phoneblock.net/)
* [Installation SPAM-Anrufbeantworter in der Fritz!Box](https://phoneblock.net/phoneblock/anrufbeantworter)
* [Installation Blocklist-Telefonbuch in der Fritz!Box](https://phoneblock.net/phoneblock/setup)
* [Installation PhoneBlock Mobile auf Android-Mobiltelefonen](https://phoneblock.net/phoneblock/setup-android)
* [Installation PhoneBlock auf iPhones](https://phoneblock.net/phoneblock/setup-iphone)
* [Berichte über aktuelle Werbeanrufer](https://phoneblock.net/phoneblock/status)
* [Fragen und Antworten zu PhoneBlock](https://phoneblock.net/phoneblock/faq)
* [API für Entwickler](https://phoneblock.net/phoneblock/api)
* [Spende für den Betrieb von PhoneBlock](https://phoneblock.net/phoneblock/support)


## Über diesen Fork

**Dies ist ein unabhängiger, inoffizieller Fork von PhoneBlock.** Das Originalprojekt stammt von Bernhard Haumacher und der PhoneBlock-Community. Vielen Dank an alle Mitwirkenden für ihre Arbeit!

- Originalprojekt (Upstream): [haumacher/phoneblock](https://github.com/haumacher/phoneblock)
- Offizielle Website: [phoneblock.net](https://phoneblock.net/)
- Fork und Quellcode: [Lausbua/phoneblock](https://github.com/Lausbua/phoneblock/tree/feature/amtskennziffer)
- Eigene Docker-Version: [ghcr.io/lausbua/phoneblock-answerbot2](https://github.com/Lausbua/phoneblock/pkgs/container/phoneblock-answerbot2)
- [Dokumentation der Erweiterungen und Installation](https://github.com/Lausbua/phoneblock/blob/feature/amtskennziffer/phoneblock-dongle/docker/README.custom.de.md)

### Änderungen im Fork (seit 29.12.2026)

Die eigenen Anpassungen befinden sich im Branch `feature/amtskennziffer` und betreffen den nativen, in C implementierten Answerbot2 für Linux/Docker:

- Optionale Entfernung einer zusätzlichen Amtskennziffer über `PHONEBLOCK_ADDITIONAL_NUMBER_PREFIX` und anschließende E.164-Rufnummernnormalisierung.
- Konfigurierbare lokale Testnummern über `PHONEBLOCK_TEST_NUMBERS`, die nur bei aktivierter Option „Lokale Testanrufe annehmen“ berücksichtigt werden.
- SIP-Digest-Authentifizierung beim Beenden von Gesprächen (BYE nach 401/407), insbesondere für TK-Anlagen wie OpenScape Business.
- Eigener AMD64-Docker-Build mit automatisierten Tests.

Dieser Fork ist kein offizielles Release des Originalprojekts. Eine Unterstützung oder Freigabe durch den ursprünglichen Entwickler wird nicht behauptet. Fragen zu den Fork-spezifischen Änderungen bitte im [Issue-Tracker des Forks](https://github.com/Lausbua/phoneblock/issues) stellen.

### Lizenz und Nutzung

Der ursprüngliche PhoneBlock-Quellcode steht gemäß [COPYRIGHT](COPYRIGHT) unter der **GNU General Public License, Version 3 oder (nach Wahl) einer späteren Version (GPL-3.0-or-later)**.

Die eigenen Beiträge in diesem Fork (© 2026 Lausbua) werden, soweit dafür eigene Urheberrechte bestehen, unter derselben Lizenz bereitgestellt. Sie dürfen nach Maßgabe der GPL verwendet, untersucht, verändert und weiterverbreitet werden. Die Urheber- und Lizenzhinweise des Originalprojekts und weiterer Rechteinhaber bleiben erhalten. Die Software wird ohne Gewährleistung nach Maßgabe der GPL bereitgestellt.

Der vollständige Lizenztext befindet sich in [LICENSE.md](LICENSE.md). Bei Weitergabe von Binärversionen gelten insbesondere die Verpflichtungen zur Bereitstellung des entsprechenden Quellcodes einschließlich der erforderlichen Build- und Installationsskripte.

**Quellcode zum Docker-Image:** Jedes vom eigenen Workflow veröffentlichte Image ist zusätzlich zu `latest` mit der Git-Commit-ID getaggt. Die zugehörige Commit-ID befindet sich im Image-Label `org.opencontainers.image.revision`. Sie lässt sich beispielsweise so ermitteln:

```bash
docker image inspect ghcr.io/lausbua/phoneblock-answerbot2:latest --format '{{index .Config.Labels "org.opencontainers.image.revision"}}'
```

Der zu genau diesem Image gehörende Quellcode ist über `https://github.com/Lausbua/phoneblock/tree/<COMMIT>` bzw. als Archiv über `https://github.com/Lausbua/phoneblock/archive/<COMMIT>.tar.gz` erhältlich (ersetze `<COMMIT>` durch die Commit-ID). Die Build-Anleitung und der Workflow befinden sich im Repository. Die Lizenzbedingungen von separat enthaltenen Drittkomponenten bleiben unberührt.

Die GPL-Lizenz der Software gewährt keine zusätzlichen Rechte an der PhoneBlock-Datenbank, den Inhalten der offiziellen Website oder Marken. Für diese gelten die jeweiligen gesonderten Lizenz- und Nutzungsbedingungen des Rechteinhabers; siehe [offizielle Website](https://phoneblock.net/).

---

Die nachfolgende Beschreibung stammt aus dem Originalprojekt.

## Wie funktioniert PhoneBlock?

Mit dem PhoneBlock Adressbuch kannst Du unerwünschte Anrufe an Deiner FRITZ!Box oder Mobiltelefon blockieren. 
Das Adressbuch wird von der PhoneBlock-Community gepflegt, indem Telefonnummern von Spam-Anrufern (Werbung, Betrugsversuche, Umfragen) gesammelt und allen zur Verfügung gestellt werden. 
Dieses Adressbuch kann entweder in deinem Internet-Router "FRITZ!Box" als Sperrliste eingerichtet werden, steuert den PhoneBlock-Anrufbeantworter, oder kann mit Hilfe einer App (z.B. [PhoneBlock Mobile](https://play.google.com/store/apps/details?id=de.haumacher.phoneblock_mobile)) auf Deinem Mobiltelefon unerwünschte Anrufe unterdrücken oder markieren.
Sobald eine Nummer zu der Sperrliste hinzugefügt wird, weist entweder deine FRITZ!Box Anrufer mit dieser Nummer automatisch ab, oder der PhoneBlock-Anrufbeantworter geht ran. 
Das Telefon bleibt stumm.

Solltest du trotzdem einen unerwünschten Anruf erhalten, weil die Nummer noch nicht in der Sperrliste ist, kannst du die Nummer ganz einfach melden und damit die Sperrliste ergänzen. 
Einen unerwünschten Anrufer meldest Du, indem Du entweder einen neuen Kontakt im PhoneBlock-Adressbuch deiner FRITZ!Box erstellst, die Nummer über die App PhoneBlock Mobile als SPAM markierst, oder die Nummer auf der [PhoneBlock-Webseite](https://phoneblock.net) suchst und negativ bewertest. 
Sobald du dies getan hast, werden Anrufe von dieser neuen Nummer bei Dir und allen anderen Mitgliedern der PhoneBlock-Community sofort abgewiesen.

## Was sind die Voraussetzungen?

PhoneBlock kann sowohl für einen "Festnetzanschluss" als auch auf dem Mobiltelefon verwendet werden.
Bei der Installation fürs Festnetz meldest Du den FritzBox-Anrufbeantworter als VOIP-Telefon an Deinem Internet-Router an. Dieser geht dann bei SPAM-Anrufen sofort ran und verwickelt den Anrufer in ein nettes Gespräch.  
Alternativ kannst Du die Blockliste in den Internet-Router als CardDAV-Telefonbuch integrieren (hierfür wird eine "FRITZ!Box" mit FRITZ!OS 07.29 oder neuer benötigt). 
Du erstellst dann eine Regel für die Rufbehandlung, die Anrufer aus dem Blocklisten-Telefonbuch direkt abweist, oder an Deinen Anrufbeantworter weiterleitet.  
Beim Import der Blockliste direkt in den Router kann allerdings nur ein Teil der Blockliste verwendet werden, da es eine Größenbeschränkung für Telefonbücher in der FRITZ!Box gibt. 
Besser ist daher der FritzBox-Anrufbeantworter, weil dieser die gesamte Blockliste verwenden kann.
Am einfachsten ist die Verwendung auf Deinem Android Mobiltelefon. Hier installierst Du einfach die PhoneBlock Mobile App und unerwünschte Anrufer werden direkt abgewiesen. 
Auf Deinem iPhone kannst Du die Blockliste als Internet-Telefonbuch abonieren und siehst bei einem Anruf sofort, dass es sich nicht lohnt das Gespräch anzunehmen.  

## Bist du bereit, loszulegen?

Nutze PhoneBlock live unter: https://phoneblock.net/ - keine Kosten, keine Zusatzhardware notwendig.

Du möchtest den PhoneBlock-Anrufbeantworter lieber bei Dir zu Hause betreiben? Kein Problem:

- **PhoneBlock-Dongle:** ein kleiner ESP32-Stick, der sich direkt an Deiner Fritz!Box anmeldet – kein eigener Server nötig: https://phoneblock.net/phoneblock/dongle
- **Docker-Image:** dieselbe Software für Deinen Raspberry Pi, NAS oder Heimserver: https://hub.docker.com/r/phoneblock/answerbot2


# English Version
The Spam-Filter for your Phone (FRITZ!Box oder mobile) - no cost, no additional hardware

* [PhoneBlock homepage](https://phoneblock.net/)
* [Installing SPAM answering machine in the Fritz!Box](https://phoneblock.net/phoneblock/anrufbeantworter)
* [Installing block list phone book in the Fritz!Box](https://phoneblock.net/phoneblock/setup)
* [Installing PhoneBlock Mobile on Android mobile phones](https://phoneblock.net/phoneblock/setup-android)
* [Installing PhoneBlock on iPhones](https://phoneblock.net/phoneblock/setup-iphone)
* [Reports on current advertising callers](https://phoneblock.net/phoneblock/status)
* [Questions and answers about PhoneBlock](https://phoneblock.net/phoneblock/faq)
* [API for developers](https://phoneblock.net/phoneblock/api)
* [Donate to support PhoneBlock](https://phoneblock.net/phoneblock/support)


## About this fork

**This is an independent, unofficial fork of PhoneBlock**, originally developed by Bernhard Haumacher and the PhoneBlock community. Many thanks to all upstream contributors!

- Upstream: [haumacher/phoneblock](https://github.com/haumacher/phoneblock)
- Official website: [phoneblock.net](https://phoneblock.net/)
- Fork source: [Lausbua/phoneblock – feature/amtskennziffer](https://github.com/Lausbua/phoneblock/tree/feature/amtskennziffer)
- Custom image: [ghcr.io/lausbua/phoneblock-answerbot2](https://github.com/Lausbua/phoneblock/pkgs/container/phoneblock-answerbot2)
- [Custom build and installation documentation (German)](https://github.com/Lausbua/phoneblock/blob/feature/amtskennziffer/phoneblock-dongle/docker/README.custom.de.md)

The fork-specific modifications since 29 December 2026 include optional PBX access-prefix removal and E.164 normalization, configurable local test numbers subject to the existing test-call setting, SIP BYE Digest authentication after 401/407, and a custom AMD64 Docker build of the C-based Answerbot2. This is not an official upstream release or an endorsement by the original authors.

### License and source code

The original PhoneBlock software and the fork-specific contributions (© 2026 Lausbua, to the extent covered by the contributor's copyright) are provided under the GNU General Public License version 3 or, at your option, any later version (GPL-3.0-or-later). The software may be used, modified and redistributed under the terms of this license and is provided without warranty as specified therein. All upstream and third-party notices remain applicable. See [LICENSE.md](LICENSE.md) and [COPYRIGHT](COPYRIGHT).

For each published custom Docker image, the matching source revision is the image's commit tag or the value of the `org.opencontainers.image.revision` label. The source and build scripts can be obtained from `https://github.com/Lausbua/phoneblock/tree/<COMMIT>` or `https://github.com/Lausbua/phoneblock/archive/<COMMIT>.tar.gz`. Redistribution of binaries is subject to the GPL's corresponding-source requirements. Third-party components, PhoneBlock database content, website content and trademarks remain subject to their own applicable terms.

---

The description below is from the upstream project.

## How does PhoneBlock work?

With the PhoneBlock address book, you can block unwanted calls to your FRITZ!Box or cell phone. 
The address book is maintained by the PhoneBlock community, which collects phone numbers of spam callers (advertising, fraud attempts, surveys) and makes them available to everyone. 
This address book can either be set up as a block list in your “FRITZ!Box” internet router, which controls the PhoneBlock answering machine, or it can be used to suppress or mark unwanted calls on your cell phone with the help of an app (e.g., [PhoneBlock Mobile](https://play.google.com/store/apps/details?id=de.haumacher.phoneblock_mobile)).
As soon as a number is added to the block list, either your FRITZ!Box automatically rejects callers with this number, or the PhoneBlock answering machine picks up. 
The phone remains silent.

If you still receive an unwanted call because the number is not yet on the block list, you can easily report the number and add it to the block list. 
You can report an unwanted caller by either creating a new contact in the PhoneBlock address book of your FRITZ!Box, marking the number as SPAM via the PhoneBlock Mobile app, or searching for the number on the [PhoneBlock website](https://phoneblock.net) and giving it a negative rating. 
Once you have done this, calls from this new number will be immediately rejected by you and all other members of the PhoneBlock community.


## What are the requirements?

PhoneBlock can be used for both landlines and cell phones.
When installing it for a landline, you register the FritzBox answering machine as a VOIP phone on your internet router. It then immediately answers spam calls and engages the caller in a friendly conversation.  
Alternatively, you can integrate the block list into the Internet router as a CardDAV phone book (this requires a “FRITZ!Box” with FRITZ!OS 07.29 or newer). 
You then create a rule for call handling that either rejects callers from the block list phone book directly or forwards them to your answering machine.  
However, when importing the block list directly into the router, only part of the block list can be used because there is a size limit for phone books in the FRITZ!Box. 
The FritzBox answering machine is therefore better because it can use the entire block list.
The easiest way to use it is on your Android mobile phone. Simply install the PhoneBlock Mobile app and unwanted callers will be rejected immediately.
On your iPhone, you can subscribe to the block list as an Internet phone book and see immediately when a call comes in that it is not worth answering.  


## Ready to get started?

Start using PhoneBlock live at: https://phoneblock.net/ - no cost, no additional hardware required.

You would prefer to operate the answering machine at home? No problem:

- **PhoneBlock Dongle:** a small ESP32 stick that registers directly with your Fritz!Box – no server of your own needed: https://phoneblock.net/phoneblock/dongle
- **Docker image:** the same software for your Raspberry Pi, NAS or home server: https://hub.docker.com/r/phoneblock/answerbot2
