---
sidebar_label: "4.6 Logout"
title: "Logout"
sidebar_position: 6
---

## Der Logout-Prozess 

### Logout und Sitzungsverwaltung implementieren

Beim Logout muss zwischen der **lokalen Anwendungssitzung** des Bildungsangebots, der **VIDIS-Sitzung** und der Sitzung beim zuständigen **Identity Provider** unterschieden werden. 

Das Beenden der lokalen Anwendungssitzung führt nicht automatisch zur Beendigung der Sitzung bei VIDIS.

Damit VIDIS die Sitzung beenden und die zugehörigen temporär gespeicherten Nutzerdaten entfernen kann, leitet das Bildungsangebot den Browser an den Logout-Endpunkt (end_session_endpoint) der jeweiligen VIDIS-Umgebung weiter. 

Die lokale Anwendungssitzung muss ebenfalls beendet werden. Dabei müssen die der Sitzung zugeordneten Zugangsinformationen und Tokens sicher behandelt beziehungsweise entfernt werden.

Ob durch den Logout bei VIDIS auch die Sitzung beim zuständigen Identity Provider beendet wird, hängt von der jeweiligen Anbindung und Logout-Konfiguration ab.


```
Testsystem: https://aai-test.vidis.schule/auth/realms/vidis/protocol/openid-connect/logout

Produktivsystem: https://aai.vidis.schule/auth/realms/vidis/protocol/openid-connect/logout 
```

Für die Logout-Anfrage werden folgende Parameter verwendet:

| Parameter | Beschreibung |
|---|---|
| `id_token_hint` | Enthält das zuvor ausgestellte ID Token und ist gemäß den VIDIS-Vorgaben für Service Provider verpflichtend. |
| `post_logout_redirect_uri` | Gibt die registrierte URL an, zu der nach dem Logout zurückgeleitet werden soll. |
| `state` | Optionaler Wert zur Zuordnung der Logout-Antwort zur ursprünglich gestarteten Logout-Anfrage. |

**Beispiel: Logout-Anfrage**

```http
GET <LOGOUT_ENDPOINT>?id_token_hint=<ID_TOKEN>&post_logout_redirect_uri=<REDIRECT_URI>
```

### Backchannel Logout

VIDIS unterstützt außerdem den **Backchannel Logout**. Dabei informiert VIDIS das Bildungsangebot über eine direkte serverseitige HTTPS-POST-Anfrage über die Beendigung einer Sitzung. Eine Weiterleitung über den Browser ist hierfür nicht erforderlich.

Hierfür muss das Bildungsangebot einen Backchannel-Logout-Endpunkt bereitstellen, der eingehende Logout Tokens validiert und die zugehörige lokale Anwendungssitzung beendet.