# Allgemein
Ansible ist eine Open Source IT Automations Software, die zur Konfiguration und Administration von Systemen genutzt werden kann. Im Gegensatz zu vielen Alternative benötigt Ansible hierfür keinen zusätzlichen Agent auf dem Zielsystem, sondern provisioniert das System mithilfe von SSH. Dadurch wird auf dem Zielsystem lediglich OpenSSH und Python benötigt. Weiterhin nutzt es die einfache Sprache YAML zur Beschreibung der automatisierten Aufgaben, was einen einfachen Einstieg ermöglicht. 

# Verwalten des Inventars in Textdateien
Die von Ansible verwalteten Systeme werden standardmäßig in einer sehr simplen INI Datei in selbst gewählten Gruppen aufgelistet. Alternativ können diese Informationen aber auch von anderen Quellen bezogen werden.

Die INI Datei sieht hierbei folgendermaßen aus:
```
[webservers]
www1.example.com
www2.example.com

[dbservers]
db0.example.com
db1.example.com
```
