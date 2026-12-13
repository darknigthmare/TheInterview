# The Interview — Bible du jeu

**Révision du 13 décembre 2026 — reconstitution du concept original.**

Cette bible rassemble les décisions retrouvées dans les échanges de décembre 2024 à février 2025 et les rapproche de la branche Unreal historique du dépôt. Les indications « décidé », « proposé » et « à trancher » décrivent le statut de conception. Elles ne constituent pas une déclaration d'implémentation.

L'[état des sources techniques](ETAT_SOURCES.md) précise ce qui est réellement conservé dans GitHub, les branches concernées et les limites des fichiers Git LFS. Le projet historique déclare Unreal Engine 5.5 ; les systèmes décrits ci-dessous ne sont pas réputés jouables par la seule présence de ces assets.

## 1. Identité et promesse

**Enquêter sur une épidémie avec un partenaire qui filme, tout en protégeant les personnes et les preuves qui permettront d'en comprendre l'origine.**

The Interview est un jeu d'horreur, de survie et d'enquête. Son point de vue principal appartient à une personne présente dans la scène : Lucas, le cameraman. Le joueur peut donc diriger Mathieu tout en voyant le monde depuis la position de son partenaire. Les déplacements de l'un, les obstacles entre eux et leurs ordres mutuels ont une conséquence directe sur la perception et l'action.

L'enquête conduit un détective et un reporter dans une zone de quarantaine avec une équipe SWAT. Ils cherchent un possible Patient Zero, des informations sur la propagation et des pistes permettant de comprendre ou traiter l'épidémie. Les personnes infectées restent des personnes ; l'objectif initial retrouvé privilégie l'évitement des confrontations et la protection du duo.

Les influences discutées le 9 janvier 2025 comprennent Resident Evil, Outlast, The Devil Inside, P.T., REC, The Bay, Cloverfield, Blair Witch et Diary of the Dead. Elles orientent la peur, la vulnérabilité, l'enquête et la présentation filmée. La géographie et le récit doivent rester ceux de The Interview.

## 2. Piliers

- **Un regard incarné.** La caméra se trouve dans le monde, avec un opérateur, une position, une orientation et des limites.
- **Un duo interdépendant.** L'intervenant agit et s'expose ; le cameraman observe, accompagne et documente. Les rôles restent compréhensibles lors d'un changement de contrôle.
- **Une enquête sous contrainte.** Témoignages, documents, images et objets doivent permettre de progresser malgré la quarantaine et les menaces.
- **Des ressources de captation.** Enregistrer, conserver et transférer des données introduit des choix de stockage et de sécurité.
- **Une horreur lisible.** Les défauts d'image et les angles difficiles créent une tension, sans rendre les commandes arbitraires.
- **Une progression située.** Chaque zone donne un objectif, une découverte et une raison de poursuivre l'enquête.

La demande du 24 février 2025 donne une priorité précise au premier prototype : le déplacement de l'intervenant et le suivi de caméra IA doivent déjà être réalistes, cohérents et intuitifs. Le reste de la production s'appuie sur ce socle.

## 3. Protagonistes et équipe

| Personnage | Éléments retrouvés | Rôle dans le jeu |
| --- | --- | --- |
| Mathieu « Matt » Perrin | Détective expérimenté ; culpabilité et désillusion après la mort de son partenaire | Intervenant principal, enquête, interaction et décisions sur le terrain |
| Lucas « Luck » Monroe | Cameraman-reporter de 25 ans ; humour ironique, recherche de vérité après une attaque qu'il soupçonne d'avoir été montée | Captation, observation, documentation et second point de vue |
| Ramirez | Membre nommé de l'équipe SWAT ; présenté comme commandant dans les dialogues proposés | Encadrement de l'opération et tension entre mission et enquête |
| Vargas, O'Neill, Simmons | Membres nommés du SWAT dans les échanges du 8 janvier | Présence de groupe, dialogues et réactions aux événements |

La rencontre initiale de Matt et Lucas au commissariat est explicitement demandée le 6 janvier. Leur association répond à une volonté de transparence contrôlée et de documentation de l'opération. Ils doivent apprendre à travailler ensemble pendant la mission.

Les fonctions détaillées, biographies et issues des membres SWAT ne sont pas entièrement retrouvées. La bible conserve leurs noms et leur présence sans leur attribuer de nouvelles morts, spécialités ou révélations.

## 4. Boucle d'enquête et de survie

La boucle suivante synthétise les systèmes discutés :

1. Recevoir un objectif et comprendre la zone à rejoindre.
2. Observer depuis la caméra disponible, choisir un passage et positionner le duo.
3. Explorer, interroger et examiner documents ou objets sans perdre de vue les menaces.
4. Filmer ou photographier ce qui mérite d'être conservé, selon les capacités disponibles.
5. Gérer inventaires, stockage et état des personnages ; décider de poursuivre, contourner ou se replier.
6. Rassembler les indices nécessaires au prochain accès ou à la prochaine étape de l'enquête.
7. Rejoindre, lorsque le niveau le permet, un point où transférer les enregistrements et préparer la suite.

Une découverte doit avoir une utilité identifiable : information, orientation, dialogue, accès ou compréhension du récit. La collecte exhaustive de chaque objet ne doit pas être supposée obligatoire si les objectifs ne l'exigent pas.

## 5. Modes de vue et personnages contrôlés

Les échanges ont fait évoluer les états d'enregistrement. Le contrôle des personnages est mieux établi que la matrice finale de capture.

| Mode | Contrôle et vue retrouvés | Statut de conception |
| --- | --- | --- |
| Vue principale du cameraman | Le joueur contrôle Mathieu ; Lucas IA le suit et fournit l'image principale | Noyau confirmé en janvier, réaffirmé les 24–25 février |
| Caméra libre | Le joueur contrôle Lucas ; Mathieu passe sous IA | Mode décrit le 9 janvier ; comportement précis de l'IA Mathieu à compléter |
| Bodycam | Vue portée par Mathieu, qui reste l'intervenant contrôlé | Vue explicitement demandée ; effets travaillés le 14 janvier |
| CCTV | Caméras fixes et observation des deux personnages sous IA dans la définition de janvier | Possibilité d'ordres à distance discutée dès le 30 décembre, avec Experience 112 comme référence |

Le changement de vue doit annoncer qui reçoit les commandes. Une caméra ne doit pas continuer à piloter un personnage devenu IA parce qu'un ancien état de contrôle subsiste.

La proposition initiale du 9 janvier désactivait l'enregistrement en caméra libre, bodycam et CCTV. Les échanges ultérieurs du même jour envisagent des coûts de stockage pour ces sources et une activation manuelle de CCTV. **La politique finale d'enregistrement de chaque mode reste à trancher.** Une implémentation devra conserver cette question visible et établir une seule table d'états, plutôt que mélanger silencieusement les versions historiques.

## 6. Cameraman IA, déplacement et visée

Les ordres explicitement retrouvés sont : **rester/stop, suivre, proche, loin et réajuster sa position**. L'ordre « rester » doit conserver son sens lorsque Mathieu s'éloigne ; la caméra ne peut pas se téléporter pour maintenir artificiellement le cadrage.

Le suivi demandé en février anticipe le mouvement de Mathieu et vise une sensation naturelle. Les solutions techniques de position prédite, vitesse adaptative, NavMesh et traces d'obstacle étaient des propositions de réalisation. Le résultat attendu reste un cameraman qui se déplace dans le niveau, évite les obstacles et rend le contrôle de Mathieu intuitif.

Lors de la visée, la demande du 25 février prévoit une petite vue incrustée depuis l'intervenant et une légère réorientation de la caméra de Lucas vers la cible. Les pourcentages de mélange et durées cités dans les anciennes réponses étaient des suggestions ; ils ne sont pas des valeurs d'équilibrage approuvées.

Si Lucas n'est pas arrêté et que sa vue reste bloquée pendant une durée définie, il doit chercher un meilleur placement. Le délai, la recherche d'emplacement et le comportement en passage étroit doivent être ajustés et testés. Le repositionnement ne doit pas annuler un ordre explicite ni faire traverser une paroi.

## 7. Captation et fonctions de la caméra

La demande du 14 janvier précise un ensemble de capacités dépendant de l'équipement : zoom et mise au point selon l'objectif, flash et luminosité adaptés à la pièce, vision nocturne ou thermique selon les modules, microphone réglable, photographie consommant du stockage et fonction de scan des objets ou ennemis.

Ces fonctions ont besoin d'un usage concret dans les niveaux. Une capacité ne doit pas révéler automatiquement toute l'enquête sans observation. Le scan était demandé comme système du jeu ; sa classification, sa portée et ses informations exactes restent à spécifier avant d'en annoncer les effets.

Les interfaces proposées montrent notamment batterie, zoom, focus et état d'enregistrement. Le joueur doit distinguer une image observée en direct, une capture en cours et un fichier effectivement conservé. Une animation « REC » seule ne prouve pas qu'un enregistrement existe.

Les effets visuels discutés en janvier incluent distorsion de lentille, grain, mouvement du porteur, pluie, poussière et salissures. Leur présence doit correspondre à l'environnement et à l'état de la caméra. Les éléments d'interface fictifs peuvent porter un horodatage et un identifiant ; aucun modèle ou numéro proposé à titre d'exemple n'est élevé ici au rang d'identité définitive.

## 8. Cadrage, stockage et transfert

### Règle de cadrage

La demande du 9 janvier prévoit une contrainte de cadrage pendant l'enregistrement : l'intervenant doit rester dans le champ et un minuteur signale son absence. Elle précise aussi que cette mécanique est désactivée lorsque le cameraman est contrôlé par l'IA. Le joueur ne doit donc pas subir un échec de cadrage causé par une IA qu'il ne pilote pas directement.

Le mode manuel exact qui active cette contrainte, sa tolérance et la sanction finale restent liés à la matrice d'enregistrement encore ouverte. Aucune durée ni condition de game over n'est fixée par cette bible.

### Supports et ressources

Les décisions retrouvées prévoient un stockage partagé entre les captations de Lucas et la bodycam de Mathieu, des disques interchangeables et un support externe récupérable pour CCTV. L'espace consommé doit correspondre à une capture active et à sa source.

Une hiérarchie de consommation a été discutée : bodycam plus coûteuse, captation principale standard, caméra libre moins coûteuse, CCTV sur son support séparé. Elle doit être conciliée avec les états d'enregistrement avant implémentation. Les capacités et débits exacts ne sont pas retrouvés comme décisions définitives.

Lorsque le stockage est plein, l'interface avertit et demande un changement de support ou une libération d'espace. Un minuteur supplémentaire et ses conséquences ont été envisagés, mais ne sont pas fixés. Toute suppression doit permettre de comprendre quel enregistrement est perdu et son éventuelle importance pour l'enquête.

### Transfert sous tension

L'upload discuté correspond à un transfert des enregistrements depuis des points disponibles dans le monde. Vitesse, proximité et interruptions doivent pouvoir influencer l'opération. La demande rapproche ce moment d'une sauvegarde exposée à la tension, dans l'esprit d'Alien: Isolation.

La relation exacte entre fichier transféré, progression narrative et checkpoint reste à définir. Interrompre un transfert ne doit pas être assimilé sans règle à la suppression de toute la partie. Les situations d'attaque, de perte de connexion fictionnelle, de reprise et de support plein demandent des états distincts.

## 9. Interviews, indices et inventaires

Le titre du projet se rattache à une enquête filmée et à des échanges avec les personnes rencontrées. Le proof of concept proposé le 23 janvier comprend des interviews à choix, avec effets sur confiance, hostilité et indices. Cette articulation constitue une direction de conception retrouvée ; son catalogue de dialogues et ses valeurs ne sont pas attestés comme implémentés.

Les réponses doivent refléter le contexte et les informations connues. Une personne peut être effrayée, méfiante ou incapable de répondre immédiatement. Les choix doivent produire un retour compréhensible et permettre de suivre l'origine d'une information.

L'utilisateur indique le 7 janvier utiliser **Advanced Jigsaw Inventory** pour les objets du jeu. Les inventaires séparés en grille figurent dans la proposition de prototype. L'état technique des dépendances doit être vérifié avant de les annoncer installées et opérationnelles.

Les objets proposés dans les échanges comprennent caméra portable, radio, badge, carte de quarantaine, clé USB, pages de journal et fournitures. Les objets de quête doivent relier description, emplacement et utilité. Les listes anciennes constituent une base de contenu à valider, et non une preuve que chaque objet figure dans la branche conservée.

## 10. Campagne et Ring 1 : Limbo / Confusion

La structure en « rings » inspirés de Dante est retrouvée dans la conception. **Seul le déroulement du premier ring est suffisamment documenté dans les sources récupérées pour être détaillé ici.** Les autres anneaux ne sont pas remplis automatiquement avec les cercles de l'œuvre de référence.

La rencontre au commissariat introduit les deux protagonistes et leur mission. La proposition de prototype enchaîne briefing, déplacement vers la quarantaine et première enquête. Les détails d'un trajet en véhicule et de son équipement appartiennent aux scènes proposées, à confirmer dans le découpage final.

Le parcours retrouvé pour Ring 1 suit :

1. Une zone résidentielle extérieure où l'équipe recherche un possible Patient Zero.
2. La transition vers l'entrée du ghetto, avec dégradation de la situation et barrages.
3. L'exploration des lieux et la collecte d'indices menant au bâtiment central ou à l'hôpital évoqué dans les échanges.
4. La poursuite de l'enquête sur les premières personnes contaminées et les informations médicales disponibles.

L'équipe SWAT accompagne cette phase. Les dialogues proposés évoquent un appartement brûlé, des pillards, des chiens et l'approche du bâtiment central. Ces situations servent la confusion et la montée de la violence, mais leur ordre précis et leur statut de rencontre obligatoire ne sont pas entièrement établis.

Une hypothèse historique de pandémie liée à des nanobots, des sociétés et une dissimulation institutionnelle apparaît dans les propositions de l'assistant. **La cause définitive de l'épidémie, les responsables et la révélation finale ne sont pas retrouvés comme décisions approuvées.** Ils restent dans le registre des propositions, sans devenir le canon de la bible.

## 11. Horreur, conflit et choix

Le monde doit rester habité par des personnes, des traces de vie et des motivations. L'enquête n'autorise pas à traiter toute silhouette comme une cible. Observer, contourner, négocier ou attendre peut être plus utile qu'engager un affrontement.

La tension naît des angles de caméra, de la séparation du duo, du bruit, des passages obstrués et de la difficulté à conserver ses preuves. Les menaces doivent garder une origine perceptible et des réponses possibles. La caméra ne doit pas créer une difficulté en refusant arbitrairement de montrer une interaction indispensable.

Des choix moraux, des chemins différents et plusieurs fins ont été proposés dans les échanges. Le nombre de fins, leurs conditions et leurs scènes ne sont pas établis. Une future décision devra relier ces issues aux actes du joueur et aux preuves conservées, avec une traçabilité dans les données narratives.

## 12. Direction artistique, son et confort

La présentation recherchée associe enquête filmée, caméra portée et bodycam. L'utilisateur a demandé un travail spécifique sur les particules Niagara et les effets de lentille. Les propositions de janvier incluent mouvement du torse, déformations optiques, bruit d'image et éclairage réaliste.

La lisibilité reste essentielle : la silhouette de Mathieu, la direction de déplacement, la cible visée et les informations de capture doivent être identifiables. Les réglages de confort et l'atténuation des mouvements sont des exigences de production proposées ici pour préserver ce contrôle, à tester sur l'expérience réelle.

Le son doit soutenir orientation, distance et présence du cameraman. Microphone, radio, respiration, pas et bruits hors champ peuvent transmettre des informations différentes. Les réglages du microphone demandés doivent avoir un retour audible et lisible. Le contenu exact des ambiances et les droits des ressources utilisées restent à documenter.

## 13. Plan de production fondé sur les demandes retrouvées

| Étape | Périmètre | Critère de passage |
| --- | --- | --- |
| Socle v0.0.1 demandé en février | Déplacement de Mathieu et suivi physique de Lucas | Parcours avec angles, portes et obstacles, sans contrôle incohérent ni téléportation |
| Ordres et visée | Stop, suivre, distances, réajustement, incrustation de visée | Ordres conservés, personnage contrôlé explicite, vue bloquée traitée correctement |
| Table des modes | Vue principale, libre, bodycam, CCTV | Matrice contrôle/IA/enregistrement validée avant branchement du stockage |
| Captation et supports | Caméra, photos, HDD, support CCTV et transfert | Contenu conservé de façon cohérente, états plein/interruption/reprise vérifiables |
| Prototype narratif | Rencontre, briefing et portion cohérente de la quarantaine | Objectif, indice, interaction et sortie de séquence compréhensibles |
| Ring 1 | Parcours résidentiel, ghetto et bâtiment central | Continuité spatiale, dialogues et progression documentés |
| Suite de campagne | Rings restants, révélations et conclusions | Décisions de conception nouvelles explicitement validées et sourcées |

Le prototype de février réduit volontairement la première étape au mouvement et au suivi. Le périmètre plus large de janvier reste une cible de vertical slice ; il ne justifie pas de déclarer les systèmes déjà livrés.

## 14. Questions de conception encore ouvertes

- Fixer l'enregistrement et la consommation de chaque mode dans une table unique.
- Définir où la contrainte de cadrage s'applique en contrôle manuel et sa sanction.
- Déterminer le lien exact entre transfert, archive d'enquête et sauvegarde de progression.
- Définir les ordres disponibles en CCTV et le comportement de Mathieu sous IA.
- Fixer les fonctions des équipements, les quantités de ressources et les conditions de perte.
- Retrouver ou écrire les autres rings, leur ordre, les antagonistes et les fins sans transformer les propositions historiques en décisions acquises.

## 15. Sources et entretien de la bible

| Référence | Source retrouvée | Apport |
| --- | --- | --- |
| R1 | Échanges des 29–30 décembre 2024 | CCTV, contrôle du duo et référence Experience 112 |
| R2 | Échanges des 6–8 janvier 2025 explicitement consacrés à The Interview | Matt/Lucas, première rencontre, mission Patient Zero, Ring 1 et équipe SWAT |
| R3 | Échange du 7 janvier 2025 sur Advanced Jigsaw Inventory | Choix d'outil d'inventaire et travail sur les objets |
| R4 | Échanges du 9 janvier 2025 | Horreur, modes, cadrage, captation, stockage et transfert ; évolutions de règles conservées |
| R5 | Échanges du 14 janvier 2025 | Modules caméra, bodycam et effets visuels |
| R6 | Échange du 23 janvier 2025 | Demande de proof of concept et proposition de première séquence |
| R7 | Échanges des 24–25 février 2025 | Priorité v0.0.1, suivi IA, ordres, visée incrustée et repositionnement |
| R8 | [Branche Unreal historique](https://github.com/darknigthmare/TheInterview/tree/454117f637924ef42b98c0483a5dd85af09b02b3) et [état des sources](ETAT_SOURCES.md) | Corroboration technique datée du 10 janvier 2025, version UE et inventaire conservé |

Les références conversationnelles sont des échanges retrouvés, paraphrasés ici ; aucun lien de conversation non fourni n'est inventé. Une évolution de conception devra mettre à jour le statut de la règle et sa source. Une évolution de code devra apporter sa propre preuve de fonctionnement. La rédaction de cette bible n'a compilé ni exécuté le projet Unreal.
