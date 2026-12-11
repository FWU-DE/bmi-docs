---
sidebar_label: "4.3 UserInfo"
title: "Abrufen der Benutzerinformationen"
sidebar_position: 3
---


## Abrufen der Informationen

### Schritt 1: Access Token bereitstellen

Im Rahmen des Authorization Code Flow erhält das Bildungsangebot nach dem erfolgreichen Austausch des Authorization Codes unter anderem ein Access Token (`access_token`).

Dieses Access Token wird als Bearer Token verwendet, um die für das Bildungsangebot freigegebenen Identitätsinformationen über den UserInfo-Endpunkt von VIDIS abzurufen.

Eine separate Anforderung eines Access Tokens ist nicht erforderlich, sofern bereits ein gültiges und für den UserInfo-Endpunkt geeignetes Access Token vorliegt.


### Schritt 2: Benutzerinformationen abrufen

Das Bildungsangebot sendet eine HTTPS-Anfrage an den UserInfo-Endpunkt der jeweiligen VIDIS-Umgebung. Das Access Token wird dabei im HTTP-Authorization-Header als Bearer Token übermittelt.

UserInfo-Endpunkt des Testsystems:

https://aai-test.vidis.schule/auth/realms/vidis/protocol/openid-connect/userinfo

UserInfo-Endpunkt des Produktivsystems:

https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/userinfo

**Beispiel: UserInfo-Anfrage mit cURL**

```bash
curl --location --request GET \
  'https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/userinfo' \
  --header 'Authorization: Bearer <TOKEN>'
```

Welche Identitätsinformationen über den UserInfo-Endpunkt bereitgestellt werden, hängt von der Konfiguration des OIDC-Clients, den verfügbaren Informationen des zuständigen Identity Providers sowie den für das Bildungsangebot freigegebenen Identitätsinformationen ab.

Der Platzhalter `<TOKEN>` muss durch den zuvor erhaltenen Access Token ersetzt werden.

### Schritt 3: Benutzerinformationen verarbeiten

Der UserInfo-Endpunkt liefert die freigegebenen Identitätsinformationen in Form von Claims zurück. Bei einer JSON-Antwort kann das Bildungsangebot diese Informationen auslesen und entsprechend den Anforderungen der Anwendung verarbeiten.

**Beispiel: JSON-Antwort**
```
{
  "sub": "39e0063a-8377-4a1c-bd15-ea16f65a5a15"
}
```

Der Claim **`sub` (Subject Identifier)** enthält den eindeutigen Identifikator der angemeldeten Person innerhalb des jeweiligen Ausstellerkontexts.

Das Bildungsangebot muss überprüfen, ob der über den UserInfo-Endpunkt erhaltene `sub`-Wert exakt mit dem `sub`-Wert des zuvor validierten ID Tokens übereinstimmt. Stimmen die Werte nicht überein, dürfen die erhaltenen Benutzerinformationen nicht verwendet werden.

### Dekodierung von JSON Web Tokens (JWT)
Zu Entwicklungs- und Debugging-Zwecken können die in einem JSON Web Token (JWT) enthaltenen Claims durch Dekodierung eingesehen werden.

Hierfür stehen beispielsweise folgende Online-Werkzeuge zur Verfügung:

- [JWT.io](https://jwt.io/)
- [DevToolZone JWT Decoder](https://devtoolzone.com/decoder/jwt)

**Sicherheitshinweis:** Tokens mit realen Nutzerdaten oder gültigen Zugangsinformationen dürfen nicht in öffentliche Online-Decoder eingegeben werden.

Das Dekodieren eines JWT ersetzt nicht den Aufruf des UserInfo-Endpunkts, da die enthaltenen Claims voneinander abweichen können.
