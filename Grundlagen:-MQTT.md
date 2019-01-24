# MQTT (Message Queue Telemetry Transport)
## Allgemein
Bei MQTT handelt es sich um ein einfaches TCP/IP basiertes Nachrichtenprotokoll, das auf den Bereich Mobile und Internet of Things zugeschnitten ist. MQTT ist gerade im Bereich der Homeautomation sehr beliebt.

Ziele von MQTT sind neben einer hohen Zuverlässigkeit ein sparsamer Umgang mit Bandbreite und Ressourcen. Dadurch eignet sich MQTT auch zur Kommunikation mit mobilen Geräten bei denen Bandbreite und Ressourcen knapp sind. Für besonders stromsparende Geräte wie beispielsweise Sensoren gibt es weiterhin das Nachrichtenprotokoll MQTT-SN (MQTT for Sensor Networks), welches auf UDP und dadurch nicht den TCP/IP Stack benötigt. Auf MQTT-SN wird <hier> näher eingegangen.

## Publish/Subscribe
Der Nachrichtenaustausch bei MQTT funktioniert über das Publish/Subscribe Muster.
Bei Publish/Subscribe kommuniziert der Sender der Nachricht nicht direkt mit dem Empfänger, sondern wendet sich an einen Broker, welcher die Zustellung der Nachricht übernimmt. Der Broker entkoppelt so den Sender vom Empfänger der Nachrichten. 
