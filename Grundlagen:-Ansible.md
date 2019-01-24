# Allgemein
Ansible ist eine Open Source IT Automations Software, die zur Konfiguration und Administration von Systemen genutzt werden kann. 

# Gründe für Ansible
Im Gegensatz zu vielen Alternative benötigt Ansible keine Agent-Software auf dem Zielsystem, sondern provisioniert das System mithilfe von SSH. Dadurch wird auf dem Zielsystem lediglich OpenSSH und Python benötigt. Weiterhin nutzt es die einfache Sprache YAML zur Beschreibung der automatisierten Aufgaben, was einen einfachen Einstieg ermöglicht.

# Ansible Module
Module in Ansible sind Python-Skripte, die die unterschiedlichen Aufgaben beim Provisionieren des Systems erledigen. Es gibt inzwischen über 500 Module (über 50 standardmäßig enthalten, die anderen können nach Bedarf hinzugefügt werden).
Beispiele für solche Module sind:
- apt (Verwaltet apt- packages)
- file (Erlaubt die Bearbeitung von Dateien)
- template (Ermöglicht das Erstellen/Bearbeiten von Dateien entsprechend von templates)
- Informationen über Module sind in den [docs](https://docs.ansible.com/ansible/latest/modules/modules_by_category.html) von ansible aufgelistet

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
