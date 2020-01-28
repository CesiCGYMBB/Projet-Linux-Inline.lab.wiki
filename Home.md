# Projet Linux 
#### Baptiste Belard, Christopher Garabos, Yannick Mbatchou

## Introduction 

La société Avocat Inline souhaite renouvelé son infrastructure informatique afin d'évoluer. Ils nous ont donc missionné pour proposer une solution qui pourrait leur permettre cette évolution de leur réseau professionnel ainsi que de leur clientèle.

Le document suivant détaille donc l'infrastructure proposé ainsi que la configuration de cette dernière.
Vous retrouverez dans l'ordre :

 1. [Introduction](#introduction)
 2. [Ressources Utilisées](#ressources-utilis%C3%A9es)
	 * Machines Virtuelles
	 * Schéma d'infrastructure
 3. [Procédures d'installation](#proc%C3%A9dures-dinstallation) 
	 * Serveur de Nom / DHCP
	* Serveur Web
	* Pare-Feu / Passerelle
	* Base de Données
	* Annuaire
	* Supervision
	* Sauvegarde
	* Gestion de configuration
	* Dépôt de packages
 4. [Procédures d'exploitation](#proc%C3%A9dures-dexploitation)
	 * Serveur de Nom / DHCP
	* Serveur Web
	* Pare-Feu / Passerelle
	* Base de Données
	* Annuaire
	* Supervision
	* Sauvegarde
	* Gestion de configuration
	* Dépôt de packages
 5. [Sources](#sources)
 6. A compléter
 7. A compléter
 8. A compléter


## Ressources Utilisées
### Machines Virtuelles
	
 |Nom du Serveur  |Roles	| CPU	| RAM	| Disque | Adaptateur Réseau |
|--|--|--|--|--|--|
 DNS-DHCP.inline.lab	| DNS/DHCP 		|1 vCPU  | 2Go  |20 Go |1 (LAN)		|
 WordPress.inline.lab 	| Web			|1 vCPU  | 2Go  |20 Go |1 (LAN)		|
 PFSense.inline.lab	| Pare-Feu		|1 vCPU  | 2Go  |20 Go |2 (DMZ/LAN)	| 
 BBD.inline.lab		| Base de Données|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 IPA.inline.lab		| Annuaire|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 Nagios.inline.lab		| Supervision|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 Save.inline.lab		| Sauvegarde|1 vCPU  | 2Go  |20 Go (OS) + 100 Go (Sauvegarde) |1 (LAN) |	
Gconf.inline.lab		| Gestion de configuration|1 vCPU  | 2Go  |20 Go |1 (LAN) |		
Repo.inline.lab		| Base de Données|1 vCPU  | 2Go  |40 Go |1 (LAN) |		

### Schéma d'infrastructure
![Schéma d'infrastructure](https://i.imgur.com/SlpTwn2.jpg)
## Procédures d'installation 
### Serveur de Nom / DHCP
#### Description des Services
Le serveur de nom sert créer et enregistrer des alias qui font correspondre des noms a des adresses IP et inversement. Dans notre cas, il sert a pouvoir communiquer entre nos serveurs en utilisant les noms d’hôtes.

L'autre rôle du serveur est le DHCP qui est un service qui distribue des adresses IP a des clients sur une plage donné. Dans notre cas, la plage DHCP est de 10.10.10.1 à 10.10.10.253 avec un masque de sous-réseaux en 255.255.255.0 ou /24.
#### Installation

### Serveur Web
### Pare-Feu / Passerelle 
### Base de Données
### Annuaire
### Supervision
### Sauvegarde
### Gestion de configuration 
### Dépôt de packages
## Procédures d'exploitation
### Serveur de Nom / DHCP
### Serveur Web
### Pare-Feu / Passerelle 
### Base de Données
### Annuaire
### Supervision
### Sauvegarde
### Gestion de configuration 
### Dépôt de packages
## Sources 

