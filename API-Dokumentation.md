# AIRLABS API

## Überblick

Für den Vergleich der Backend-Architekturen wird die **[AIRLABS API](https://airlabs.co/docs/flights)** genutzt. Diese stellt weltweit aktuelle Flugdaten in Echtzeit zur Verfügung und eignet sich insbesondere für Anwendungen mit kontinuierlichem Datenabruf und Echtzeit-Weiterverarbeitung.

---

## Verwendeter Endpoint

```
https://airlabs.co/api/v9/flights?api_key=AIRLABS_API_KEY
```

Der Endpoint liefert ein JSON-Dokument mit allen aktuell registrierten Flügen weltweit. Jeder Eintrag repräsentiert einen einzelnen Flug und enthält unter anderem Positions-, Geschwindigkeits- und Identifikationsdaten.

---

## Beispielhafter API-Response

Der folgende Ausschnitt zeigt einen gekürzten, exemplarischen Response der AIRLABS API:

```json
[
  {
    "hex": "780695",
    "reg_number": "B-5545",
    "flag": "CN",
    "lat": 28.397377,
    "lng": 115.1008,
    "alt": 7078,
    "dir": 269,
    "speed": 775,
    "v_speed": -7.8,
    "squawk": "0205",
    "flight_number": "9429",
    "flight_icao": "CSH9429",
    "flight_iata": "FM9429",
    "dep_icao": "ZSPD",
    "dep_iata": "PVG",
    "arr_icao": "ZGHY",
    "arr_iata": "HNY",
    "airline_icao": "CSH",
    "airline_iata": "FM",
    "aircraft_icao": "B738",
    "updated": 1626153069,
    "status": "en-route"
  }
]
```

Die vollständige API-Antwort enthält deutlich mehr Einträge und Felder. Für die Darstellung in dieser Dokumentation wurde der Umfang bewusst reduziert.

---

## Verarbeitung im Projekt

Im Rahmen dieses Projekts wird **nicht der vollständige API-Response** an die Clients weitergeleitet. Stattdessen erfolgt eine gezielte Reduktion der Daten auf die für die Anwendung relevanten Informationen.

Gründe für diese Reduktion sind:

* Verringerung der übertragenen Datenmenge
* Reduzierung der Netzwerklast
* bessere Performance bei Echtzeit-Übertragung
* klarere und stabilere Datenstruktur für Clients

---

## Beispiel: Gekürztes JSON für Clients

```json
{
  "flight_iata": "FM9429",
  "lat": 28.397377,
  "lng": 115.1008,
  "alt": 7078,
  "dir": 73.2,
  "dep_iata": "ARN",
  "arr_iata": "STN",
}
```

Dieses reduzierte Datenobjekt wird über eine WebSocket-Verbindung an alle verbundenen Clients übertragen und in regelmäßigen Intervallen aktualisiert.

---

## Aktualisierungsintervall

Der Abruf der AIRLABS API erfolgt im Projekt in einem festen Intervall von **10 Sekunden**. Der Datenabruf wird automatisch pausiert, sobald keine aktiven Client-Verbindungen mehr bestehen, um unnötige API-Anfragen zu vermeiden.

---

## Zusammenfassung

Die AIRLABS API bildet die technische Grundlage für den Echtzeit-Anwendungsfall dieser Bachelorarbeit. Durch die Kombination aus regelmäßigem Datenabruf, serverseitiger Filterung und WebSocket-basierter Verteilung eignet sich die API ideal für den Vergleich klassischer serverbasierter und serverloser Backend-Architekturen.
