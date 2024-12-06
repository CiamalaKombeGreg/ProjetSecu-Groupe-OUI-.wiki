# Mécanismes de sécurité Mis en place

## Vlan

Mise en place des vlan dans la zone interne:
- Vlan 10 : Vlan des médecins
- Vlan 20 : Vlan des secrétaire
Chacun ont accès à leur propre DB de façon sécurisé.
deux pool d'ip différents dans le DHCP

## Switch

1. Dynamic ARP Inspection (DAI) et DHCP Snooping :

Activés sur les VLANs 10 et 20 pour éviter l'ARP Poisoning.
Configurés pour limiter le nombre de paquets ARP par seconde.

2. Spanning Tree Protection :

Activé BPDU Guard et PortFast sur les ports d'accès pour éviter les attaques STP.
Configuré Rapid-PVST pour une convergence rapide.

## Fire-Wall

Deux fire-walls on été mis en place. 

### FW1

Le premier pour gérer l'accès à la DMZ, vérifier qu'on ne puisse accéder qu'au DNS publique et au serveur Web externes depuis l'extérieur du réseau.
De plus, en théorie il devrait aussi laissé passé un flux pour le VPN que nous n'avons malheureusement pas mis en place.

### FW2

Le second est là pour empêché quiconque d'accéder au réseau interne depuis l'extérieur et donc de protégé les données sensible.
Mais laissé les utilisateur interne accédé au réseau extérieur et internet. 
Et aussi en théorie laissé passer le flux du VPN.

De nombreuses règles ont été mises en place sur les firewall pour gérer les flux en ne laissant que les port nécessaire passé (voir config Firewall)
avec un deny all à la fin pour chaque port avec les log dans le but de voir et enregistrer tout ceux qui essaye de forcer les règles du firwall.

le DNS interne est là dans le but que seul les personnes de la zone interne aient connaissance des infrastructure interne tel que : 
- Web Serveurs interne
- Windows Serveur
- Serveur File (pas mis en place pour l'instant)

## Rajout Potentiel 

- VPN
- Redondance des Switchs
- Mise en place d'un parfeu actif et passif pour prévoir les pannes (malheureusement pas assez de port disponible pour le faire)
- Mise en Place du Domaine contrôleur (pas fait du à des problème interne de connexion entre GNS3 et Windows Server dès l'activation de l'active Directory)

