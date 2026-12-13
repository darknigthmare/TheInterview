# The Interview — État technique des sources retrouvées

Relevé documentaire du 13 décembre 2026. Cette annexe décrit les références GitHub effectivement consultées. Le concept et les décisions narratives sont regroupés séparément dans la bible du jeu ; une dépendance activée ou un asset présent ne prouve pas qu'une mécanique est terminée.

## 1. Deux branches à préserver

| Branche | Référence examinée | Contenu constaté |
| --- | --- | --- |
| `main` | `df90ee47401ed6ce5b034e1869ea6a6e592797a8` | README du projet et documentation d'outillage ajoutée en novembre 2026 |
| `master` | `454117f637924ef42b98c0483a5dd85af09b02b3` | Archive technique Unreal Engine : fichier projet, réglages Git et contenu sous `Content/` |

Le [README initial de main](https://github.com/darknigthmare/TheInterview/blob/59f7adaac046c764200eb5a8a0fbcb24d2bc456c/README.md), créé le 10 janvier 2025, contient le titre et la description « The Interview Ue5 Video Game Projet ». Il ne détaille pas le scénario, les personnages ou la boucle de jeu.

La [branche historique master](https://github.com/darknigthmare/TheInterview/tree/454117f637924ef42b98c0483a5dd85af09b02b3) doit rester identifiable. L'ajout d'une bible sur `main` ne constitue pas une fusion de cette archive ni une reconstruction du jeu.

## 2. Chronologie technique du 10 janvier 2025

| Heure UTC | Commit | Objet |
| --- | --- | --- |
| 20 h 30 | `04a3fcb7ed3444543f0c1e6adb4daa91523cb94b` | Réglages Git initiaux |
| 20 h 34 | `fd55b5813a045c60e53ddab92b93b3a5de2b468c` | Premier ajout de contenu |
| 21 h 06 | `454117f637924ef42b98c0483a5dd85af09b02b3` | Ajout de `TheInterview.uproject` |

Les heures servent à relier la provenance technique aux échanges de conception. Elles ne donnent pas la date d'achèvement d'une fonctionnalité.

## 3. Version Unreal et dépendances

Le [fichier projet lu](https://github.com/darknigthmare/TheInterview/blob/454117f637924ef42b98c0483a5dd85af09b02b3/TheInterview.uproject) possède `FileVersion: 3` et `EngineAssociation: "5.5"`. Les champs `Category` et `Description` sont vides.

Sa liste active notamment Narrative, SKGShooterFramework, ChaosVehiclesPlugin, FlexPatrol, MotionWarping, PoseSearch, BinkMedia et plusieurs outils d'édition. Ces déclarations établissent une configuration du projet. Elles ne démontrent ni présence locale de chaque plugin, ni compatibilité avec une autre version d'Unreal, ni utilisation effective de toutes leurs fonctions dans le jeu.

Une reprise devra vérifier les dépendances disponibles et leurs versions avant d'ouvrir puis de reconstruire cette archive. Aucun changement de moteur n'est décidé par ce relevé.

## 4. Inventaire de l'archive

L'arbre Git lu contient **105 fichiers** : 102 fichiers d'assets ou de cartes, plus `.gitattributes`, `.gitignore` et `TheInterview.uproject`.

| Dossier | Fichiers d'assets ou de cartes | Ce que le chemin permet d'identifier |
| --- | ---: | --- |
| `Content/ActionCameraman` | 92 | Pack de caméra, matériaux, éléments de démonstration et mannequin |
| `Content/AI` | 7 | Éléments de configuration d'agents |
| `Content/AfricanAnimalsPack` | 1 | Mesh de lion dans le sous-dossier LionAndLioness |
| `Content/CCTV_Screens` | 2 | Textures d'écrans et d'effets de surveillance |
| **Total** | **102** | **101 `.uasset` et une `.umap`** |

La seule carte listée est `Content/ActionCameraman/Levels/ThirdPersonExampleMap.umap`. Ce nom évoque une carte d’exemple technique ; il ne suffit pas à identifier un niveau de campagne. Aucun dossier `Source/` ou `Config/` n'est présent dans l'arbre de cette référence.

L'inventaire repose sur les chemins et types de fichiers. Il ne valide pas leur apparence, leurs Blueprints internes ni leur fonctionnement en jeu.

## 5. Pointeurs Git LFS

Les entrées `.uasset` et `.umap` apparaissent dans Git sous forme de petits fichiers de 129 à 132 octets. La lecture d'un échantillon de `Content/AI` confirme un pointeur Git LFS avec version, identifiant SHA-256 et taille du contenu natif.

Le pointeur est une référence au fichier Unreal ; il ne contient pas le Blueprint ou la ressource exploitable par le moteur. Le contenu binaire de ces assets n'a pas été téléchargé ou décodé pendant ce contrôle documentaire.

Avant toute livraison technique, il faudra récupérer les objets LFS correspondants, vérifier leur intégrité et leur disponibilité, puis constater l'ouverture du projet dans l'environnement prévu. Une liste d'assets ou une copie des pointeurs seule ne constitue pas une archive jouable complète.

## 6. Limites de ce relevé

Les références accessibles confirment l'identité du projet, sa base Unreal 5.5 et une première archive de contenu du 10 janvier 2025. Elles ne prouvent pas, à elles seules, une campagne, un inventaire jouable, une IA aboutie ou une séquence filmée complète.

Aucune compilation, partie de contrôle ou vérification matérielle n'a été exécutée pour cette annexe. Les décisions issues des conversations de conception doivent être tracées dans la bible, puis rapprochées des assets et des tests réels lors de la reprise du développement.
