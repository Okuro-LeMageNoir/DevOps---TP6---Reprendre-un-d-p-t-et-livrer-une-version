## Problemes :
___

- Une version sauvegardée de Panier.java dans src est gardée . 
	- **Problematique**: 
		> Il vaut mieux garder ses projets git propres.
	- **Solution** :
		> Effacer cette version , c'est une copie conforme de "l'original".

- Deux branches (test-marc et nouvelle-tva) ne sont jamais merge avec la branche principale.
	- **Problematique**:
		> La meme que la dernière , et si des fonctionnalités sont en suspend c'est dommage.	

	- **Solution** :
		> Il faudra merge les modifications faites sur ces branches la , tot ou tard avec git merge depuis la branche principale.

- La présence d'un fichier .env	dans le repo avec clé d'API
	- **Problematique** : 
		> En terme de sécurité on se retrouverais avec des variables d'environement qui se baladent.
	- **Solution** : 
		> Déclarer .env dans un gitignore pour qu'il ne soit pas gitté.

