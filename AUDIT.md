## Problemes :  
___  
  
### Une version sauvegardée de Panier.java dans src est gardée .    
       - **Problematique**:  
               > Il vaut mieux garder ses projets git propres.  
       - **Solution** :  
               > Effacer cette version , c'est une copie conforme de "l'original".  
  
- Deux branches (test-marc et nouvelle-tva) ne sont jamais merge avec la branche principale.  
- **Problematique**:  
               > La meme que la dernière , et si des fonctionnalités sont en suspend c'est dommage.  
- **Solution** :  
               > Il faudra merge les modifications faites sur ces branches la , tot ou tard avec git merge depuis la branche principale.  
  
### La présence d'un fichier .env dans le repo avec clé d'API  
  - #### **Problématique** :  
               > En terme de sécurité on se retrouverais avec des variables d’environnement qui se baladent.  
   - #### **Solution** :  
               > Déclarer .env dans un gitignore pour qu'il ne soit pas gitté.       
               > Et drop le commit "fix" qui est le seul point d'entré du fichier.
                 
### Les commentaires des commits :
- #### **Problématique** :  
			- Ils ne sont pas claire, vagues , voir totalement hors sujet  
- #### **Example** :
> [!Example] #### **Example** :  
> ```bash  
> 		55e8518 modifs  
>         src/Stock.java | 15 +++++++++++++++  
>   
>         ## Aucune modification réele  
>         ## Le fichier a été ajouté pour la première fois ici  
>   
>         fe4c0e6 fix  
>         .env | 2 ++  
>         1 file changed, 2 insertions(+)  
>   
>         ## Aucun fix , ajout d'un fichier sensible a un projet  
> ```
>        

- #### **Solution** : 
	   - Faire des messages de commit plus clair , utiliser les types de commit.
	   - Editer l'historique des commit.


## Coup de balais sur clé Ⓞ═╦╗
Dans le cas ou le depot aurait été publique , il est tout a fait possible que n'importe qui ai pu consulter le repos et recuperer la clé.
Dans ce cas nettoyer l'historique n'est pas assez , il faudrais se debarrasser des clé et en avoir de nouvelles en cas d'activité externe sur le repo.

## Étude de la branche test-marc :

test-marc est une branche avec uniquement une difference sur un commentaire , on le merge avec une branche faite pour ticket puis on se debarasse du commentaire

~/Documents/Esaip/Numérique/DevOps/Eval/inventaire-legacy main* 26s
❯ git diff origin/main test-marc
diff --git a/src/Stock.java b/src/Stock.java
index 1b0b538..34c8244 100644
--- a/src/Stock.java
+++ b/src/Stock.java
@@ -14,3 +14,4 @@ public class Stock {
         return quantite;
     }
 }
+// essai

