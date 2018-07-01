Pré-requis

1)	Environnement de développement

Que ce soit en local sur votre ordinateur ou sur internet, votre hébergement doit  posséder les éléments suivant pour pouvoir utiliser Prolocal:

•	PHPLibrairie5 ou supérieur pour langage de programmation  http://us1.php.net/downloads.php ,  
http://us1.php.net/docs.php 

•	Librairie html5  est le langage de balisage conçu pour représenter les pages web



•	Le module apache mod_rewrite activé pour utiliser la réécriture d'url  https://httpd.apache.org/download.cgi 
https://httpd.apache.org/docs/ 

•	Bootstrap  2.3.0  utile à la création du design (graphisme, animation et interactions avec la page dans le navigateur, et pour rendre le site web responsive http://getbootstrap.com/2.3.2/ 

•	WampServer 2.5  Convertir l’ordinateur en serveur pour avoir  un environnement de programmation local 
http://www.wampserver.com/ 

•	Mysql 5.6.17 Comme système de gestion de base de données https://www.mysql.com/fr/downloads/ 
https://dev.mysql.com/doc/ 

•	Ajax   permet de construire des applications Web et des sites web dynamiques interactifs sur le poste client en se servant de différentes technologies ajoutées aux navigateurs web 

•	CSS 3 servent à mettre en forme des documents web, type page HTML ou XML. Par l'intermédiaire de propriétés d'apparence (couleurs, bordures, polices, etc.) et de placement (largeur, hauteur, côte à côte, dessus-dessous, etc.) 

•	JavaScript pour enrichir des pages web et leur donner un comportement dynamique (qui va interagir avec l'utilisateur)) 







Liste des fichiers des plugin


Un plugin est composé de plusieurs fichiers : certains sont obligatoires, d’autres optionnels.



Nom du fichier		Description	
		
admin.php	Fichier utilisé dans l’administration de PluXml.	optionnel
	Contient l’interface pour les utilisateurs accédant à	
	l’administration de PluXml pour utiliser le plugin.	
		
config.php	Fichier utilisé dans l’administration de PluXml.	optionnel
	Contient l’interface pour les administrateurs pour configurer	
	et paramétrer le plugin.	
		
icon.png	Image identifiant le plugin et affichée sur l’écran de gestion	optionnel
	des plugins (Menu Paramètres > Plugins).	
	Formats autorisés : jpg, gif, png	
	Taille de l’image : 48 x 48 pixels	
		
infos.xml	Fichier xml contenant les informations sur le plugin :	obligatoire
	-	Titre	
	-	Auteur	
	-	N° de version	
	-	Date du plugin	
	-	Site de l’auteur	
	-	Description du plugin	
		
parameters.xml	Fichier xml contenant le paramétrage servant au	optionnel
	fonctionnement du plugin.	
	NB : Depuis la version 5.1.7 de PluXml, le fichier parameters.xml est stocké dans	
	le dossier data/configuration/plugins/	
		
plugin.php	Fichier core du plugin. Le nom du fichier doit être le même	obligatoire
	 que celui du répertoire dans lequel il est stocké, écrit avec la	
	   même orthographe en respectant les majuscules et	
	minuscules.	

Oui on peut y avoir des  contraints  technique.  La majorité du code de ce site est  écrit en PHP 5.  Si le serveur utilise PHP 6 ou 7. Cela ne va pas fonctionné. 
Autre  contraint nous avons utile MySQL comme base de donner  qui  va être  désuet  dans plus  dans moins de 10 ans.  
Notre logiciel occupe une espace très petite  au fur  et  à mesure qui  va être  agrandir. 
Sa taille minimale est de 64  Mo.
On devrait l’installer sur  un serveur : nous nous  utilisons le wamp server  pour faire  le test.
2)  Procédure pour obtenir une copie du code

Pour avoir une copie du code de ProLocal il suffit d`aller sur le lien https://github.com/kendy7/PENSEURS-PROLOCAL  pour pourvoir le télécharger en zip. 

3)Procédure pour compiler l’exécutable

Pour compiler  l’exécutable  on devrait ouvrir une page navigateur web et  taper 
 localhost/le nom du site.  Si on va travailler  en local. 
Sinon  on tape  le nom du site  suivi www.
A condition les fichiers devraient être importés  sur le  serveur Wamp  ou héberger sur un server.

4) Environnement de déploiement

Pour le déploiement du projet Prolocal nous avons plusieurs environnements de déploiements 
•	Nous avons utilisé l`outil GitHub  pour qu`on puisse déposer  à chaque fois qu`on  a fini une fonctionnalité du logiciel grâce à cet outil tous les  développeurs peuvent  y accéder et  porter des modifications si nécessaire.
•	L`environnement qu`on a utilisé  pour tester la dernière version de l`application est le Serveur Wamp
•	Le serveur Wamp sera utilisé  comme environnement ou les futurs utilisateurs ou client finaux auront à valider  la dernière version de l`exécutable ce qui serait considéré comme serveur de Pré production 
•	 Les smartphones et les ordinateurs seront considérés comme des serveurs de production puisse que l’utilisation finale sera faite sur ces plateformes-là.


Caractéristiques du serveur d’intégration  (Git HuB)
L’application Git Hub est un outil qui fonctionne en ligne donc il n’est pas nécessaire de l’installer sur l’ordinateur, il suffit d’inscrire et  y travailler.

Caractéristiques du serveur Wamp

Processeur  = Intel(R)  Celeron (R) CPU 1007U @ 1.50GHz x 2 (1.50Ghz). / AMD 
OS=Windows 7,8, 10
RAM : 1Go 
Espace sur le disque : 584 Mo minimal.

Après avoir  fini d’installer  le wamp serveur : 
Il nous faut ces logiciels :
	Apache 2.4.27 
	PHP 5.6.31, 7.0.23, 7.1.9 
	MySQL 5.7.19 
	 MariaDB 10.2.8 
	 PhpMyAdmin 4.7.4 
	Adminer 4.3.1 
	PhpSysInfo 3.2.7

En  voici le lien de téléchargement  du wamp serveur : www.wampserver.com/

NB : Il en existe deux (2) types de wamp serveur : 
	wamp serveur 64 bits 
	wamp serveur 32 bits.
