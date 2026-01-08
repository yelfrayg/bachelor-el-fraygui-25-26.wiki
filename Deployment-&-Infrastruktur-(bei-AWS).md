## Lokales Setup
- Code wird in VSCode geschrieben
- Hauptprogrammiersprache: JavaScript
- Versionierungstool: Git
- Konfiguraton über Umgebungsvariablen (`.env`)

## Deployment Prozess
- **Terraform** _Infrastruture as Code_-Tool genutzt
> - Deklarative Definition aller Ressourcen
> - Reproduzierbares Deployment
> - Einzelne Funktionen werden gezipt und dann bei AWS deployed

- **AWS SAM** (Serverless Application Model) wird genutzt für:
> - Lokales Testen von Lambda-Funktionen
> - Simulationen von API-Aufrufen
> - Schnellere Entwicklungszyklen ohne direkte Cloud-Deployments

### Ablauf
1. Infrastrukturdefinition mit Terraform
2. Lokales Testen der Lambda-Funktionen mit SAM
3. Deployment der Infrastruktur über Terraform
4. Automatische Bereitstellung der Services/Infrastruktur in AWS

## Infrastruktur
- ...