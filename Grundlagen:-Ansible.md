![Image of Ansible Logo](ansible-wide.png)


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

# Inventory
Beim Inventory handelt es sich um eine Liste der Server die mit Ansible verwaltet werden sollen. Diese beinhaltet die entsprechenden IP-Adressen bzw die zugehörigen DNS-Namen. Konfiguriert wird das Inventory mit einer Textdatei im INI-Format, die sich standardmäßig in */etc/ansible/hosts* befindet, aber auch von anderen Orten bezogen werden kann. 

Die Konfigurationsdatei ist in Gruppen unterteilt, auf denen jeweils die gleichen Aufgaben erfüllt werden sollen.
Das folgende Beispiel zeigt einen Beispielhaften Aufbau dieser Konfigurationsdatei, wobei weitere Optionen für die Konfiguration auf der Ansible [docs](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)

```yaml
[webservers]
1.example.com
2.example.com

[mailservers]
3.example.com
192.168.100.5
```

# Playbooks
Playbooks beinhalten die Schritte die Ansible auf den einzelnen Systemen ausführen soll. Diese Aufgaben in Playbooks werden sequentiell abgearbeitet und können mit einer Datei im YAML (Yet Another Markup Language) beschrieben werden.
Das folgende Beispiel zeigt einen beispielhaften Aufbau eines Playbooks (Weitere Funktionen von Playbooks finden sich in den Ansible [docs](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html):

```yaml
---
- hosts: webservers
  tasks:
    - name: ensure apache is installed
      apt:
        name: apache2
        state: present
- hosts: mailservers
  tasks:
    - name: copy dovecot configuration
      template:
        src: local.j2
        dest: /etc/dovecot/local.conf
  notify:
    - Reload dovecot
```
Playbooks können zur Übersichtlichkeit, Kapselung der Teilaufgaben und Wiederverwendbarkeit in mehrere Plays aufgeteilt werden.
```yaml
---
- hosts: clt
  tasks:
    - include mysql.yml mysql_port=3306
    - include apache.yml
    vars:
      http_port: 8080
```

# Roles
Aufgaben wie unter [Playbooks](#Playbooks) beschrieben zu konfigurieren wird schnell unübersichtlich. Diese Teilaufgaben können auch mit Roles beschrieben werden, die dann in die Playbooks eingebunden werden können. Durch diese Modularisierung sind die einzelnen Teilaufgaben klar voneinander getrennt. Dies verbessert die Übersichtlichkeit und sorgt für eine bessere Wiederverwendbarkeit der einzelnen Aufgaben in anderen Playbooks. Die Playbooks verknüpfen dementsprechend nur noch die in Rollen beschriebenden Aufgaben mit den einzelnen Hosts.
```yaml
---
- hosts: webservers
  roles:
    - mysql
    - apache
    - wordpress 
```

Bei den einzelnen roles ist folgende Dateistruktur einzuhalten:
```
roles/
    <name of the role>/   # this hierarchy represents a "role"
        tasks/            #
            main.yml      #  <-- tasks file can include smaller files if warranted
        handlers/         #
            main.yml      #  <-- handlers file
        templates/        #  <-- files for use with the template resource
            ntp.conf.j2   #  <------- templates end in .j2
        files/            #
            bar.txt       #  <-- files for use with the copy resource
            foo.sh        #  <-- script files for use with the script resource
        vars/             #
            main.yml      #  <-- variables associated with this role
        defaults/         #
            main.yml      #  <-- default lower priority variables for this role
        meta/             #
            main.yml      #  <-- role dependencies
```
Nähere Informationen zu den Konfigurationsmöglichkeiten mit Rollen finden sich in den Ansible [docs](https://docs.ansible.com/ansible/latest/user_guide/playbooks_reuse_roles.html)