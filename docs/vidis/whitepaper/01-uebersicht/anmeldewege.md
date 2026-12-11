---
sidebar_label: "1.3 Anmeldewege"
title: "Einstiegsmöglichkeiten in den Anmeldeprozess"
sidebar_position: 3
---

Nach der erfolgreichen Anbindung eines Bildungsangebots stehen grundsätzlich zwei Einstiegsmöglichkeiten zur Verfügung.

Anmeldung über ein Landes- oder Schulportal: Nutzerinnen und Nutzer melden sich zunächst bei ihrem Landes- oder Schulportal an und wählen dort ein freigeschaltetes Bildungsangebot aus. Das Bildungsangebot startet den Anmeldeprozess über VIDIS. VIDIS vermittelt die Authentifizierungsanfrage an den zuständigen Identity Provider. Besteht beim zuständigen Identity Provider bereits eine gültige und für die Anfrage geeignete Sitzung, kann die Authentifizierung ohne erneute Eingabe der Zugangsdaten erfolgen. Nach erfolgreicher Authentifizierung erfolgt die Rückleitung über VIDIS zum Bildungsangebot.

Anmeldung direkt über das Bildungsangebot: Alternativ rufen Nutzende das Bildungsangebot direkt auf und starten dort die Anmeldung über VIDIS. Anschließend wird der zuständige Identity Provider ausgewählt beziehungsweise über eine entsprechende Vorauswahl festgelegt und direkt zum richtigen Identity Provider weitergeleitet. Nach erfolgreicher Authentifizierung werden die Nutzerinnen und Nutzer zum Bildungsangebot zurückgeleitet.

Beide Einstiegsmöglichkeiten verwenden denselben grundlegenden Authentifizierungsprozess. Die technische Kommunikation zwischen VIDIS und dem Bildungsangebot basiert auf dem Standard OpenID Connect (OIDC).