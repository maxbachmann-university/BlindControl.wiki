![Image of unbound](unbound.svg)
# DNS
Um eine Internetseite aufzurufen wird die IP-Adresse (IPv4 bzw IPv6) des zugehörigen Servers benötigt. Dem Nutzer ist in der Regel allerdings nur der Domain-Name (z.B. www.example.com) bekannt, da diese wesentlich leichter zu merken sind. Die Übersetzung von Domain-Namen in IP-Adressen wird Namensauflösung genannt, der vom DNS (Domain Name System) zur Verfügung gestellt wird. 
DNS ist ein hierarchisches Verzeichnissystem, das der Verwaltung des Namensraums (Domain-Name-Space) dient. Die Hauptaufgabe ist es Anfragen zur Namensauflösung zu beantworten.
Jede DNS Anfrage durchläuft hierbei mehrere Stufen.
Das folgende Beispiel beschreibt besipielsweise die Namensauflösung von ~~www.google.com~~:

Die Anfrage wird an den Resolver auf dem eigenen Computer gestellt, der prüft ob er die Information bereits lokal gecacht vorliegen hat.
Liegen die Informationen nicht lokal vor wird die Anfrage an einen rekursiven DNS Server (standardmäßig meist der des eigenen Internet Service Providers) weitergeleitet. Dieser wiederum prüft ob er die Informationen lokal gecacht hat.
Hat der rekursive DNS Server die Informationen nicht vorliegen, so besitzt er eine Liste von Authoritativen DNS Nameservern, an die er nacheinander die Anfragen stellt. Jeder Teil einer Domain wie ~~www.google.com~~ liegt auf einem spezifischen Authoritativen DNS Nameserver vor. 
Der Rekursive DNS Server verfügt über eine Liste von root Domain Nameservern. Die Root Domain Nameserver verfügen über die IP Addressen der Authoritativen DNS Nameservern für alle Top Level Domains (TLD) wie ~~.com~~ oder ~~.de~~. Der Rekursive DNS Nameserver fragt in dem Beispiel nach der IP Adresse für ~~.com~~. Nach dem selben Schema erfährt der Rekursive DNS Nameserver danach die IP Adressen der Authoritativen Domain Nameservern für ~~google.com~~ und schlussendlich ~~www.google.com~~.

![Image of recursive DNS](recursive-dns.png)

# Probleme mit dem Vorgehen
Die Verbindung zu den rekursiven DNS Nameservern in der Regel unverschlüsselt, was sowohl ein SIcherheits als auch ein Privatsphäreproblem darstellt, da die Daten mithilfe von man in the middle Angriffen eingesehen und modifiziert werden können. Zur Behebung dieses Problems können DoT (DNS over TLS) oder DoH (DNS over HTTPS) eingesetzt werden. Das Problem hierbei ist, dass viele rekursive DNS Nameserver diese Funktionen nicht unterstützen. Weiterhin wird auch auf Clientseite für verschlüsselte DNS Anfragen weitere Software benötigt, da die Software der meisten Router dies nicht unterstützt.
Ein weiteres Problem ist, dass auch bei verschlüsselter Kommunikation mit den rekursiven DNS Nameserver, diese die Information zwangsgedrungen erhalten und diese Information auch Auswerten/Verkaufen können.

# Unbound
Unbound ist ein validierender, rekursiver und cachender Open Source Nameserver. Das bedeutet, dass er die Anfragen ebenfalls direkt an die Authoritativen Domain Nameserver stellt, die bereits gestellten ANfragen lokal cached und die Anfragen mithilfe von DNSSEC (Domain Name System Security Extensions) validiert um die Authentizität und Integrität der Daten zu gewährleisten. Unbound bietet dementsprechend die selbe Funktionalität wie jeder andere rekursive DNS Nameserver, nur ohne hierfür die Privatspähre und Sicherheit zu gefärden. Der einzige Nachteil dieses Vorgehens ist, dass durch die geringere Anzahl an Anfragen auch weniger Informationen im lokalen cache vorliegen, wodurch die Anfragen etwas länger dauern können, wobei dieser Zeitverlust nicht wirklich störend ist.
