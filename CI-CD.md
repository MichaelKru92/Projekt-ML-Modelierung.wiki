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

![Github Actions](https://github.com/user-attachments/assets/b5e91649-c0aa-406e-9e07-40645fc536b1)

### Warum ist CI/CD wichtig?

* **Schnellere Releases**: Durch Automatisierung können neue Funktionen und Updates schneller veröffentlicht werden.
* **Höhere Qualität**: Automatisierte Tests und Integrationen helfen, Fehler frühzeitig zu erkennen und zu beheben.
* **Geringeres Risiko**: Häufige, kleinere Releases reduzieren das Risiko von großen, fehlerhaften Releases.
* **Effizienz**: Automatisierung reduziert manuelle Aufgaben und spart Zeit und Ressourcen.
* **Bessere Zusammenarbeit**: CI/CD fördert die Zusammenarbeit zwischen Entwicklungs- und Betriebsteams.

### CI/CD in PF-Cost

Unser Projekt nutzt CI/CD-Pipelines, um die Qualität unseres Codes zu gewährleisten und neue Versionen schnell bereitzustellen.

**Continuous Integration (CI)**:

* **Run Python on Model**: Bei jedem Pull Request oder Push auf der _main_ Branch in unser Repository wird die Datei _Python CI.yml_ ausgeführt. Diese Datei enthält Anweisungen, um den Python-Code unseres Models (_Modelentwicklung und Modelvalidierung auf Fakedatenbank_) zu überprüfen und mögliche Logikfehler oder Syntaxprobleme zu finden.
* **Validate Model**: Nach erfolgreicher Ausführung von _Run Python on Model_ die Datei _Model Test.yml_ ausgeführt. Diese Datei testet unser trainiertes Modell ("optimized_xbg_model.pkl") mit synthetischen Patientendaten, um sicherzustellen, dass Änderungen im Code nicht die Genauigkeit des Modells beeinträchtigen.

**Continuous Deployment (CD)**:
* **App:** Für die Interaktion mit unserem ML-Modell wurde eine Web-Applikation auf Basis des Python-Frameworks Flask realisiert. Diese Applikation ermöglicht die strukturierte Erfassung von Patientendaten über eine interaktive Weboberfläche. Die Flask-Applikation fungiert als Bindeglied zwischen der Weboberfläche und dem Modell und gewährleistet die korrekte Verarbeitung und Auswertung der Daten."
* **Automatisiertes Deployment**: Wir nutzen Render, einen Cloud-Service für Hosting und Deployment, um unsere Anwendung automatisch bereitzustellen.
* **Pages.yml**: Die Datei _Pages.yml_ wird ausgeführt sobald _Validate Model_ erfolgreich war und sie enthält die Konfiguration für das Deployment auf Render.
* **Link zum Model:** [https://projekt-ml-modelierung.onrender.com/](https://projekt-ml-modelierung.onrender.com/)

### Anwendungsbereiche unseres Modells

Unser ML-Modell kann in verschiedenen Bereichen des Gesundheitswesens eingesetzt werden, um die Kostenschätzung und Budgetplanung zu verbessern.

**Akteure**:

* **Krankenhäuser/Kliniken**: Nutzen das Modell zur Kostenschätzung.
* **Ärzte**: Verwenden das Modell, um Patienten über die voraussichtlichen Kosten ihrer Behandlung und modifizierbare Risikofaktoren zu informieren.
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

