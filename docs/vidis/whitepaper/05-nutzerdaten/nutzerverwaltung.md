---
title: "Benutzerverwaltung"
sidebar_position: 1
---


# Benutzerverwaltung

Nach erfolgreicher Authentifizierung stellt VIDIS dem Bildungsangebot die für den jeweiligen Service Provider freigegebenen Identitätsinformationen zur Verfügung. 


## Automatische Benutzerregistrierung

Service Provider müssen sicherstellen, dass Nutzerinnen und Nutzer bei ihrer erstmaligen Anmeldung über VIDIS automatisch im Bildungsangebot registriert werden. Eine zusätzliche manuelle Registrierung darf für die Nutzung des Angebots nicht erforderlich sein. Die Verwaltung der Benutzerkonten erfolgt durch das jeweilige Bildungsangebot. VIDIS vermittelt die Authentifizierung über den zuständigen Identity Provider und stellt die freigegebenen Identitätsinformationen bereit, verwaltet jedoch keine Benutzerkonten innerhalb der angebundenen Anwendungen.


## Benutzeridentifikation über `sub` und Pairwise Identifier

Zur eindeutigen Identifikation einer Nutzerin oder eines Nutzers stellt VIDIS den Claim `sub` (Subject Identifier) bereit. Dieser enthält einen eindeutigen Identifikator, anhand dessen das Bildungsangebot eine Person bei nachfolgenden Anmeldungen wiedererkennen kann. 

Für die dauerhafte Zuordnung zu einem Benutzerkonto sollte die Kombination aus dem Aussteller (iss) und dem Subject Identifier (sub) verwendet werden.

VIDIS verwendet hierfür angebotsbezogene pseudonyme Identifikatoren (Pairwise Identifier). Dadurch können unterschiedliche Bildungsangebote für dieselbe Person unterschiedliche Kennungen erhalten, sodass eine angebotsübergreifende Zuordnung anhand dieser Kennungen nicht ohne Weiteres möglich ist.


## Zuordnung bestehender Benutzerkonten

Existiert bereits ein Benutzerkonto im Bildungsangebot, kann dieses mit der über VIDIS bereitgestellten Identität verknüpft werden. Die Zuordnung muss anhand geeigneter, verlässlich überprüfter Identitätsmerkmale erfolgen, um eine versehentliche Verknüpfung unterschiedlicher Personen zu verhindern.


## Rollen und Berechtigungen

VIDIS kann Informationen über die schulische Rolle einer Person übermitteln, beispielsweise ob es sich um eine Lehrkraft (LEHR), eine lernende Person (LERN) oder eine Schulleitung (LEIT) handelt.

Die Auswertung dieser Informationen und die Vergabe der entsprechenden anwendungsinternen Rollen und Berechtigungen liegen in der Verantwortung des Bildungsangebots.

Da sich schulische Rollen und Organisationszugehörigkeiten ändern können, muss das Bildungsangebot die bereitgestellten Identitätsinformationen bei nachfolgenden Anmeldungen entsprechend berücksichtigen und die anwendungsinternen Berechtigungen bei Bedarf aktualisieren.