# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier

## [1.0.0] - 2026-12-18

### Ajouté
- AUDIT.md : audit du dépôt hérité, complété par l'étude de la branche test-marc (#16).
- README.md, CONTRIBUTING.md, LICENSE et .gitignore.
- Règles de Pull Request dans CONTRIBUTING.md (#17).
- .env.example : modèle de configuration sans valeur réelle.
- journal.md : journal d'Ayham, avec le hash du premier commit du dépôt (#14) et la prédiction de l'étape 8 (#20).

### Modifié
- env.example renommé en .env.example et LICENSE.md en LICENSE, comme le demande l'énoncé (#11).
- .gitignore complété : fichiers compilés, copies .bak et fichiers d'IntelliJ (#12).
- main relié à l'historique d'origine du dépôt, sans modifier aucun fichier (#15).
- Branche test-marc fusionnée, puis son commentaire de test retiré (#16).
- Calcul du total TTC : passage au taux de TVA réduit de 5,5 % (nouvelle-tva), retenu lors de la fusion avec arrondi (#19).

### Supprimé
- src/Panier.java.bak (copie morte de Panier.java) et target/Panier.class (fichier compilé).

### Sécurité
- Fichier .env et sa clé d'API retirés de tout l'historique avant la publication.

[1.0.0]: https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/releases/tag/v1.0.0