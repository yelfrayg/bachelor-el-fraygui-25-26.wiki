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

# ADR2