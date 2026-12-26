# Mini-plateforme-de-e-recrutement
Une mini plateforme de e-recrutement propose des services de publication (dépôt) et de  consultation des annonces de recrutement aux profits des recruteurs (entreprises) et des  demandeurs d'emploi. Nous allons dans ce TP nous intéresser aux annonces d'emploi dans le  domaine de l'informatique.


## Organisation du code

| Élément | Rôle |
|---|---|
| `E_Recrutement.c` | Programme principal |
| `Lib/Annonceurs`, `Lib/Offres`, `Lib/Demandes` | Fonctions sur les annonceurs, les offres et les demandes |
| `Lib/EMPLOI_LLC_BIBLIO` | Structures de données (listes chaînées) et leur machine abstraite |
| `Lib/Basic_Functions` | Fonctions de base : dates, langues, compétences, diplômes |
| `Lib/Display`, `Lib/Menus` | Affichage et menus |
| `Data/` | Fichiers texte lus par le programme (format décrit dans `0 - Layout.txt`) |

## Exécution

Le programme fonctionne sous **Windows** uniquement (il utilise `windows.h` et `conio.h`).
Lancer `E_Recrutement.exe` depuis la racine du dépôt, à côté du dossier `Data/`, sans modifier la largeur de la fenêtre.

## Auteurs

TP réalisé par Merhab Abderraouf et Abdelkebir Achraf, sous la supervision de Mme Temglit Nacéra.

## Licence

Code sous licence [MIT](LICENSE). L'énoncé appartient à l'ESI.
