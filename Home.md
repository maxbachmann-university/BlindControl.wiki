# **Willkommen zum BlindControl Wiki!**
# Allgemein
Das Projekt BlindControl entstand im Rahmen der Mikrocontroller Vorlesung des Dozenten Hans Jürgen Herpel an der [DHBW Ravensburg Campus Friedrichshafen](https://www.ravensburg.dhbw.de/startseite.html). Ziel ist es, eine Projektentwicklung anhand eines selbstgewählten Beispiels zu durchlaufen, um die entsprechenden Vorgänge zu erlernen und zu dokumentieren.
Dieses Wiki dokumentiert sämtliche Grundlagen und Arbeitsschritte, wie sie in der Vorlesung behandelt und angewandt wurden.
Das fertige Projekt kann in dem zugehörigen [Git Repository](https://github.com/maxbachmann/BlindControl) auf Github angesehen und verwendet werden.

# Zugrundeliegende Problemstellung
Die dem Projekt zugrundeliegende Idee ist die automatische Ansteuerung einer Jalousie mittels Home Assistant. Viele Jalousien sind nur manuell zu steuern oder nur mit teurer Technik automatisiert. Dennoch birgt eine automatische Steuerung einen hohen Comfort, auf den auch andere Anwender nicht verzichten sollten.
Anwendungsbeispiele sind Folgende:
* Bei zu hoher Sonneneinstrahlung verdunkelt die Jalousie automatisch, um eine angenehme Raumtemperatur auch im Sommer zu wahren.
* Jalousien sind durch ihren Aufbau sehr windanfällig und können leicht Schaden nehmen, oder gar anwesende Personen gefährden, sollte ein Sturm aufziehen. Auch hier kann eine Steuerung reagieren und die Jalousien automatisiert hochfahren und so zu schützen.
* Zusätzlich zu der automatisierten Steuerung kann es auch vorkommen, dass ein Nutzer beispielsweise auf dem Sofa liegt und durch die Sonnen geblendet wird. Um nicht aufstehen und zum Schalter an der Wand laufen zu müssen, könnte eine Heimautomatisierung zum Einsatz kommen, in der eine manuelle Steuerung der Jalousien integriert ist. Damit könnten diese mit dem Smartphone, das viele Benutzer immer bei sich haben, gesteuert werden.
* Auch die nachträgliche Installation solcher Technik kann Probleme bereiten, wenn beispielsweise Leitungen von der Jalousie zu dem Steuerungsserver gelegt werden müssen. Dagegen ist eine auf Funk basierte Kommunikation der einzelnen Komponenten optimal.

Auf Grundlage der genannten Anwendungssituationen wurden für das Projekt BlindControl die Anforderungen(Requirements) entworfen, sowie die Hardware und Software ausgewählt.