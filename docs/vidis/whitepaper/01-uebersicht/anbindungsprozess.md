---
sidebar_label: "1.5 Anbindungsprozess"
title: "Teilnahme- und Anbindungsprozess"
sidebar_position: 5
---

Die Teilnahme an VIDIS umfasst neben der technischen Integration auch datenschutzrechtliche Anforderungen. Bevor ein Bildungsangebot für Schulen bereitgestellt werden kann, durchläuft es einen mehrstufigen Teilnahme- und Prüfprozess.


### 1 Teilnahmevorbereitung und Angebotsregistrierung

Voraussetzung für den Beginn des Teilnahmeprozesses ist die bestätigte Absicht mindestens eines Bundeslandes, das Bildungsangebot einzusetzen. Nach dieser Bestätigung kann der Anbieter den Teilnahmeprozess über das VIDIS-Portal beginnen.

Der Bildungsanbieter registriert sich im VIDIS-Portal, akzeptiert die geltenden Teilnahmebedingungen und hinterlegt die erforderlichen Informationen zu seinem Bildungsangebot.

### 2 Datenschutzrechtliche Vorprüfung

Im Rahmen der Datenschutzprüfung stellt der Anbieter Informationen zu seinem Bildungsangebot bereit. Dazu gehören eine Selbstauskunft sowie relevante Unterlagen, beispielsweise die Datenschutzerklärung, Nutzungsbedingungen und Auftragsverarbeitungsverträge. Während der datenschutzrechtlichen Vorprüfung wird anhand der Selbstauskunft abgestimmt, welche Identitätsinformationen für das Bildungsangebot erforderlich sind und über VIDIS bereitgestellt werden dürfen.

### 3 Testanbindung

Nach der entsprechenden Vorprüfung erfolgt die technische Integration des Bildungsangebots als OpenID-Connect-Client. Dies erfolgt zunächst im Testsystem. Diese Anbindung ist Voraussetzung für die spätere Anbindung an das Produktivsystem. Hierfür stellt VIDIS die benötigten Konfigurationsdaten bereit. Der Anbieter konfiguriert seine Anwendung und richtet die Verbindung zur VIDIS-Testumgebung ein. 

Für die Überprüfung der Anbindung stellt VIDIS geeignete Testkonten bereit. Damit können die Anmeldung und die Übermittlung von Identitätsinformationen über das Test-Landesportal sowohl im Testsystem als auch im Produktivsystem überprüft werden.

### 4 Produktivanbindung

Nach erfolgreicher Testanbindung wird die Verbindung zur VIDIS-Produktivumgebung eingerichtet. Hierfür werden erneut Konfigurationsdaten bereitgestellt. Test- und Produktivumgebung werden getrennt konfiguriert. Nach der Einrichtung der Produktivanbindung wird die technische Funktionsfähigkeit gemeinsam überprüft. Dabei werden insbesondere der vollständige Anmeldeprozess, die korrekte Übermittlung der freigegebenen Identitätsinformationen, die Weitergabe des Parameters vidis_idp_hint sowie die Rückleitung zum Bildungsangebot und der Logout kontrolliert.

### 5 Abschließende Prüfung und Freigabe

Nach erfolgreicher technischer Produktivanbindung erfolgt die abschließende Prüfung des Bildungsangebots. Dabei werden unter anderem die Umsetzung der datenschutzrechtlichen Anforderungen und die Verarbeitung der übermittelten Identitätsinformationen überprüft.

Nach erfolgreichem Abschluss des Prüfverfahrens wird das Bildungsangebot im VIDIS-Portal freigeschaltet.

Die Nutzung in den einzelnen Bundesländern setzt anschließend die jeweilige Freigabe durch das zuständige Land voraus. Erst danach können berechtigte Schulen das Bildungsangebot im VIDIS-Portal aktivieren und die erforderlichen vertraglichen Vereinbarungen abschließen.