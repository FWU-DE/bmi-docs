---
sidebar_label: "4.5 Login-Button"
title: "VIDIS-Login-Button"
sidebar_position: 5
---


## Integration des VIDIS-Login-Buttons

Der VIDIS Login Button ist als Webkomponente erstellt und sollte daher in jeder HTML-basierten Umgebung funktionieren.

### Schritt 1: CDN-Link einbinden

Damit der VIDIS-Login-Button funktioniert, muss zunächst die entsprechende JavaScript-Datei über einen CDN-Link in die Website eingebunden werden.

**Beispiel mit der Standard-URL:**
```html
<script src="https://repo.vidis.schule/repository/vidis-cdn/latest/vidisLogin.umd.js"></script>
```

**Alternativ können Sie eine versionsspezifische URL verwenden:**

- Versionsspezifische URL:
  `https://repo.vidis.schule/repository/vidis-cdn/{version}/vidisLogin.umd.js`
- Beispiel für Version 0.11.0:
  `https://repo.vidis.schule/repository/vidis-cdn/0.11.0/vidisLogin.umd.js`


### Schritt 2: Webkomponente einbinden

Der VIDIS-Login-Button kann an der gewünschten Position auf der Website als Webkomponente eingefügt werden.

```html
<vidis-login loginurl="https://www.beispielbildungsangebot.de/login/"></vidis-login>
```

### Schritt 3: Login-URL hinterlegen

Damit der Button funktioniert, muss die Login-URL des eigenen Bildungsangebots angegeben werden.

**Wichtig:** Die Login-URL muss mit "https://" beginnen, um erkannt zu werden. 

Der Benutzer wird umgeleitet, indem die angegebene Login-URL mit diesem Abfrageparameter ergänzt wird: vidis_idp_hint 


### Schritt 4: VIDIS-Login-Button konfigurieren

Der VIDIS-Login-Button kann über verschiedene Attribute angepasst werden.

#### Größe (`size`)

Mit dem Attribut `size` wird die Größe des Buttons festgelegt.

| Wert | Beschreibung |
|---|---|
| `L` | Große Darstellung (Standardwert) |
| `M` | Mittlere Darstellung |
| `S` | Kleine Darstellung |

#### Cookie-Speicherung (`cookie`)

Mit dem Attribut `cookie` kann die Speicherung der letzten IdP-Auswahl in einem Cookie aktiviert oder deaktiviert werden.

| Wert | Beschreibung |
|---|---|
| `true` | Die letzte IdP-Auswahl wird gespeichert. |
| `false` | Die letzte IdP-Auswahl wird nicht gespeichert. |

**Hinweis:** Es wird empfohlen, die Cookie-Speicherung zunächst auf `false` zu setzen und erst nach Prüfung der datenschutzrechtlichen Voraussetzungen zu aktivieren.

### Vollständiges Integrationsbeispiel

Das folgende Beispiel zeigt die Einbindung des VIDIS-Login-Buttons mit einer Login-URL, der Größe `L` und deaktivierter Cookie-Speicherung.

```html
<script src="https://repo.vidis.schule/repository/vidis-cdn/1.0.1/vidisLogin.umd.js"></script>

<vidis-login
  loginurl="https://www.beispielbildungsangebot.de/login/"
  size="L"
  cookie="false">
</vidis-login>
```



