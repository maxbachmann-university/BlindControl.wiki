![Deployment Diagramm](https://github.com/maxbachmann/BlindControl/blob/master/Dokumentation/DeploymentDiagramm/Deployment.png)

# 1) Aufsetzen des Raspberry Pi
Der Raspberry Pi dient als [OpenThread Border Router](https://openthread.io/guides/border-router) mit . Weiterhin läuft auf ihm [HomeAssistant]() als grafische Oberfläche zur Steuerung der Jalousien, sowie die Regler Software, die entsprechend der Sensordaten bzw. einer manuellen Steuerung die Jalousien steuert.
Zur einfacheren Installation der benötigten Softwarekomponenten auf dem Raspberry Pi gibt es ein ansible script, welches die Einrichtung automatisiert.

```bash
# clone this repo
git clone https://github.com/maxbachmann/BlindControl.git --depth 1

# change to nextcloud13 directory
cd BlindControl/ansible

# install ansible and needed python modules
./prepare_system.sh

# run playbook
ansible-playbook setup.yml
```

# 2) Aufsetzen des Network Co-Processor (NCP)
Der NCP lässt sich auf jedem NRF52840 board aufsetzen. In diesem Beispiel nutzen wir den Nordic NRF52840 dongle. Der NCP wird im Betrieb über USB mit dem Raspberry Pi verbunden. 
Um die benötigte Software auf den dongle zu flashen wird die GNU toolchain benötigt. Da diese bereits im ersten Schritt auf dem Raspberry Pi installiert wurde macht es Sinn auch den zweiten Schritt auf dem Raspberry Pi durchzuführen.

# 3) Aufsetzen des Sensor Moduls

# 2) Aufsetzen des Aktor Moduls

