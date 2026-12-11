---
sidebar_label: "2.3 Authentifizierungsablauf"
title: "Ablauf des Authentifizierungsprozesses"
sidebar_position: 3
---

Die Authentifizierung zwischen dem Service Provider, VIDIS und dem Identity Provider erfolgt über den OpenID Connect Authorization Code Flow. 

Der Service Provider initiiert als OIDC-Client den Authentifizierungsprozess und erhält nach erfolgreicher Authentifizierung der Nutzerin oder des Nutzers einen zeitlich begrenzt gültigen Authorization Code. Diesen tauscht es anschließend unter Verwendung der Client-Authentifizierung über eine direkte serverseitige Kommunikation mit VIDIS gegen Tokens aus. Dadurch werden die Tokens nicht unmittelbar über die Weiterleitung im Browser an die Anwendung übergeben.

Die folgende Abbildung veranschaulicht die einzelnen Schritte des Authentifizierungsprozesses und das Zusammenspiel zwischen dem Service Provider, VIDIS und dem zuständigen Identity Provider.

![alt text](image-1.png)

### 1. Anmeldung starten

Die Nutzerin oder der Nutzer ruft das Bildungsangebot auf und startet die Anmeldung über VIDIS. Das Bildungsangebot erstellt daraufhin einen sogenannten Authorization Request und leitet den Browser an VIDIS weiter. 

Der Request enthält unter anderem die Client ID zur Identifikation des Bildungsangebots, die registrierte Redirect URI für die spätere Rückleitung sowie weitere Parameter zur Steuerung und Absicherung des Authentifizierungsprozesses.


### 2. Identity Provider auswählen

VIDIS ermittelt den zuständigen Identity Provider. Sofern dieser noch nicht festgelegt wurde und eine Auswahl erforderlich ist, wählen die Nutzerinnen und Nutzer ihren zuständigen Identity Provider aus.

Bei einem Einstieg über ein Landes- oder Schulportal kann der zuständige Identity Provider bereits vorausgewählt sein. Die technische Umsetzung dieser Vorauswahl mithilfe des Parameters `vidis_idp_hint` wird in [4.4 - IdP-Vorauswahl](../04-implementierung/vidis_idp_hint.md) erläutert.


### 3. Authentifizierung beim Identity Provider

Sofern eine erneute Authentifizierung erforderlich ist, leitet VIDIS den Browser an den zuständigen Identity Provider weiter. Dort erfolgt die Anmeldung mit den bestehenden Zugangsdaten.

Besteht beim zuständigen Identity Provider bereits eine gültige Anmeldesitzung, kann die Authentifizierung ohne erneute Eingabe der Zugangsdaten erfolgen. Besteht bereits eine gültige und für die Anfrage geeignete Sitzung bei VIDIS, kann gegebenenfalls auch eine erneute Weiterleitung zum Identity Provider entfallen.


### 4. Rückmeldung an VIDIS

Sofern eine Authentifizierung beim Identity Provider erfolgt ist, erhält VIDIS das Authentifizierungsergebnis sowie die vom Identity Provider bereitgestellten Identitätsinformationen.


### 5. Verarbeitung der Identitätsinformationen

VIDIS verarbeitet die erhaltenen Identitätsinformationen und führt das konfigurierte Attribut-Mapping sowie eine Pseudonymisierung durch. 


### 6. Rückleitung zum Bildungsangebot

Nach erfolgreicher Authentifizierung leitet VIDIS den Browser an die zuvor registrierte Redirect URI des Bildungsangebots zurück. Die Rückleitung enthält einen Authorization Code sowie den zuvor vom Bildungsangebot übermittelten state-Parameter. 

Das Bildungsangebot überprüft den zurückgegebenen state-Wert, um die Authentifizierungsantwort der ursprünglich gestarteten Anfrage zuzuordnen und den Anmeldeprozess gegen CSRF-Angriffe abzusichern. Fehlt der erwartete state-Wert oder stimmt dieser nicht mit dem ursprünglich gespeicherten Wert überein, muss der Anmeldeprozess abgebrochen werden.


### 7. Austausch des Authorization Codes

Das Bildungsangebot übermittelt den erhaltenen Authorization Code über eine direkte serverseitige HTTPS-Anfrage an den Token-Endpunkt von VIDIS.

Dabei authentifiziert sich das Bildungsangebot als Confidential Client gegenüber VIDIS mithilfe der Client ID und des Client Secrets.

Nach erfolgreicher Prüfung der Anfrage stellt VIDIS die entsprechenden Tokens bereit. Dazu gehören insbesondere das ID Token und das Access Token.

Die Übertragung der Tokens erfolgt direkt zwischen VIDIS und dem Bildungsangebot und nicht über eine Weiterleitung im Browser.


### 8. Anmeldung abschließen

Das Bildungsangebot validiert das erhaltene ID Token und verarbeitet die bereitgestellten Identitätsinformationen. Über den UserInfo-Endpunkt können mithilfe des Access Tokens gegebenenfalls weitere freigegebene Identitätsinformationen abgerufen werden.

Anschließend wird die angemeldete Person einem bestehenden Benutzerkonto zugeordnet oder bei erstmaliger Anmeldung automatisch registriert. Nach erfolgreicher Zuordnung und Prüfung der erforderlichen Zugriffsberechtigungen (empfohlen wird hier die Schulkennung) erstellt die Anwendung eine eigene Benutzersitzung und ermöglicht den Zugriff auf das Bildungsangebot.

