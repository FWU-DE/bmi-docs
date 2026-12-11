---
sidebar_label: "4.2 Authorization Code Flow"
title: "Authorization Code Flow implementieren"
sidebar_position: 2
---

Nachdem der OIDC-Client aufseiten VIDIS eingerichtet und die erforderlichen Konfigurationsdaten (Client ID, Client Secret und benötigte URLs) zwischen VIDIS und dem Bildungsanbieter ausgetauscht wurden, kann der Anmeldeprozess technisch implementiert werden.

Der Ablauf besteht aus mehreren Schritten: Das Bildungsangebot startet eine Authentifizierungsanfrage, verarbeitet die Rückleitung von VIDIS, tauscht den erhaltenen Authorization Code gegen Tokens aus und validiert anschließend das ID Token.

Für die Implementierung wird die Verwendung einer geeigneten OIDC-Clientbibliothek empfohlen. Diese übernimmt wesentliche Bestandteile des standardisierten Authentifizierungsprozesses, insbesondere die Erstellung der Anfragen, die Verarbeitung der Antworten und die Validierung der Tokens. Die folgenden Schritte beschreiben die technische Umsetzung. 

## Schritt 1: Authorization Request erstellen

Der Anmeldeprozess beginnt, sobald eine Nutzerin oder ein Nutzer die Anmeldung über VIDIS startet.

Das Bildungsangebot erstellt einen Authorization Request und leitet den Browser an den Authorization-Endpunkt der jeweiligen VIDIS-Umgebung weiter. Die zugehörigen Endpunkte für das Test- und Produktivsystem sind im vorherigen Abschnitt aufgeführt.

### Die Anfrage enthält folgende Parameter:

| Parameter | Beschreibung |
|---|---|
| `client_id` | Eindeutige Kennung des bei VIDIS registrierten OIDC-Clients. |
| `response_type` | Legt den Authentifizierungsablauf fest. Für den Authorization Code Flow wird `code` verwendet. |
| `redirect_uri` | Registrierte Rückleitungsadresse des Bildungsangebots, an die VIDIS nach der Authentifizierung weiterleitet. |
| `scope` | Gibt die angeforderten Scopes an. Für OpenID Connect muss mindestens `openid` enthalten sein. |
| `state` | Zufällig erzeugter Wert zur Zuordnung der Authentifizierungsantwort zur ursprünglichen Anfrage und zum Schutz vor CSRF-Angriffen. |
| `nonce` | Optionaler, kryptografisch zufällig erzeugter Wert zur Verknüpfung der Authentifizierungsanfrage mit dem später ausgestellten ID Token. Beim Authorization Code Flow ist dieser Parameter nach OIDC nicht grundsätzlich verpflichtend. |
| `code_challenge` | Aus dem PKCE Code Verifier abgeleiteter Wert zum Schutz des Authorization Codes. |
| `code_challenge_method` | Verfahren zur Berechnung der Code Challenge. Empfohlen wird `S256`. |

**PKCE (Proof Key for Code Exchange)** dient der zusätzlichen Absicherung des Authorization Code Flow und wird auch für Confidential Clients empfohlen. Bei Verwendung von PKCE werden die Parameter `code_challenge` und `code_challenge_method` im Authorization Request übermittelt. Der zugehörige `code_verifier` wird erst beim späteren Tokenaustausch benötigt.

PKCE ersetzt nicht die Client-Authentifizierung am Token-Endpunkt. Die Verwendung von PKCE muss mit der Konfiguration des jeweiligen VIDIS-Clients übereinstimmen.

Für jeden Anmeldevorgang müssen die erforderlichen Sicherheitswerte neu und kryptografisch sicher erzeugt werden. Der `state`-Wert sowie gegebenenfalls der `nonce`-Wert und der `code_verifier` müssen geschützt und dem jeweiligen Anmeldevorgang zugeordnet gespeichert werden.

> **Hinweis:** Wird das Bildungsangebot aus einem Landesportal mit dem Parameter `vidis_idp_hint` aufgerufen, muss dieser gemäß den VIDIS-Vorgaben bei der Erstellung des Authorization Requests berücksichtigt werden. Die konkrete Umsetzung wird im Abschnitt [IdP-Vorauswahl](../04-implementierung/vidis_idp_hint.md) erläutert.

### Beispiel: Authorization Request mit JavaScript und openid-client

Das folgende Beispiel zeigt die serverseitige Erstellung eines Authorization Requests mithilfe der JavaScript-Bibliothek openid-client ab Version 6.

**Zunächst wird die Bibliothek installiert:**

```bash
npm install openid-client@6
```

**Die Anwendung benötigt folgende Konfigurationsparameter:**

| Umgebungsvariable | Beschreibung |
|---|---|
| `OIDC_ISSUER` | Issuer der jeweiligen VIDIS-Umgebung. |
| `CLIENT_ID` | Client ID des Bildungsangebots. |
| `CLIENT_SECRET` | Client Secret des Bildungsangebots. |
| `REDIRECT_URI` | Registrierte Rückleitungsadresse des Bildungsangebots. |

```javascript
import * as client from "openid-client";

// OIDC-Konfiguration über Discovery laden
const config = await client.discovery(
    new URL(process.env.OIDC_ISSUER),
    process.env.CLIENT_ID,
    process.env.CLIENT_SECRET
);

// Sicherheitswerte für diesen Login erzeugen
const state = client.randomState();
const nonce = client.randomNonce();
const codeVerifier = client.randomPKCECodeVerifier();

// PKCE Code Challenge berechnen
const codeChallenge =
    await client.calculatePKCECodeChallenge(codeVerifier);

// Authorization-URL erstellen
const authorizationUrl = client.buildAuthorizationUrl(config, {
    redirect_uri: process.env.REDIRECT_URI,
    scope: "openid",
    response_type: "code",
    state: state,
    nonce: nonce,
    code_challenge: codeChallenge,
    code_challenge_method: "S256"
});
```
Nach der geschützten Speicherung der erzeugten Sicherheitswerte wird der Browser an die erstellte Authorization-URL weitergeleitet.

Die konkrete Implementierung der Speicherung und der Browserweiterleitung hängt vom verwendeten serverseitigen Webframework ab.


## Schritt 2: Authentifizierung und Rückleitung verarbeiten

Nach dem Aufruf des Authorization-Endpunkts vermittelt VIDIS die Authentifizierung an den zuständigen Identity-Provider. Dort authentifiziert sich die Nutzerin oder der Nutzer mit den vorhandenen Zugangsdaten. Nach erfolgreicher Authentifizierung leitet VIDIS den Browser an die registrierte Redirect URI des Bildungsangebots zurück.

Die Rückleitung enthält einen Authorization Code sowie den ursprünglichen `state`-Wert. Das Bildungsangebot muss überprüfen, ob der zurückgegebene `state`-Wert mit dem für diesen Anmeldevorgang gespeicherten Wert übereinstimmt. Stimmen die Werte nicht überein, muss der Anmeldevorgang abgebrochen werden. Enthält die Rückleitung einen Fehler, beispielsweise weil die Authentifizierung abgebrochen wurde, muss die Anwendung diesen entsprechend behandeln und die richtige Fehlermeldung ausgeben.

Der Authorization Code ist nur kurzzeitig gültig und darf nur einmal verwendet werden.


## Schritt 3: Authorization Code gegen Tokens austauschen

Nach erfolgreicher Prüfung der Rückleitung übermittelt das Bildungsangebot den Authorization Code über eine serverseitige HTTPS-Anfrage an den Token-Endpunkt der jeweiligen VIDIS-Umgebung.

Für Confidential Clients ist die konfigurierte Client-Authentifizierung erforderlich. 

**Die Anfrage enthält insbesondere folgende Parameter:**

| Parameter | Beschreibung |
|---|---|
| `grant_type` | Für den Authorization Code Flow wird der Wert `authorization_code` verwendet. |
| `code` | Der zuvor erhaltene Authorization Code. |
| `redirect_uri` | Die im ursprünglichen Authorization Request verwendete Redirect URI. |
| `code_verifier` | Der ursprünglich erzeugte PKCE Code Verifier, sofern PKCE verwendet wurde. |

Darüber hinaus muss sich das Bildungsangebot als Confidential Client gegenüber VIDIS authentifizieren. Hierfür wird das für den jeweiligen OIDC-Client konfigurierte Client-Authentifizierungsverfahren verwendet.

### Beispiel: Tokenaustausch mit openid-client

```javascript
const tokens = await client.authorizationCodeGrant(
    config,
    callbackUrl,
    {
        pkceCodeVerifier: storedCodeVerifier,
        expectedState: storedState,
        expectedNonce: storedNonce,
        idTokenExpected: true
    }
);

const idToken = tokens.id_token;
const accessToken = tokens.access_token;

// Validierte Claims des ID Tokens abrufen
const claims = tokens.claims();
```

Die Variable `callbackUrl` enthält die vollständige URL der eingegangenen Authentifizierungsantwort. Die Variablen `storedCodeVerifier`, `storedState` und `storedNonce` enthalten die zuvor für diesen Anmeldevorgang gespeicherten Sicherheitswerte.

Die OIDC-Clientbibliothek verarbeitet die Authentifizierungsantwort, führt den Tokenaustausch durch und nimmt die für diesen Ablauf vorgesehenen Validierungsprüfungen vor.

Schlägt eine erforderliche Prüfung fehl, muss der Anmeldevorgang abgebrochen werden. 

**Nach erfolgreicher Prüfung der Anfrage stellt VIDIS unter anderem ein ID Token und ein Access Token bereit.**

Der Authorization Code darf nur einmal verwendet werden. Die erhaltenen Tokens müssen vor unberechtigtem Zugriff geschützt werden.

## Schritt 4: ID Token validieren

Das ID Token enthält Informationen über die erfolgte Authentifizierung und freigegebene Daten der angemeldeten Person. Bevor das Bildungsangebot die Anmeldung akzeptiert, muss das ID Token gemäß den OpenID-Connect-Vorgaben validiert werden.

**Dazu gehören insbesondere folgende Prüfungen:**

| Prüfung | Beschreibung |
|---|---|
| **Subject Identifier (`sub`)** |	Der Claim muss vorhanden sein und einen gültigen Subject Identifier der authentifizierten Person enthalten. Zusammen mit dem Issuer (iss) dient er der eindeutigen Identifikation innerhalb des jeweiligen Ausstellerkontexts. |
| **Issuer (`iss`)** | Der Aussteller des Tokens muss exakt mit dem erwarteten VIDIS-Issuer übereinstimmen. |
| **Audience (`aud`)** | Bezeichnet die vorgesehenen Empfänger des ID Tokens. Er ist verpflichtend und muss die Client ID des Bildungsangebots enthalten. Bei mehreren Audiences sind die zusätzlichen OIDC-Anforderungen zu beachten. |
| **Authorized Party (`azp`)** | Bezeichnet die autorisierte Partei, für die das ID Token ausgestellt wurde. Ist dieser Claim vorhanden, sollte überprüft werden, ob sein Wert mit der eigenen Client ID übereinstimmt. Enthält der Audience-Claim mehrere Empfänger, sollte geprüft werden, ob der Claim azp vorhanden ist. |
| **Gültigkeitsdauer (`exp`)** | Das Token darf nicht abgelaufen sein. |
| **Ausstellungszeitpunkt (`iat`)** | Der Ausstellungszeitpunkt muss vorhanden sein und kann zur Prüfung des Tokenalters verwendet werden. |
| **Nonce (`nonce`)** | Wurde im Authorization Request ein Nonce-Wert übermittelt, muss das ID Token einen entsprechenden Claim enthalten. Dieser muss mit dem ursprünglich gespeicherten Wert übereinstimmen. |

Die Tokenvalidierung sollte durch eine geeignete OIDC-Clientbibliothek erfolgen. Diese muss die für den verwendeten Authentifizierungsablauf geltenden Sicherheitsprüfungen durchführen.


## Schritt 5: Anmeldung im Bildungsangebot abschließen

Nach erfolgreicher Validierung des ID Tokens kann das Bildungsangebot die angemeldete Person anhand des Subject Identifiers (`sub`) identifizieren (eindeutige Benutzerkennung). Das Bildungsangebot prüft anschließend, ob bereits ein entsprechendes Benutzerkonto existiert. Ist ein Benutzerkonto vorhanden, kann die Person diesem zugeordnet werden. Andernfalls erfolgt eine automatische Registrierung im Bildungsangebot. Nach erfolgreicher Zuordnung und Prüfung der erforderlichen Zugriffsberechtigungen (etwa über die Schulkennung oder die Rolle) erstellt das Bildungsangebot eine eigene Anwendungssitzung.

Weitere freigegebene Identitätsinformationen können bei Bedarf über den UserInfo-Endpunkt der jeweiligen VIDIS-Umgebung abgerufen werden. Hierfür wird das zuvor erhaltene Access Token verwendet.

**Sicherheitshinweis:** Das Bildungsangebot muss Client Secrets, Authorization Codes und Tokens vor unberechtigtem Zugriff schützen. Client Secrets, vollständige Tokens und Authorization Codes dürfen nicht in Anwendungslogs oder Fehlermeldungen ausgegeben werden.
