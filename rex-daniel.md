# Retour d'expérience - Daniel Totov

## Ce que j'ai fait
* Issues: #1, #2, #5, #8 and #13
* Pull requests: #11, #12, #14, #15 and #18
* Reviews: on #16, #17, #19 and #20


- Milestone v1.0.0, label et issues du binôme ; board à trois colonnes.
- [#11](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/11) : renommer .env.example et LICENSE.
- [#12](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/12) : compléter le .gitignore.
- [#14](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/14) : hash du script dans le journal.
- [#15](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/15) : relier les deux historiques.
- [#18](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/18) : CHANGELOG 1.0.0.
- Revues : [#16](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/16), [#17](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/17), [#19](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/19), [#20](https://github.com/Okuro-LeMageNoir/DevOps---TP6---Reprendre-un-d-p-t-et-livrer-une-version/pull/20).

## Ce qui a coincé
* J'ai remarqué l'existence de deux historiques Git distincts, dus au fait que la commande `git init` a été exécutée deux fois : une première fois via un script Bash, puis une seconde fois lors de la création du dépôt sur GitHub, où le commit initial a généré un nouvel historique Git avec un nouveau hash. J'ai constaté la présence de ces deux historiques dans le projet et j'ai procédé à leur fusion.
* Mon collègue a oublié d'inclure le fichier `journal.md` ; je lui ai donc indiqué comment l'ajouter au projet. Comme la branche `main` était protégée, il hésitait à y apporter des modifications. Je lui ai alors conseillé de créer une nouvelle branche, d'y transférer le commit contenant `journal.md`, puis de soumettre une « pull request » avant d'effectuer la fusion.
## Ce que je referais autrement
J' ai passé beaucoup de temps de chercher pourquoi il y avait deux hashes c'étaient: `712a520e0710d40e314dc11f33e0bb67938b02f4e92a30a13128f4c2e05235fe` cree par le script et `522b2daff79b1f5837ab9e2549e03507b7f3c66bde09ac8b8d3d3b1d49b36f21` cree par github.
si ça etait apperçu au debut j'aurrais supprimé tous et recommencé des le debut