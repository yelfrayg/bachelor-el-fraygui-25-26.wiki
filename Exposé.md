
In den vergangenen Jahren hat sich die Softwarearchitektur von monolithischen Systemen zunehmend zu cloudbasierten/verteilten Architekturen entwickelt. 

Klassische Serverarchitekturen erfordern eine sorgfältige Planung (s. Ressourcen, Kapazitäten, Auslastung, ...) bei der im Voraus benötigte Ressourcen abgeschätzt werden müssen. Diese Schätzung führt häufig zu einer Unter- oder Überkonfiguration, was häufig unerwartete Kosten mit sich zieht. 

Serverless Computing verspricht dagegen eine Reihe von Vorteilen. Die automatische Skalierung passt sich automatisch dem benötigten Ressourcenbedarf an, ohne dass Entwickler manuell eingreifen müssen. Weiter wird durch das Deployment von Code bei Anbietern wie AWS oder Google der Entwicklungsaufwand reduziert, da keine Zeit für die Verwaltung von einem privatem aufgebracht werden muss. 

Das Ziel der Bachelorarbeit ist daher ein Vergleich von klassischer Serverarchitektur und dem Serverless Computing. Um einen Vergleich mit großen Datensätzen zu schaffen, werden sich dauerhaft ändernde Flugdaten mittels API, vom jeweiligen Backend an das Frontend gesendet. Eine hohe Aktualisierungsrate (z.B. alle 3-5 Sekunden) lässt demnach den Aspekt der Erfassung und der Verarbeitung überwachen. 

Um beide Architekturen bestmöglich miteinander zu vergleichen, werden beide Backend mit möglichst identischem Code versehen. 