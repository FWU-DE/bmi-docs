---
sidebar_label: "Informationen von VIDIS an den Anbieter"
title: "Informationen von VIDIS an den Anbieter"
sidebar_position: 2
---

##  Austausch der Konfigurationsdaten

Für die Anbindung eines OpenID Connect Clients müssen folgende Parameter ausgetauscht und sowohl im VIDIS-System als auch beim OpenID Connect Client konfiguriert werden. 

> **Hinweis:** Es wird die Verwendung einer OIDC-Clientbibliothek empfohlen, da diese die Konfigurationsinformationen automatisiert abrufen und verarbeiten kann.

### Informationen von VIDIS an den Anbieter: Client ID, Client Secret und OIDC-Konfiguration

| Parameter | Beschreibung |
|---|---|
| Client ID | Eindeutiger Identifikator des registrierten OIDC-Clients. |
| Client Secret | Vertrauliches Geheimnis zur Authentifizierung des OIDC-Clients gegenüber VIDIS. |

Das Client Secret muss in einer geschützten serverseitigen Umgebung gespeichert werden. Es darf weder im öffentlich zugänglichen Quellcode noch im Frontend oder in einem öffentlich zugänglichen Git-Repository enthalten sein.

### Endpunkte des Testsystems

| Endpunkt | URL |
|---|---|
| Discovery Endpoint | https://aai-test.vidis.schule/auth/realms/vidis/.well-known/openid-configuration |
| Authorization Endpoint (`authorization_endpoint`) | https://aai-test.vidis.schule/auth/realms/vidis/protocol/openid-connect/auth |
| Token Endpoint (`token_endpoint`) | https://aai-test.vidis.schule/auth/realms/vidis/protocol/openid-connect/token |
| Logout Endpoint (`end_session_endpoint`) | https://aai-test.vidis.schule/auth/realms/vidis/protocol/openid-connect/logout |

### Endpunkte des Produktivsystems

| Endpunkt | URL |
|---|---|
| Discovery Endpoint | https://aai.vidis.schule/auth/realms/vidis/.well-known/openid-configuration |
| Authorization Endpoint (`authorization_endpoint`) | https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/auth |
| Token Endpoint (`token_endpoint`) | https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/token |
| Logout Endpoint (`end_session_endpoint`) | https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/logout |



#### Automatische Ermittlung der OIDC-Konfiguration über den Discovery Endpoint

OpenID Connect Discovery (Discovery Endpoint) ermöglicht es dem Bildungsangebot, die Konfiguration des OpenID Providers automatisiert abzurufen. Hierfür stellt VIDIS ein standardisiertes JSON-Dokument über den jeweiligen Discovery-Endpunkt bereit.

Dieses Dokument enthält unter anderem folgende Konfigurationsinformationen:

| Parameter | Beschreibung |
|---|---|
| `issuer` | Eindeutiger Identifikator des OpenID Providers. |
| `authorization_endpoint` | Endpunkt zum Starten des Authentifizierungsprozesses. |
| `token_endpoint` | Endpunkt zum Austausch des Authorization Codes gegen Tokens. |
| `userinfo_endpoint` | Endpunkt zum Abrufen freigegebener Benutzerinformationen. |
| `end_session_endpoint` | Endpunkt zum Anfordern der Beendigung einer Sitzung beim OpenID Provider. |


