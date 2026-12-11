---
sidebar_label: "2.2 Systeme und Rollen"
title: "Beteiligte Systeme und Rollen"
sidebar_position: 2
---

An einer Authentifizierung über VIDIS sind drei wesentliche Komponenten beteiligt:

### Identity Provider (IdP)

Der Identity Provider ist das Identitätsmanagementsystem eines Landes oder einer Schule. Er verwaltet die Benutzeridentitäten, führt die Authentifizierung durch und stellt die verfügbaren Identitätsinformationen bereit.

### VIDIS als Identitätsvermittler

VIDIS vermittelt die Authentifizierung zwischen den angebundenen Identity Providern und den digitalen Bildungsangeboten. Gegenüber dem Bildungsangebot übernimmt VIDIS die Rolle eines OpenID Providers. VIDIS verarbeitet die vom zuständigen Identity Provider erhaltenen Identitätsinformationen, führt ein Attribut-Mapping sowie eine Pseudonymisierung durch und stellt die für das Bildungsangebot freigegebenen Informationen über die OIDC-Schnittstelle bereit.

### Service Provider (SP)

Der Service Provider ist das digitale Bildungsangebot, das die Anmeldung über VIDIS ermöglicht. Er initiiert den Authentifizierungsprozess, verarbeitet die von VIDIS bereitgestellten Tokens und Identitätsinformationen und verwaltet die anwendungsinterne Benutzersitzung. Im OpenID-Connect-Kontext wird eine solche Anwendung auch als **Relying Party (RP)** beziehungsweise **OIDC-Client** bezeichnet. Diese Begriffe beschreiben die Rolle der Anwendung innerhalb des Protokolls.