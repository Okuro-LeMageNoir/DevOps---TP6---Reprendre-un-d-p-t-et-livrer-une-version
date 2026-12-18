____
	**Auteur** : BATRAH Ayham
	**Enseignant** : SEGA Syla
	**Cours**: DevOps
____

## Avant-Propos
___
*Ce rapport fait état des travaux fait par l'auteur , **BATRAH Ayham** , dans le cadre des Travaux Pratiques du TP6; Réalisé en Binome avec **TOTOV Daniel**.*
*Ces travaux ont été exécute a distance sur les machines locaux respectifs et personnel du binôme ; Les repos étaient après push sur un dépôt Github*

## Mise en place du Repo : 
___
Le repo GitHub a d'abords été créer avant de lancer le script du zip fournis par Mr SEGA .
Puis après les modifications due a l'Audit . Le repo a été merge .

> [!Attention] Difficultés
> La difficulté principale a été de connecter le compte github via ssh . 
> Le protocole de hachage par défaut du service git sur arch-linux utilise SHA-1 , Hors ce dernier n'est plus pris en compte par GitHub pour des mesure de sécurité.
> 
> Ce qui rendait les pulls de repo distant vers le repo local impossible tant que ce problème n'est pas réglé.
> J'ai du donc chercher et modifier l'option qui fessait ceci dans le coeur git avec la commande git config suivante :
> 
> ```bash 
> ~/Documents/Esaip/Numérique/DevOps/Eval/inventaire-legacy doc-RexBatrah  
> ❯ git config --global init.defaultObjectFormat sha256
> ```
> 



## Tickets pris en charge : 
___
Les tickets que j'ai pris en compte sont les tickets suivants : 
```bash
~/Documents/Esaip/Numérique/DevOps/Eval/inventaire-legacy doc-RexBatrah  
❯ gh issue list --assignee @me --state all  
  
Showing 3 of 3 issues in Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version that match your se  
arch  
  
ID   TITLE                                   LABELS         UPDATED              
#10  Rex d Ayham                             documentation  about 1 hour ago  
#7   Fusionner arrondi et nouvelle-tva       enhancement    less than a minute ago
#4   Decider du sort de test-marc            nettoyage      about 16 hours ago  
#3   Ajouter les regles de Pull Reque...     documentation  about 16 hours ago
``` 
*Le ticket #7 n'a été assignée qu’après résolution , d'ou la date d'Update a moins d'une minute*
### Ticket #3 :
___
Ce dernier s'est résumé en un simple ajout de texte dans un document déjà existant .
Aucune difficulté notable a signaler .

### Ticket #4 :
____
Une branche a été laissé dans le dépot originel .
La différence qu'elle contenait par rapport a la branche principale était un commentaire ajouté a la fin du fichier dont le contenu , des plus primordial pour la compréhension de la classe, était le suivant : 

```java
# test
```

Évidement il a été décidé de ce s'en débarrasser : la branche a été fusionner puis la ligne supprimé pour garder une trace de cette modification . 
Cependant il est tout a fait défendable de supprimer la branche directement .

## Ticket #7 : 
___
Ce ticket  concerne les deux branches `arrondi` et `nouvelle-tva`.
La divergence principale étant le retour pour une méthode java identique au sien d'une classe . Les deux renvoyant deux retours différents.

En regardant l'historique , on a jugé que la branche `nouvelle-tva` était plus fiable . `arrondi` se présentant plus comme un test.
