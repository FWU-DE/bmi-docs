---
title: "Bereitstellung von Nutzerdaten"
sidebar_position: 2
---


## Bereitstellung von Nutzerdaten

VIDIS stellt die für den jeweiligen Service Provider freigegebenen Identitätsinformationen über die OIDC-Schnittstelle bereit. Welche Daten tatsächlich übermittelt werden, hängt von der Konfiguration des Clients, den verfügbaren Informationen des zuständigen Landes-Identity-Providers und den jeweiligen Freigaben ab.

### Claims im ID Token und über UserInfo

Ein Teil der Identitätsinformationen kann bereits im ID Token enthalten sein. Weitere beziehungsweise ergänzende Angaben können über den UserInfo-Endpunkt von VIDIS abgerufen werden.

Welche Claims über welchen Weg bereitgestellt werden, richtet sich nach der jeweiligen VIDIS-Konfiguration. Das Bildungsangebot sollte daher nur mit den tatsächlich verfügbaren und freigegebenen Informationen arbeiten.

### OIDC-Parameter und Claims

| OIDC-Name | Beschreibung | Typ | Auslieferung | Verfügbarkeit | Beispiel | Multivalue |
|---|---|---|---|---|---|---|
| `sub` | Eineindeutige ID (Sub, ggf. Pseudonym, ID Token) | String | Token + UserInfo-Endpunkt | Pflichtfeld | `e8c4cc50-d2e1-4de3-90c7-2262494f6121` | Nein |
| `akronym` | Abgekürzter Personenbezeichner zu Anzeigezwecken (die ersten beiden Anfangsbuchstaben von Vor- und Nachname) | String | UserInfo-Endpunkt | Optional | `HaWu` | Nein |
| `schulkennung` | Schul-Identifier der Stammschule (eineindeutige länderübergreifende Kennung, bestehend aus Landeskennung + landesspezifischer Schul-ID) | Array | Token + UserInfo-Endpunkt | Pflichtfeld | `["DE-BY-12345"]` | Ja |
| `bundesland` | Bundesland | String | Token + UserInfo-Endpunkt | Pflichtfeld | `DE-BY` | Nein |
| `heimatorganisation` | Identity Provider | String | Token + UserInfo-Endpunkt | Optional | `DE-NI-SANIS`, `DE-SN-EVLKS`, `DE-SN-Schullogin` | Nein |
| `rolle` | Rolle in der Stammschule für den Service Provider | String (`LEHR` / `LERN` / `LEIT`) | Token + UserInfo-Endpunkt | Pflichtfeld | `LERN` | Nein |
| `vorname` | Vorname (wird nur für Lehrkräfte und Leitungen übermittelt) | String | Token + UserInfo-Endpunkt | Optional | `Max` | Nein |
| `nachname` | Nachname (wird nur für Lehrkräfte und Leitungen übermittelt) | String | Token + UserInfo-Endpunkt | Optional | `Mustermann` | Nein |
| `email` | E-Mail-Adresse aus dem IDM (nur für Lehrkräfte oder Leitungen) oder pseudonymisiert von VIDIS | String | Token + UserInfo-Endpunkt | Optional | `e8c4cc50-d2e1-4de3-90c7-2262494f6121@vidis.schule` | Nein |
| `vidisInfo` | SchulConneX - Unterstützung verschiedener Rollen, mehrerer Schulen, Gruppen und Klassendaten im Personenkontext | Object | Token + UserInfo-Endpunkt | Optional, wenn vom IdP unterstützt | Siehe Abschnitt „Gruppen und Klassendaten über SchulConneX-Schnittstelle“ | – |
| `forschungs-id` | Eineindeutige ID, angebotsübergreifend im Bundesland | String | Token + UserInfo-Endpunkt | Optional | `z5c4cc50-d2e1-4de3-90c7-2262494f6846` | Nein |
| `Scope` | Nicht unterstützt: `name`, `family_name`, `given_name`, `middle_name`, `nickname`, `picture`, `updated_at`, `email`, `email_verified` | Standardisierte OIDC-Claims | – | Nicht unterstützt | – | – | 


#### Beispiel: JSON-Attribute eines ID Tokens

```json
{
  "exp": 1796735400,
  "iat": 1796735100,
  "auth_time": 1796735090,
  "jti": "0a081ce3-5e15-4d85-9919-4ec95c2051ea",
  "iss": "https://aai-test.vidis.schule/auth/realms/vidis",
  "aud": "client-alias",
  "sub": "f3738cf7-a646-4bd7-af61-4a4c9e8151ef",
  "typ": "ID",
  "acr": "1",
  "azp": "client-alias",
  "nonce": "dG9Q8xK2mN4vL7sR5bW3cF6hJ1uY0zAe",
  "session_state": "b6b0b7f9-daf6-4377-a2e6-965f3356b3ba",
  "sid": "b6b0b7f9-daf6-4377-a2e6-965f3356b3ba",
  "rolle": "LEHR",
  "schulkennung": [
    "DE-LAND-12345"
  ],
  "bundesland": "DE-LAND",
  "heimatorganisation": "DE-LAND-Schulportal"
}
```

Die tatsächlich enthaltenen Claims hängen von der Authentifizierungsanfrage, der Konfiguration des OIDC-Clients und den für das Bildungsangebot freigegebenen Identitätsinformationen ab.

Die Claims `iss`, `sub`, `aud`, `exp` und `iat` sind gemäß OpenID Connect verpflichtende Bestandteile eines ID Tokens. Weitere Claims können abhängig vom Authentifizierungsverfahren und der Konfiguration enthalten sein.

Wurde im Authorization Request der Parameter `nonce` übermittelt, muss das ID Token den entsprechenden Wert enthalten.

Die dargestellten JSON-Daten entsprechen ausschließlich dem dekodierten Inhalt eines ID Tokens. Die Dekodierung ersetzt nicht die erforderliche Tokenvalidierung.

### Gruppen- und Klassendaten

Gruppen- und Klassendaten können von VIDIS weitergegeben werden, sofern Sie vom IdP zur Verfügung gestellt weden und dieser **SchulConneX** unterstützt. Weitere Informationen zu SchulConneX finden sie unter: https://schulconnex.de/

>Hinweis: Bitte beachten Sie, dass derzeit nur vereinzelte Identity Provider SchulConneX unterstützen. VIDIS hat keinen Einfluss darauf, welche Informationen von den IdPs übertragen werden. 

| Attribute Key | Type | Description |
|---|---|---|
| `person.kontext.<number>.id` | String | ID des Kontexts |
| `person.kontext.<number>.referrer` | String | ID der Gruppe im Quellsystem. Wird vom Quellsystem vergeben und muss dort eindeutig sein. |
| `person.kontext.<number>.org.id` | String | ID der Organisation |
| `person.kontext.<number>.org.kennung` | String | Kennung der Schule (Schulidentifikator) |
| `person.kontext.<number>.org.vidis_schulidentifikator` | String | VIDIS-Schulidentifikator |
| `person.kontext.<number>.org.name` | String | Name der Schule |
| `person.kontext.<number>.org.typ` | String | Typ der Organisation |
| `person.kontext.<number>.rolle` | String | Rolle der Person |
| `person.kontext.<number>.status` | String | Status |
| `person.kontext.<number>.gruppen` | JSON | Gruppen und Zugehörigkeit |
| `person.kontext.<number>.loeschung` | JSON | Zeitpunkt der Löschung |


#### Beispiel: Gruppen- und Klassendaten als JSON

```json
{
  "gruppen": [
    {
      "gruppe": {
        "id": "ab34d607-b950-41a5-b69d-80b8812c224a",
        "mandant": "02feb60dc3f691af4a4bf92410fac8292bb8e7d6adebb70b2a65d3c35d825d8a",
        "orgid": "02feb60dc3f691af4a4bf92410fac8292bb8e7d6adebb70b2a65d3c35d825d8a",
        "referrer": "fe4e50cb-c148-4156-8c2f-dc5260b267cf",
        "bezeichnung": "Englisch, 2. Klasse",
        "thema": "Thema",
        "beschreibung": "Beschreibung der Gruppe",
        "typ": "SONSTIG",
        "bereich": "WAHL",
        "optionen": [
          "01",
          "02"
        ],
        "differenzierung": "G",
        "bildungsziele": [
          "GS"
        ],
        "jahrgangsstufen": [
          "JS_02"
        ],
        "faecher": [
          {
            "code": "EN"
          }
        ]
      }
    }
  ]
}
```


### 5.5.4 Forschungs-ID

Im Gegensatz zu den regulären angebotsbezogenen VIDIS-Pseudonymen ermöglicht die Forschungs-ID eine gezielte angebotsübergreifende Zuordnung von Nutzerdaten. Ihre Bereitstellung setzt die entsprechenden Freigaben sowie die Erfüllung der datenschutzrechtlichen Voraussetzungen voraus.

Ein Forschungsverbund in Brandenburg, bestehend aus der Technischen Universität Dortmund, dem Deutschen Zentrum für Lehrkräftebildung Mathematik und dem DIPF | Leibniz-Institut für Bildungsforschung und Bildungsinformation, nutzt im Rahmen des Projekts „Abako“ personalisierte Bildungsmedien über VIDIS und die Plattform „alea.schule“.

Dabei werden personenbezogene Daten unter Verwendung von VIDIS-Pseudonymen erhoben. Zusätzlich erhält der Forschungsverbund vom Land Brandenburg die Genehmigung, eine angebotsübergreifende Forschungs-ID zu verwenden.

Diese Forschungs-ID wird einem kurzen, für Lehrkräfte leicht zu merkenden Probandencode zugeordnet. Die Zuordnung erfolgt entweder mithilfe eines Hashing-Algorithmus oder anhand einer Konkordanzliste, die innerhalb des Forschungsverbunds mit einer Löschfrist von zehn Jahren gespeichert wird.

Bei weiteren Befragungen im Rahmen des Projekts geben die Lehrkräfte zusätzlich zu ihren Antworten diesen Probandencode an. Dadurch können die erhobenen Daten angebotsübergreifend für Forschungszwecke einander zugeordnet werden. 