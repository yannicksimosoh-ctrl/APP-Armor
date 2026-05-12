# APP-Armor
Conception, Développement et déploiement d’un gestionnaire web sécurisé pour l’administration et l’audit des profils App Armor avec détection et mitigation des comportements malveillants

Fonctionnalités 
1.	Partie technique App Armor 
		Création de profils
 		Modes :
				Complain, 
				Enforce. 
		Restriction d’accès fichiers/processus
2.	Partie ATTACK (obligatoire)
 		Exemple concret : 
				Application vulnérable 
		Tentative : 
				Accès /etc/shadow,
 				Exécution /bin/Bash,
 				reverse shell.
3.	Partie DEFENSE
 		Avec App Armor :
 				Limiter accès fichiers, 
				Bloquer exécution, 
				Sandbox application.
4.	Analyse 
		Logs App Armor,
 		Comparaison avant/après, 
		Impact sécurité.
5.	Partie Web 
		Le web doit servir à :
				 Visualiser profils,
 				Activer/désactiver,
 				Voir les logs.

