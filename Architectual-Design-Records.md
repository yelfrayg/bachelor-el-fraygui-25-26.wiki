# ADR1: Entscheidung für PostgreSQL mit Prisma

## Status
Akzeptiert

## Kontext
Ich benötige eine relationale Datenbank, um verbundene Nutzer und den Polling Status zu speichern.
Über diese kann dann der Fetch-Abruf gestartet werden.

## Entscheidung
Ich verwende PostgreSQL als Datenbank und Prisma ORM für den Datenzugriff.

## Begründung
- Open-Source und stabil
- Gute Integration mit Node.js
- Prisma bietet Typsicherheit und einfache Migrationen
- Skalierbar und für komplexe Datenmodelle geeignet

## Alternativen
- MongoDB (verworfen, da Dokumentenstruktur weniger geeignet)
- MySQL (ähnlich, aber geringere Integration mit Prisma)

## Konsequenzen
- Einrichtung einer PostgreSQL-Instanz erforderlich
- Schulung im Umgang mit Prisma-Migrationen notwendig

---

# ADR2: NodeJS als Laufzeitumgebung

## Status
Akzeptiert

## Kontext
Ich benötige eine Laufzeitumgebung, die dazu in der Lage ist, WebSockets aufrechtzuerhalten und Daten zuverlässig und verlustfrei an alle verbundenen Clients zu senden

## Entscheidung
Ich verwende NodeJS als Laufzeitumgebung.

## Begründung
- Open-Source und stabil
- JavaScript Nutzung außerhalb des Browsers
- Zusätzliche APIs (Netzwerk, HTTP-Anfragen, File Reading, ...)

## Alternativen
- Bun (schneller, aber keine Unterstützung unter AWS)
- Deno (nur eingeschränkter Support von AWS)

## Konsequenzen
- Nicht die schnellste und effektivste Option

---

# ADR3: AWS als Cloud-Provider

## Status
Akzeptiert

## Kontext
Ich brauche einen Cloud-Anbieter, bei dem ich meine Anwendung serverlos deployen kann.

## Entscheidung
Ich verwende AWS als Cloud-Provider.

## Begründung
- Am weitesten verbreitet
- Einfache Integration
- Kompatibilität mit Terraform

## Alternativen
- Google Cloud
- Microsoft Azure

## Konsequenzen
- Lernen des AWS Ökosystems
- Lernen von Terraform Syntax

---

# ADR4: DynamoDB als Key-Value Datenbank

## Status
Akzeptiert

## Kontext
Ich brauche eine Datenbank in der ich serverlos bestehende aktive Nutzerverbindungen speichern kann.

## Entscheidung
Ich verwende DynamoDB.

## Begründung
- Schneller, einfacher Zugriff im einstelligen Millisekunden-Bereich
- Einfache Integration

## Alternativen
- S3-Buckets
- AWS RDS

## Konsequenzen
- Neue Syntax