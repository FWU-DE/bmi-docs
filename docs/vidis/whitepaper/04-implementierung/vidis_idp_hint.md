---
sidebar_label: "4.4 IdP-Vorauswahl"
title: "Vorauswahl des Identity Providers"
sidebar_position: 4
---

## Vorauswahl des IdP (vidis_idp_hint) 

Für bestimmte Anwendungsfälle, insbesondere beim direkten Einstieg aus einem Landesportal, ist die Vorauswahl des zuständigen Identity Providers (IdP) erforderlich, um einen möglichst nahtlosen Anmeldeprozess und Single Sign-On (SSO) zu ermöglichen. VIDIS benötigt dafür vom Service Provider den Parameter vidis_idp_hint. Die Verarbeitung und Weitergabe dieses Parameters ist eine Voraussetzung für die Anbindung an VIDIS.

Wird ein Bildungsangebot aus einem Landesportal aufgerufen, wird dem Service Provider dieser Parameter in der Regel bereits in der aufgerufenen URL vom jeweiligen Landesportal übergeben (z. B.: https://beispielbildungsangebot.de/login?vidis_idp_hint=Landesportal)

Das Bildungsangebot muss diesen Parameter aus der URL auslesen und unverändert an den Authorization Request anhängen und an VIDIS weitergeben. VIDIS verwendet den übermittelten Wert, um den zuständigen Landes-IdP zu bestimmen.

Besteht bereits eine gültige Anmeldung beim jeweiligen Landes-IdP, kann der Authentifizierungsprozess ohne erneute Eingabe der Zugangsdaten erfolgen. Nutzerinnen und Nutzer gelangen dadurch direkt in das Bildungsangebot.

Ist noch keine gültige Sitzung vorhanden, werden sie zur Anmeldung an den vorausgewählten Landes-IdP weitergeleitet. Die IdP-Auswahlseite von VIDIS wird dabei übersprungen.


**Beispiel mit JavaScript:**

```javascript
const incomingUrl = new URL(requestUrl);

const idpHint =
    incomingUrl.searchParams.get("vidis_idp_hint");

if (idpHint) {
    authorizationUrl.searchParams.set(
        "vidis_idp_hint",
        idpHint
    );
}
```