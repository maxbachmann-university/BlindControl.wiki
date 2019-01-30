![Image of deployment diagram](https://github.com/maxbachmann/BlindControl/blob/master/Dokumentation/DeploymentDiagramm/Deployment_Diagram.pdf)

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
Der NCP lässt sich auf jedem NRF52840 board aufsetzen. In diesem Beispiel nutzen wir den Nordic NRF52840 dongle.

# 3) Aufsetzen des Sensor Moduls

# 2) Aufsetzen des Aktor Moduls

