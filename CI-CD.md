## Kontinuierliche Integration und Kontinuierliche Bereitstellung (CI/CD)

### Was bedeutet CI/CD?

CI/CD steht für "Continuous Integration" (kontinuierliche Integration) und "Continuous Delivery" oder "Continuous Deployment" (kontinuierliche Bereitstellung). Es handelt sich um eine Reihe von Praktiken und Prinzipien in der Softwareentwicklung, die darauf abzielen, den Prozess der Softwareentwicklung zu automatisieren und zu beschleunigen.

**Continuous Integration (CI)**:

* Entwickler integrieren ihre Codeänderungen regelmäßig in ein gemeinsames Repository (z. B. GitHub).
* Bei jeder Integration werden automatisch Build- und Testprozesse ausgeführt, um sicherzustellen, dass der neue Code keine Fehler verursacht.
* CI hilft, Integrationsprobleme frühzeitig zu erkennen und zu beheben.

**Continuous Delivery (CD)**:

* CD erweitert CI, indem es den automatisierten Bereitstellungsprozess in verschiedene Umgebungen (z. B. Test-, Staging- oder Produktionsumgebungen) umfasst.
* CD ermöglicht es, neue Funktionen und Updates schnell und sicher zu veröffentlichen.

**Continuous Deployment (CD)**:

* CD geht noch einen Schritt weiter als Continuous Delivery und automatisiert den gesamten Bereitstellungsprozess bis hin zur Produktionsumgebung.
* Jede Codeänderung, die die Tests erfolgreich durchläuft, wird automatisch in der Produktion bereitgestellt.

### Warum ist CI/CD wichtig?

* **Schnellere Releases**: Durch Automatisierung können neue Funktionen und Updates schneller veröffentlicht werden.
* **Höhere Qualität**: Automatisierte Tests und Integrationen helfen, Fehler frühzeitig zu erkennen und zu beheben.
* **Geringeres Risiko**: Häufige, kleinere Releases reduzieren das Risiko von großen, fehlerhaften Releases.
* **Effizienz**: Automatisierung reduziert manuelle Aufgaben und spart Zeit und Ressourcen.
* **Bessere Zusammenarbeit**: CI/CD fördert die Zusammenarbeit zwischen Entwicklungs- und Betriebsteams.

### CI/CD in unserem Projekt

Unser Projekt nutzt CI/CD-Pipelines, um die Qualität unseres Codes zu gewährleisten und neue Versionen schnell bereitzustellen.

**Continuous Integration (CI)**:

* **Python Code Checks**: Bei jedem Pull Request oder Push in unser Repository wird die Datei "Python CI.yml" ausgeführt. Diese Datei enthält Anweisungen, um unseren Python-Code unseres Models ("Modelentwicklung und Modelvalidierung auf Fakedatenbank") zu überprüfen und mögliche Fehler oder Syntaxprobleme zu finden.
* **Modelltests**: Bei jedem Push oder Pull Request zum Hauptzweig wird die Datei "Model Test.yml" ausgeführt. Diese Datei testet unser trainiertes Modell ("optimized_xbg_model.pkl") mit synthetischen Patientendaten, um sicherzustellen, dass Änderungen im Code nicht die Genauigkeit des Modells beeinträchtigen.

**Continuous Deployment (CD)**:
* **App:** Für die Interaktion mit unserem ML-Modell wurde eine Web-Applikation auf Basis des Python-Frameworks Flask realisiert. Diese Applikation ermöglicht die strukturierte Erfassung von Patientendaten über eine interaktive Weboberfläche. Die Flask-Applikation fungiert als Bindeglied zwischen der Weboberfläche und dem Modell und gewährleistet die korrekte Verarbeitung und Auswertung der Daten."
* **Automatisiertes Deployment**: Wir nutzen Render, einen Cloud-Service für Hosting und Deployment, um unsere Anwendung automatisch bereitzustellen.
* **Pages.yml**: Die Datei "Pages.yml" enthält die Konfiguration für das Deployment auf Render.
* **Link zum Model:** [https://projekt-ml-modelierung.onrender.com/predict](https://projekt-ml-modelierung.onrender.com/predict)

### Anwendungsbereiche unseres Modells

Unser ML-Modell kann in verschiedenen Bereichen des Gesundheitswesens eingesetzt werden, um die Kostenschätzung und Budgetplanung zu verbessern.

**Akteure**:

* **Krankenhäuser/Kliniken**: Nutzen das Modell zur Kostenschätzung, Budgetplanung und Ressourcenallokation.
* **Ärzte**: Verwenden das Modell, um Patienten über die voraussichtlichen Kosten ihrer Behandlung zu informieren.
* **Patienten**: Erhalten transparente Informationen über die finanziellen Aspekte ihrer Behandlung.
* **Krankenversicherungen**: Nutzen das Modell zur Risikobewertung und zur Gestaltung von Versicherungsplänen.

**Beispielprozess**:

1. **Datenerfassung**: Der Arzt erfasst die relevanten Patientendaten (z. B. Diagnose, medizinische Vorgeschichte, geplante Behandlung).
2. **Modellabruf**: Die erfassten Patientendaten werden an das trainierte ML-Modell übermittelt.
3. **Vorhersage**: Das Modell berechnet die voraussichtlichen Behandlungskosten basierend auf den Eingabedaten.
4. **Kostenschätzung und Patienteninformation**: Die vorhergesagten Kosten werden dem Patienten mitgeteilt, um ihm eine Vorstellung von den finanziellen Aspekten seiner Behandlung zu geben. Die Klinik kann die Information für interne Zwecke verwenden.

**Vorteile**:

* **Transparenz**: Patienten erhalten frühzeitig Informationen über die voraussichtlichen Kosten ihrer Behandlung.
* **Kosteneffizienz**: Krankenhäuser können Ressourcen besser planen und verwalten.
* **Personalisierung**: Die Kostenvorhersage ist auf den individuellen Patienten zugeschnitten.
* **Qualitätsverbesserung**: Durch die Analyse der Daten können potenzielle Kostentreiber identifiziert und optimiert werden.

**Herausforderungen**:

* **Datenqualität und -quantität**: Eine hohe Qualität und ausreichende Menge an Trainingsdaten sind entscheidend für die Genauigkeit des Modells.
* **Ethische Aspekte**: Der Einsatz von ML-Modellen im medizinischen Bereich erfordert eine sorgfältige Abwägung ethischer Fragen, insbesondere im Hinblick auf Datenschutz und Fairness.
* **Modellvalidierung und -wartung**: Das Modell muss regelmäßig validiert und angepasst werden, um seine Genauigkeit zu gewährleisten und sich an neue medizinische Erkenntnisse anzupassen.
* **Integration in klinische Abläufe**: Die Integration des Modells in die bestehenden klinischen Abläufe kann eine Herausforderung sein.

