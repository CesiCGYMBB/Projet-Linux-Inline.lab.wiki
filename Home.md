# Projet Linux 
#### Baptiste Belard, Christopher Garabos, Yannick Mbatchou

## Introduction 

La société Avocat Inline souhaite renouveler son infrastructure informatique afin d'évoluer. Ils nous ont donc missionné pour proposer une solution qui pourrait leur permettre cette évolution de leur réseau professionnel ainsi que de leur clientèle.

Le document suivant détaille donc l'infrastructure proposé ainsi que la configuration de cette dernière.
Vous retrouverez dans l'ordre :

 1. [Introduction](#introduction)
 2. [Ressources Utilisées](#ressources-utilis%C3%A9es)
	 * [Machines Virtuelles](#machines-virtuelles)
	 * [Schéma d'infrastructure](#schéma-dinfrastructure)
 3. [Procédures d'installation](#proc%C3%A9dures-dinstallation) 
	* [Serveur de Nom / DHCP](#Serveur-de-Nom--DHCP)
	* [Serveur Web](#Serveur-Web)
	* [Pare-Feu / Passerelle](#Pare-Feu--Passerelle)
	* [Base de Données](#Base-de-Données)
	* [Annuaire](#Annuaire)
	* [Supervision](#Supervision)
	* [Sauvegarde](#Sauvegarde)
	* [Dépôt de packages](#Dépôt-de-packages)
 4. [Procédures d'exploitation](#proc%C3%A9dures-dexploitation)
	* [Serveur de Nom / DHCP](#Serveur-de-Nom--DHCP-1)
	* [Serveur Web](#Serveur-Web-1)
	* [Pare-Feu / Passerelle](#Pare-Feu--Passerelle-1)
	* [Base de Données](#Base-de-Données-1)
	* [Annuaire](#Annuaire-1)
	* [Supervision](#Supervision-1)
	* [Sauvegarde](#Sauvegarde-1)
	* [Dépôt de packages](#Dépôt-de-packages-1)
 5. [Sources](#sources)

## Ressources Utilisées
### Machines Virtuelles
	
 |Nom du Serveur  |Roles	| CPU	| RAM	| Disque | Adaptateur Réseau |
|--|--|--|--|--|--|
 DNS-DHCP.inline.lab	| DNS/DHCP 		|1 vCPU  | 2Go  |20 Go |1 (LAN)		|
 WordPress.inline.lab 	| Web			|1 vCPU  | 2Go  |20 Go |1 (LAN)		|
 PFSense.inline.lab	| Pare-Feu		|1 vCPU  | 2Go  |20 Go |2 (DMZ/LAN)	| 
 BBD.inline.lab		| Base de Données|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 IPA.inline.lab		| Annuaire|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 Centreon.inline.lab		| Supervision|1 vCPU  | 2Go  |20 Go |1 (LAN) |	
 Save.inline.lab		| Sauvegarde|1 vCPU  | 2Go  |20 Go (OS) + 100 Go (Sauvegarde) |1 (LAN) |	
Gconf.inline.lab		| Gestion de configuration|1 vCPU  | 2Go  |20 Go |1 (LAN) |		
Repos.inline.lab		| Base de Données|1 vCPU  | 2Go  |40 Go |1 (LAN) |		

### Schéma d'infrastructure
![Schéma d'infrastructure](https://i.imgur.com/SlpTwn2.jpg)
## Procédures d'installation 
### Serveur de Nom / DHCP
#### Description des Services
Le serveur de nom sert créer et enregistrer des alias qui font correspondre des noms a des adresses IP et inversement. Dans notre cas, il sert a pouvoir communiquer entre nos serveurs en utilisant les noms d’hôtes.

L'autre rôle du serveur est le DHCP qui est un service qui distribue des adresses IP a des clients sur une plage donné. Dans notre cas, la plage DHCP est de 10.10.10.1 à 10.10.10.253 avec un masque de sous-réseaux en 255.255.255.0 ou /24.
#### Installation

Dans un premier temps, il faut installer le paquet qui va permettre de configurer un serveur DNS :

    sudo yum install bind9 bind-utils
  Ensuite, nous configurons le fichier de configurations de bind9, **/etc/named.conf** :
  

    sudo vi /etc/named.conf
    options {
     directory "/var/named";
    };
    zone "." IN {
	    type hint;	
	    file "named.ca";
	};

    // /etc/named.conf
    zone "inline.lab" {
	    type master;
	    file "zone.inline.lab"
    };
    
    include "/etc/named.rfc1912.zones";
Nous allons mettre les droits sur le fichier **/etc/named.conf** :

    sudo chown root:named /etc/named.conf
    sudo chmod 0640 /etc/named.conf
Il faut configurer le fichier **/var/named/zone.inline.lab** comme ceci :

    ; /var/named/zone.inline.lab
	$TTL 86400
    $ORIGIN inline.lab.
    @ IN SOA DNS-DHCP.inline.lab. (
       2019020801   ; sn
            10800   ; refresh 
              600   ; retry 
          1814400   ; expiry 
            10800   ; minimum 
    ;
    @       IN      NS      DNS-DHCP.inline.lab.
     
    DNS-DHCP   	IN      A       192.168.10.12
    Wordpress	IN      A       192.168.10.11
    PFSense	        IN      A       192.168.10.254
    BDD		IN      A       192.168.10.13
    IPA		IN      A       192.168.0.17
    Centreon	IN      A       192.168.10.10
    Save	        IN      A       192.168.10.16
    Gconf	        IN      A       192.168.10.15
    Repos	        IN      A       192.168.10.14

Nous allons maintenant configuré le DHCP qui va nous servir a délivrer des adresses IP dans une plage avec le service **dhcp3-server** :

    yum install dhcp3-server
Nous nous plaçons ensuite dans le dossier  **/etc/default/** où se situe le fichier **isc-dhcp-server** et nous modifions la ligne **"INTERFACES"**:

    vi /etc/default/isc-dhcp-server
    
    INTERFACES="ens33"

> Note : Cette ligne sert a définir quel carte ethernet va être utilisée

Ensuite nous modifions le fichier suivant **/etc/dhcp/dhcpd.conf** :

    subnet 10.10.10.0 netmask 255.255.255.0 {
    range 10.10.10.1 172.18.0.254;
    option domain-name-servers 192.168.10.12;
    option domain-name "inline.lab";
    option routers 192.168.10.254;
    option broadcast-address 10.10.10.255;
    default-lease-time 600;
    max-lease-time 7200;
    }
    

> subnet : Réseau dans lequel se situe la plage 

> netmask : masque de sous-réseau

> range : étendu de la plage

> option domain-name-servers : IP du serveur DNS

> option domain-name : Nom de domaine

> option routers : IP de la passerelle

> default-lease-time : temps du bail par défaut en sec ( 600 sec = 10 min

> max-lease-time : temps maximal du bail en sec ( 7200 = 120 min

Enfin, on redémarre :
 `service isc-dhcp-server restart`

### Serveur Web
Nous avons choisi WordPress pour notre serveur WEB :

Premièrement nous installons le package httpd :
`sudo yum install httpd`

Une fois l’installation terminée on démarre le service Apache avec la commande suivante : 

`sudo systemctl start httpd.service`

Puis nous ouvrons les ports nécessaires à l'accès du service :

	sudo firewall-cmd --permanent --zone=public --add-service=http

	sudo firewall-cmd --permanent --zone=public --add-service=https

	sudo firewall-cmd --reload 

On vérifie que l'ouverture de port à l'aide de la commande : 
`sudo firewall-cmd –list-all`

Et vérifier l'accès Web en accédant à l'adresse depuis une autre machine: 
http://192.168.10.11

Nous pouvons ainsi apercevoir la page Web par défaut d'Apache

Nous mettons en place le démarrage du service apache au démarrage : 

`sudo systemctl enable httpd.service`

Nous pouvons ensuite passer à l'installation de PHP : 

`sudo yum install php php-mysql`

Lorsque le paquet est installé, on redémarre le service Web :

`sudo systemctl restart httpd.service`

Avant de mettre en place WordPress, il est indispensable d'installer un serveur de BDD 

Nous pouvons ainsi passer à l'installation du serveur de Base de données ce référer à ce lien 

Installation de WordPress :
Pour commencer nous avons besoin d'installer le paquet php-gd :

`sudo yum install php-gd`  
Et s'il n'est pas présent, le paquet Wget et rsync :

`sudo yum install wget`

`sudo yum install rsync`

On redémarre le service Apache : 

`sudo service httpd restart`

Ensuite, on télécharge le wordpress : 

`wget http://wordpress.org/latest.tar.gz`

On décompresse le fichier : 

`tar xzvf latest.tar.gz`

Puis on termine l'installation avec la commande : 

`sudo rsync -avP ~/wordpress/ /var/www/html/`

Rysnc va copier en toute sécurité tout le contenu du répertoire que vous avez décompressé vers la racine du document **/var/www/html/**
Cependant, nous devons encore ajouter un dossier pour que **WordPress** stocke les fichiers téléchargés. Nous pouvons le faire avec la commande **mkdir**
Nous devons maintenant attribuer les droits de propriété et les autorisations appropriés à nos fichiers et dossiers **WordPress**. Cela augmentera la sécurité tout en permettant à **WordPress** de fonctionner comme prévu.

Avec la commande 
`sudo chown -R apache:apache /var/www/html/*`

Configuration de WordPress : 
On commence par vous déplacer dans le répertoire racine Apache où vous avez installé WordPress
Avec la commande 
`cd /var/www/html`

Le fichier de configuration principal utilisé par **WordPress** est appelé **wp-config.php**. Un exemple de fichier de configuration qui correspond le plus souvent aux paramètres dont nous avons besoin est inclus par défaut. Tout ce que nous avons à faire est de le copier dans l’emplacement par défaut du fichier de configuration afin que **WordPress** puisse reconnaître et utiliser le fichier :
`cp wp-config-sample.php wp-config.php` 

On va ensuite ouvrir le fichier de config et le modifier :

`vim wp-config.php`
Dans ce fichier nous allons indiquer le nom de la base de données, le nom de l’utilisateur et son mot de passe 

On peut également accéder à la page d'installation de WordPress en accédant à la page web wpadmin.php 

Il suffit d'y renseigner les informations demandées, premièrement la création d'un compte pour se logguer sur la page d'administration de WordPress

![](https://i.imgur.com/7eSelC8.png)

Ensuite, nous renseignons l'emplacement de la base de données: 

![](https://i.imgur.com/aq7DWHn.png).

Puis lancer l'installation :

![](https://i.imgur.com/J1KMlc4.png)

La page se recharge et nous pouvons nous y connecter avec le login entré au début de l'installation 

![](https://i.imgur.com/lYfegmT.png)



### Pare-Feu / Passerelle 
Puisque nous avons besoin de gérer plusieurs réseau au sein de l'infrastructure, nous avons décidé de mettre en place une machine PFSense avec 3 cartes réseau différentes faisant office de passerelle dans 3 réseaux :

 1. La première est interconnectée au réseau "Serveurs" sur le plan IP
    **192.168.10.0/24** et porte l'adresse **192.168.10.254**
 2. La seconde est interconnectée au réseau "Utilisateurs" sur le plan
    IP **10.10.10.0/24** et porte l'adresse **10.10.10.254**
 3. La dernière est celle qui est connectée à Internet et permet aux
    réseau "utilisateurs" d'accéder à internet, elle portera l'IP publique de
    l'entreprise.

Les utilisateurs accèdent donc aux applications à travers ce pare-feu
Ce dernier nous permettrait également de donner un accès aux serveurs depuis l'extérieur à l'aide des règles de NAT vers le serveur de rebond si l'entreprise en émet un jour le besoin C'est la solution que nous utilisons aujourd'hui pour gérer les serveurs à distance.

### Base de Données
Après avoir modifié le hostname du serveur avec la commande 


	hostnamectl set-hostname bdd.inline.lab

On peut configurer le serveur de base de données avec la commande suivante :

	sudo yum install mariadb-server mariadb

On démarre MariaBd avec la commande et on vérifie son statut avec les commandes


	sudo systemctl start mariadb
	systemctl status mariadb.service

Mariadb propose un script perrmettant de sécuriser la base, on l'exécute à l'aide de cette commande :

	Avec la commande sudo mysql_secure_installation

J’active le service de façon récurrente
	
	sudo systemctl enable mariadb.service

Puis On se connecte à la bdd avec la commande 
	
	mysql -u root -p

On crée la base de données et on vérifie qu’elle existe 
	
	Create database « WPBDD » projetlinux 

puis 

	Show databases ;

On crée un utilisateur qui aura accès à la base de données créée et on lui donne un mot de passe 

	CREATE USER wordpress@192.168.10.11 IDENTIFIED BY 'tgbyhn123';

Puis on donne l’accès à cette base de donnée à l’utilisateur avec la commande :

	GRANT ALL PRIVILEGES ON WPBDD.* TO wordpress@192.168.10.11 IDENTIFIED BY 'tgbyhn123';

On met a jour les modifications apportées à l'utilisateur avec la commande :

	FLUSH PRIVILEGES;

Puis on peut sortir de la console de la base de données :

	exit

### Annuaire
Le serveur d'annuaire que nous allons installer sert a référencé les serveurs ainsi que les utilisateurs. Ces derniers peuvent être référencé dans des groupes qui vont donner des droits spécifique.
Dans un premier temps nous allons etablir les configurations de base pour que le serveur accepte l'installation de notre solution **FreeIPA**.
#### Prérequis
Tout d'abord, dans le fichier **/etc/hosts** nous allons référencé l'IP de notre serveur ainsi que son nom en ajoutant la ligne suivante: 

    192.168.10.12 ipa.inline.lab ipa
Ensuite, nous devons configurer le pare-feu du serveur en autorisant certains ports, nous tapons donc les commande suivante :

    firewall-cmd --permanent --add-port={80/tcp,443/tcp,389/tcp,636/tcp,88/tcp,464/tcp,53/tcp,88/udp,464/udp,53/udp,123/udp}
    firewall-cmd --reload
Nous avons aussi besoin d'installer le service **rng-tools** ainsi que de le démarrer et l'activer :

    yum install rng-tools
    systemctl start rngd
    systemctl enable rngd
    yum install ipa-server ipa-server-dns
#### Installation et configuration
L'installation de FreeIPA est assez facile, en effet une commande est nécessaire pour l'effectuer : 

    ipa-server-install -U -p MDPDIRMAN -a MDPADMIN --ip-address=192.168.10.12 -n inline.lab -r INLINE.LAB --hostname=ipa.inline.lab

> -U : Sans intervention de l'utilisateur
> -p : mot de passe du directory manager
> -a : mot de passe de l'administrateur
> -ip-address : Adresse IP du serveur
> -n : Domaine géré par FreeIPA
> -r : Realm Kerberos 
> -hostname : nom complet du serveur

   A la fin de l'installation, un fichier dans **/tmp** est référencé sous la mention **Please add records in this file to your DNS system:** . 
   Ce fichier recense les entrée DNS a faire sur le serveur de noms afin de garantir le bon fonctionnement de notre serveur d'annuaire. Il suffit ainsi de copier son contenu dans le fichier de configuration **named.conf** sur le serveur de nom 
   Contenu du fichier: 
   

    _kerberos-master._tcp.inline.lab. 	86400 	IN SRV 0 100 88 ipa.inline.lab.
    _kerberos-master._udp.inline.lab. 	86400 	IN SRV 0 100 88 ipa.inline.lab.
    _kerberos._tcp.inline.lab. 		86400 	IN SRV 0 100 88 ipa.inline.lab.
    _kerberos._udp.inline.lab. 		86400 	IN SRV 0 100 88 ipa.inline.lab.
    _kerberos.inline.lab. 		        86400 	IN TXT "INLINE.LAB"
    _kpasswd._tcp.inline.lab. 		86400 	IN SRV 0 100 464 ipa.inline.lab.
    _kpasswd._udp.inline.lab. 		86400 	IN SRV 0 100 464 ipa.inline.lab.
    _ldap._tcp.inline.lab. 		        86400 	IN SRV 0 100 389 ipa.inline.lab.
    _ntp._udp.inline.lab. 		        86400 	IN SRV 0 100 123 ipa.inline.lab.
    ipa-ca.inline.lab. 			86400 	IN A 192.168.10.12

Enfin on vérifie que le serveur fonctionne bien. Lors du lancement des commandes on doit obtenir :
*Commande 1 :*
   

     kinit admin
*Résultat 1 :*
 

       Password for admin@INLINE.LAB:

*Commande 2 :*

    ipa user-find admin
*Resultat 2 :*

        --------------
    1 user matched
    --------------
    User login: admin
    Last name: Administrator
    Home directory: /home/admin
    Login shell: /bin/bash
    Principal alias: admin@INLINE.LAB
    UID: 407200000
    GID: 407200000
    Account disabled: False
    ----------------------------
    Number of entries returned 1
    ----------------------------
En finalité, nous avons maintenant accès a la console WEB qui se situe sur **https://ipa.inline.lab**

### Supervision
Dans cette partie nous allons installer **Centreon** qui est notre solution de supervision.
Dans un premier temps après avoir fait la configuration de base de notre serveur, nous exécutons la commande suivante en tant que **root**: 

    curl -L https://raw.githubusercontent.com/centreon/centreon/master/unattended.sh | sh
>Cette commande permet d’exécuter l'installation et aussi la configuration du système pour accepter **Centreon**.

Ensuite, il suffit de se connecter sur la console Web qui se situe **http://192.168.10.10/centreon**
La console Web permet de finir la configuration.
Les trois premières pages, la configuration n'a pas besoin d’être modifiée. 
Sur **la quatrième page**, il faut modifier des informations :

![Page 5 de la configuration de centreon](https://i.imgur.com/OCnj6qS.png)

Pour les autres pages rien n'a besoin d’être modifié. Il suffit juste de cliquer sur **Next**
Enfin à la **Page 8**, cliquer sur **Install** 
L'installation du produit est donc terminée.
Passons au lancement des service de Centreon avec les commandes suivantes :

  

    systemctl start cbd
    systemctl start centengine
    systemctl start centcore
    systemctl start centreontrapd
Et à l'activation de ces services afin qu'ils soient lancer au démarrage de la machine :

    systemctl enable centcore
    systemctl enable centreontrapd
    systemctl enable cbd
    systemctl enable centengine
    systemctl enable centreon
### Sauvegarde
Pour les sauvegardes, nous avons decidé d'utiliser **rsync** et **crontab** puis nous avons créé un script permettant d'effectuer la sauvegarde.
#### Rsync 
Le service Rsync permet de faire des transferts de fichier sur des serveurs distants, ce qui va nous permettre de sauvegarder les données des serveurs sur notre serveur de sauvegarde **Save.inline.lab**. 
Le script qui sera executé sera : 

	#!/bin/bash
	#Exemple : Backup de Var Log vers une machine distante

	#Récupération de la date dans la variable date

	date=`date +%y%m%d`

	#Ce que l'on souhaite sauvegarder

	backuptarget="/var/log"

	#IP de la machine distante sur laquelle on souhaite sauvegarder

	iptarget="192.168.10.16" #IP du serveur de sauvegarde

	#Dossier distant dans lequel nous souhaitons sauvegarder

	distfolder="/mnt/databackup"

	#Dossier local dans lequel nous souhaitons sauvegarder

	localfolder="/mnt/databackupdist"

	#Dossier temporaire ou l'archive est placée temporairement

	tmparchive="/tmp/backup"

	#Nom de la backup avec la date

	nombackup="backup_$date.tar.gz"

	echo "Création de l'archive $nombackup"

	#On se déplace dans le dossier temporaire où l'archive sera créée

	cd $tmparchive

	#On créé l'archive du dossier ciblé avec le nom daté

	sudo tar -czvf $nombackup $backuptarget

	#On synchronise l'archive créée vers le dossier local ou distant (selon choix)

	rsync -avz $tmparchive/$nombackup $iptarget:$distfolder


Ce script s'éxecute depuis toutes les machines clientes que l'on souhaite sauvegarder.

Il sauvegarde un répertoire donné vers le serveur de sauvegarde : 
il créé une archive du répertoire, puis il le synchronise vers la machine distante.

#### Crontab
**Crontab** est un service qui pemet d'effectuer des taches a intervalle régulier notamment lancer des scripts. C'est pour cela que nous allons l'utiliser pour executer notre processus de sauvegarde quotidien.
Tout d'abord il faut installer Crontab, étant donné que nous sommes sur Centos 7, nous l'installons grace à la commande :

    yum install cronie 
Puis nous configurons l'execution auto du script de sauvegarde : 

    crontab -e 
    00 23 * * * /root/scripts/backup.sh
   >crontab -e : éditer les actions de **crontab**
  
 >Le format de la commande est sous forme de : `mm hh jj MM JJ action`
  
 >mm : minutes
  
 >hh : heures
  
 >jj : jour du mois
  
 >MM : mois 
  
 >JJ : Jours de la semaine
  
 >actions : commande exécuté
  
  **Crontab** exécutera donc le script **backup.sh** se touvant dans **/root/scripts/** tous les jours à **23:00**

### Dépôt de packages
Puisques les serveurs n'ont pas accès à Internet, nous avons mis en place un serveur sur lequel tous nous téléchargeons la totalité des packages provenant de CentOS. Tous les serveurs téléchargent leur paquets directement depuis cette machine. 
Afin de mettre en place ce serveur nous avons besoin de ces différents packages :
 - Nginx
 - Epel-Release
 - createrepo
 - yum-utils


		yum install nginx
		yum install epel-release
		yum install createrepo
		yum install yum-utils

Nous pouvons ensuite démarrer le service Nginx et tester le serveur Web :

	systemctl start nginx
	systemctl enable nginx
	systemctl status nginx

Puis on ouvre les ports du service nginx (80 et 443) au niveau du pare-feu du serveur afin de le rendre accessible depuis d'autres machines  :

	firewall-cmd --zone=public --permanent --add-service=http`
	firewall-cmd --zone=public --permanent --add-service=https
	firewall-cmd --reload

Nous arrivons donc sur la page par défaut de Nginx à l'aide de cette adresse : 
http://192.168.10.14
   
On créé un dossier dans lequel nous stockons tous nos packages :

	mkdir -p /var/www/html/repos/{base,centosplus,extras,updates}

Et nous lançons les commandes suivantes qui vont nous permettre de télécharger tous les packages de CentOS : 

	reposync -g -l -d -m --repoid=base --newest-only --download-metadata --download_path=/var/www/html/repos/
	reposync -g -l -d -m --repoid=centosplus --newest-only --download-metadata --download_path=/var/www/html/repos/
	reposync -g -l -d -m --repoid=extras --newest-only --download-metadata --download_path=/var/www/html/repos/
	reposync -g -l -d -m --repoid=updates --newest-only --download-metadata --download_path=/var/www/html/repos/

Une fois tous les packages téléchargés nous pouvons créés les fichiers XML repodata qui contiennent les différentes informations des packages : 


	createrepo -g comps.xml /var/www/html/repos/base/
	createrepo -g comps.xml /var/www/html/repos/centosplus/
	createrepo -g comps.xml /var/www/html/repos/extras/
	createrepo -g comps.xml /var/www/html/repos/updates/

Afin de les afficher sur la page Web, nous créons un virtualhost sur le service Web :


`vim /etc/nginx/conf.d/repos.conf`
 
	server {
	listen   80;
	server_name  repos.test.lab;
	 	real domain 
        root   /var/www/html/repos;
        location / {
                index  index.php index.html index.htm;
                autoindex on;	
        }
    }

Nous pouvons maintenant relancer le service Nginx pour prendre en compte nos modifications.

Puis tester le lien suivant : 
http://repos.inline.lab

Configuration du client : 
Pour que les autres serveurs puissent télécharger les packages depuis notre repository local, il faut créér un fichier dans le répertoire "yum.repos.d"


`vim /etc/yum.repos.d/local-repos.repo`

	[local-base]
	name=CentOS Base
	baseurl=http://repos.inline.lab/base/
	gpgcheck=0
	enabled=1

	[local-centosplus]
	name=CentOS CentOSPlus
	baseurl=http://repos.inline.lab/centosplus/
	gpgcheck=0
	enabled=1

	[local-extras]
	name=CentOS Extras
	baseurl=http://repos.inline.lab/extras/
	gpgcheck=0
	enabled=1

	[local-updates]
	name=CentOS Updates
	baseurl=http://repos.inline.lab/updates/
	gpgcheck=0
	enabled=1

Ce fichier pourra être distribué par Ansible sur tous les serveurs

On lance ensuite la commande suivante pour vérifier les repos YUM disponible sur la machine : 

`yum repolist  all`

Nous voyons ainsi que les lignes "local-base, local-centoplus, local-extras et local-updates"  

## Procédures d'exploitation
### Serveur de Nom / DHCP
#### Ajout de nouveaux hôtes dans le DNS
Par défaut, grace à l'annuaire ainsi qu'au serveur DNS, les noms d'hotes sont directement enregistrer. Cenpendant dans le cas ou cela ne serait pas le cas, nous pouvons faire de cette façon ;
1. Se rendre dans le fichier de configuration **/var/named/zone.inline.lab**
2. Ajouter une ligne avec la syntaxe suivante :
 
`[nom_d'hôte]	IN	A	[adresse_ip]`

3. redémarrer le service  **named** :
  
`systemctl restart named`

#### Ajout d'une nouvelle plage d'adresses IP
Pour rajouter une plage d'adresse, il est nécessaire de modifier **/etc/dhcp/dhcpd.conf** de la facon suivante : 

    subnet [adresse_réseaux] netmask [masque_de_sous_réseaux] {
    range [1ere_IP] [Dern_IP];
    option domain-name-servers [IP_DNS];
    option domain-name "inline.lab";
    option routers [Passerelle];
    option broadcast-address 10.10.10.255;
    default-lease-time 600;
    max-lease-time 7200;
    }

### Serveur Web
### Pare-Feu / Passerelle 
### Base de Données
### Annuaire
Pour l'exploitation, nous allons voir comment faire pour ajouter un utilisateur ainsi qu'un groupe dans la console Web.
#### Ajout d'un utilisateur
Pour ajouter un utilisateur, il faut se situer dans le menu **Identity** > cliquer sur **"Add"** > **"Users"**, puis remplir les champs : 

**User login** : Nom d'utilisateur

**First name**: Prénom de l'utilisateur

**Last name** : Nom de famille de l'utilisateur

**Password** : mot de passe de l'utilisateur

> Le prénom ainsi que le nom de famille sont obligatoire pour la création d'un utilisateur

> Le mot de passe devra être changer lots de la première connexion par défaut 
#### Ajout d'un groupe 
L'ajout d'un groupe se fait sous le meme menu que l'ajout d'utilisateurs, c'est a dire **"Identity"**>**"Add"**> **"Group"**, seul le champ du nom de groupe est requis.

Pour ajouter un utilisateur a un groupe il faut se mettre dans le menu du group et cliquer sur **"Add"**, Les utilisateurs disponible apparaissent, il suffit ensuite de les sélectionner et de valider.
#### Politique de sécurité
L'annuaire IPA permet de gérer les droits sur des hôtes distants. Ces derniers ont besoin d'avoir installer un client IPA :

    yum install ipa-client
    ipa-client-install -U --domain=inline.lab --realm=INLINE.LAB --server=ipa.inline.lab --mkhomedir -p admin -w MDPADMIN
> -U : Sans besoin de l'utilisateur

> -domain : domaine a rejoindre 

> -realm : nom kerberos 

> -server : contrôleur de domaine

> -mkhomedir : création automatique du dossier /home

> -p : utilisateur autorisé a intégrer des hôtes

> -w : mot de passe de l'utilisateur autorisé a intégrer des hôtes


Ainsi lorsqu'un de nos autres serveur est intégrer au domaines inline.lab, nous pouvons passer au autorisation des utilisateurs a se connecter aux hôtes.

Par défaut tous le utilisateurs ont le droits d’accéder a tous les hôtes. Cependant, nous ne voulons pas que tous les utilisateurs accèdent aux serveurs par exemple donc il faut créer une nouvelle règle qui va nous permettre de filtrer l’accès au serveur seulement sur certains utilisateurs ou groupe d'utilisateurs.

Pour cela nous allons nous mettre dans le menu **"Policy"** ou se trouve le sous menu **"### Host Based Access Control"** qui va nous permettre de faires des règles de controle d'accès.
D'ici, on clique sur **"Add"** qui nous ouvrira une fenetre intégré nous demandant le nom de la regle (Ce champ est requis), puis il faut cliquer sur **"Add and Edit"**.
Dans la fenetre, il y a les trois catégories suivantes :

**Who** : A qui nous donnons les droits

**Accessing** : Sur quel(s) hôte(s)

**Via Service** : et quel(s) service(s)

Si on prend l'exemple d'utilisateurs classique voulant se connecter a un poste en SSH, la parametrage serait le suivant :

**Who** :  **Users Groups** > Selectionner **Users**

**Accessing** : **Hosts Groups** > Selectionner **Computer**

**Via Service** : **Service** > Selectionner **sshd**


### Supervision
Nous allons voir maintenant comment ajouter de nouveaux hôtes :
1.  Il faut tout d'abord installer un plugin qui va prendre en charge la supervision des systèmes Linux avec le protocole SNMP.
![Ajout du Pack Linux SNMP](https://i.imgur.com/OHIL75z.png)
2. Il Faut ensuite aller dans **Configurations** -> **Hosts** -> **Hosts** et ajouter un serveur grâce à **Add**. Ensuite il faut renseigner les infos comme ci dessous dans la capture d'écran:
![Page de configurations Hosts](https://i.imgur.com/1GH929d.png)
3. Puis nous allons configurer le contrôle du trafic réseaux de l’hôte ajouté précédemment:
![Configuration trafic réseaux](https://i.imgur.com/2vcxvlz.png)
4. Notre hôte a bien été ajouté et configuré. Lorsque nous allons sur la page des statuts des hôtes, nous voyons tous les services configuré: ![Resulta Hotes BDD](https://i.imgur.com/mxT6UpS.png)

Tableau récapitulatif des services superviser par **Centreon**:

|Serveur |Services controlés  |
|--|--|
|DHCP-DNS | bind9 / isc-dhcp-server |
|WordPress | httpd |
|PFSense |  |
|BDD | MariaDB |
|IP A | ipa-server |
|Gconf | ansible |
|Repos | Nginx |
>Sur tous les serveurs les services suivants sont superviser :
>* CPU
>* RAM
>* DISK
>* Trafic réseaux
>* Uptime
>* Ping
### Sauvegarde
Pour modifier **backup.sh**, il faut aller le modifier dans son dossier **/root/scripts/**. De la on peut ajouter des options, des hotes, des actions au script. 
Si nous souhaitons changer les répertoires de sauvegarde, nous pouvons modifier la variable `$backuptarget`.

Si nous souhaitons changer le serveur de destination de sauvegarde, nous modifions la variable `$iptarget`.

Pour une sauvegarde immediate : `/root/scripts/backup.sh`

Pour programmer une autre execution automatique du script :

    crontab -e
    mm hh jj MM JJ action`
   > Où :

   >mm : minutes

   >hh : heures

   >jj : jour du mois

   >MM : mois 

   >JJ : Jours de la semaine

   >action : commande exécuté

### Dépôt de packages

Afin de mettre à jour la base régulièrement, nous avons mis en place une crontab qui s'exécutera tous les jours :
`vim /etc/cron.daily/update-localrepos`

	#!/bin/bash
	##specify all local repositories in a single variable
	LOCAL_REPOS=”base centosplus extras updates”
	##a loop to update repos one at a time 
	for REPO in ${LOCAL_REPOS}; do
	reposync -g -l -d -m --repoid=$REPO --newest-only --download-metadata --download_path=/var/www/html/repos/
	createrepo -g comps.xml /var/www/html/repos/$REPO/  
	done

Puis on y ajoute les permissions du script : 

`chmod 755 /etc/cron.daily/update-localrepos`

La base de package seront donc synchronisée chaque jour avec les dépots officels

## Sources 

