---
sidebar_label: "3. Voraussetzungen"
title: "Technische und sicherheitsrelevante Voraussetzungen"
sidebar_position: 3
---

- Für die technische Anbindung an VIDIS muss das Bildungsangebot bestimmte Anforderungen erfüllen und bereits vollständig entwickelt und funktionsfähig sein. 

- Der Service Provider muss OpenID Connect (OIDC) unterstützen und den Authorization Code Flow implementieren können. Hierfür wird die Verwendung einer geeigneten OIDC-Clientbibliothek empfohlen, die die standardisierten Authentifizierungsabläufe und die Verarbeitung der erhaltenen Tokens unterstützt.

- VIDIS setzt die Verwendung eines Confidential Clients voraus. Public Clients werden nicht unterstützt. Das Client Secret muss in einer geschützten serverseitigen Umgebung gespeichert und verarbeitet werden. Es darf weder im öffentlich zugänglichen Frontend noch im an den Browser ausgelieferten JavaScript-Code enthalten sein.

- Die Kommunikation zwischen VIDIS und den angebundenen Bildungsangeboten erfolgt über TLS-verschlüsselte HTTPS-Verbindungen. Die erforderlichen Endpunkte müssen erreichbar und die Weiterleitungsadressen (Redirect URIs) korrekt konfiguriert sein. Empfangene Tokens müssen vor ihrer Verwendung validiert und sicher verarbeitet werden.

- Darüber hinaus verwaltet das Bildungsangebot die eigene Benutzerverwaltung selbst. Eine angemeldete Person wird demnach einem bestehenden Benutzerkonto zugeordnet oder bei erstmaliger Anmeldung automatisch registriert. 