## Architekturüberblick
Die entwickelte Anwendung basiert auf einer klar getrennten Client-Server-Architektur. Das Frontend ist für die Darstellung und Filterung der Flugdaten, sowie die Verwaltung der Websocket-Verbindung verantwortlich, während das Backend die wiederholende Abfrage der AIRLABS-API übernimmt. Es empfängt Flugdaten und leitet sie an alle verbundenen Clients weiter.
Ziel der Architektur ist es, eine kontinuierliche und möglichst ressourcenschonende Bereitstellung von Echtzeitdaten zu ermöglichen.

### Deployment-Variante A: AWS (Serverless)
In der serverlosen Deployment-Variante wird die Backend-Logik vollständig über AWS-Managed-Services umgesetzt. Die Ausführung der Anwendungslogik erfolgt ereignisbasiert, sodass keine dauerhaft laufende Serverinstanz erforderlich ist.
Die wiederholende Abfrage der AIRLABS-API wird über eine zeitgesteuerte Auslösung realisiert, während die Weitergabe der Daten an das Frontend über Websocket-Verbindungen erfolgt. Das automatische Skalieren wird dabei von AWS selbst übernommen.
Ein zentraler Vorteil dieses Ansatzes liegt in der automatischen Skalierbarkeit und dem Wegfall administrativer Aufgaben wie Serverwartung oder manuelle Ressourcenanpassung.

### Deployment-Variante B: NodeJS-Server
Bei der zweiten Variante wird das Backend auf einem klassischen NodeJS-Server betrieben. Dieser läuft dauerhaft und übernimmt sowohl die regelmäßige Abfrage der AIRLABS-API als auch die Verwaltung der Websocket-Verbindungen.
Die Skalierung der Anwendung müsste in diesem Fall manuell geplant und umgesetzt werden, beispielsweise durch den Einsatz zusätzlicher Serverinstanzen oder eines Load-Balancers.
Der Vorteil dieses Ansatzes liegt in der vollständigen Kontrolle über die Laufzeitumgebung sowie in einer einfacheren lokalen Entwicklung und Fehlersuche.

## Vergleich beider Architekturen
Beide Architekturen verfolgen denselben funktionalen Ansatz, unterscheiden sich jedoch deutlich mir Blick auf Kosten, Latenz und Skalierbarkeit.
Während die serverlose AWS-Variante durch automatische Skalierung und geringeren Wartungsaufwand überzeugt, bietet der NodeJS-Server eine höhere Kontrolle über die Infrastruktur, erfordert jedoch zusätzlichen administrativen Aufwand.
Im Hinblick auf Ressourceneffizienz ist die serverlose Architektur insbesondere bei schwankender Nutzerzahl im Vorteil, da Ressourcen nur bei tatsächlicher Nutzung verbraucht werden. Der lokale NodeJS-Server hingegen verbraucht unabhängig von der aktuellen Auslastung kontinuierlich Ressourcen.

## Architektur Fazit
Zusammenfassend zeigt sich, dass beide Architekturvarianten für die Umsetzung der Anwendung grundsätzlich geeignet sind. Für Anwendungen mit variierender Nutzerzahl und Fokus auf Skalierbarkeit und niedrigen Wartungsaufwand erweist sich der serverlose Ansatz als vorteilhaft.
Der klassische NodeJS-Server bietet hingegen Vorteile in Bezug auf Kontrolle und Einfachheit im Entwicklungsprozess, ist jedoch weniger flexibel bei steigender Last.
Im Kontext dieser Arbeit stellt die serverlose Architektur eine zukunftssichere und skalierbare Lösung dar, insbesondere für Anwendungen mit unvorhersehbarem Nutzungsverhalten.