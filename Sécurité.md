# Mécanismes de sécurité Mis en place

## Vlan

Mise en place des vlan 10 et 20 dans la zone interne permettant de séparé les médecins et les secrétaire. chacun ont accès à leur propre DB de façon sécurisé.

# Switch

1. Dynamic ARP Inspection (DAI) et DHCP Snooping :

Activés sur les VLANs 10 et 20 pour éviter l'ARP Poisoning.
Configurés pour limiter le nombre de paquets ARP par seconde.

2. Spanning Tree Protection :

Activé BPDU Guard et PortFast sur les ports d'accès pour éviter les attaques STP.
Configuré Rapid-PVST pour une convergence rapide.

# Fire-Wall

Deux fire wall on été mis en place. 

Le premier pour gérer l'accès à la DMZ, vérifier qu'il n'accède qu'au DNS publique et au serveur Web externes. et en théorie il devrait aussi laissé passé un flux pour le VPN que nous n'avons malheureusement pas mis en place.

Le second est là pour empêché quiconque d'accéder au réseau interne depuis l'extérieur et donc de protégé les données sensible. Mais laissé les utilisateur interne accédé au réseau extérieur et internet.

De nombreuse règle ont été mise en place sur les fireall pour gérer les flux.

le DNS interne est là pour que seul les personnes de la zone interne aient connaissance du serveur web interne.

# Rajout Potentiel 

- Redondance des Switchs
- Mise en place d'un parfeu actif et passif pour prévoir les pannes (malheureusement pas assez de port disponible pour le faire)

