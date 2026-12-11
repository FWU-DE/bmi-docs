---
sidebar_label: "7. Glossar"
title: "Glossar"
sidebar_position: 7
---

# Glossar

## Attribut-Mapping

Attribut-Mapping bezeichnet die Zuordnung und gegebenenfalls Umwandlung von Identitätsinformationen zwischen unterschiedlichen Systemen. VIDIS verwendet Attribut-Mapping, um die freigegebenen Informationen aus den angebundenen Identity Providern in einer einheitlichen Form für Bildungsangebote bereitzustellen.

## Authentifizierung

Authentifizierung bezeichnet die Überprüfung eines vorgelegten Identitätsnachweises durch ein System. Dabei wird geprüft, ob die behauptete Identität anhand der bereitgestellten Nachweise bestätigt werden kann.

## Authentisierung

Die Authentisierung bezeichnet den Vorgang, bei dem eine Person einen Nachweis ihrer behaupteten Identität erbringt, beispielsweise durch die Eingabe eines Benutzernamens und Passworts.

## Authorization Code

Ein Authorization Code ist ein zeitlich begrenzt gültiger und einmalig verwendbarer Code, den ein Client am Token-Endpunkt gegen Tokens austauschen kann.

## Authorization Code Flow

Der Authorization Code Flow ist ein standardisierter Ablauf innerhalb von OAuth 2.0 und OpenID Connect, bei dem ein Client zunächst einen Authorization Code erhält und diesen anschließend am Token-Endpunkt gegen Tokens austauscht.

## Autorisierung

Die Autorisierung bezeichnet die Prüfung, ob eine authentifizierte Person oder ein System über die erforderlichen Berechtigungen verfügt, um auf bestimmte Ressourcen oder Funktionen zuzugreifen. Sie legt fest, welche Zugriffe erlaubt sind.

## Claim

Ein Claim ist eine benannte Information innerhalb eines Tokens oder einer UserInfo-Antwort. Claims können beispielsweise Angaben zur Identität einer Person, zu deren Eigenschaften oder zum Authentifizierungsvorgang enthalten.

## Client ID

Die Client ID ist der eindeutige Identifikator eines registrierten Clients innerhalb des jeweiligen Autorisierungsservers beziehungsweise OpenID Providers. Sie stellt kein Geheimnis dar.

## Client Secret

Ein Client Secret ist ein vertrauliches Geheimnis, das zur Authentifizierung eines Clients gegenüber einem Autorisierungsserver verwendet werden kann.

## Confidential Client

Ein Confidential Client ist ein Client, der seine Zugangsinformationen sicher verwahren und sich gegenüber einem Autorisierungsserver authentifizieren kann. Typischerweise handelt es sich um serverseitig betriebene Anwendungen.

## CSRF – Cross-Site Request Forgery

Cross-Site Request Forgery bezeichnet einen Angriff, bei dem der Browser einer angemeldeten Person dazu gebracht wird, unbeabsichtigt eine Anfrage an eine Anwendung zu senden. Dabei können automatisch übermittelte Authentifizierungsinformationen, beispielsweise Sitzungscookies, missbraucht werden, um Aktionen im Namen der angemeldeten Person auszuführen.

## Deeplink

Ein Deeplink ist eine Verlinkung, die Nutzerinnen und Nutzer direkt zu einer bestimmten Ressource oder einem bestimmten Bereich innerhalb eines Bildungsangebots führt. Im VIDIS-Kontext werden Deeplinks beispielsweise verwendet, um aus einem Landes- oder Schulportal direkt zu einem Bildungsangebot oder zu bestimmten Inhalten innerhalb eines Bildungsangebots zu gelangen.

## Forschungs-ID

Die Forschungs-ID ist ein pseudonymer Identifikator, der unter bestimmten Voraussetzungen eine gezielte angebotsübergreifende Zuordnung von Nutzerdaten für Forschungszwecke ermöglicht. Ihre Bereitstellung setzt die entsprechenden Freigaben und datenschutzrechtlichen Voraussetzungen voraus.

## Identity Broker – Identitätsvermittler

Ein Identity Broker vermittelt Authentifizierungsanfragen zwischen Identity Providern und angebundenen Anwendungen. Er kann Identitätsinformationen aus unterschiedlichen Quellsystemen verarbeiten und in einer einheitlichen Form bereitstellen. VIDIS übernimmt die Rolle eines solchen Identitätsvermittlers.

## IdP – Identity Provider

Ein Identity Provider ist ein System, das Nutzerinnen und Nutzer authentifiziert und vertrauenswürdige Identitätsinformationen für andere Systeme bereitstellt. Im VIDIS-Kontext übernehmen insbesondere die Identitätsmanagementsysteme der Länder diese Rolle.

## OAuth 2.0

OAuth 2.0 ist ein standardisiertes Autorisierungsframework, das Anwendungen einen kontrollierten Zugriff auf geschützte Ressourcen ermöglicht. OpenID Connect erweitert OAuth 2.0 um Funktionen zur Authentifizierung.

## OIDC-Client

Ein OIDC-Client ist eine Anwendung, die OpenID Connect zur Authentifizierung verwendet. Sie initiiert den Authentifizierungsprozess und verarbeitet die vom OpenID Provider bereitgestellten Tokens und Identitätsinformationen.

## OIDC Protokoll - OpenID Connect Protokoll

OpenID Connect ist eine standardisierte Authentifizierungsschicht auf Basis des Autorisierungsframeworks OAuth 2.0. Sie ermöglicht Anwendungen, die Identität einer Nutzerin oder eines Nutzers anhand der von einem vertrauenswürdigen OpenID Provider bereitgestellten Informationen zu überprüfen.

## OpenID Connect Discovery

OpenID Connect Discovery ist ein standardisiertes Verfahren zur Ermittlung der Konfiguration eines OpenID Providers. Über ein bereitgestelltes Metadaten-Dokument können unter anderem die verfügbaren Endpunkte abgerufen werden.

## OpenID Provider

Ein OpenID Provider ist ein System, das im Rahmen von OpenID Connect Informationen über eine erfolgte Authentifizierung und die Identität einer Person bereitstellt. Gegenüber den angebundenen Bildungsangeboten übernimmt VIDIS diese Rolle.Die Authentifizierung erfolgt dabei über einen angebundenen Identity Provider.

## PKCE – Proof Key for Code Exchange

PKCE ist eine Sicherheitserweiterung des OAuth 2.0 Authorization Code Flow. Sie verknüpft den Authorization Request mit dem späteren Tokenaustausch und schützt vor der unberechtigten Verwendung eines abgefangenen Authorization Codes.

## Pseudonymisierung

Die Pseudonymisierung bezeichnet die Verarbeitung personenbezogener Daten in einer Weise, dass diese ohne zusätzliche Informationen nicht mehr einer bestimmten Person zugeordnet werden können. Die zusätzlichen Informationen müssen gesondert aufbewahrt und durch geeignete technische und organisatorische Maßnahmen geschützt werden. Im Gegensatz zur Anonymisierung bleibt bei der Pseudonymisierung eine Zuordnung zu einer Person grundsätzlich möglich. Pseudonymisierte personenbezogene Daten unterliegen daher weiterhin den datenschutzrechtlichen Anforderungen.

## Redirect URI

Eine Redirect URI ist eine beim Autorisierungsserver beziehungsweise OpenID Provider registrierte Rückleitungsadresse eines Clients. An diese Adresse wird der Browser nach der Bearbeitung einer Authentifizierungsanfrage zurückgeleitet.

## SchulConneX

SchulConneX ist ein Standard zum Austausch schulbezogener Identitäts- und Organisationsinformationen. Dazu können insbesondere Personen-, Rollen-, Organisations-, Gruppen- und Klassendaten gehören.

## Schulkennung

Eine Schulkennung ist ein Identifikator zur eindeutigen Zuordnung einer Schule. VIDIS stellt Schulkennungen über den Claim `schulkennung` bereit.

## Session – Sitzung

Eine Sitzung bezeichnet den zeitlich begrenzten Zustand einer Interaktion zwischen einer Person und einem System. Im VIDIS-Kontext wird zwischen der lokalen Anwendungssitzung, der VIDIS-Sitzung und der Sitzung beim Identity Provider unterschieden.

## Single Sign-On (SSO)

Single Sign-On (SSO) bezeichnet ein Anmeldeverfahren, bei dem Nutzerinnen und Nutzer nach einer einmaligen Authentifizierung und bei bestehender Sitzung auf mehrere angebundene Anwendungen zugreifen können, ohne sich bei jedem Dienst erneut mit ihren Zugangsdaten anmelden zu müssen.

## Service Provider (Relying Party)

Ein Service Provider ist ein Dienstanbieter, der Nutzerinnen und Nutzern den Zugriff auf eine Anwendung oder einen digitalen Dienst ermöglicht.

Im VIDIS-Kontext ist der Service Provider das angebundene Bildungsangebot. Dieses verwendet VIDIS zur Vermittlung der Authentifizierung und verarbeitet die bereitgestellten Identitätsinformationen. Im OpenID-Connect-Kontext wird das Bildungsangebot auch als Relying Party (RP) beziehungsweise OIDC-Client bezeichnet.

## Subject Identifier (`sub`)

Der Subject Identifier ist ein eindeutiger Identifikator einer Person innerhalb des jeweiligen Ausstellerkontexts. Für die dauerhafte Benutzerzuordnung sollte die Kombination aus Issuer und Subject Identifier verwendet werden.

## TLS – Transport Layer Security

Transport Layer Security ist ein kryptografisches Protokoll zur Absicherung von Netzwerkverbindungen. Es schützt übertragene Informationen vor unberechtigtem Mitlesen und Manipulation.

## Token

Ein Token ist eine digital bereitgestellte Informationseinheit, die innerhalb eines Authentifizierungs- oder Autorisierungsverfahrens verwendet wird. Im OAuth-2.0- und OpenID-Connect-Kontext werden insbesondere folgende Token-Typen unterschieden:
- **ID Token:** Enthält Informationen über die Authentifizierung und die Identität der Nutzerin oder des Nutzers.
- **Access Token:** Ermöglicht den Zugriff auf geschützte Ressourcen.
- **Refresh Token:** Kann verwendet werden, um neue Tokens anzufordern, ohne den Authentifizierungsprozess vollständig erneut durchlaufen zu müssen.

## URI – Uniform Resource Identifier

Eine URI ist eine standardisierte Zeichenfolge zur Identifikation einer Ressource. Eine URL ist eine Form der URI, die zusätzlich den Zugriffsort beziehungsweise die Zugriffsart einer Ressource beschreibt.

## `vidis_idp_hint`

Der Parameter `vidis_idp_hint` dient der Vorauswahl des zuständigen Identity Providers bei einer Anmeldung über VIDIS. Er kann beispielsweise beim Aufruf eines Bildungsangebots aus einem Landes- oder Schulportal übergeben werden. Besteht beim zuständigen Identity Provider bereits eine geeignete Anmeldesitzung, kann dadurch ein Anmeldeprozess ohne erneute Eingabe der Zugangsdaten ermöglicht werden.