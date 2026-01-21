## Server-Angriffe

Angreifer nutzen DDos-Angriffe um Server mit Anfragen zu überlasten und sie somit zu einem Crash zu führen. Damit dies passiert bietet AWS ein Rate-Limit pro Sekunde/Minute/... an (s. Throttling). Dadurch erhalten Nutzer ab einer bestimmten Anzahl von Requests pro Zeiteinheit eine Antwort in Form eines `429-Fehlers (Too many requests)` zurück. Während dieses Feature standardmäßig über die AWS Web Oberfläche gesteuert werden kann, muss serverseitig dafür ein anderer Ansatz gewählt werden. Im NodeJS Kontext wurde für diese Arbeit die Middleware-Library `rate-limiter-flexible` verwendet. Diese hat denselben Zweck wie die AWS-Lösung und bietet darüber hinaus weitere Sicherheitsmechanismen, wie das Rate-Limiting nach IP-Adresse, Benutzer-ID oder, falls erforderlich, API-Key filtern. 

## API-Keys & Limits

1. Um API-Kosten zu sparen, wurden sowohl im Frontend als auch im Backend Sicherheitsmechanismen eingeführt. Diese umfassen primär Session Timeouts, die Nutzer nach eine bestimmten Zeit vom Server bzw. Web Socket trennen. Dadurch haben auch im Hintergrund laufende Tabs (z.B. auf  Mobilgeräten) keinen Zugriff auf den Web Socket.

2. Das Limit der API des Flugdaten-Anbieters liegt bei 1000 Requests pro Monat. Aus diesem Grund ist eine korrekte Umsetzung von Punkt 1 dringend erforderlich, da das Limit ansonsten in kurzer Zeit überschritten wird und so die Nutzung der Anwendung unmöglich wäre.

## Sicherheitsmaßnahmen

- Session Timeouts
- TTL für "Connections" (-> Datenbank)
- Rate-Limiting (-> Standard-Feature bei AWS, `rate-limiter-flexible` bei NodeJS)