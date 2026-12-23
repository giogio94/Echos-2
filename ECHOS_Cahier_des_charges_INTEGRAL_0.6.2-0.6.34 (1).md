# ÉCHOS

**Cahier des charges intégral & dossier de traçabilité**

**Périmètre logiciel : 0.6.2 Sélection Fab → 0.6.34 Audio Carte Jackpot Ombre**  
Révision documentaire intégrale • 21 décembre 2026 • FR  
Destinataires : créateur, développeur, agent IA local, artiste, testeur.

## 00 — Mode d’emploi et état des preuves

Ce dossier remplace les résumés de reprise pour le périmètre demandé. Il combine un référentiel fonctionnel complet de la 0.6.34, un historique de livraison et des preuves techniques. Il ne s’agit ni d’une nouvelle mise à jour du jeu ni d’un projet Unreal complet. Aucun code du jeu n’a été modifié lors de sa préparation.

**Règle d’autorité.** Pour reproduire la 0.6.34, suivre la partie A et vérifier le code de l’archive 0.6.34. Pour le prochain développement, les décisions créatives postérieures, séparées en partie D, priment lorsqu’elles sont explicites ; leur intégration doit être conçue et validée. Une ancienne note de version ne doit jamais écraser une règle plus récente. En cas de contradiction entre intention et implémentation, la documenter, ne pas la masquer ni modifier le jeu sans accord.

**État des sources.** 36 archives de mise à jour (variantes et correctifs inclus) de la 0.6.10 à la 0.6.34 ont été ouvertes et contrôlées par CRC. Les six nouvelles archives de 0.6.32 à 0.6.34 sont incluses. Les ZIP de 0.6.2 à 0.6.9c ne sont pas présents : l’historique de ces versions repose sur les échanges sauvegardés, pas sur une comparaison de leur code. Le cahier maître 0.6.34 est conservé en substance dans la partie A ; les notices originales et les écarts réels de fichiers sont ajoutés en B et C. Les conversations manquantes, les fichiers locaux non fournis (carte, ressources Fab, configurations, sauvegardes), et les tests réellement effectués sur le PC ne peuvent pas être intégralement reconstitués. Cette limite interdit de garantir une exhaustivité absolue de chaque échange ou ligne modifiée depuis le début.

**Tests réalisés lors de cette révision.** Le test autonome `TESTS/rules_test.cpp` de la 0.6.34 a été compilé et exécuté avec GCC et Clang en C++17. Les deux sorties sont identiques et comportent 18 groupes PASS. Tous les fichiers des manifestes SHA-256 internes disponibles ont été contrôlés. Cela ne valide ni UnrealBuildTool/UHT, ni la compilation Windows, ni les interactions en jeu.

### Carte du dossier

| Partie | Rôle |
|---|---|
| A — Spécification fonctionnelle et technique | Règles complètes du jeu, données, économie, UX, art, production et tests. |
| B — Historique des mises à jour | Chronologie 0.6.2–0.6.34, correctifs et notices originales conservées. |
| C — Audit de reprise | Matrice des fichiers, évolutions critiques, résultats et plan de non-régression. |
| D — Décisions après 0.6.34 | Nouvelle structure des secteurs et mécaniques futures, non attribuées à la version jouable. |
| Dossier de preuves (ZIP complémentaire) | Inventaires SHA-256, différences textuelles, notes et sorties des tests autonomes. |

### Consignes impératives pour une IA qui reprend le projet

1. Identifier le chantier demandé par le créateur et la version effectivement installée. Lire le présent cahier puis les sources pertinentes ; ne jamais prendre les anciennes notices pour les paramètres courants.
2. Ne pas faire de réécriture globale non demandée. Préserver les identifiants de statistiques, sauvegardes, migrations, fonctionnalités et ressources. Ne jamais effacer une partie existante.
3. Pour modifier le jeu, obtenir les sources réelles du projet, `Config`, `.uproject` et les ressources ciblées. Le dernier ZIP est un patch, non un projet autonome. Le développeur local doit compiler avec la version Unreal installée.
4. Fournir le diff, la procédure de retour arrière, le résultat des tests effectivement exécutés et les points non validés. Maintenir le cahier à chaque décision importante, même sans code. Budget supplémentaire 0 CHF ; qualité et pérennité avant quantité.

# PARTIE A — Référentiel complet de la 0.6.34

## A01 — Vision, identité et principes de conception

ÉCHOS est un RPG d'action 3D à la troisième personne combinant progression incrémentale, exploration, survie et risque roguelike. Il s'agit d'un jeu solo PvE local, hors ligne, natif Unreal Engine, sans obligation de serveur ni de multijoueur. Le joueur découvre un monde fantasy monumental et mystérieux, dont la difficulté et les possibilités augmentent indéfiniment avec la profondeur.

- Objectif : une progression intéressante pendant au moins 100 heures, puis un système extensible sans fin imposée. Le repère de réglage actuel est d'atteindre vers la profondeur 20 et environ 60 heures la puissance autrefois atteinte après environ 1 h 35 : 55 000 PV, 5 200 dégâts de base, 2 800 armure, 725 attaques/s environ. Ce repère est une cible de playtest, non un résultat garanti ni un plafond.
- Le cœur du jeu est l'acquisition de statistiques par utilisation, absorption d'ennemis, choix de niveau, équipement et développement du refuge. Les boss ouvrent progressivement de nouvelles possibilités d'absorption.
- Chaque récompense doit être ressentie. Les objets rares, boss, coffres et jackpots doivent rester significatifs. Le joueur ne doit pas devenir invincible après un seul boss, ni gagner tellement peu que la progression devient frustrante.
- L'exploration doit apporter à la fois du plaisir visuel et des récompenses. Les biomes doivent progressivement introduire des dangers et comportements nouveaux, pas seulement des nombres plus grands.
- La mort a de vraies conséquences mais ne détruit jamais toute la progression. Les gains permanents et incrémentaux sont protégés.
- Boucle centrale : refuge → préparation → exploration → combat et entraînement → absorption, XP et butin → choix de niveau → boss et nouvelles possibilités → retour au refuge → investissements → exploration plus profonde.

### Convention de lecture et autorité

Les règles décrites au présent correspondent au référentiel de conception arrêté à la 0.6.34 ou aux mécanismes identifiés dans ses sources ; elles ne constituent pas toutes une preuve d’intégration ou de validation en jeu. Les passages « Cible » définissent le résultat final recherché ; les passages « À valider » signalent une incertitude, une divergence ou un chantier. Les coefficients numériques issus du prototype sont des réglages de travail, modifiables avec l'accord du créateur ou dans le cadre d'un équilibrage explicitement demandé. Priorité : décision la plus récente du créateur, puis règles de ce document, puis code existant pour les détails non spécifiés. Ne jamais supprimer une mécanique fondamentale pour faciliter l'implémentation.

### Gouvernance du projet et contrainte financière

Le créateur est le directeur créatif et décisionnaire d’ÉCHOS : il apporte les idées, définit l’expérience souhaitée et valide les résultats. L’IA ou le développeur est son partenaire technique : transformer ces idées en solutions concrètes, rechercher la meilleure méthode, concevoir, programmer, tester, optimiser et guider le créateur dans les opérations qui doivent être effectuées sur son ordinateur. Le créateur accepte de participer aux manipulations nécessaires, à condition que les instructions soient précises, accessibles et utiles.

**Budget de développement : 0 CHF.** Aucun achat, abonnement supplémentaire, API facturée, crédit payant, plugin indispensable payant ou essai à durée limitée ne doit être nécessaire. Vérifier le coût réel, les quotas et les licences avant de recommander une solution. Ne pas utiliser un compte tiers ou un service payant comme dépendance du projet. Le projet doit rester exploitable indépendamment de l’accès actuel à une IA. Si un outil commercial offre un avantage, chercher d’abord son équivalent gratuit ou créer la fonctionnalité avec les outils existants. L’absence de budget n’est pas une raison de réduire l’ambition artistique ou fonctionnelle ; adapter la méthode, le temps de travail et les étapes aux moyens disponibles. Les éventuelles obligations liées à une commercialisation future devront être évaluées avant publication.

L’IA ne doit pas se limiter à exécuter littéralement une demande : anticiper les problèmes, signaler les meilleures technologies disponibles, proposer les alternatives pertinentes dès que leur intérêt apparaît et expliquer les compromis. Ne pas attendre que le créateur découvre lui-même un outil qui éviterait des semaines de travail. La liberté d’initiative porte sur les moyens techniques et les détails délégués, pas sur la modification silencieuse de la vision ou des règles validées. Aucune promesse de capacité ou de résultat impossible à vérifier.

## A02 — Monde, biomes et exploration

### Structure et génération

- Profondeur 0 : refuge sécurisé et départ. Profondeur 1, 2, 3… : zones explorables de difficulté croissante, sans dernière profondeur prévue. La génération procédurale doit être déterministe, extensible, et chargée par secteurs selon la position du joueur. Les lieux, découvertes, états et récompenses restent cohérents lors des allers-retours et des sauvegardes.
- Le prototype combine une zone continue autour du refuge et des zones d'expédition générées. Les terrains simples et plats sont acceptés temporairement pour développer le gameplay, pas comme direction artistique définitive. Taille variable, suffisamment vaste pour explorer. Les limites ne doivent ni coincer le joueur ni afficher des décors non chargés comme des surfaces primitives inattendues.
- Les transitions doivent être sûres : avertissement rouge bien visible avec numéro de profondeur, distance et multiplicateur de danger ; aucune attaque venant d'une autre profondeur. Les ennemis ne peuvent pas attaquer avant d'être raisonnablement visibles. Le code prévoit une protection de transition de 3 secondes à vérifier en jeu.
- Chaque profondeur contient des ennemis prépositionnés, des boss en arène, des coffres, des obstacles et des points de voyage adaptés aux règles ci-dessous.

### Huit familles de biomes

| Famille | Identité artistique recherchée |
|---|---|
| Val des Aurores | Prairies, eau turquoise, ruines, cascades, montagnes, lumière dorée. |
| Forêt des Titans | Arbres immenses, racines, mousse, brume, rayons lumineux ; sentiment de petitesse. |
| Hautes Falaises | Plateaux, ponts naturels, parois minérales, cascades vertigineuses. |
| Désert des Éternités | Dunes, canyons, oasis, temples enfouis, grès et lumière chaude. |
| Terres du Silence | Neige, glaciers, lacs gelés, aurores, solitude et grandeur. |
| Terres de Cendres | Basalte, obsidienne, lave, cendres, atmosphère volcanique. |
| Abysses Cristallins | Cavernes colossales, cristaux iridescents, eaux souterraines. |
| Confins de l'Infini | Îles suspendues, ruines célestes, nuages et horizons vertigineux. |

Les familles se répètent actuellement selon un cycle de huit profondeurs. Cible : variantes originales, identité sonore et visuelle propre, géométrie adaptée, ennemis et mécaniques spécifiques. Le cycle actuel n'est pas une limite définitive.

### Introduction et refuge

Cible : réveil dans une clairière sécurisée, puis traversée guidée naturellement par les reliefs, la lumière et les arbres. Les premiers combats et l'acquisition de statistiques sont introduits avant un belvédère sans ennemis révélant une vallée spectaculaire. Après cette révélation, exploration libre et retour rapide au refuge sans répéter le parcours. L'introduction et sa révélation ne se jouent qu'une fois par personnage. Les bâtiments achetés apparaissent physiquement et la clairière garde de la place pour les extensions.

### Portails et carte

- Profondeur 1 : un seul portail, celui du refuge ; aucune autre arche de téléportation dans cette profondeur. Profondeurs suivantes : au moins deux portails répartis de façon pseudo-aléatoire, jamais dans une arène, un obstacle ou un emplacement dangereux. Activation individuelle persistante, retour au refuge et voyage entre portails découverts. Cible : modèle original et particules discrètes par biome.
- Carte M : brouillard de guerre noir, refuge révélé au départ, exploration dévoilée autour de la position réelle. Les frontières de profondeur, les portails et les arènes sont révélés progressivement. Flèche orientée conformément à la caméra et aux axes du monde ; zoom/dézoom étendu, déplacement à la souris par clic maintenu et WASD uniquement dans la carte. Le joueur ne doit pas se déplacer dans le monde en manipulant la carte.
- Les arènes restent visibles après la mort des boss ; le compte à rebours de leur réapparition figure au centre de leur arène sur la carte seulement. Minicarte active par défaut, en haut à droite, réglable de 60 à 150 % et désactivable dans Options > Gameplay. Même brouillard de guerre et orientation que la carte M ; aucun dévoilement des zones inconnues. Rendu texturé mis en cache, filtrage bilinéaire et contours lissés : grille 192 × 192 pour la carte, 96 × 96 pour la minicarte. Préserver les découvertes enregistrées, le zoom, le déplacement et les marqueurs. Éviter les chevauchements avec les alertes d’assaut. Cible : cartographie lisible, fluide, précise et non pixelisée.

## A03 — Référentiel des statistiques et progression

### Valeurs, ordre et déblocages

L'ordre ci-dessous est commun aux statistiques (C), origines, arbre infini, incrémental, pertes, limites, bestiaire et sanctuaire. Les 34 identifiants internes doivent rester stables dans les sauvegardes. La colonne ID interne ci-dessous provient directement de `E613Rule::DisplayOrder` dans Echos613Rules.h : le rang affiché commence à 1, mais l’ID est un index historique de 0 à 33. Ne jamais confondre les deux. Le numéro de boss est aussi la profondeur minimale permettant d'absorber la statistique. Un tiret signifie disponible à l'absorption dès le départ. Les valeurs initiales sont celles d'un personnage neuf sans équipement ; les valeurs 0 ci-dessous désignent l'absence de bonus, sous réserve du tableau de base du projet complet.

| N° | ID interne | Statistique | Base | Boss / prof. min. |
|---:|---:|---|---|---|
| 1 | 0 | Vie maximale | 10 PV | — |
| 2 | 1 | Dégâts | 1 | — |
| 3 | 2 | Armure | 0 | — |
| 4 | 6 | Régénération de vie | 0,5 PV/s | — |
| 5 | 4 | Cadence de tir | 0,5/s | 1 |
| 6 | 8 | Chance de coup critique | 0 % | 2 |
| 7 | 26 | Dégâts critiques | 150 % (×1,5) | 3 |
| 8 | 9 | Projectiles | 1 | 4 |
| 9 | 31 | XP | 0 | 5 |
| 10 | 30 | Or | 0 | 6 |
| 11 | 7 | Chance | 0 | 7 |
| 12 | 5 | Endurance | 60 | 8 |
| 13 | 29 | Régénération d'endurance | 18/s | 9 |
| 14 | 28 | Bouclier | 0 | 10 |
| 15 | 32 | Régénération de bouclier | 0 | 11 |
| 16 | 3 | Vitesse de déplacement | 4,5 m/s | 12 |
| 17 | 25 | Esquive | 1 % | 13 |
| 18 | 14 | Ricochet | 0 pt (rayon 7 m) | 14 |
| 19 | 33 | Nombre de ricochets | 1 | 15 |
| 20 | 16 | Pénétration d'armure | 0 % | 16 |
| 21 | 13 | Vol de vie | 0 | 17 |
| 22 | 10 | Ronce | 0 | 18 |
| 23 | 11 | Poison | 0 % | 19 |
| 24 | 12 | Givre | 0 % | 20 |
| 25 | 15 | Barrière | 0 % | 21 |
| 26 | 17 | Écho | 0 % | 22 |
| 27 | 22 | Ricochet ancestral | 0 | 23 |
| 28 | 24 | Pénétration d'armure ancestrale | 0 | 24 |
| 29 | 21 | Vol de vie ancestral | 0 | 25 |
| 30 | 18 | Ronce ancestrale | 0 | 26 |
| 31 | 19 | Poison ancestral | 0 | 27 |
| 32 | 20 | Givre ancestral | 0 | 28 |
| 33 | 23 | Barrière ancestrale | 0 | 29 |
| 34 | 27 | Écho ancestral | 0 | 30 |

### Origines et persistance des gains

- Base : valeurs natives du personnage. Acquises : absorption, gains achetés chez le marchand, récompenses de coffre et jackpot de statistiques, autres gains exposés à la mort selon leur source. Permanentes : notamment sanctuaire, arbre infini et récompenses explicitement protégées. Incrémentales : entraînement par action, permanent et comptabilisé séparément. Temporaires : bonus de la run perdus à la mort. Équipement : bonus apportés uniquement par les objets portés. La limite volontaire ne modifie jamais la réserve réelle.
- L'onglet Origines détaille les valeurs par source, permanent et temporaire à côté de chaque statistique ; arbre infini et entraînement ont leurs compteurs propres, à zéro avant acquisition. L'onglet Pertes présente la dernière mort et le cumul depuis le début du personnage. Afficher unités, total, valeur effective et explication précise.
- Le système doit accepter des valeurs très grandes et des gains infimes. Ne pas arrondir les valeurs internes à la précision de l'interface. Les pourcentages ont des limites fonctionnelles explicites ; éviter tout plafond arbitraire sur le stockage de progression.

### Niveaux et incrémental

Barre d'XP centrée : NV.1 | XP 0/100. XP automatique par élimination, dépendant de la profondeur et du type ; la statistique XP ajoute 1 XP par point à chaque kill. Chaque niveau déclenche deux choix distincts : trois offres de bonus de raretés variées (une choisie, permanente ou temporaire), puis cinq offres de l'arbre infini (une choisie, permanente). Les statistiques connues enrichissent le pool. L'arbre continue indéfiniment. La rareté améliore les gains. Réglage XP de référence : 100 + 18 × (niveau − 1) + 7 × (niveau^1,32 − 1).

Chaque utilisation pertinente entraîne la statistique correspondante : tirs → cadence ; dégâts infligés → dégâts ; déplacements → vitesse ; effort → endurance ; récupération réelle → régénération ; absorption par bouclier, coups bloqués, critiques, esquives, vol de vie, poison, ronce, givre, écho, ricochets et gains d'or/XP/chance → compteurs respectifs. Les gains sont minuscules, avec rendements décroissants lorsque nécessaire, et ne peuvent être perdus. Éviter de récompenser les actions fictives ou les boucles artificielles. Exemples : esquive +0,0000001 point par esquive réussie ; cadence ordre de 0,000005 point par unité entraînée dans les règles du prototype ; rayon et nombre de ricochets environ 10^-9 m et 10^-9 point par rebond initial. Les coefficients complets sont dans TrainingUnit/UseGain (Echos613Rules.h) ; les conditions réelles d'entraînement dans le code de combat.

### Déblocage de l'absorption

Les quatre premières statistiques sont absorbables partout. Vaincre le boss de profondeur d débloque la statistique n° d+4 pour cette profondeur et toutes les suivantes. Exemple : boss 1 → cadence partout ; boss 2 → critique à partir de profondeur 2 ; une fois les boss 1 à 3 vaincus, les ennemis de profondeur 1 ne donnent toujours pas la chance critique ni les dégâts critiques. Le code vérifie chaque boss, pas uniquement le plus haut vaincu. Le déblocage est conservé après la mort. Ce verrou concerne uniquement les gains par absorption des ennemis/boss ; il ne s'applique pas aux équipements, coffres, marchand, sanctuaire, arbre, incrémental ou jackpot de l'Ombre. Des réserves transférables distinctes existent pour les attributs non présents dans la fiche de combat. La première victoire qui déverrouille une statistique attribue directement +1 point acquis de cette statistique en plus des récompenses usuelles, une seule fois par boss et personnage (par exemple +1 cadence ou +1 point de pourcentage de critique). Les victoires ultérieures n’accordent pas ce minimum garanti. Les nouveaux gains par absorption sont possibles dès les éliminations suivantes dans les profondeurs autorisées. Aucun bonus rétroactif aux boss déjà débloqués.

## A04 — Combat et règles de calcul

### Combat du personnage

- Troisième personne, tir et visée à la souris, animations et effets lisibles. Les dégâts affichés correspondent à la puissance réellement calculée, sans être tronqués aux PV restants de la cible. Distinguer les dégâts de base et par tir : dégâts bruts = dégâts × projectiles (minimum 1 projectile) ; DPS théorique = dégâts bruts × cadence. Le regroupement de tirs ne doit pas faire croire à une augmentation gratuite de la puissance.
- Critique : 1 point de chance = 1 point de pourcentage, max 100 %. Multiplicateur de départ ×1,5 ; +1 point de dégâts critiques = +0,01×. Appliquer le critique avant les défenses. Les coups critiques s'affichent en rouge.
- Armure : 1 point bloque 0,25 dégât par impact. Pénétration d'armure réduit le montant d'armure pris en compte (max 100 %). Barrière réduit ensuite les dégâts en pourcentage (max 75 %). Dégâts résiduels absorbés par le bouclier avant les PV. L'esquive (max 75 %) annule complètement l'attaque et affiche « ESQUIVÉ » plutôt que 0. Un coup bloqué sans esquive affiche 0. Pas de dégât minimum artificiel imposé par l'armure.
- Bouclier : recharge immédiate sans délai, y compris en combat, à 10 % du maximum par seconde plus 1 point/s par point de régénération de bouclier. La barre bleue est placée au-dessus de la vie. De futures mécaniques pourront ignorer le bouclier, sans les présumer actives.
- Vol de vie : 1 point = 1 PV soigné par touche réussie, dans la limite des PV manquants. Affichage vert de la quantité réellement soignée sous les dégâts. Ronce : 1 dégât fixe renvoyé par point même si l'attaque reçue est bloquée à 0 ; appliquer l'armure puis le bouclier de l'adversaire, sans boucle de renvois.
- Poison : pourcentage du dégât du tir réparti sur 4 s, non cumulatif, max 200 %. Givre : ralentissement pendant 3 s, max 60 %. Écho : chance d'ajouter 50 % de dégâts au coup, max 100 %. Les variantes ancestrales contribuent à raison de deux points ordinaires par point ancestral, dans les limites propres à l'effet.
- Ricochet : rayon autour de la première cible = 7 m + 0,001 × (points ordinaires + 2 × points ancestraux). Nombre de rebonds = partie entière de la statistique Nombre de ricochets ; base 1. Chaque rebond touche un autre ennemi dans ce rayon, avec ses propres défenses et les dégâts bruts de l'attaque. Pas de cible répétée ni de cascades récursives d'effets. Sans cible valide, aucun rebond supplémentaire. Le gain de rayon n'augmente jamais le nombre de rebonds.
- Endurance : sprint 12/s, dash 15 ; régénération hors sprint. Sprint ×1,45 ; la vitesse physique du joueur est actuellement limitée à 25 m/s en marche, même si la statistique stockée est supérieure. Cible : contrôle volontaire et traitement des valeurs extrêmes sans supprimer la progression. Saut et réception sans dégâts de chute.

### Statistiques extrêmes et limites

Le joueur peut volontairement limiter chaque statistique qu'il possède via un curseur et une saisie numérique exacte. Pas de limite volontaire active par défaut. Le jeu conserve la valeur brute et applique la valeur effective en combat ; les ennemis qui tuent le joueur héritent sur la base de la valeur brute, jamais de sa limite volontaire. La cadence du joueur n'a pas de plafond de gameplay arbitraire : le moteur utilise un crédit de tirs et des impacts groupés pour gérer de très hautes fréquences. Ne pas créer un acteur ou une trace pour chaque attaque à des millions d'attaques/s. Conserver dégâts, critiques, absorption, effets et entraînement autant que possible ; les approximations doivent être explicites et testées. Les valeurs très grandes doivent rester finies, les gains très petits représentables.

## A05 — Ennemis, boss, absorption et mort

### Ennemis ordinaires

Six raretés : commun (gris), peu commun (vert), rare (bleu), épique (violet), légendaire (or/orange), mythique (rouge vif). Le corps des ennemis est coloré, pas un long nom au-dessus de chaque tête. Couleurs saturées et assez foncées pour rester distinctes au loin. Toutes les raretés existent à chaque profondeur ; communs proches du refuge/entrée, puis raretés croissantes vers la sortie, sans regroupement injuste. Les ennemis sont prépositionnés et réapparaissent à leur emplacement ; une réduction d'environ un tiers des communs s'applique globalement, puis la densité ordinaire de la profondeur 1 est réduite de moitié.

| Paramètre | Valeur actuelle de référence |
|---|---|
| Commun profondeur 1 | 30 PV, 2 dégâts, 0 armure, 0,5 attaque/s, vitesse 3,8 m/s, endurance 10, régénération endurance 2/s, chance 0,05, esquive 0,2 %, critique 0 %, dégâts critiques 150 %, 1 projectile. |
| Rareté | Facteur 1,4^r (r = 0 à 5) sur les attributs concernés. Armure initiale 0 uniquement pour commun prof. 1 ; sinon (1+r) avant mise à l'échelle. |
| Profondeur | Facteur 1,45^(d−1) sur les attributs scalables ; vitesse, cadence, pourcentages et boss suivent leurs règles spécifiques. |
| Cadence ennemie | 0,5 × 1,4^r × 1,04^(d−1), avec plafonds de calcul actuels (8/s ; exposant limité à 100). |
| Vitesse ennemie | Progression de rareté ×1,5, plafonnée par bandes de 5 profondeurs : 8,55 ; 12,825 ; 19,2375 ; 28,85625 m/s (maximum de la bande mythique). Assaut ×2 après plafond. |
| Réapparition normale | 30 / 60 / 90 / 120 / 150 / 180 s du commun au mythique ; en assaut, aucun délai obligatoire. |
| Niveau | Numéro de profondeur ; boss = profondeur +4. |

L'aggro normale est locale (55 m dans les règles), nécessite une ligne de vue et la même profondeur. Toucher un ennemi distant provoque cet ennemi, pas tous les autres. Entrer dans le refuge supprime l'aggro et bloque les attaques dans les deux sens. Les ennemis doivent contourner arbres/rochers et détecter le sur-place ; décalage latéral local max 1 m par tentative, sans déplacements démesurés. Les hitboxes de végétation doivent correspondre au volume réel. Visibilité, couleur, LOD et barres de vie doivent être cohérents avec la portée d'attaque.

### Boss

Boss puissant dans sa grande arène dédiée (rayon de référence 60 m), sans ennemi ordinaire ni portail à l'intérieur. Il ne quitte jamais l'arène, ne doit pas pouvoir frapper un joueur hors de celle-ci ; avertissement et silhouette visibles bien à l'avance. Réapparition toutes les 5 min, arène conservée, timer sur la carte. Le boss récupère ses PV si le joueur abandonne l'arène (règle de repli : 15 % du maximum par seconde). Les ennemis ordinaires blessés conservent leurs PV, sauf leur propre régénération ou vol de vie, jusqu'à leur mort ou à la mort du joueur. Le déchargement ne doit pas les soigner.

Réglages : boss de profondeur 1 = 8 400 PV, dégâts de base 30, armure 8, cadence 0,85/s ; vie et bouclier ×1,75 par profondeur ; autres attributs selon les règles ennemies. Les ancestrales ne sont pas attribuées aux ennemis/boss avant profondeur 10. Les boss doivent rester des défis, avec effets et comportements distinctifs à développer, pas de simples mannequins gonflés. Leurs PV gigantesques ne constituent pas une réserve de statistiques intégralement transférable.

### Absorption et maîtrise

- Première victoire sur un type d'ennemi : taux nominal 25 % du pool transférable. Puis 1 % par élimination, +1 point de pourcentage permanent à chaque palier 100, 1 000, 10 000, 100 000… (2 %, 3 %, 4 %, etc.). Pas de répétition du bonus de première victoire. Le code identifie les types par famille de biome et rareté, et les compteurs de maîtrise par profondeur/type ; les boss sont des types distincts. Le bestiaire expose ces compteurs.
- Le transfert effectif applique un pool équilibré, pas un pourcentage direct des PV de combat : référence commune à profondeur 1 ×1,20^(d−1) ×1,4^r (boss : ×2 et pas de multiplicateur de rareté), limité aux attributs disponibles. Facteurs supplémentaires selon la puissance de la statistique : par défaut 0,40, vitesse 0,001, cadence 1/6 (coefficient actuel 0,5/3), plusieurs multiplicateurs puissants 0,025, endurance et sa régénération 0,20, chance/or/XP 0,10, nombre de ricochets 0,001. Les valeurs exactes sont définies dans BalancedReward. Les réserves spéciales permettent d'absorber des statistiques sans effet de combat correspondant.
- À partir de la deuxième élimination, les points réellement reçus sont déduits d'une réserve persistante par profondeur/type/statistique, qui ne descend jamais sous 50 % de sa valeur de base. Le gain diminue avec la réserve et s'arrête au plancher. Les ennemis déjà vivants gardent leurs attributs ; seuls les nouveaux ennemis/réapparitions adoptent l'affaiblissement. Le retour au refuge ou un changement de profondeur ne restaure pas ces réserves.
- Récompenses automatiques en or, XP et statistiques, plus un diamant tous les 100 kills éligibles. Or de référence : 8 ×1,20^(d−1) ×1,4^r pour un ennemi, 110 ×1,20^(d−1) pour un boss, puis bonus Or. XP : 18 ou 100 ×1,20^(d−1), puis bonus XP. L'or et l'XP restent obtenables lorsque la réserve de statistiques est épuisée.

### Mort du joueur

Le type responsable hérite de 10 % des statistiques brutes du personnage, y compris celles protégées que le joueur conserve. Le joueur perd 10 % de ses gains acquis vulnérables, ses temporaires et 5 % de son or (règle actuelle du code). Permanents, incrémental et déblocages de boss préservés. La réserve du type tueur dans cette profondeur est réinitialisée, sans redonner le bonus de première élimination. Retour au refuge, remise en état de la vie/bouclier/endurance, blessures des ennemis réinitialisées. Message rouge vif avec contour noir pendant 7 s, nom/type, rareté, niveau et profondeur du responsable. Les pertes sont enregistrées dans les onglets dédiés.

## A06 — Mode assaut et Ombre fuyarde

### Assaut par profondeur

Après une heure de présence cumulée dans une profondeur, tous ses ennemis ordinaires convergent vers le joueur, quel que soit leur emplacement, sans délai de réapparition et avec vitesse ×2. Les boss et l'Ombre ne participent pas. Les protections du refuge, les arènes et les frontières de profondeur restent valables. L'assaut est persistant : quitter la zone, retourner au refuge, mourir ou quitter le jeu ne doit pas l'annuler. Seule la réinitialisation payante via le bâtiment Mode assaut permet de remettre son compteur à zéro. Déclenchement manuel : d diamants pour profondeur d. Réinitialisation : 1 000 × d or. Afficher le temps restant ou « ASSAUT DE PROFONDEUR ACTIF ». Le code réinitialise les variables locales de suivi, mais conserve la table SiegeByDepth ; vérifier expressément la persistance à la mort en jeu.

### Ombre fuyarde — ennemi jackpot

Ennemi noir profond, trois fois plus grand proportionnellement qu’un ennemi de référence, sans arme ni attaque, qui fuit le joueur au lieu de le combattre. Adapter maillage, cible de tir, hauteur des PV et collision à son gabarit. Animation de sprinteur avec balancement des bras, anticipation des obstacles, trajectoires alternatives et secours si bloqué. Les frontières des profondeurs et le refuge sont des obstacles à anticiper : marge de sécurité de 12 m, jamais de course sur place contre une limite. Ne pas entrer dans le refuge ni une autre profondeur. La navigation et le gabarit restent à valider en jeu. Elle ne possède que vie, régénération et vitesse. En profondeur d : PV = 2 × PV de base du boss ; vitesse = 25 + 5(d−1) m/s ; régénération = 10 + 5d(d−1) PV/s (10, 20, 40, 70…). Détection de fuite à 65 m ou lorsqu'elle est touchée ; chargement de référence 165 m et affichage à 110 m. La visibilité doit rester suffisante pour la chasse ; une portée de 200 m avec contour discret est une proposition non validée.

Jackpot garanti à la victoire : 50 % pour deux équipements, 50 % pour trois gains distincts de statistiques acquises. En supplément systématique : or de base 1 000 ×1,20^(d−1), XP de base 900 ×1,20^(d−1), bonus Or et XP du personnage, et jetons (1 + partie entière de (d−1)/5). Une élimination par profondeur et par personnage dans le prototype ; aucun bâtiment de dépense des jetons défini.

Les raretés dépendent uniquement de la profondeur, pas de la Chance du joueur. Poids des gains de stats à profondeur 1 : 40 % / 30 % / 18 % / 8,5 % / 3 % / 0,5 %. Pour chaque rang r, multiplier le poids par 1,045^((d−1)×r), puis normaliser (exposant de profondeur borné à 300 dans le code). Les gains de stats suivent minimum selon puissance ×10 ×1,20^(d−1) ×3^r × variation 1 à 1,25. Les ancestrales sont exclues avant profondeur 10. Les quantités du jackpot de statistiques sont conservées : le créateur apprécie leur puissance.

| Jackpot à profondeur 1 | Commun | Peu commun | Rare | Épique | Légendaire | Mythique |
|---|---:|---:|---:|---:|---:|---:|---:|
| Statistiques | 40 % | 30 % | 18 % | 8,5 % | 3 % | 0,5 % |
| Équipements | 0 % | 0 % | 0 % | 96,5 % | 3 % | 0,5 % |

Ces probabilités sont conditionnelles à la catégorie du jackpot, chacune choisie avec 50 % de chance. Pour les équipements, les tirages commun à épique deviennent épiques ; légendaire et mythique conservent leur rang. Chaque objet possède des valeurs fixes et des suffixes multipliés par 3 par rapport à un objet ordinaire comparable. La rareté des suffixes reste indépendante. Le butin doit récompenser réellement la difficulté de la chasse.

Onglet C > Ombre : saisie de profondeur, fiche de la créature, récompenses garanties, probabilités distinctes, et tableau inférieur des quantités min/max de chaque statistique pour la rareté sélectionnée. Une victoire ouvre une fenêtre de jackpot en pause avec le sac : or, XP, jetons et gains affichés et attribués une seule fois ; objets récupérables individuellement, par glisser-déposer ou E. Les objets non pris restent au sol et sont sauvegardés, même lorsque le sac est plein. Vérifier l’absence de duplication, la montée de niveau après fermeture, et la persistance lors d’une sauvegarde avec fenêtre ouverte. Les Ombres déjà vaincues ne réapparaissent pas à l’installation d’une mise à jour.

## A07 — Butin, équipement et coffres

### Probabilités de butin

Raretés communes à tous les systèmes : commun gris, peu commun vert, rare bleu, épique violet, légendaire or/orange, mythique rouge vif. Distinguer la probabilité de faire tomber un objet de la probabilité conditionnelle de sa rareté. Onglet Butin : deux tableaux indépendants, ennemis normaux et boss ; taux de drop global puis distribution des raretés dont la somme vaut 100 %.

- Ennemis ordinaires : taux de drop initial 1 %. Boss : 50 %, avec un objet garanti lors de la première victoire de chaque profondeur dans le code actuel. Aucun butin garanti à chaque victoire suivante.
- Progression du taux de drop ordinaire par 100 points de Chance : +1 point de pourcentage jusqu'à 25 %, puis +0,1 jusqu'à 50 %, puis +0,01 jusqu'à 75 %, puis +0,001 jusqu'à 100 %. Pour les boss, augmentation dix fois plus lente. Les seuils sont appliqués par tranche, jamais par saut.
- Distribution conditionnelle à 0 Chance : 100 % commun. Seuils de Chance pour ouvrir les raretés supérieures avec une probabilité cumulée initiale de 0,1 % : peu commun 1 ; rare 10 ; épique 1 000 ; légendaire 100 000 ; mythique 1 000 000. À partir de chaque seuil s, la probabilité d'obtenir au moins cette rareté est min(100 %, 0,1 % × Chance/s). La part exacte de chaque rareté est la différence entre deux probabilités cumulées voisines. Pour les boss, Chance effective ×1 000. Le calcul des équipements ajoute également un bonus de profondeur de 0,5 × (d−1)² à la Chance (GearLuck) ; vérifier et harmoniser les tableaux affichés avec les tirages réels, sans confondre taux global et rareté.
- Les objets sont physiques, ramassés avec E, visibles à la distance des ennemis ordinaires. Nom/type lisible et trait horizontal épais de couleur de rareté. Si le sac est plein, afficher « Inventaire plein », sans perdre l'objet.

### Équipement et inventaire

Sept emplacements actuellement : casque, torse/armure, épaules, gants, jambes, bottes, arme principale. Les objets équipés n'occupent pas en plus un emplacement de bonus générique. L'arme est un véritable objet de butin, au même titre que les armures. Cible : catégories extensibles, armes variées, reliques, modèles 3D et apparences propres aux équipements.

- Niveau de drop = niveau de l'ennemi tué (les coffres et jackpots utilisent leur profondeur). Commun : 1 ligne fixe ; chaque rareté supérieure ajoute une ligne, jusqu'à 6. Les statistiques fixes sont cohérentes avec l'emplacement (torse : vie, armure, régénération ; gants : cadence, critique, armure ; bottes : mobilité ; arme : dégâts, cadence, etc.). Formule de travail d'une ligne fixe : 2,5 × pas de la statistique ×2^r ×(1+0,07 × niveau).
- Suffixes distincts, aléatoires, avec leur propre rareté et un trait vertical coloré à gauche. Nombre actuel : 1 + partie entière de r/2. Leur rareté bénéficie de Chance et profondeur ; valeur de travail = moitié de la ligne de référence, selon leur rareté, niveau de drop et variation 0,85–1,15. Améliorer les stats fixes ne modifie pas les suffixes, et inversement.
- Inventaire avec silhouette/aperçu 3D, vraies cases, grille, icônes professionnelles centrées, comparaison avec l'objet porté incluant tous les gains et toutes les pertes, suffixes compris. Équiper/déséquiper, jeter au sol, ramasser, recycler. Lors du recyclage, sélectionner automatiquement le prochain objet non équipé. Un objet jeté n'est pas recyclé ; empêcher duplication et perte accidentelle. Cible : tri, filtres et onglets de rareté achetables, pas de capacité maximale de conception imposée.
- Sac initial : 20 places. Recycleur : +5 places par amélioration, coût 100 ×10^n or (100, 1 000, 10 000…), n = achats précédents. Limites techniques actuelles à revoir si elles deviennent gênantes.
- Valeur de recyclage dépend du niveau, de la rareté de l'objet, de la quantité et puissance de ses lignes fixes, des suffixes et de leur rareté. Base du calcul : 50 × niveau ×3^r ; chaque ligne ajoute une valeur pondérée par sa statistique et sa rareté (suffixes davantage valorisés). Bonus du bâtiment recycleur : +20 % selon les règles du prototype. Le prix doit rester proportionné à la rareté et à l'impact réel.

### Coffres

Trois petits coffres par profondeur, avec couleur de rareté identique aux ennemis et objets. Ils sont visibles à 100 m ; jusqu’à 50 m, signal sonore mono spatialisé en 3D depuis le coffre le plus proche, volume croissant en s’approchant. Gain de référence du code : 2,5 × (1 − 0,9 × distance/50 m) dans la portée, multiplié par le réglage audio utilisateur ; nul au-delà de 50 m. La direction suit la caméra. Cible : localisation naturelle sur 360° au casque, y compris avant/arrière ; le panoramique natif gauche/droite est intégré, un rendu binaural compatible reste à valider ou intégrer gratuitement. Ils ne sont jamais dans l'eau, un obstacle, le refuge, un portail ou une arène. Après ouverture complète, le coffre disparaît et est repositionné aléatoirement dans la même profondeur. Le nombre de coffres ouverts est mémorisé par profondeur.

Rareté du coffre : même distribution conditionnelle que le butin ordinaire, avec Chance effective = Chance du joueur + 0,5 × (d−1)² + nombre de coffres déjà ouverts dans cette profondeur. Pas de jet de taux de drop global : un coffre contient toujours une récompense. Un coffre de rang r fournit 1+r objets et 2(1+r) gains de statistiques, choisis parmi les stats que le personnage possède. Montants de référence : minimum de la catégorie de puissance ×2,5^r × variation 1–1,25.

| Rareté du coffre | Objets | Gains de stats |
|---|---:|---:|
| Commun | 1 | 2 |
| Peu commun | 2 | 4 |
| Rare | 3 | 6 |
| Épique | 4 | 8 |
| Légendaire | 5 | 10 |
| Mythique | 6 | 12 |

À l'ouverture, mettre le jeu en pause et afficher coffre et inventaire simultanément, contenu lisible avec raretés et quantités. E récupère tout ce qui peut être pris ; possibilité de glisser-déposer les objets. Un sac plein ne doit jamais détruire les objets restants ni permettre de réclamer plusieurs fois les stats. Le déplacement du coffre intervient après récupération de son contenu. Glisser-déposer et cas de sac plein à valider en jeu.

## A08 — Refuge, bâtiments et économie

Zone de repos protégée : une seule zone de sécurité autour du vrai refuge dans le monde continu, aucune zone fantôme autour d’anciens portails. Les accès aux expéditions ont leurs protections propres à vérifier. Les ennemis restent visibles depuis le refuge, mais ne peuvent ni détecter ni tirer sur le joueur à l'intérieur ; le joueur ne peut pas les attaquer depuis cette zone. Le retour annule leur aggro. Aucun bâtiment acheté d'avance. Les bâtiments sont classés par prix croissant dans l'onglet Refuge, et possèdent chacun leur onglet propre. L'achat doit afficher le bâtiment dans le monde ; l'amélioration n'enlève pas le joueur de la page ni ne décale sa sélection. Les prix ci-dessous sont les valeurs de construction de la 0.6.34, en or.

| Bâtiment | Prix | Rôle |
|---|---:|---|
| Fontaine de soin | 10 | Soins de zone et amélioration du débit. |
| Sanctuaire | 100 | Achat de statistiques permanentes. |
| Armurerie | 150 | Amélioration des niveaux et lignes fixes des équipements. |
| Forge | 200 | Amélioration des suffixes. |
| Autel des essences | 300 | Usage de monnaie rare. |
| Recycleur | 500 | Recyclage et capacité de sac. |
| Mode assaut | 1 000 | Activation et réinitialisation par profondeur. |
| Marchand | 5 000 | Offres de statistiques acquises. |

### Fontaine, sanctuaire, armurerie et forge

Fontaine : zone de soins centrale bien visible, de rayon de référence 5,2 m, indépendante de la régénération de vie du personnage. Rien avant construction. Niveau 1 : 10 PV/s ; niveau 2 : 15 PV/s pour 100 or ; ensuite +5 PV/s par niveau, coût 100 × niveau actuel. Ne soigne pas les ennemis.

Sanctuaire : liste ordonnée de toutes les statistiques, niveau d'achat individuel, valeur actuelle → valeur après achat et prix. Débloque deux statistiques par niveau du bâtiment (niveau 1 : vie/dégâts). Amélioration du bâtiment : 200 × niveau actuel². Le nombre d'achats de chaque statistique est plafonné par le niveau du personnage, pas par un maximum indépendant. Achat permanent. Gain minimal généralement 1 point (ou 1 point de pourcentage), coût croissant avec l'importance de la statistique ; nombre de ricochets : exception de 0,001 point pour préserver l'équilibre. Prix de base par stat dans SanctuaryBasePrices, puis ×(1+0,5 × nombre d'achats). Cadence de tir : prix multiplié par 3 à tous les niveaux (1 500 or au premier achat), gain inchangé. Respecter caps d'esquive et critique. Les améliorations de bâtiment ne modifient pas rétroactivement les valeurs acquises.

Armurerie : sélectionner ou déposer un équipement, augmenter son niveau et uniquement ses stats fixes. Forge : sélectionner ou déposer un équipement, augmenter uniquement la puissance de ses suffixes. Coût de référence : 50 × niveau ×2^r pour le niveau fixe ; 80 × rang/niveau pertinent ×2^r pour suffixes (voir UpgradeCost et appels). Les deux systèmes sont indépendants et ne donnent pas un bonus global au personnage sans équipement. Interface de comparaison avant/après, conservation de la rareté et absence de duplication à valider.

### Marchand

Cinq offres simultanées de statistiques déjà possédées (valeur brute >0). Pas de tableau latéral encombrant. Une offre achetée est marquée comme telle ; aucune rotation automatique par temps. Lorsque les cinq sont achetées, proposer un nouveau lot. Un diamant permet de renouveler immédiatement les cinq offres. Les achats sont des gains acquis, non des gains permanents. Aucun plafond d'achats par niveau de personnage ; les plafonds fonctionnels des stats restent applicables.

Probabilité des rangs à Chance 0 : commun 85 %, peu commun 11,5 %, rare 2,9 %, épique 0,52 %, légendaire 0,075 %, mythique 0,005 %. La Chance augmente les probabilités cumulées supérieures, sans modifier le stock en cours. Multiplicateurs de quantité : 1, 10, 50, 250, 1 250, 6 250 ; variation 1–1,25. Minimum par catégorie de puissance : 1 / 0,5 / 0,25 point ou point de pourcentage ; nombre de ricochets 0,001. Prix = quantité relative au minimum × coût de catégorie (10 / 30 / 80) ×3^r, arrondi ; les raretés supérieures doivent être clairement plus puissantes et plus chères pour une même statistique, sans ignorer l'importance des différentes stats. Ne jamais proposer une statistique nulle ni une offre qui dépasse son cap fonctionnel.

Le bâtiment du marchand se développe indépendamment : première amélioration 1 000 or, puis ×1,6 par niveau ; réduction multiplicative de 1 % du prix à chaque amélioration (0,99^(niveau−1)). Le prix des offres existantes est recalculé immédiatement. Conserver les offres, les achats et le niveau dans la sauvegarde. Marchands cachés en exploration avec récompenses exceptionnelles : cible de développement distincte du marchand du refuge.

### Monnaies

- Or : éliminations, bonus de stat Or (+1 par point par kill), recyclage ; utilisé pour constructions, achats, améliorations et reset d'assaut. Pas de ramassage manuel pour l'or des kills.
- Essence : 1 par boss vaincu dans le code actuel ; autel proposant 1 essence contre +1 Chance permanente. Cible : préserver le caractère rare et développer les usages spéciaux.
- Diamants : 1 par 100 ennemis éligibles éliminés ; renouvellement du marchand et déclenchement manuel d'assaut.
- Jetons : récompense exclusive garantie de l'Ombre. Utilité future à définir, sans inventer un bâtiment déjà fonctionnel.

## A09 — Interface, commandes, audio et sauvegardes

### HUD et navigation

HUD discret mais lisible : profondeur, niveau, or, essence, diamants et jetons, minuterie de partie, PV et bouclier, endurance, barre XP avec niveau et valeurs actuelle/max, réticule, alertes de danger, état d'assaut. Notifications de gains de stats à gauche : icône distincte + quantité, compactes, cumulées si nécessaire. Les dégâts reçus sont rouges avec contour noir près de l'épaule du joueur, cumulés sur 0,45 s ; aucune mention superflue, sauf « ESQUIVÉ ». Le message de mort suit les règles de la section 05.

Barres des ennemis : niveau à gauche, PV actuels/max centrés au-dessus (la valeur actuelle baisse, le maximum reste stable), bouclier bleu si présent. Échelle proche = deux tiers de la taille de référence, puis réduction progressive avec distance. Portée de référence 110 m pour les ordinaires et 260 m pour les boss ; affichage des PV ennemis désactivable. Garder la visibilité des modèles/alertes compatible avec le gameplay ; éviter les noms longs et l'encombrement. Les icônes doivent être distinctes (endurance ≠ régénération endurance, vitesse ≠ esquive), simples, propres, monochromes si pertinent ; le vol de vie est représenté par une bouche de vampire et une goutte de sang. Ricochet et Nombre de ricochets ont des symboles distincts : trajectoire déviée et succession de cibles/rebonds ; variante ancestrale dorée. Les icônes existantes sont provisoires ; identité finale originale de qualité professionnelle, sans copier directement les symboles d'un autre jeu.

Menus C : Stats, Origines, Arbre infini, Incrémental, Butin, Pertes, Limites, Bestiaire, Ombre. Bestiaire : silhouettes noires et entrées inconnues avant première victoire ; ensuite rareté/type, niveau, profondeur saisissable directement, statistiques d'apparition et compteur de kills, avec réserve restante et progression de maîtrise. Les valeurs en cours de combat doivent être distinguées de celles d'un nouvel ennemi. Interface française et anglaise ; descriptions exactes avec unités et formules.

Toutes les pages : souris (clic, survol avec surbrillance, molette, glisser-déposer lorsque pertinent) et clavier. Aucun défilement ou déplacement de sélection involontaire lors d'un achat ou changement de valeur ; exception intentionnelle : sélection du prochain objet après recyclage. Le joueur doit pouvoir configurer, ajouter, retirer et réinitialiser les touches, y compris tir et visée, sans conflit bloquant. Déplacements WASD/ZQSD ; E interaction/butin ; I ou Tab inventaire ; C statistiques ; M carte ; F1 pause ; autres touches selon configuration. Cible : glissade/dash animé, sprint bascule, saut crédible, absence de dégâts de chute. Manette non imposée à ce stade.

### Menu principal et personnages

Écran de titre avec image originale en rapport avec le jeu, options Nouvelle partie, Continuer (si sauvegarde), Options, Statistiques et quitter. Trois emplacements indépendants : chaque personnage possède nom, niveau, inventaire, bâtiments, monnaies, états d'ennemis, exploration, assauts, déblocages et progression propres. Si un seul personnage existe, Continuer le charge directement ; sinon, affichage des cartes de sélection. Nouvelle partie permet de créer dans un emplacement libre ou de remplacer explicitement un emplacement occupé. Demander une confirmation et réaliser une copie de sécurité de la sauvegarde précédente avant tout remplacement ; aucune perte des deux autres personnages. Véritable champ de saisie Slate natif, cliquable, avec curseur, sélection, copier-coller, validation Entrée et boutons Créer/Remplacer et jouer ou Annuler. Nom de 1 à 20 caractères, lettres/chiffres/espaces dans le prototype ; comparaison insensible à la casse et aux espaces (Daniel et Dan iel identiques, Daniel2 différent). Ne pas introduire de suppression automatique de sauvegarde. L'ancienne partie principale doit être préservée en emplacement 1 lors de la migration.

Sauvegarde automatique de la progression à la sortie et aux moments pertinents ; en pause, choix Retour au menu principal ou Retour au bureau, avec sauvegarde avant exécution. Si sauvegarde échoue, interrompre la sortie et informer le joueur. Réinitialiser les états temporaires d'entrée/souris au changement de menu. Les essais d'équilibrage doivent utiliser des sauvegardes séparées ; conserver la compatibilité des parties existantes.

### Audio

Audio réaliste, bruitages enregistrés sous licence, spatialisation et volumes indépendants. Pas de son de mort des ennemis. Sons de tir sans boucle résiduelle lorsque personne ne tire ; variations et mix adaptés aux cadences extrêmes, ne pas jouer un son par tir agrégé. Pas synchronisés avec le contact réel des pieds au sol (marche, course, changement de vitesse) et surface ; aucun bruit de pas immobile ou en l'air ; réception unique. Sons de dégâts, hitmarker court et agréable, arme, ricochet, glissade, coffre et portail. Les sons de hitmarker et d'impact joueur doivent encore être affinés à l'écoute. Ambiances par biome et musique non envahissante. Volume des coffres réglable séparément ; spatialisation mono 3D à 50 m, avec gain suffisant face à l’ambiance, sans saturation. Tester les orientations et distances au casque.

Bibliothèque locale : `D:\Games\Bibliotheque_Audio_ECHOS\Sonniss_GDC_2024`. Catalogue de 609 WAV dans 182 dossiers de banques sonores selon le relevé précédent. Trois sons personnalisés déjà importés avec succès : Rifle_Player, Rifle_Enemy, Impact_Player. Répertoire Unreal `/Game/EchosAudio/Custom0613/`. Hitmarker à remplacer avec un son validé par le créateur ; pas d'obligation d'utiliser les candidats déjà rejetés. Conserver les WAV d'origine, convertir les copies utiles (par exemple 48 kHz) si nécessaire et tracer licences/crédits. Ne pas redistribuer les banques brutes sans droit. Le catalogue et la bibliothèque ne sont pas inclus dans ce cahier ; ils peuvent être transmis séparément.

## A10 — Direction artistique, optimisation et qualité finale

### Direction artistique

Fantasy semi-réaliste à tendance réaliste, cinématographique, mystérieuse et monumentale. Quatre piliers : émerveillement (vallées ouvertes, cascades, ruines), atmosphère (écorces/mousse/brume, lumière naturelle), petitesse (échelle humaine face aux arbres/reliefs géants), immensité (horizons à plusieurs plans). Les paysages sont des compositions jouables, pas une dispersion uniforme d'objets. Alternance de passages fermés et vues ouvertes, chemins, repères et secrets, espaces de combat lisibles. Genshin Impact sert uniquement de référence de qualité du level design, pas de style à copier. L'identité artistique d'ÉCHOS doit être originale.

Cible : modèles humains/créatures détaillés, animations naturelles, posture de tir crédible avec les deux mains attachées correctement au modèle d'arme par animations/IK, crosse sans traverser le torse, poses cohérentes en mouvement et visée. L'Ombre doit courir sans arme et avec mouvement des bras. Les mannequins UE, armes Fab, végétation actuelle, matériaux et icônes de prototype ne sont pas les assets finaux. Les éclairages ne doivent être ni brûlés en regardant le soleil ni trop sombres dans l'autre direction. Éviter les avertissements de plusieurs éclairages directionnels concurrents, les textures étirées aux raccords et les arbres à collisions démesurées. Cible : eau, météo, brume, végétation animée, VFX de qualité, portails propres à chaque biome, bâtiments et loot visuellement distinctifs.

### Options et performances

Options Pause et menu principal : gameplay, clavier/souris, audio, vidéo, graphismes. Profil de rendu, ombres, distance d'affichage, Lumen et brume volumétrique. Vidéo : résolution/mise à l'échelle, FPS max, VSync, exposition/luminosité, contraste, saturation, exposition automatique, bloom et flou de mouvement, restauration des paramètres ; aperçu du rendu en direct derrière le menu, sauvegarde des réglages. Le fond du panneau vidéo ne doit pas cacher les changements. Cible de qualité de type AAA pour ergonomie et cohérence ; les options ne sont pas toutes considérées comme validées.

- Profils manuels intégrés : Performance, Équilibré, Qualité, Ultra, Extrême. Paramètres indépendants : anticrénelage (dont TSR, TAA, FXAA), résolution de rendu, qualité AA, textures, ombres, distance, végétation, effets, post-traitement, reflets, éclairage indirect, eau, filtrage anisotrope, Lumen, brume volumétrique et ray tracing matériel si compatible. Les réglages s’appliquent en direct derrière les menus translucides et sont sauvegardés. Désactiver Lumen ne doit pas rendre le jeu noir. Ne jamais modifier la topologie ou la difficulté via les graphismes.
- DLSS, DLAA et génération d’images : non intégrés à ce stade ; rechercher uniquement des plugins gratuits et compatibles avec la version UE et le GPU, vérifier leurs conditions d’utilisation. Ne jamais afficher une option comme opérationnelle si elle ne l’est pas. TSR est l’alternative native actuelle.

| Calibration automatique | FPS cible | Profil de départ |
|---|---:|---|
| Qualité extrême | 30 | Extrême |
| Qualité | 60 | Ultra |
| Performance | 30 | Qualité |
| Extrême performance | 60 | Équilibré |

La calibration mesure le PC réel : désactiver temporairement VSync, limite FPS et ray tracing matériel ; tester les profils du plus exigeant au moins exigeant à partir du profil de départ. Chaque essai dure 7 s dont 2 s de stabilisation ; analyser FPS moyens et FPS correspondant au 95e percentile du temps de frame. Le code exige une marge moyenne de 3 % en qualité ou 15 % en performance et un percentile au moins égal à la cible. Conserver le premier profil satisfaisant ; sinon le profil minimal et un message explicite « cible non atteinte ». À la fin, cap FPS sur l’objectif. L’annulation restaure les réglages précédents. Mesure actuellement limitée à la scène derrière le menu en pause : étendre aux scènes représentatives et aux assauts, sans garantir 30/60 FPS sur toutes les configurations.
- PC de référence du créateur (relevé initial) : Ryzen 7 5800H, RTX 3050 Laptop 4 Go, 16 Go RAM, Windows. Viser 60 FPS avec réglages adaptés en 1080p et mise à l'échelle ; RAM idéalement <13 Go, VRAM dédiée <3 Go sur ce scénario. Ces cibles sont à mesurer, pas garanties. Le PC actuel n'est pas le plafond visuel du produit final.
- Optimiser chaque MAJ : chunks, instancing/HISM, LOD/HLOD, culling, streaming de textures, budget d'acteurs et d'IA, réduction des ticks, pooling si utile, agrégation des tirs, dégâts, effets, UI et audio. Ne pas générer ou conserver tout le monde en mémoire. Mesurer FPS, frametime, RAM, VRAM, CPU/GPU et températures sur des scènes comparables et sessions longues. Éviter toute régression non expliquée.
- Technologies UE possibles : PCG, Nanite pour assets adaptés, Niagara, MetaSounds, PBR, Lumen, VSM, TSR. Choisir selon les besoins et profils, pas les imposer partout. Cible finale : jeu Windows packagé et lançable sans éditeur ni compilation par l'utilisateur final.

## A11 — Reprise technique et état réel de la version

### Environnement et fichiers à transmettre

Le développement est natif Unreal Engine 5.8 (5.8.4 selon le cahier initial), C++ et scripts d'automatisation Windows/Python d'éditeur ; Visual Studio Community 2026 selon l'environnement initial. Le projet de référence est situé à `D:\Games\Jeux Daniel\Nouvelle_Version\ECHOS_UE5`. Les MAJ sont stockées à `D:\Games\Mises_a_jour_ECHOS`. L'installateur cherche UE dans `C:\Moteur Unreal Engine\UE_5.8` puis le dossier Epic Games standard.

Archive de référence : `ECHOS_0.6.34_Audio_Carte_Jackpot_Ombre.zip`, patch prévu pour la 0.6.33. Elle contient huit fichiers C++/en-têtes principaux, les images UI, scripts d'installation et tests. Ce ZIP n'est pas une copie intégrale du projet Unreal (assets Fab, .uasset, maps, configuration et fichiers de base sont sur le PC). Pour reprendre dans un autre chat : fournir ce document et le dernier ZIP, puis si nécessaire une archive des sources intégrales `Source`, du `.uproject`, de `Config` et les ressources ciblées. Ne pas transmettre des sauvegardes ou banques audio massives si elles ne sont pas nécessaires.

| Fichier source dans Source/Echos | Responsabilité principale |
|---|---|
| Echos613Rules.h | Formules pures, raretés, progression, coûts, caps, ordre, absorption. |
| EchosMode.h | Types, acteurs, données, déclarations, états et sauvegardes. |
| EchosMode.cpp | Personnage, statistiques, HUD, niveau, sauvegardes, affichage des menus de stats. |
| EchosCombat613.cpp | Combat, mort, dégâts, effets, absorption, ennemis, Ombre. |
| EchosWorld.cpp | Terrain, monde et éclairage. |
| EchosWorld613.cpp | Profondeurs, refuge, bâtiments, portails, coffres, exploration. |
| EchosEquipment.cpp | Équipement, inventaire, pose et rendu du personnage. |
| EchosMenu.cpp | Commandes, options, menus, sélection des personnages et carte. |

Installer : fermer jeu/éditeur, extraire le ZIP dans le répertoire MAJ, lancer `INSTALLER_ECHOS_0634.bat`. Le PowerShell vérifie les empreintes, sauvegarde les fichiers et SaveGames, compile et prévoit la restauration en cas d'échec. Après réussite, lancer `JOUER_ECHOS_0634.bat`. `TESTER_EQUILIBRAGE_0634.bat` lance un profil de test avec sauvegardes séparées. Aucun changement de numéro de version ou nouvelle installation n'est requis pour lire ce cahier. Si une compilation échoue, demander le journal complet, corriger la cause et livrer un patch ciblé compatible.

### Flux de production recommandé (à mettre en place, sans frais)

La méthode prioritaire devient le développement local assisté par un agent de programmation, si un accès gratuit ou déjà disponible le permet. Codex en local est une option : ouvrir le projet réel, lire AGENTS.md et ce cahier, vérifier les outils installés, limiter les permissions au projet et aux opérations de compilation nécessaires. Vérifier les conditions d’accès, quotas et compatibilité Windows au moment de l’installation ; ne pas acheter de crédits. Si Codex est indisponible, conserver la possibilité de travailler via une autre IA gratuite, Visual Studio et des scripts locaux. Aucun agent cloud ne doit être supposé capable de compiler sur le PC du créateur.

Git local est recommandé avant toute nouvelle modification : initialiser un dépôt dans le projet, vérifier le .gitignore Unreal (caches Binaries, Intermediate, DerivedDataCache ; sauvegardes privées Saved hors dépôt), ne pas ignorer les sources, Config, .uproject ou les assets nécessaires. Créer un état de référence de la dernière version fonctionnelle, une branche par chantier, commits explicites et tags de versions après validation. Préserver séparément les SaveGames et ressources locales. Pas de dépôt public ni de transfert de données/ressources sans autorisation et contrôle de licence. Un dépôt distant n’est pas obligatoire ; Git ne remplace pas une copie de sécurité externe quand elle est disponible.

### Ce qui est établi et ce qui reste à valider

Les fichiers de la 0.6.34 contiennent les systèmes décrits : combat, stats, progression, butin, inventaire, bâtiments, exploration, coffres, assaut, Ombre, options et sauvegardes. Le rapport de tests fourni dans le ZIP annonce la réussite des tests C++ autonomes GCC/Clang (formules, probabilités, progression et tests sur 10 000 profondeurs), contrôles structurels et empreintes SHA256. Les fonctions de la dernière version ont été consultées pour actualiser ce cahier ; ce travail documentaire n’est pas une nouvelle compilation ni une modification du jeu. La présence du code et ces tests ne démontrent pas que toutes les interactions UE fonctionnent. La compilation Unreal/UHT sous Windows, l'installation effective et le résultat visuel de la 0.6.34 ne sont pas confirmés dans les informations disponibles.

Points prioritaires de validation :

- Vérifier compilation et lancement sans erreur de la dernière MAJ, puis trois personnages réellement indépendants, autosave et migration. Tester la sortie vers les deux destinations, le vrai champ de saisie, la comparaison des noms, le remplacement confirmé, la copie de sécurité et les changements de personnage sans contamination des données.
- Tester les déblocages de boss un par un, l'absorption sur des ennemis vivants et réapparus, la limite de 50 %, les paliers et le vol sur valeurs non limitées. Le premier bonus de 25 % est équilibré via la réserve, pas via les PV bruts. Vérifier les cas de réserve transférable et l'affichage du bestiaire. Confirmer si les types cycliques entre profondeurs correspondent exactement à l'intention du créateur.
- Vérifier la persistance de l'assaut même après une mort, l'arrivée des ennemis distants, le refuge et le reset payant. Vérifier aussi que les tirages réels correspondent au tableau de rareté, notamment avec le bonus de profondeur, et les coffres en cas de sac plein.
- Vérifier l’attribution unique de +1 au premier boss débloqué, la cadence du sanctuaire ×3 et la recharge immédiate du bouclier. Vérifier le gameplay à cadence élevée : dégâts effectifs, ricochets, effets, récupération, bouclier et statistiques incrémentales. Tester les règles de position et portée, les portails, la navigation de l'Ombre, l'absence d'ennemis dans les arènes et les dégâts inter-profondeur.
- Vérifier l’absence de zone de sécurité fantôme vers X 4,3 m / Y 271,5 m en profondeur 1 ; carte et minicarte lissées, zoom/pan, tailles et brouillard ; audio du coffre à 0/10/45/50/51 m avec rotation 360° ; Ombre ×3, fuite près du refuge et des frontières, deux catégories de jackpot, sac plein et sauvegarde sans doublon. Vérifier la calibration des quatre profils, les FPS en jeu réel, les options incompatibles et l’annulation. Vérifier l'éclairage en direct depuis les options, la visibilité des ennemis, les textures des profondeurs, les collisions des arbres, la pose des mains, la synchronisation des pas, l'audio et les interfaces au clavier et à la souris. Ne pas déclarer ces défauts résolus sans test visuel ou retour du créateur.
- Mener des tests chronométrés sur plusieurs runs, avec et sans assaut et avec différentes stratégies économiques, du premier ennemi jusqu'à la profondeur 20 et au-delà. Ajuster les gains, dépenses, temps de kill et paliers pour atteindre l'objectif de 60 h et conserver un intérêt au moins 100 h. La difficulté du départ (10 PV contre un ennemi de 30 PV) doit être exigeante mais jouable ; un ennemi commun nécessite 30 tirs de base avant effets, soit environ une minute à 0,5 tir/s. Mesurer le risque réel, pas seulement le DPS.

## A12 — Charte de développement, outils et critères de livraison

### Obligations permanentes du partenaire technique

1. Lire ce cahier et inspecter la dernière version réellement disponible. Le créateur décide de la direction du jeu ; l’IA prend en charge la recherche, les choix techniques, la réalisation et le contrôle. La décision la plus récente du créateur prime. Ne pas recommencer le projet si une amélioration ciblée suffit.
2. Respecter le budget de 0 CHF. Avant de développer une solution complexe, rechercher les outils natifs, les logiciels libres et les ressources légalement réutilisables qui permettent d’obtenir un meilleur résultat. Comparer qualité, performances, difficulté d’intégration, compatibilité, maintenance et coût. Proposer spontanément la meilleure voie gratuite, pas seulement la plus facile à coder. Si aucune solution gratuite suffisante n’existe, guider la création de A à Z, dans les limites des outils réellement disponibles.
3. Travailler en français. Donner au créateur des étapes concrètes, chemins, boutons, commandes, fichiers attendus et moyen de vérifier la réussite. Il n’a pas à deviner ce que l’IA aurait pu anticiper. Préférer automatisation reproductible aux longues manipulations, mais expliquer les opérations et demander accord avant une action destructive ou une publication externe. Ne jamais demander un achat ou un abonnement supplémentaire.
4. Qualité avant vitesse de livraison : traiter ensemble toutes les demandes compatibles ; ne pas imposer artificiellement des petites MAJ. Réaliser une analyse des impacts avant le code, puis une revue distincte après le code. Vérifier les dépendances, les signatures d’API de la version UE installée, les includes, l’UHT, les conversions et conflits de noms (notamment C4456/C4458). Réutiliser des composants robustes au lieu de multiplier les contournements fragiles.
5. Préserver fonctionnalités, ressources, identifiants, sauvegardes et règles d’équilibrage non visées. Vérifier les interactions entre combat, économie, mort, loot, incrémental, profondeur, performance et sauvegarde. Toute nouvelle statistique possède une formule, une origine, des unités, une icône, une description, des règles de gain/perte, une sauvegarde et des tests. Documenter les choix autonomes importants sans en faire des exigences irrévocables.
6. Compiler le projet complet via UnrealBuildTool/UHT sur la machine locale si l’agent a réellement accès à Unreal. Corriger les erreurs et relancer avant la livraison. Exécuter les tests autonomes et tests d’intégration ; effectuer un lancement et des tests de fumée lorsque les outils le permettent. Sinon, signaler explicitement la limite : ne jamais présenter une vérification de syntaxe ou des formules C++ comme une compilation Unreal réussie. En cas d’échec, lire le journal entier et préserver la version fonctionnelle.
7. Livrer une version cohérente, revue et testée autant que possible. En local : diff, commit, résultats des tests et procédure de retour arrière. En ZIP : prérequis exacts, installateur versionné, sauvegarde/rollback, contrôle d’intégrité et procédure de lancement. Séparer clairement les tests réussis, les tests non exécutés et les problèmes connus. Les maquettes ne prouvent pas le rendu en jeu. Ne pas livrer volontairement un correctif incomplet sous prétexte de rapidité.
8. Maintenir le présent document et AGENTS.md à jour après chaque évolution majeure : état courant, règles validées, objectifs et validations restantes. Ne pas accumuler les noms ou mécanismes obsolètes. Les sources, instructions, licences et fichiers de référence restent accessibles au créateur indépendamment d’une IA ou d’un service payant.

### Boîte à outils gratuite et méthode artistique

Les outils ci-dessous sont des candidats de production, pas des dépendances déjà installées. Vérifier leur disponibilité, licence, coût réel et compatibilité avant usage. Éviter les achats, les abonnements, les quotas payants et les ressources non autorisées ; garder un plan de remplacement local. Pour Unreal, vérifier les conditions de licence et éventuelles royalties lors d’une publication commerciale.

| Outil / ressource | Usage recommandé |
|---|---|
| Unreal Engine | Moteur actuel ; C++, PCG, paysage, eau, matériaux, Niagara, MetaSounds, Control Rig, IK Retargeter, Animation Blueprints, profiling. |
| Codex local ou autre agent gratuit | Modifier les vrais fichiers, analyser et compiler avec les outils installés ; accès et quotas à vérifier, aucun achat. |
| Git + Visual Studio Community | Versions locales, branches, revue des diffs, compilation et débogage ; respecter la licence Community. |
| Blender (blender.org) | Modèles 3D, personnages, armures, bâtiments, rigging, animations, UV, collisions, LOD et export FBX/glTF selon le pipeline UE. Scripts Python locaux pour automatiser. |
| Fab (fab.com) | Assets gratuits compatibles ; vérifier la licence de chaque ressource et conserver les crédits. |
| Poly Haven (polyhaven.com), ambientCG (ambientcg.com) | Textures PBR, HDRI et modèles, ressources sous licence à vérifier ; choisir les résolutions adaptées au GPU. |
| Mixamo (mixamo.com), Quaternius (quaternius.com) | Animations et modèles de référence gratuits selon les conditions d’accès/licence ; contrôler leur cohérence artistique. |
| Krita, Inkscape, Material Maker | Concepts, textures, atlas d’icônes SVG originaux, matériaux procéduraux. |
| Audacity, Sonniss, Freesound | Montage et conversion audio, sons existants et nouveaux ; vérifier droit d’usage commercial et attribution. |
| Game-icons.net | Références ou icônes réutilisables selon licence ; respecter attribution et identité visuelle propre. |

Pipeline artistique : définir une référence visuelle et une échelle cohérente ; sélectionner ou créer des ressources gratuites ; préparer dans Blender (géométrie, UV, rig, collisions, LOD, matériaux) ; importer dans Unreal ; régler les shaders, animations, IK et éclairages ; valider à l’écran et profiler. Pour les arbres et l’eau, comparer les outils natifs UE (PCG, foliage, Water, matériaux) et Blender avant de fabriquer un système maison. Pour le personnage et les armes, privilégier rig, sockets et IK calibrés sur les vrais modèles plutôt que des positions approximatives répétées. Pour les huit biomes, réaliser un secteur de référence de qualité, puis généraliser ses règles de génération. Pour les icônes, créer un langage visuel cohérent, vectoriel et lisible aux petites tailles ; les icônes provisoires ne sont pas l’identité définitive.

Tenir un registre des ressources : nom, auteur, URL, version/date de récupération, licence, droit d’utilisation commerciale, attribution et restrictions de redistribution. Ne pas redistribuer les banques audio ou assets bruts sans droit. Priorité aux ressources libres ou gratuites légalement utilisables. L’objectif est de créer le meilleur jeu possible avec les moyens existants, et non d’augmenter les dépenses du créateur.

### Priorités de production

1. Sécuriser la version fonctionnelle, les sauvegardes et le flux local de compilation/Git ; installer uniquement les outils gratuits utiles, avec instructions détaillées.
2. Consolider les fondations : équilibrage mesuré, tests de régression, sauvegardes, interfaces, navigation, audio et performances. Ne pas renoncer aux objectifs de gameplay pour simplifier le code.
3. Monter en qualité artistique parallèlement lorsque cela accélère le projet : secteur de référence, personnages et armes, végétation/eau, animations, puis déclinaison en biomes, boss et équipements. Valider les choix avec le créateur avant généralisation.
4. Finaliser et optimiser pour plusieurs configurations, mesurer des sessions longues et préparer une version Windows autonome. Les usages futurs des jetons/essences, marchands cachés, contenu des biomes, familles d’armes et créatures restent des chantiers de conception.

### Références de reprise

Document maître précédent : ECHOS_Cahier_des_charges_maitre_0.6.32.md (base intégralement reprise et actualisée) ; cahier initial ECHOS_Cahier_des_charges_complet(4).pdf pour la vision fondatrice ; décisions du créateur jusqu’au 17 décembre 2026 ; archive ECHOS_0.6.34_Audio_Carte_Jackpot_Ombre.zip, fichiers C++/en-têtes, LISEZ-MOI et rapports de tests. Les fichiers du projet Unreal non inclus dans le patch et le résultat réel de compilation sur Windows restent à contrôler. La présente version est une référence de conception, pas une nouvelle mise à jour logicielle. Pour une autre IA, fournir ce Markdown, AGENTS.md et les sources ou le dernier patch ; pour un agent local, placer AGENTS.md et ce cahier à la racine du projet. En cas de divergence entre code et exigence, signaler et corriger après vérification, ne pas inventer une validation.


# PARTIE B — Historique des créations, modifications et correctifs

## B01 — Sélection Fab et fondations jouables (0.6.2 à 0.6.9c)

**Source :** `Texte collé(20261203-162649).txt`, lignes 11331 à 14640. Les numéros de lignes sont conservés dans l’extrait du dossier de preuves. Les affirmations de livraison sont historiques ; les archives correspondantes ne sont pas disponibles ici.

### 0.6.2 — Sélection Fab (l. 11331–11749)

- Remplacement de la sélection automatique parmi 7 982 assets par 32 références explicitement choisies : deux variantes de hêtres, deux aulnes, deux érables (8K), six fougères Lady Fern, falaises et rochers nordiques, sol forestier, quatre herbes, quatre fleurs, deux mousses, tronc moussu, arche de chapelle, rivière, cascade, Manny Epic. Textures RAW 8K lorsque documentées ; pas de confirmation RAW pour les arbres.
- Réserve d’assets : Medieval Village Megascans (2 728), Goddess Temple (1 184), Env SciFi (1 746), Nanite Environment Bundle (345), Advanced Companion Drone (330), DZ Assets (177), SciFi Trooper (80), Chaotic Skies (65). Ces nombres sont ceux de l’inventaire rapporté à l’époque, pas une nouvelle vérification. Gravier 3 858 510 triangles sans Nanite écarté ; azalée squelettique écartée pour l’instanciation dense. Aucun asset ancien supprimé. Arches décoratives modifiées sans changer les portails de gameplay.
- Installateur `INSTALLER_ECHOS_062.bat`, sauvegarde des fichiers, vérification des références ; lancement `OUVRIR_ECHOS_SANS_IMPORT.bat`, qualité Moyenne. Installation réussie rapportée dans le dialogue, rendu encore à améliorer.

### 0.6.3 — Sol et forêt (l. 11750–12162)

- Mélange progressif forêt/terre/roche, suppression des coupures triangulaires, réduction de brillance ; arbres plus grands et denses, couronnes élargies, fougères réelles, correction taille des arches. Streaming textures adapté aux profils bas/moyen, originaux 8K conservés. Numéro de version en pause. Compilation réussie rapportée ; premier lancement potentiellement long (matériaux). Les captures ont motivé de nouvelles corrections du terrain, de l’eau et de l’éclairage.

### 0.6.4 / 0.6.4a — Berges, lumière et écran noir (l. 12163–12300)

- Renforcement lumière ambiante, ombres moins bleues, végétation au sol, rivière méandreuse et largeur variable, berges adoucies, matériaux RAW 8K des rochers et ancrage, sol moins brillant, optimisation VRAM.
- Régression rapportée : écran noir en jeu malgré HUD. Diagnostic historique : intensité soleil passée de 42 000 lux à 6 lux avec exposition diurne. 0.6.4a restaure l’éclairage original de la carte en conservant berges, rivière, végétation, rochers et streaming. Leçon : valider unités d’éclairage, exposition et rendu en jeu ; ne pas confondre réussite de compilation et résultat visuel.

### 0.6.5 — Forêt jouable (l. 13316–13419)

- Priorité à la jouabilité : terrain presque plat vallonné, arbres Fab jusqu’à 54 m, terre/mousse/herbe, fougères/fleurs, chemin naturel, petit bassin, éclairage d’appoint, obstacles ancrés, clairières de combat et distances adaptées aux profils. Anciennes montagnes, rivière rectiligne et cascade éblouissante retirées du générateur. Mannequin, ennemis provisoires, statistiques, loot, menus et God Mode conservés. Les décors simplifiés ne constituent pas la direction artistique finale.

### 0.6.6 / 0.6.6a — Inventaire et combat (l. 13420–13632)

- Inventaire I, 20 emplacements, clavier/souris, raretés, équipement/déséquipement/dépôt, pause, emplacement arme ; détection prévue du Soviet Assault Rifle Fab, arme initiale, ennemis mannequins hors zone sûre, poursuite, XP/or/butin. Commandes historiques : clic gauche tir, clic droit visée, E loot, R onde de choc, C stats, M carte, P/F1 pause, F5 sauvegarde, F9 chargement.
- Échec du premier installateur sur `DefaultInput.ini` différent. Garde-fou empêchant l’écrasement des commandes ; 0.6.6a adapte le fichier fourni et remplace uniquement Tab par I. Pas de changement artistique ou de gameplay supplémentaire annoncé.

### 0.6.7 — Inventaire RPG (l. 13633–13906)

- Deux panneaux sombres, cases individuelles, aperçu mannequin 3D, armure et arme à gauche, sac 20 cases à droite, transfert, sélection souris, détails et couleurs par rareté. À ce stade, glisser-déposer non intégré, armures non créées. Mesh de l’arme introuvable, malgré présence de l’item logique : rapport `ECHOS_066_WEAPON_REPORT.txt`, nécessité de la référence exacte Unreal.

### 0.6.8 — Arme Fab (l. 13907–13968)

- Utilisation du vrai modèle Fab et attache à la main droite du joueur et des ennemis, conservation inventaire et carte. Tenue à deux mains, animations et tirs ennemis à développer. Retours : profil Moyen non pris en compte, arme mal tenue, ennemis ne tirent pas, joueur n’inflige pas de dégâts, absence de son.

### 0.6.9 — Combat et immersion sonore (l. 13969–14089)

- Lanceur autonome transmettant le profil, Moyen par défaut, autres profils conservés ; tenue deux mains par articulation, visée relève arme, même système ennemis, conservation locomotion. Tir à distance ennemi, collisions, dégâts affichés, PV ennemis blessés, ennemis actifs même God Mode. Tirs joueur/ennemi spatialisés, impacts, pas, vent, oiseaux, ramassage et inventaire, réglage Audio.
- La première livraison n’a pas réellement remplacé 0.6.8 : C2039 `SetSkeletalMeshAsset` dans EchosEquipment.cpp rapporté ; compilation de secours de la 0.6.8 affichée réussie. Le numéro de version est le contrôle final du lancement.

### 0.6.9a / 0.6.9b / 0.6.9c — Correctifs de compilation (l. 14090–14640)

- 0.6.9a : remplacement d’une fonction incompatible et messages d’installation distinguant échec/rollback. 0.6.9b : fonctions audio regroupées dans un fichier compilé plutôt qu’une unité C++ séparée, éviter symboles absents/doublons. 0.6.9c : conflit de variable C4458 corrigé, fonctions audio préservées, test isolé rapporté. Portrait blanc de l’inventaire et qualité des poses/sons encore à tester. Ces versions constituent le socle requis par le patch 0.6.10.

## B02 — Notices de livraison et écarts observés (0.6.10 à 0.6.34)

La suite conserve toutes les notices principales des archives effectivement disponibles. Chaque bloc indique les différences de contenu de fichiers sources par rapport à leur dernière présence dans les ZIP ordonnés. Les comptages de lignes (+/−) sont des diffs textuels, non des nombres de fonctionnalités. Une absence dans un patch ne signifie pas une suppression dans le projet. Une première présence ne prouve pas une création dans cette version. Les anciens chiffres, bugs, limitations et instructions sont volontairement conservés à titre historique. Pour jouer ou modifier 0.6.34, utiliser la partie A et le dernier installateur uniquement.

### 0.6.10 — Combat Audio Interface(1)

**Archive :** `ECHOS_0.6.10_Combat_Audio_Interface(1).zip`. Intégrité ZIP : OK. 9 fichiers. Empreinte SHA-256 : `037acba9e212f9c5185a9779fc222a76c0b5ba0fa32683c5f22d97fc15048d49`.

**Écart des sources observé :** EchosEquipment.cpp (+253/−0); EchosMenu.cpp (+88/−0); EchosMode.cpp (+230/−0); EchosMode.h (+160/−0)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.10 - Combat, audio, inventaire et ameliorations  
Base obligatoire : 0.6.9c. Fermer Unreal et le jeu. Extraire TOUT le ZIP, lancer INSTALLER_ECHOS_0610.bat.  
Lancer ensuite JOUER_ECHOS_0610.bat dans le projet, choisir 1 Moyen. Les sources sont sauvegardees et restaurees si compilation en echec. Les fichiers de la carte, les assets Fab et les sauvegardes de partie ne sont pas modifies.

Audio : 7 canaux, volume general x canal. Les anciens reglages sont conserves : si le general est a 0%, remonter a 100%. Tirs joueur 100%, ennemis 32%, pas 85%, ambiance 55%, interface 80%, impacts 80%. Les sons de pas utilisent les vrais fichiers Grass/Dirt de Medieval Village quand disponibles. Les sons existants sont conserves comme secours pour les tirs. Aucun enregistrement de fusil n'est fourni dans ce ZIP : le serveur de fichiers distant est inaccessible depuis cet environnement.  
SON AK47 REEL (CC0) : https://freesound.org/people/LeMudCrab/sounds/163457/ (compte Freesound gratuit requis pour le WAV). Auteur LeMudCrab, licence CC0. Telecharger le WAV, ouvrir le tiroir a contenu Unreal, clic droit dans Contenu > Nouveau dossier EchosAudio. Importer le WAV dans ce dossier, renommer la ressource AK47_Shot puis enregistrer tout. Au prochain lancement Echos charge /Game/EchosAudio/AK47_Shot.AK47_Shot pour joueur et ennemis. Pas de nouvelle compilation necessaire.

Combat : degats ennemis x0.5, delai 1.45-2.2s, dispersion volontaire (chance nominale de visee environ 32-75% selon distance et mouvement), collisions conservees. L'IK a ete ajustee sur les deux mains, a valider visuellement sur le modele local.  
UI : atlas original 32 icones (25 stats, arme, 6 equipements). Utilise dans inventaire, butin au sol et choix. Les loot conservent leur acteur et ramassage E mais le cone est masque, remplace par marqueur projetee en jeu. Menu de choix en pause, souris clic direct, W/Z/S et fleches, Entree. Capture portrait 3D corrigee cote exposition, resultat visuel a confirmer. Aucune nouvelle armure ni musique n'est ajoutee. Les icones sont chargees du PNG local (mode editeur et lancement -game), un futur build package devra inclure le fichier brut.

VALIDATION MANUELLE (non executable ici, Unreal 5.8 absent):  
- Profil Moyen au lancement. Volume general 0 : tirer et marcher, silence; 100 : son. Baisser chaque canal independamment.  
- Sans God Mode, bouger pendant un combat: les ennemis doivent rater, les degats par impact doivent etre divises par deux (avant armure).  
- Gagner un niveau, clic sur une carte, puis W/S et Entree pour le second choix.  
- Tuer, ramasser avec E, ouvrir I, voir les icones, equiper/desequiper un bonus.  
- Verifier les deux mains sur l'arme et le portrait. Si anomalie, fournir capture et Saved/Logs/ECHOS_GAME_0610.log.



### 0.6.10 — récupération C1001 — Installateur Recuperation C1001(1)

**Archive :** `ECHOS_0.6.10_Installateur_Recuperation_C1001(1).zip`. Intégrité ZIP : OK. 9 fichiers. Empreinte SHA-256 : `9d16b4a614fa26b3b857a28d393e6ed4d012be9f30d9be3ebf5882ca2537933f`.

**Écart des sources observé :** aucun nouveau contenu source identifié par comparaison des chemins PATCH/ disponibles.

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.10 - INSTALLATEUR DE RECUPERATION C1001

1. Fermer Unreal et le jeu, ainsi que Visual Studio et les applications lourdes.  
2. Extraire tout ce ZIP dans un nouveau dossier.  
3. Lancer INSTALLER_RECUPERATION_0610.bat (pas l'ancien installateur).  
4. Si succes, lancer JOUER_ECHOS_0610.bat dans le dossier du jeu, choisir 1 Moyen.

L'installateur verifie les empreintes des sources 0.6.9c, deplace le cache Intermediate/Build  
vers Saved/ECHOS_C1001_.../AncienCacheBuild et recompile la base avant d'appliquer la MAJ.  
UBA est desactive, compilation sequentielle. Si C1001 persiste, essai sans PCH.  
Les options sont limitees a ces commandes; aucun changement global de Visual Studio ou Unreal.  
Les assets et sauvegardes ne sont pas touches. Les fichiers de la MAJ sont identiques au ZIP initial.  
Si la base ne compile pas, aucun nouveau fichier de jeu n'est installe.  
Si la MAJ echoue, restauration des sources et tentative de recompilation de secours.  
En cas d'echec, transmettre les journaux du dossier Saved/ECHOS_C1001_... affiche a l'ecran.  
La compilation Windows/Unreal ne peut pas etre testee dans l'environnement de creation du ZIP.

ECHOS 0.6.10 - Combat, audio, inventaire et ameliorations  
Base obligatoire : 0.6.9c. Fermer Unreal et le jeu. Extraire TOUT le ZIP, lancer INSTALLER_RECUPERATION_0610.bat.  
Lancer ensuite JOUER_ECHOS_0610.bat dans le projet, choisir 1 Moyen. Les sources sont sauvegardees et restaurees si compilation en echec. Les fichiers de la carte, les assets Fab et les sauvegardes de partie ne sont pas modifies.

Audio : 7 canaux, volume general x canal. Les anciens reglages sont conserves : si le general est a 0%, remonter a 100%. Tirs joueur 100%, ennemis 32%, pas 85%, ambiance 55%, interface 80%, impacts 80%. Les sons de pas utilisent les vrais fichiers Grass/Dirt de Medieval Village quand disponibles. Les sons existants sont conserves comme secours pour les tirs. Aucun enregistrement de fusil n'est fourni dans ce ZIP : le serveur de fichiers distant est inaccessible depuis cet environnement.  
SON AK47 REEL (CC0) : https://freesound.org/people/LeMudCrab/sounds/163457/ (compte Freesound gratuit requis pour le WAV). Auteur LeMudCrab, licence CC0. Telecharger le WAV, ouvrir le tiroir a contenu Unreal, clic droit dans Contenu > Nouveau dossier EchosAudio. Importer le WAV dans ce dossier, renommer la ressource AK47_Shot puis enregistrer tout. Au prochain lancement Echos charge /Game/EchosAudio/AK47_Shot.AK47_Shot pour joueur et ennemis. Pas de nouvelle compilation necessaire.

Combat : degats ennemis x0.5, delai 1.45-2.2s, dispersion volontaire (chance nominale de visee environ 32-75% selon distance et mouvement), collisions conservees. L'IK a ete ajustee sur les deux mains, a valider visuellement sur le modele local.  
UI : atlas original 32 icones (25 stats, arme, 6 equipements). Utilise dans inventaire, butin au sol et choix. Les loot conservent leur acteur et ramassage E mais le cone est masque, remplace par marqueur projetee en jeu. Menu de choix en pause, souris clic direct, W/Z/S et fleches, Entree. Capture portrait 3D corrigee cote exposition, resultat visuel a confirmer. Aucune nouvelle armure ni musique n'est ajoutee. Les icones sont chargees du PNG local (mode editeur et lancement -game), un futur build package devra inclure le fichier brut.

VALIDATION MANUELLE (non executable ici, Unreal 5.8 absent):  
- Profil Moyen au lancement. Volume general 0 : tirer et marcher, silence; 100 : son. Baisser chaque canal independamment.  
- Sans God Mode, bouger pendant un combat: les ennemis doivent rater, les degats par impact doivent etre divises par deux (avant armure).  
- Gagner un niveau, clic sur une carte, puis W/S et Entree pour le second choix.  
- Tuer, ramasser avec E, ouvrir I, voir les icones, equiper/desequiper un bonus.  
- Verifier les deux mains sur l'arme et le portrait. Si anomalie, fournir capture et Saved/Logs/ECHOS_GAME_0610.log.



### 0.6.11 — Statistiques Inventaire Carte Audio

**Archive :** `ECHOS_0.6.11_Statistiques_Inventaire_Carte_Audio.zip`. Intégrité ZIP : OK. 10 fichiers. Empreinte SHA-256 : `aea026908d50656f7dce0723ff73055b89289399ced621d99c16916c34ff93be`.

**Écart des sources observé :** EchosEquipment.cpp (+9/−7); EchosMenu.cpp (+12/−12); EchosMode.cpp (+117/−22); EchosMode.h (+6/−3)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.11 — Statistiques, inventaire, carte et audio  
Correctif cumulatif pour la 0.6.10 installée avec récupération C1001.

INSTALLATION  
1. Fermer le jeu, Unreal Editor et Visual Studio. Extraire le ZIP intégralement.  
2. Lancer INSTALLER_ECHOS_0611.bat. Le projet habituel est détecté; sinon saisir son dossier.  
3. L'installateur vérifie les SHA256 des sources 0.6.10, sauvegarde les fichiers remplacés dans Saved/ECHOS_0611_BACKUP_..., compile avec un seul processus sans UBA/XGE. Si C1001, il déplace le cache de compilation et réessaie sans PCH. Si échec, il restaure les sources et recompile la version précédente. Les logs sont conservés dans Saved/ECHOS_0611_LOGS_...  
4. Seulement après succès, lancer JOUER_ECHOS_0611.bat dans le dossier du jeu. Choisir 1 Moyen pour comparer à la précédente version.  
Aucune carte, ressource Fab, sauvegarde de partie, fichier de configuration existant ou fichier d'autres systèmes n'est remplacé. L'ancien lanceur reste présent.

LES 8 POINTS  
1. C : descriptions FR/EN des statistiques découvertes et valeurs effectives. Les effets spéciaux encore non branchés dans le code sont signalés honnêtement.  
2. Atlas de 32 icônes retravaillé (1536x768), arme dessinée avec détails de bois et acier. Rendu en jeu à vérifier.  
3. Inventaire : sélectionner un bonus. Comparaison de la valeur actuelle et après remplacement/déséquipement, delta à droite vert/rouge, neutre si égal. Le fusil de base ne donne pas de bonus statistique propre.  
4. Deux points de prise locaux sur le modèle de fusil, position revue pour joueur et ennemis. Ajustage exact des mains non validé visuellement. Réglage Gameplay > Afficher les dégâts reçus, sauvegardé dans GameUserSettings.ini. Affiche les PV effectivement perdus (pas les dégâts fictifs en God Mode).  
5. C > Probabilités de butin : estimation calculée par la fonction ER::Rarity existante, profondeur actuelle, Chance réelle, source normale/boss. Par objet normal et par élimination (20% chance de drop), boss (100%). Pas de modification des tables de loot. Estimation par recherche des seuils si distribution monotone; échantillonnage déterministe sinon. Les ennemis d'une autre profondeur peuvent différer.  
6. Molette dans les stats, choix de niveau, inventaire (sélection), pause, portails (liste) et carte (zoom). Les menus sans liste n'ont pas besoin de défilement. C et M mettent la partie en pause, disposent de boutons et se ferment avec Echap.  
7. Les impacts reçus dépendent maintenant à la fois du canal ennemis et du canal impacts. À zéro sur l'un des deux, silence. Les anciens bruitages de tirs et d'impacts refusés ne servent plus de repli. Voir AUDIO.txt : les nouveaux enregistrements ne sont pas inclus; sans import, tirs/impacts concernés silencieux. Les sons de pas, ambiance, interface restent.  
8. M : carte du terrain procédural en couleurs, relief ombré, lignes de niveau approximatives, grille, orientation, coordonnées et portails activés, 5 zooms. Pas une capture satellite du niveau Fab: les décors placés à la main ne sont pas cartographiés. La flèche est calculée à partir de la position et direction du personnage. Calcul de terrain mis en cache; mesures FPS non effectuées.

VALIDATION  
Archive et SHA256 vérifiés. Contrôle lexical des délimiteurs des 4 fichiers C++ modifiés; ce n'est pas une compilation. Unreal 5.8.4 et les autres fichiers sources (EchosRules.h, EchosWorld.h etc.) ne sont pas disponibles ici. Compilation réelle, test graphique, mixage et performances restent à vérifier sur le PC. Ne pas considérer les huit points comme tous finalisés.

Si la prise en main reste incorrecte, fournir une capture de côté et de face. Le fichier Saved/ECHOS_066_WEAPON_PATH.txt garde ses réglages existants; ligne 5 facultative : fraction du point de support (0.40 à 0.85, défaut 0.64). Ne pas changer les quatre premières lignes sans sauvegarde.

**Complément : `AUDIO.txt`**

ECHOS — Remplacement des sons  
Le téléchargement externe a échoué dans l'environnement de création de la MAJ. Aucun faux son ni fichier WAV simulé n'est livré.

Sources candidates sous CC0 :  
- AK47 Shot, LeMudCrab : https://freesound.org/people/LeMudCrab/sounds/163457/  
- AK-47, qubodup : https://freesound.org/people/qubodup/sounds/184750/ (enregistrements d'entraînement, choisir et découper un tir isolé)  
- Face Punch, Body Impact, 4x, Kinoton : https://freesound.org/people/Kinoton/sounds/503277/ (Foley, choisir un impact bref, pas un enregistrement de blessure par balle)  
Le son exact et la qualité audible n'ont pas été contrôlés ici. Conserver les crédits et licences.

Dans Unreal Editor, ouvrir le projet puis Content Browser. Créer /Game/EchosAudio si absent. Importer un WAV mono de tir isolé (PCM 16 bits, 44.1/48 kHz) et le nommer AK47_Shot. Il sera utilisé pour les deux tireurs, sauf si des sons distincts Rifle_Player et Rifle_Enemy sont présents. Importer un WAV court d'impact nommé Impact_Body; les assets Impact_Player et Impact_Enemy peuvent le remplacer séparément. Sauvegarder les assets, fermer l'éditeur, relancer le jeu. Ne pas écraser un asset existant sans le sauvegarder.  
Sans ces assets, les mauvais bruitages de la 0.6.10 ne sont pas rejoués: silence sur les événements concernés. Le volume des impacts reçus dépend maintenant des deux réglages (ennemis et impacts). Les autres canaux ne changent pas.

### 0.6.12 — Commandes Progression Inventaire Audio

**Archive :** `ECHOS_0.6.12_Commandes_Progression_Inventaire_Audio.zip`. Intégrité ZIP : OK. 11 fichiers. Empreinte SHA-256 : `973708ebf7dfd3aaab1659171fb392f76e66c4625b9a5b806eec14e8445d851b`.

**Écart des sources observé :** EchosEquipment.cpp (+2/−2); EchosMenu.cpp (+27/−12); EchosMode.cpp (+56/−33); EchosMode.h (+9/−3)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.12 — Commandes, statistiques, inventaire et audio  
BASE : ECHOS 0.6.11 confirme en jeu. Ne pas utiliser sur une autre version.

INSTALLATION  
1. Fermer Unreal Editor et le jeu.  
2. Extraire tout le ZIP, y compris PATCH et INSTALLER_AUDIO_0612.ps1.  
3. Lancer INSTALLER_ECHOS_0612.bat. Les sources et l'atlas 0.6.11 sont controles par SHA256 ; si une source differe, aucune modification. Sauvegarde des sources et copie des sauvegardes locales dans Saved/ECHOS_0612_BACKUP_... . Compilation mono-processus, sans XGE/UBA, nouvel essai sans PCH sur C1001. Restauration automatique si la compilation echoue.  
4. Si compilation reussie, l'installateur tente de recuperer/importer des sons CC0 via Internet (une seule installation). Si l'audio echoue, la mise a jour de gameplay reste installee, et le journal indique la limite. Voir AUDIO.txt.  
5. Lancer JOUER_ECHOS_0612.bat depuis le dossier du jeu, choisir 1 Moyen, puis tester. Ne pas utiliser Play de l'editeur comme mesure de performance identique au jeu standalone.

MODIFICATIONS  
- Options > Clavier/souris : + ajoute une touche, - demande la touche a retirer, = remplace, Suppr efface toutes les touches de la ligne. Jusqu'a 4 touches par action. Eviter conflits entre actions. Les anciennes affectations sont migrees. F1/Echap, Entree, fleches, Suppr, PgUp/PgDn, molette restent reserves a la navigation/recuperation. Les axes souris et leurs options restent distincts. Pause P configurable avec secours F1.  
- Degats recus : uniquement le nombre rouge, pas d'unite ni de titre. L'option d'affichage est conservee.  
- Statistiques : Details des gains (total, base, acquis, gains de niveau acquis, permanent, temporaire, entrainement, equipement). Arbre infini : les 25 stats dont celles encore non decouvertes, valeur de gain permanent et gains de niveau non proteges. Incremental : gain cumule d'entrainement et taux reel (cadence par tir simule, vitesse par seconde en mouvement, regeneration par seconde de soins). Les stats non entrainees par usage sont marquees explicitement. Aucune invention de gain. Les precedents bonus de l'arbre restent dans Protected.  
- Les trois choix et les cinq choix utilisent la fonction de rarete du loot (profondeur, chance, sans bonus boss). Multiplicateur 1.8^rarete, conserver les coefficients precedents : 1 pour acquis, 2 pour temporaire, .55 pour arbre. Cette ponderation est un choix provisoire a equilibrer. Le montant affiche est exactement celui applique, pas de relance du tirage a la selection. Les choix acquis des niveaux restent vulnerables a la mort ; l'arbre reste protege. Les temporaires sont sauvegardes jusqu'a la mort.  
- Sauvegarde ancienne : Protected et Training preservent les gains historiques ; ancien Acquired melangeait ennemis et recompenses de niveau, impossible de separer retroactivement. Les nouveaux gains acquis de niveau sont suivis a part sans double comptage, et diminuent proportionnellement lors de la perte de stats acquises. Le jeu marque les anciennes sauvegardes.  
- Inventaire : grande case d'arme equipee/ vide, avec icone affinee, icones plus grandes, details, comparaison conservee. La capture 3D blanche est retiree temporairement pour eviter le rendu incorrect. Les armures physiques restent des emplacements reserves ; le loot actuel reste compose de bonus de statistiques. Pas de remplacement de ton asset rifle ou des meshes Fab.  
- Suppression du son de mort des ennemis. Tirs/impacts : import automatique tente, pas de fichiers audio reels inclus ; les canaux de volume restent conserves.

TESTS A FAIRE SUR LE PC  
- Ajouter une seconde touche, tester les deux, en retirer une, relancer et tester la persistance. Verifier le secours F1.  
- Desactiver God Mode, subir un coup : un nombre seul. Tester l'option off.  
- Monter un niveau : verifier rarete, valeur appliquee, puis 5 choix de l'arbre ; comparer les onglets. Sauvegarder/recharger, mourir et verifier les pertes.  
- Equiper/desequiper le fusil et verifier la place dans le sac, la comparaison et les FPS. Tester les sons et chaque volume a 0%.  
- Les avertissements de lumieres directionnelles et le placement exact de la main gauche vus sur les captures n'ont pas ete modifies dans ce patch (hors des sept demandes). La carte et le contenu Fab sont conserves.

VALIDATION : verifications statiques, hashes et archive seulement. Unreal Engine et Visual Studio ne sont pas disponibles ici : compilation, import audio, apparence en jeu, sauvegarde et performances non testes sur le moteur.

**Complément : `AUDIO.txt`**

ECHOS 0.6.12 - AUDIO  
L'installateur principal tente automatiquement de recuperer et importer les WAV, apres compilation, sans intervention dans Unreal. Aucun ancien bruitage de tir/impact rejete n'est reactive. Le son de mort des ennemis est retire. Le jeu reste hors ligne apres installation.  
Sources : Tabasco, Gunshot Sounds, CC0 (enregistrements reels), https://opengameart.org/content/gunshot-sounds ; BMacZero, Metal Impact Sounds, CC0, https://opengameart.org/content/metal-impact-sounds (impact metallique bref). Le script tente le fichier SKS/Mosin et thud2.wav. Il convertit le PCM compatible en mono 16 bits, isole le premier transitoire et normalise. Le tir ennemi partage ce fichier avec le joueur si aucun asset distinct n'existe ; spatialisation et variations de hauteur deja integrees. Les fichiers originaux ne sont pas livres, le telechargement externe etant bloque dans notre environnement. La recuperation et la qualite audible sont donc a valider sur le PC. Si Internet, le format de la banque ou l'import UE echoue, le jeu reste installe mais les sons concernes restent muets. Les anciens assets Fab, les fichiers audio existants et leurs reglages restent intacts. Aucun fichier existant n'est ecrase par l'import automatique.

### 0.6.13 — Progression Monde Refuge

**Archive :** `ECHOS_0.6.13_Progression_Monde_Refuge.zip`. Intégrité ZIP : OK. 18 fichiers. Empreinte SHA-256 : `a613e774298a455764e49f73838d8f39f86f82b6ab43ec7c377aaad0f1509396`.

**Écart des sources observé :** Echos613Rules.h (+26/−0); EchosCombat613.cpp (+59/−0); EchosEquipment.cpp (+8/−3); EchosMenu.cpp (+12/−12); EchosMode.cpp (+108/−79); EchosMode.h (+64/−3); EchosWorld613.cpp (+118/−0)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.13 - PROGRESSION, MONDE ET REFUGE  
Correctif experimental cumulatif pour 0.6.12 validee, UE 5.8 / Windows.

INSTALLATION  
1. Dans 0.6.12, sauvegarder avec F5, fermer jeu et Unreal.  
2. Decompresser integralement cette archive.  
3. Executer INSTALLER_ECHOS_0613.bat. Verification SHA256 de quatre sources existantes, sauvegarde des sources et SaveGames, compilation sequentielle, tentative sans PCH si C1001, restauration et recompilation de la 0.6.12 en cas d'echec. Ne pas lancer la 0.6.13 si le script signale un echec.  
4. Si compilation reussie, lancer JOUER_ECHOS_0613.bat depuis le projet, choisir 1 (Moyen). F9 pour reprendre la sauvegarde. F5 apres validation. Les anciennes sauvegardes sont sauvegardees avant migration ; ne pas revenir a 0.6.12 avec une sauvegarde 0.6.13 sans restaurer la copie d'avant migration.  
5. En cas d'erreur, transmettre les fichiers du dossier Saved/ECHOS_0613_LOGS_*.  
Le patch ne remplace pas la carte umap, EchosWorld, les assets Fab, l'atlas ni les fichiers SaveGames. Les sources du generateur original ne figuraient pas dans le ZIP 0.6.12.

COMBAT ET STATS  
Ronce : renvoi d'une fraction des degats directs recus apres mitigation. Poison : fraction des degats du tir sur 4 s, effet le plus fort rafraichi, non cumulatif. Givre : ralentissement 3 s, max 60 %. Drain : soin d'une fraction des degats effectivement infliges. Chaine : jusqu'a 3 autres cibles proches (8 m), sans recursivite. Barriere : mitigation max 75 %. Perforation : ignore une fraction de l'armure. Echo : chance d'ajouter 50 % de degats. Les 8 variantes ancestrales ont double poids dans les memes effets. Des limites d'effets sont appliquees pour eviter des boucles de renvoi. L'echo ancestral est nouveau. Les ennemis partagent une base comportementale, pas encore huit IA et modeles uniques. La chaine n'a pas de cible secondaire pour un jeu a un seul joueur. Les effets de poison et ronce ne relancent pas eux-memes des effets en boucle.  
Esquive initiale 1 %, plafonnee a 75 % ; +0,0000001 point de pourcentage par esquive reussie. Gain de niveau de base 0,015 point avant multiplicateurs. Critique initial 0 %, degat critique initial 150 % = x1,5 ; le cumul ancien de critique reste conserve en valeur brute, interpretee maintenant comme points de pourcentage. La cadence extreme conserve le DPS agrege de l'ancien moteur ; probabilite critique par tir simule, pas par projectile theorique. Equilibrage non valide sur 100 h.

VOL, MORT ET HISTORIQUE  
Premier meurtre d'un type (16 types logiques : 8 familles x normal/boss) : 25 % de toutes ses stats non nulles ; suivants 10 %. Les ennemis de ce type heritent de 10 % de toutes les stats effectives du joueur lorsqu'un ennemi le tue. Les valeurs protegees et l'entrainement restent au joueur ; 10 % des acquis vulnerables et 100 % des temporaires sont perdus. Base et objets conserves. Ancienne regle -5 % or conservee. L'onglet Pertes indique le cumul et la derniere mort depuis cette version. L'ancienne provenance et les morts passees ne sont pas reconstructibles, le suivi des types commence ici. Gains de refuge permanents distincts des gains de l'arbre.

LOOT ET XP  
Taux de drop d'une piece d'equipement : normal 10 %, boss 50 %. Niveau du loot = niveau de l'ennemi. 1/2/3/4/5/6 lignes distinctes du commun au mythique, parmi des listes adaptees a chaque emplacement. Casque, torse, epaules, gants, jambes, bottes. Un objet equipe par emplacement, les anciens bonus generiques restent compatibles. Les icones existantes sont conservees. Pas de nouveaux meshes d'armure portes sur le personnage. Boss : minimum rare si loot, une ligne ancestrale de son biome ; essence automatique. Recyclage dans le sac, objet desequipe uniquement : 5 x niveau x 2^indice de rarete (commun=0), +20 % avec recycleur construit. XP niveau 1 : 0/100 ; seuils suivants progressifs. XP d'un ennemi 18 x echelle de niveau (boss 100 x echelle), or et stats automatiques. PV des ennemis max/actuels (chiffre de droite descend), option gameplay pour afficher/masquer les chiffres.

MONDE ET BOSS  
Nouvelle expedition : portail a environ 15 m au sud du centre du refuge, E pour choisir une profondeur. La carte originale reste accessible. Profondeur.1 a .8 : Val des Aurores, Foret des Titans, Hautes Falaises, Desert des Eternites, Terres du Silence, Terres de Cendres, Abysses Cristallins, Confins de l'Infini. Les familles se repetent et les dimensions varient de maniere deterministe (440 a 656 m de cote), geometrie simple, plane, palettes et reperes distincts. Le portail oppose debloque la profondeur suivante ; les profondeurs deja debloquees peuvent etre revisitees. Pas besoin de tuer le boss pour avancer (choix de prototype). Une seule nouvelle carte instanciee a la fois, a l'ecart du monde original ; pas de nouveau fichier umap. Limite technique du compteur 2147483640 ; economie et stats restent bornees par les limites numeriques existantes.  
Ennemis de niveau profondeur, boss profondeur+4. Positions deterministes, streaming de proximite (28 max) au lieu d'apparitions aleatoires autour du joueur. Reapparition 30 s de jeu apres la mort, hors pause ; les cellules eloignees sont dechargees et rechargees. Boss : 900 PV et 18 degats avant multiplicateur, arene de rayon 18 m, retour au centre, regeneration quand le joueur sort, attaque de zone telegraphiee, rage a mi-vie. L'ancien monde ne recoit pas de nouvelle arene physique. Les boss ont un modele provisoire et partagent les animations. La difficulte et la duree du combat restent a mesurer.

REFUGE (B)  
Achat et apparition de six batiments sur le refuge : sanctuaire stats (100 or, ameliorations PV/armure), armurerie (150, achat piece aleatoire), forge (200, ameliorations degats/cadence), marchand (120, offre renouvelee toutes les 300 s de jeu), recycleur (80, +20 % or recyclage), autel (300, 1 essence contre +1 chance permanente). Prix de prototype. Les batiments sont des geometries simples et les interactions passent par B. Pas de modeles finaux, ni marchand cache/stock multiple ou ameliorations de tous les batiments. B hors refuge offre le retour. Les nouvelles profondeurs peuvent etre atteintes sans finir l'ancienne intro (pour tester la progression).

VISUEL ET AUDIO  
Priorites uniques pour les lumieres directionnelles ; aucune lumiere supprimee. Ajustement IK des deux mains sur l'arme existante. Verifier visuellement avant validation. Voir AUDIO.txt pour choisir et importer des vrais enregistrements. Aucun nouveau WAV inclus. Aucun son de mort ennemi.

VALIDATION ET TESTS SUR PC  
Voir VALIDATION.txt. Test autonome C++17 des formules et verification SHA256. Unreal/UHT, Windows et les assets locaux ne sont pas disponibles dans l'environnement de creation. Ne pas considerer les nouvelles fonctions comme validees en jeu.  
- Lancer avec un personnage neuf (God Mode desactive), verifier 1% esquive, 0% critique, x1,5 et XP 0/100.  
- Reprendre une ancienne sauvegarde F9, equipement, niveau, or, arbre ; tuer un type deux fois, observer gains. Verifier pertes apres mort, stats permanentes et incrementales intactes.  
- Tester au moins 8 profondeurs, leurs portails, retour refuge, respawn 30 s, arene et boss, sauvegarde/reprise en profondeur, loot au sol.  
- Tester chaque piece, equiper/remplacer, recycler, acheter et utiliser les six batiments, sauvegarder/charger.  
- Verifier chaque effet avec les stats correspondantes, affichages et reglages, position des mains, avertissement d'eclairage.  
- Comparer FPS/memoire a la 0.6.12 avec meme profil et resolution. Aucun gain de performance mesure ici ; aucun test 100 h.

**Complément : `AUDIO.txt`**

ECHOS 0.6.13 - BRUITAGES PERSONNALISES

Les enregistrements de la 0.6.12 rejetes ne sont plus le choix de repli Rifle_Recorded/Impact_Body. Les autres anciens sons compatibles restent disponibles si presents. Aucun nouveau WAV inclus ; aucune qualite sonore pretendue testee.

Sources a essayer et ecouter avant de choisir :  
- Free Firearm Sound Library (CC0) : https://opengameart.org/node/21826  
- Sonniss Game Audio GDC (banques professionnelles, lire les conditions) : https://sonniss.com/gameaudiogdc/  
- Kenney Impact Sounds (CC0) : https://kenney.nl/assets/impact-sounds  
- Kenney Interface Sounds (CC0) : https://opengameart.org/content/interface-sounds  
Conserver licence et provenance de chaque fichier choisi. Ne pas redistribuer les banques brutes si leur licence l'interdit.

1. Choisir des WAV PCM de preference mono, 44.1 ou 48 kHz :  
 Rifle_Player.wav = tir joueur ; Rifle_Enemy.wav = tir ennemi ;  
 Hitmarker.wav = confirmation de touche courte, distincte du tir ;  
 Impact_Player.wav = impact recu par le joueur.  
2. Deposer les WAV dans AUDIO_A_IMPORTER. Fermer Unreal et le jeu.  
3. Lancer IMPORTER_AUDIO_0613.bat et confirmer O. Cela ne remplace que les sons personnalises, avec sauvegarde de ce dossier s'il existe.  
4. Relancer le jeu. Les chemins personnalises sont prioritaires.  
Si le plugin Python d'Unreal est absent ou si l'import automatique echoue : ouvrir l'editeur, creer dans le navigateur de contenu EchosAudio/Custom0613 sous Content, importer les WAV portant exactement ces noms, enregistrer tout, fermer l'editeur puis relancer le jeu. Les chemins d'assets sont /Game/EchosAudio/Custom0613/NOM.NOM.

**Complément : `AUDIO_A_IMPORTER/DEPOSER_LES_WAV_ICI.txt`**

Rifle_Player.wav  
Rifle_Enemy.wav  
Hitmarker.wav  
Impact_Player.wav  
Les quatre fichiers sont facultatifs. Utiliser des enregistrements WAV PCM mono 44.1/48 kHz, de preference.

**Complément : `VALIDATION.txt`**

PASS: taux de loot, vol, pertes, esquive, critique, effets, armure, XP, niveaux, boss, 8 biomes, 16 types, 8 ancestrales, tailles (10000 profondeurs), raretes et recyclage.  
PASS: huit fichiers payload SHA256; quatre sources de depart 0.6.12 confirmees; syntaxe Python import audio.  
NON TESTE: compilation Unreal/UHT, PowerShell sur Windows, migration reelle, audio, rendu, performance et equilibrage.

### 0.6.13a — Correctif Compilation C2664

**Archive :** `ECHOS_0.6.13a_Correctif_Compilation_C2664.zip`. Intégrité ZIP : OK. 18 fichiers. Empreinte SHA-256 : `ac4da5e3472ff1a72b21bd5a3529351f0b1a752e624a9f28cd87fe6ceaf84dae`.

**Écart des sources observé :** EchosMode.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

CORRECTIF 0.6.13a - C2664 : remplacer le format conditionnel FString::Printf par deux appels avec formats litteraux.  
Installer sur 0.6.12 restauree. Les noms des scripts restent identiques pour compatibilite audio.

ECHOS 0.6.13 - PROGRESSION, MONDE ET REFUGE  
Correctif experimental cumulatif pour 0.6.12 validee, UE 5.8 / Windows.

INSTALLATION  
1. Dans 0.6.12, sauvegarder avec F5, fermer jeu et Unreal.  
2. Decompresser integralement cette archive.  
3. Executer INSTALLER_ECHOS_0613.bat. Verification SHA256 de quatre sources existantes, sauvegarde des sources et SaveGames, compilation sequentielle, tentative sans PCH si C1001, restauration et recompilation de la 0.6.12 en cas d'echec. Ne pas lancer la 0.6.13 si le script signale un echec.  
4. Si compilation reussie, lancer JOUER_ECHOS_0613.bat depuis le projet, choisir 1 (Moyen). F9 pour reprendre la sauvegarde. F5 apres validation. Les anciennes sauvegardes sont sauvegardees avant migration ; ne pas revenir a 0.6.12 avec une sauvegarde 0.6.13 sans restaurer la copie d'avant migration.  
5. En cas d'erreur, transmettre les fichiers du dossier Saved/ECHOS_0613_LOGS_*.  
Le patch ne remplace pas la carte umap, EchosWorld, les assets Fab, l'atlas ni les fichiers SaveGames. Les sources du generateur original ne figuraient pas dans le ZIP 0.6.12.

COMBAT ET STATS  
Ronce : renvoi d'une fraction des degats directs recus apres mitigation. Poison : fraction des degats du tir sur 4 s, effet le plus fort rafraichi, non cumulatif. Givre : ralentissement 3 s, max 60 %. Drain : soin d'une fraction des degats effectivement infliges. Chaine : jusqu'a 3 autres cibles proches (8 m), sans recursivite. Barriere : mitigation max 75 %. Perforation : ignore une fraction de l'armure. Echo : chance d'ajouter 50 % de degats. Les 8 variantes ancestrales ont double poids dans les memes effets. Des limites d'effets sont appliquees pour eviter des boucles de renvoi. L'echo ancestral est nouveau. Les ennemis partagent une base comportementale, pas encore huit IA et modeles uniques. La chaine n'a pas de cible secondaire pour un jeu a un seul joueur. Les effets de poison et ronce ne relancent pas eux-memes des effets en boucle.  
Esquive initiale 1 %, plafonnee a 75 % ; +0,0000001 point de pourcentage par esquive reussie. Gain de niveau de base 0,015 point avant multiplicateurs. Critique initial 0 %, degat critique initial 150 % = x1,5 ; le cumul ancien de critique reste conserve en valeur brute, interpretee maintenant comme points de pourcentage. La cadence extreme conserve le DPS agrege de l'ancien moteur ; probabilite critique par tir simule, pas par projectile theorique. Equilibrage non valide sur 100 h.

VOL, MORT ET HISTORIQUE  
Premier meurtre d'un type (16 types logiques : 8 familles x normal/boss) : 25 % de toutes ses stats non nulles ; suivants 10 %. Les ennemis de ce type heritent de 10 % de toutes les stats effectives du joueur lorsqu'un ennemi le tue. Les valeurs protegees et l'entrainement restent au joueur ; 10 % des acquis vulnerables et 100 % des temporaires sont perdus. Base et objets conserves. Ancienne regle -5 % or conservee. L'onglet Pertes indique le cumul et la derniere mort depuis cette version. L'ancienne provenance et les morts passees ne sont pas reconstructibles, le suivi des types commence ici. Gains de refuge permanents distincts des gains de l'arbre.

LOOT ET XP  
Taux de drop d'une piece d'equipement : normal 10 %, boss 50 %. Niveau du loot = niveau de l'ennemi. 1/2/3/4/5/6 lignes distinctes du commun au mythique, parmi des listes adaptees a chaque emplacement. Casque, torse, epaules, gants, jambes, bottes. Un objet equipe par emplacement, les anciens bonus generiques restent compatibles. Les icones existantes sont conservees. Pas de nouveaux meshes d'armure portes sur le personnage. Boss : minimum rare si loot, une ligne ancestrale de son biome ; essence automatique. Recyclage dans le sac, objet desequipe uniquement : 5 x niveau x 2^indice de rarete (commun=0), +20 % avec recycleur construit. XP niveau 1 : 0/100 ; seuils suivants progressifs. XP d'un ennemi 18 x echelle de niveau (boss 100 x echelle), or et stats automatiques. PV des ennemis max/actuels (chiffre de droite descend), option gameplay pour afficher/masquer les chiffres.

MONDE ET BOSS  
Nouvelle expedition : portail a environ 15 m au sud du centre du refuge, E pour choisir une profondeur. La carte originale reste accessible. Profondeur.1 a .8 : Val des Aurores, Foret des Titans, Hautes Falaises, Desert des Eternites, Terres du Silence, Terres de Cendres, Abysses Cristallins, Confins de l'Infini. Les familles se repetent et les dimensions varient de maniere deterministe (440 a 656 m de cote), geometrie simple, plane, palettes et reperes distincts. Le portail oppose debloque la profondeur suivante ; les profondeurs deja debloquees peuvent etre revisitees. Pas besoin de tuer le boss pour avancer (choix de prototype). Une seule nouvelle carte instanciee a la fois, a l'ecart du monde original ; pas de nouveau fichier umap. Limite technique du compteur 2147483640 ; economie et stats restent bornees par les limites numeriques existantes.  
Ennemis de niveau profondeur, boss profondeur+4. Positions deterministes, streaming de proximite (28 max) au lieu d'apparitions aleatoires autour du joueur. Reapparition 30 s de jeu apres la mort, hors pause ; les cellules eloignees sont dechargees et rechargees. Boss : 900 PV et 18 degats avant multiplicateur, arene de rayon 18 m, retour au centre, regeneration quand le joueur sort, attaque de zone telegraphiee, rage a mi-vie. L'ancien monde ne recoit pas de nouvelle arene physique. Les boss ont un modele provisoire et partagent les animations. La difficulte et la duree du combat restent a mesurer.

REFUGE (B)  
Achat et apparition de six batiments sur le refuge : sanctuaire stats (100 or, ameliorations PV/armure), armurerie (150, achat piece aleatoire), forge (200, ameliorations degats/cadence), marchand (120, offre renouvelee toutes les 300 s de jeu), recycleur (80, +20 % or recyclage), autel (300, 1 essence contre +1 chance permanente). Prix de prototype. Les batiments sont des geometries simples et les interactions passent par B. Pas de modeles finaux, ni marchand cache/stock multiple ou ameliorations de tous les batiments. B hors refuge offre le retour. Les nouvelles profondeurs peuvent etre atteintes sans finir l'ancienne intro (pour tester la progression).

VISUEL ET AUDIO  
Priorites uniques pour les lumieres directionnelles ; aucune lumiere supprimee. Ajustement IK des deux mains sur l'arme existante. Verifier visuellement avant validation. Voir AUDIO.txt pour choisir et importer des vrais enregistrements. Aucun nouveau WAV inclus. Aucun son de mort ennemi.

VALIDATION ET TESTS SUR PC  
Voir VALIDATION.txt. Test autonome C++17 des formules et verification SHA256. Unreal/UHT, Windows et les assets locaux ne sont pas disponibles dans l'environnement de creation. Ne pas considerer les nouvelles fonctions comme validees en jeu.  
- Lancer avec un personnage neuf (God Mode desactive), verifier 1% esquive, 0% critique, x1,5 et XP 0/100.  
- Reprendre une ancienne sauvegarde F9, equipement, niveau, or, arbre ; tuer un type deux fois, observer gains. Verifier pertes apres mort, stats permanentes et incrementales intactes.  
- Tester au moins 8 profondeurs, leurs portails, retour refuge, respawn 30 s, arene et boss, sauvegarde/reprise en profondeur, loot au sol.  
- Tester chaque piece, equiper/remplacer, recycler, acheter et utiliser les six batiments, sauvegarder/charger.  
- Verifier chaque effet avec les stats correspondantes, affichages et reglages, position des mains, avertissement d'eclairage.  
- Comparer FPS/memoire a la 0.6.12 avec meme profil et resolution. Aucun gain de performance mesure ici ; aucun test 100 h.

**Complément : `AUDIO.txt`**

ECHOS 0.6.13 - BRUITAGES PERSONNALISES

Les enregistrements de la 0.6.12 rejetes ne sont plus le choix de repli Rifle_Recorded/Impact_Body. Les autres anciens sons compatibles restent disponibles si presents. Aucun nouveau WAV inclus ; aucune qualite sonore pretendue testee.

Sources a essayer et ecouter avant de choisir :  
- Free Firearm Sound Library (CC0) : https://opengameart.org/node/21826  
- Sonniss Game Audio GDC (banques professionnelles, lire les conditions) : https://sonniss.com/gameaudiogdc/  
- Kenney Impact Sounds (CC0) : https://kenney.nl/assets/impact-sounds  
- Kenney Interface Sounds (CC0) : https://opengameart.org/content/interface-sounds  
Conserver licence et provenance de chaque fichier choisi. Ne pas redistribuer les banques brutes si leur licence l'interdit.

1. Choisir des WAV PCM de preference mono, 44.1 ou 48 kHz :  
 Rifle_Player.wav = tir joueur ; Rifle_Enemy.wav = tir ennemi ;  
 Hitmarker.wav = confirmation de touche courte, distincte du tir ;  
 Impact_Player.wav = impact recu par le joueur.  
2. Deposer les WAV dans AUDIO_A_IMPORTER. Fermer Unreal et le jeu.  
3. Lancer IMPORTER_AUDIO_0613.bat et confirmer O. Cela ne remplace que les sons personnalises, avec sauvegarde de ce dossier s'il existe.  
4. Relancer le jeu. Les chemins personnalises sont prioritaires.  
Si le plugin Python d'Unreal est absent ou si l'import automatique echoue : ouvrir l'editeur, creer dans le navigateur de contenu EchosAudio/Custom0613 sous Content, importer les WAV portant exactement ces noms, enregistrer tout, fermer l'editeur puis relancer le jeu. Les chemins d'assets sont /Game/EchosAudio/Custom0613/NOM.NOM.

**Complément : `AUDIO_A_IMPORTER/DEPOSER_LES_WAV_ICI.txt`**

Rifle_Player.wav  
Rifle_Enemy.wav  
Hitmarker.wav  
Impact_Player.wav  
Les quatre fichiers sont facultatifs. Utiliser des enregistrements WAV PCM mono 44.1/48 kHz, de preference.

**Complément : `VALIDATION.txt`**

PASS: taux de loot, vol, pertes, esquive, critique, effets, armure, XP, niveaux, boss, 8 biomes, 16 types, 8 ancestrales, tailles (10000 profondeurs), raretes et recyclage.  
PASS: huit fichiers payload SHA256; quatre sources de depart 0.6.12 confirmees; syntaxe Python import audio.  
NON TESTE: compilation Unreal/UHT, PowerShell sur Windows, migration reelle, audio, rendu, performance et equilibrage.

0.6.13a : format conditionnel corrige, autres appels FString::Printf verifies statiquement, SHA256 du payload actualise. Compilation UE non testee ici.

### 0.6.13b — Correctif LNK1120

**Archive :** `ECHOS_0.6.13b_Correctif_LNK1120.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `52b03aa9e108c31bac6f6bb5ff5ec8ae38b2e1ebbad629a8903d681bf1b9eafb`.

**Écart des sources observé :** aucun nouveau contenu source identifié par comparaison des chemins PATCH/ disponibles.

**Notice de livraison originale (historique, pas règle actuelle)**

CORRECTIF 0.6.13a - C2664 : remplacer le format conditionnel FString::Printf par deux appels avec formats litteraux.  
Installer sur 0.6.12 restauree. Les noms des scripts restent identiques pour compatibilite audio.

ECHOS 0.6.13 - PROGRESSION, MONDE ET REFUGE  
Correctif experimental cumulatif pour 0.6.12 validee, UE 5.8 / Windows.

INSTALLATION  
1. Dans 0.6.12, sauvegarder avec F5, fermer jeu et Unreal.  
2. Decompresser integralement cette archive.  
3. Executer INSTALLER_ECHOS_0613.bat. Verification SHA256 de quatre sources existantes, sauvegarde des sources et SaveGames, compilation sequentielle, tentative sans PCH si C1001, restauration et recompilation de la 0.6.12 en cas d'echec. Ne pas lancer la 0.6.13 si le script signale un echec.  
4. Si compilation reussie, lancer JOUER_ECHOS_0613.bat depuis le projet, choisir 1 (Moyen). F9 pour reprendre la sauvegarde. F5 apres validation. Les anciennes sauvegardes sont sauvegardees avant migration ; ne pas revenir a 0.6.12 avec une sauvegarde 0.6.13 sans restaurer la copie d'avant migration.  
5. En cas d'erreur, transmettre les fichiers du dossier Saved/ECHOS_0613_LOGS_*.  
Le patch ne remplace pas la carte umap, EchosWorld, les assets Fab, l'atlas ni les fichiers SaveGames. Les sources du generateur original ne figuraient pas dans le ZIP 0.6.12.

COMBAT ET STATS  
Ronce : renvoi d'une fraction des degats directs recus apres mitigation. Poison : fraction des degats du tir sur 4 s, effet le plus fort rafraichi, non cumulatif. Givre : ralentissement 3 s, max 60 %. Drain : soin d'une fraction des degats effectivement infliges. Chaine : jusqu'a 3 autres cibles proches (8 m), sans recursivite. Barriere : mitigation max 75 %. Perforation : ignore une fraction de l'armure. Echo : chance d'ajouter 50 % de degats. Les 8 variantes ancestrales ont double poids dans les memes effets. Des limites d'effets sont appliquees pour eviter des boucles de renvoi. L'echo ancestral est nouveau. Les ennemis partagent une base comportementale, pas encore huit IA et modeles uniques. La chaine n'a pas de cible secondaire pour un jeu a un seul joueur. Les effets de poison et ronce ne relancent pas eux-memes des effets en boucle.  
Esquive initiale 1 %, plafonnee a 75 % ; +0,0000001 point de pourcentage par esquive reussie. Gain de niveau de base 0,015 point avant multiplicateurs. Critique initial 0 %, degat critique initial 150 % = x1,5 ; le cumul ancien de critique reste conserve en valeur brute, interpretee maintenant comme points de pourcentage. La cadence extreme conserve le DPS agrege de l'ancien moteur ; probabilite critique par tir simule, pas par projectile theorique. Equilibrage non valide sur 100 h.

VOL, MORT ET HISTORIQUE  
Premier meurtre d'un type (16 types logiques : 8 familles x normal/boss) : 25 % de toutes ses stats non nulles ; suivants 10 %. Les ennemis de ce type heritent de 10 % de toutes les stats effectives du joueur lorsqu'un ennemi le tue. Les valeurs protegees et l'entrainement restent au joueur ; 10 % des acquis vulnerables et 100 % des temporaires sont perdus. Base et objets conserves. Ancienne regle -5 % or conservee. L'onglet Pertes indique le cumul et la derniere mort depuis cette version. L'ancienne provenance et les morts passees ne sont pas reconstructibles, le suivi des types commence ici. Gains de refuge permanents distincts des gains de l'arbre.

LOOT ET XP  
Taux de drop d'une piece d'equipement : normal 10 %, boss 50 %. Niveau du loot = niveau de l'ennemi. 1/2/3/4/5/6 lignes distinctes du commun au mythique, parmi des listes adaptees a chaque emplacement. Casque, torse, epaules, gants, jambes, bottes. Un objet equipe par emplacement, les anciens bonus generiques restent compatibles. Les icones existantes sont conservees. Pas de nouveaux meshes d'armure portes sur le personnage. Boss : minimum rare si loot, une ligne ancestrale de son biome ; essence automatique. Recyclage dans le sac, objet desequipe uniquement : 5 x niveau x 2^indice de rarete (commun=0), +20 % avec recycleur construit. XP niveau 1 : 0/100 ; seuils suivants progressifs. XP d'un ennemi 18 x echelle de niveau (boss 100 x echelle), or et stats automatiques. PV des ennemis max/actuels (chiffre de droite descend), option gameplay pour afficher/masquer les chiffres.

MONDE ET BOSS  
Nouvelle expedition : portail a environ 15 m au sud du centre du refuge, E pour choisir une profondeur. La carte originale reste accessible. Profondeur.1 a .8 : Val des Aurores, Foret des Titans, Hautes Falaises, Desert des Eternites, Terres du Silence, Terres de Cendres, Abysses Cristallins, Confins de l'Infini. Les familles se repetent et les dimensions varient de maniere deterministe (440 a 656 m de cote), geometrie simple, plane, palettes et reperes distincts. Le portail oppose debloque la profondeur suivante ; les profondeurs deja debloquees peuvent etre revisitees. Pas besoin de tuer le boss pour avancer (choix de prototype). Une seule nouvelle carte instanciee a la fois, a l'ecart du monde original ; pas de nouveau fichier umap. Limite technique du compteur 2147483640 ; economie et stats restent bornees par les limites numeriques existantes.  
Ennemis de niveau profondeur, boss profondeur+4. Positions deterministes, streaming de proximite (28 max) au lieu d'apparitions aleatoires autour du joueur. Reapparition 30 s de jeu apres la mort, hors pause ; les cellules eloignees sont dechargees et rechargees. Boss : 900 PV et 18 degats avant multiplicateur, arene de rayon 18 m, retour au centre, regeneration quand le joueur sort, attaque de zone telegraphiee, rage a mi-vie. L'ancien monde ne recoit pas de nouvelle arene physique. Les boss ont un modele provisoire et partagent les animations. La difficulte et la duree du combat restent a mesurer.

REFUGE (B)  
Achat et apparition de six batiments sur le refuge : sanctuaire stats (100 or, ameliorations PV/armure), armurerie (150, achat piece aleatoire), forge (200, ameliorations degats/cadence), marchand (120, offre renouvelee toutes les 300 s de jeu), recycleur (80, +20 % or recyclage), autel (300, 1 essence contre +1 chance permanente). Prix de prototype. Les batiments sont des geometries simples et les interactions passent par B. Pas de modeles finaux, ni marchand cache/stock multiple ou ameliorations de tous les batiments. B hors refuge offre le retour. Les nouvelles profondeurs peuvent etre atteintes sans finir l'ancienne intro (pour tester la progression).

VISUEL ET AUDIO  
Priorites uniques pour les lumieres directionnelles ; aucune lumiere supprimee. Ajustement IK des deux mains sur l'arme existante. Verifier visuellement avant validation. Voir AUDIO.txt pour choisir et importer des vrais enregistrements. Aucun nouveau WAV inclus. Aucun son de mort ennemi.

VALIDATION ET TESTS SUR PC  
Voir VALIDATION.txt. Test autonome C++17 des formules et verification SHA256. Unreal/UHT, Windows et les assets locaux ne sont pas disponibles dans l'environnement de creation. Ne pas considerer les nouvelles fonctions comme validees en jeu.  
- Lancer avec un personnage neuf (God Mode desactive), verifier 1% esquive, 0% critique, x1,5 et XP 0/100.  
- Reprendre une ancienne sauvegarde F9, equipement, niveau, or, arbre ; tuer un type deux fois, observer gains. Verifier pertes apres mort, stats permanentes et incrementales intactes.  
- Tester au moins 8 profondeurs, leurs portails, retour refuge, respawn 30 s, arene et boss, sauvegarde/reprise en profondeur, loot au sol.  
- Tester chaque piece, equiper/remplacer, recycler, acheter et utiliser les six batiments, sauvegarder/charger.  
- Verifier chaque effet avec les stats correspondantes, affichages et reglages, position des mains, avertissement d'eclairage.  
- Comparer FPS/memoire a la 0.6.12 avec meme profil et resolution. Aucun gain de performance mesure ici ; aucun test 100 h.

**Complément : `AUDIO.txt`**

ECHOS 0.6.13 - BRUITAGES PERSONNALISES

Les enregistrements de la 0.6.12 rejetes ne sont plus le choix de repli Rifle_Recorded/Impact_Body. Les autres anciens sons compatibles restent disponibles si presents. Aucun nouveau WAV inclus ; aucune qualite sonore pretendue testee.

Sources a essayer et ecouter avant de choisir :  
- Free Firearm Sound Library (CC0) : https://opengameart.org/node/21826  
- Sonniss Game Audio GDC (banques professionnelles, lire les conditions) : https://sonniss.com/gameaudiogdc/  
- Kenney Impact Sounds (CC0) : https://kenney.nl/assets/impact-sounds  
- Kenney Interface Sounds (CC0) : https://opengameart.org/content/interface-sounds  
Conserver licence et provenance de chaque fichier choisi. Ne pas redistribuer les banques brutes si leur licence l'interdit.

1. Choisir des WAV PCM de preference mono, 44.1 ou 48 kHz :  
 Rifle_Player.wav = tir joueur ; Rifle_Enemy.wav = tir ennemi ;  
 Hitmarker.wav = confirmation de touche courte, distincte du tir ;  
 Impact_Player.wav = impact recu par le joueur.  
2. Deposer les WAV dans AUDIO_A_IMPORTER. Fermer Unreal et le jeu.  
3. Lancer IMPORTER_AUDIO_0613.bat et confirmer O. Cela ne remplace que les sons personnalises, avec sauvegarde de ce dossier s'il existe.  
4. Relancer le jeu. Les chemins personnalises sont prioritaires.  
Si le plugin Python d'Unreal est absent ou si l'import automatique echoue : ouvrir l'editeur, creer dans le navigateur de contenu EchosAudio/Custom0613 sous Content, importer les WAV portant exactement ces noms, enregistrer tout, fermer l'editeur puis relancer le jeu. Les chemins d'assets sont /Game/EchosAudio/Custom0613/NOM.NOM.

**Complément : `AUDIO_A_IMPORTER/DEPOSER_LES_WAV_ICI.txt`**

Rifle_Player.wav  
Rifle_Enemy.wav  
Hitmarker.wav  
Impact_Player.wav  
Les quatre fichiers sont facultatifs. Utiliser des enregistrements WAV PCM mono 44.1/48 kHz, de preference.

**Complément : `VALIDATION.txt`**

PASS: taux de loot, vol, pertes, esquive, critique, effets, armure, XP, niveaux, boss, 8 biomes, 16 types, 8 ancestrales, tailles (10000 profondeurs), raretes et recyclage.  
PASS: huit fichiers payload SHA256; quatre sources de depart 0.6.12 confirmees; syntaxe Python import audio.  
NON TESTE: compilation Unreal/UHT, PowerShell sur Windows, migration reelle, audio, rendu, performance et equilibrage.

0.6.13a : format conditionnel corrige, autres appels FString::Printf verifies statiquement, SHA256 du payload actualise. Compilation UE non testee ici.

0.6.13b : les 25 symboles du journal LNK1120 ont ete retrouves dans EchosCombat613.cpp et EchosWorld613.cpp. L'installateur verifie les copies, deplace Intermediate\Build avant compilation et avant restauration. Aucun changement au code gameplay de la 0.6.13a. Compilation UE/PowerShell Windows non testee.

**Complément : `CORRECTIF_0613b.txt`**

ECHOS 0.6.13b - correctif d'installation LNK1120  
Depuis la 0.6.12 restauree : fermer Unreal, extraire ce ZIP dans un nouveau dossier, lancer INSTALLER_ECHOS_0613.bat.  
Le journal precedent montre que les deux nouvelles unites de compilation EchosCombat613.cpp et EchosWorld613.cpp ne figurent pas dans les actions de compilation. Le cache UBT est reconstruit; son ancien contenu est conserve dans Saved/ECHOS_0613_LOGS_*.  
Aucune carte, aucun asset ni fichier SaveGames n'est remplace. Les caches peuvent etre volumineux et la recompilation plus longue. En cas d'echec, transmettre le nouveau journal.  
Le correctif 0.6.13a est inclus. Aucun changement aux fonctionnalites.

### 0.6.14 — Combat Refuge Interface Audio

**Archive :** `ECHOS_0.6.14_Combat_Refuge_Interface_Audio.zip`. Intégrité ZIP : OK. 15 fichiers. Empreinte SHA-256 : `4e38e5bb71037d3ad181c3d29ea0a5831f3dc93bd513c48a63eabcb5883edf61`.

**Écart des sources observé :** Echos613Rules.h (+1/−1); EchosCombat613.cpp (+6/−6); EchosEquipment.cpp (+14/−13); EchosMenu.cpp (+1/−1); EchosMode.cpp (+27/−23); EchosMode.h (+3/−2); EchosWorld613.cpp (+2/−0)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.14 - Combat, refuge, interface et audio  
Prerequis : 0.6.13b installee et compilee avec succes. Ne pas utiliser sur 0.6.12.

INSTALLATION  
1. Fermer Unreal Engine et le jeu. Extraire le ZIP dans un nouveau dossier sous D:\Games\Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0614.bat. Attendre le message COMPILATION ET INSTALLATION 0.6.14 REUSSIES.  
   Le programme verifie les empreintes SHA256 des sources, sauvegarde les fichiers remplaces et les sauvegardes de jeu,  
   reconstruit le cache UBT et restaure les anciennes sources si la compilation echoue.  
3. Toujours avec Unreal ferme, lancer REPARER_AUDIO_0614.bat. Confirmer O.  
   Le programme reprend les 3 WAV deja choisis, normalement dans  
   D:\Games\Mises_a_jour_ECHOS\ECHOS_0.6.13b_Correctif_LNK1120\AUDIO_A_IMPORTER  
   Aucun besoin de choisir a nouveau les sons. Les originaux et le dossier de la MAJ 0.6.13b restent intacts.  
   Les copies traitees sont conservees dans Saved\Audio0614_<date> (avec sauvegarde des anciens UAsset).  
   Si le dossier n'existe plus, refaire la selection audio 0613b ou fournir le chemin des 3 WAV choisis.  
4. Lancer JOUER_ECHOS_0614.bat dans le dossier ECHOS_UE5. Choisir 1 Moyen.

MODIFICATIONS  
- IK : orientation de la paume a partir de deux axes de la main, prise au centre de la paume plutot qu'au poignet,  
  coude moins tendu, position de soutien sous le garde-main. Applique au joueur et aux ennemis.  
  Les points de prise sont encore estimes d'apres les dimensions du mesh Fab; aucun acces au mesh reel dans cet environnement.  
- HUD : niveau place 5 px a gauche de la barre, valeurs de PV centrees a 3 px au-dessus, barre de boss agrandie,  
  contour noir sur les textes, XP centre selon la largeur et hauteur mesurees du texte, degats affiches avec 2 decimales.  
- Inventaire : icones d'armures et du sac centrees; seules les anciennes gemmes/bonus sans emplacement sont listees dans  
  BONUS EQUIPES. Les armures ne s'affichent que dans leur emplacement mais contribuent toujours aux statistiques.  
- Refuge : les ennemis restent charges a portee meme lorsque le joueur est en securite. Pas de poursuite ni de tir en zone sure,  
  ni de degats residuels/poison; ils ne franchissent pas la limite. Moitie des cellules proches du refuge et limite locale de 14.  
  Rayon d'activation ancien monde 85 m; dechargement 90 m. Le terrain et les regles de zone sure d'origine sont conserves.  
- Zone de soin : disque vert avec croix, a 6,5 m a l'est du point de retour (X=650 cm, Y=0), rayon 2,6 m.  
  Soin de 10 PV/s tant que le joueur se trouve dans la zone, sans depasser les PV max. Regeneration de base 0;  
  les gains de regeneration deja acquis restent acquis. Pas d'entrainement de regen si elle vaut zero.  
- Armure fixe : max(0, degats - armure effective), avec perforation qui diminue l'armure effective et barriere appliquee ensuite.  
  Exemple : 10 degats, 1 armure, 0 perforation, 0 barriere = 9 PV perdus. Les valeurs d'armure deja acquises restent identiques.  
  Ce changement concerne les deux camps et peut modifier fortement l'equilibrage.  
- Degats sortants : affichage de la valeur calculee apres protections, avant limitation aux PV restants;  
  le drain de vie reste calcule sur les PV effectivement retires.  
- Deux nouvelles icones vectorielles, distinctes : vitesse (chevrons) et esquive (trajectoire en zigzag).  
- Audio : verification touche de tir relachee, desactivation boucle SoundWave, limite de duree des sons de combat,  
  arret sons ennemis au refuge. Le reparateur decoupe un premier transitoire estime et convertit a 48 kHz PCM 16 bits,  
  mono pour ennemi. Pas de hitmarker de secours non souhaite. Les sons peuvent necessiter un ajustement de decoupe a l'oreille.

TESTS EN JEU A FAIRE  
A. Lancer une nouvelle partie de test (ne pas ecraser la sauvegarde principale), verifier regen 0, zone soin +10 PV/s.  
B. Observer les ennemis depuis la limite du refuge : visibles, inactifs, pas de coups recus. Sortir puis rentrer.  
C. Tirer une fois, relacher, attendre 10 s : aucun tir repete. Tester egalement apres pause et retour refuge.  
D. Verifier la prise des deux mains de profil, de face, en visee horizontale/haute/basse et en mouvement.  
E. Verifier HUD XP et PV sur ennemis normaux et boss; equipe/desequipe un torse et verifie les bonus.  
F. Verifier armure fixe et les degats sur un ennemi presque mort, puis sauvegarde/chargement et FPS.

VALIDATION : tests C++ autonomes de formules reussis, conversion WAV synthetique 192 kHz 24 bits stereo -> 48 kHz 16 bits mono reussie,  
controle SHA256 ancien/nouveau et delimitateurs C++ reussi. Unreal/Windows non disponibles ici : compilation, visuel, audio reel et FPS  
restent a valider. L'installation audio est separee, avec sauvegarde/restauration. Aucun son original de Sonniss n'est livre dans le ZIP.



### 0.6.15 — Refuge Exploration Loot

**Archive :** `ECHOS_0.6.15_Refuge_Exploration_Loot.zip`. Intégrité ZIP : OK. 13 fichiers. Empreinte SHA-256 : `afb175e20b113f0e9bd3ec62c9c106baec3e4a3d0fd8c05ac83ee399f1b4317f`.

**Écart des sources observé :** Echos613Rules.h (+16/−1); EchosCombat613.cpp (+5/−4); EchosEquipment.cpp (+26/−11); EchosMenu.cpp (+1/−1); EchosMode.cpp (+39/−40); EchosMode.h (+9/−4); EchosWorld613.cpp (+36/−10)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.15 — Refuge, exploration et loot  
Prerequis : 0.6.14 compilee et installee. Fermer Unreal et le jeu.  
1. Extraire dans D:\Games\Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0615.bat. Les sources et sauvegardes sont copiees avant modification; restauration des sources en cas d'echec.  
3. Si compilation OK, lancer JOUER_ECHOS_0615.bat dans ECHOS_UE5. Choisir 1 Moyen. Ne pas reimporter les sons.

- Pose: avance le point de prise vers l'avant, portee des bras 98% au lieu de 84%, arme 84 cm nominale (ajustement visuel de 10% maximum), valeurs de prise par defaut ajustees; recherche d une position compatible avec les deux bras et la crosse devant le torse. Reglages locaux de l'asset conserves. Pas de validation visuelle du mesh Fab ici.  
- Refuge: rayon 60 m autour du point de retour, zones sures originales conservees; marqueurs de bordure. Tir, impulsion et degats directs bloques depuis le refuge. Les effets poison/givre sont annules a l'entree.  
- Soin: rayon 5,2 m, centre au point de retour, 10 PV/s. Batiments sur un anneau de 35 m.  
- 35 symboles originaux dans un atlas 1024x640, tailles 128x128, sans remplacement de l'ancien atlas.  
- Carte: noir pour les zones inconnues, base visible; rayon de decouverte ~35 m, grille logique 5 m, sauvegarde par profondeur. Les zones visitees avant cette MAJ ne sont pas reconstructibles. Carte schematique, pas un rendu satellite.  
- Loot: base 20% normal, 50% boss. Raretes conditionnelles: seuils 1, 10, 1000, 100000, 1000000, prob. d'obtenir au moins cette rarete = min(100%,0.1%*chance/seuil) une fois le seuil atteint, 0 avant. Difference des probabilites cumulatives = probabilite exacte de chaque rarete. Boss chance x1000. Les choix de niveau ne changent pas.  
- Taux de drop normal: +1 point/100 chance jusqu'a 25%, +0.1 jusqu'a 50%, +0.01 jusqu'a 75%, +0.001 jusqu'a 100%. Boss 10x plus lent, depart 50%.  
- Boss: PV, degats et regeneration de base x100; vitesse/cadence/armure non multipliees pour conserver le combat possible. Arene 120 m de diametre, population normale exclue; anciens boss espaces. Statistiques volees aux boss selon regles existantes. Equilibrage a tester.  
- Pas de modification des sons ni des assets Fab.

Tests autonomes: voir TESTS/rules_test.cpp. Compilation et validation dans Unreal Windows non effectuees ici.



### 0.6.15 — pictogrammes provisoires — Refuge Exploration Loot Icones Provisoires

**Archive :** `ECHOS_0.6.15_Refuge_Exploration_Loot_Icones_Provisoires.zip`. Intégrité ZIP : OK. 15 fichiers. Empreinte SHA-256 : `e0395aaba735a1187499b0616c816af5d3213add6918c31a156e60ea85117c13`.

**Écart des sources observé :** aucun nouveau contenu source identifié par comparaison des chemins PATCH/ disponibles.

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.15 — Refuge, exploration et loot  
Prerequis : 0.6.14 compilee et installee. Fermer Unreal et le jeu.  
1. Extraire dans D:\Games\Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0615.bat. Les sources et sauvegardes sont copiees avant modification; restauration des sources en cas d'echec.  
3. Si compilation OK, lancer JOUER_ECHOS_0615.bat dans ECHOS_UE5. Choisir 1 Moyen. Ne pas reimporter les sons.

- Pose: avance le point de prise vers l'avant, portee des bras 98% au lieu de 84%, arme 84 cm nominale (ajustement visuel de 10% maximum), valeurs de prise par defaut ajustees; recherche d une position compatible avec les deux bras et la crosse devant le torse. Reglages locaux de l'asset conserves. Pas de validation visuelle du mesh Fab ici.  
- Refuge: rayon 60 m autour du point de retour, zones sures originales conservees; marqueurs de bordure. Tir, impulsion et degats directs bloques depuis le refuge. Les effets poison/givre sont annules a l'entree.  
- Soin: rayon 5,2 m, centre au point de retour, 10 PV/s. Batiments sur un anneau de 35 m.  
- 35 pictogrammes provisoires blancs sur fond transparent, atlas 1024x640, cellules 128x128. Remplace les icones decoratives de la 0.6.15. Voir CREDITS_ICONES_PROVISOIRES.txt.  
- Carte: noir pour les zones inconnues, base visible; rayon de decouverte ~35 m, grille logique 5 m, sauvegarde par profondeur. Les zones visitees avant cette MAJ ne sont pas reconstructibles. Carte schematique, pas un rendu satellite.  
- Loot: base 20% normal, 50% boss. Raretes conditionnelles: seuils 1, 10, 1000, 100000, 1000000, prob. d'obtenir au moins cette rarete = min(100%,0.1%*chance/seuil) une fois le seuil atteint, 0 avant. Difference des probabilites cumulatives = probabilite exacte de chaque rarete. Boss chance x1000. Les choix de niveau ne changent pas.  
- Taux de drop normal: +1 point/100 chance jusqu'a 25%, +0.1 jusqu'a 50%, +0.01 jusqu'a 75%, +0.001 jusqu'a 100%. Boss 10x plus lent, depart 50%.  
- Boss: PV, degats et regeneration de base x100; vitesse/cadence/armure non multipliees pour conserver le combat possible. Arene 120 m de diametre, population normale exclue; anciens boss espaces. Statistiques volees aux boss selon regles existantes. Equilibrage a tester.  
- Pas de modification des sons ni des assets Fab.

Tests autonomes: voir TESTS/rules_test.cpp. Compilation et validation dans Unreal Windows non effectuees ici.



### 0.6.16 — Combat Carte Bouclier Progression

**Archive :** `ECHOS_0.6.16_Combat_Carte_Bouclier_Progression.zip`. Intégrité ZIP : OK. 14 fichiers. Empreinte SHA-256 : `bf42eb7411ea828725ed4719cecff1ec2b2ea5ebd2beedbd5ade9c560168b46f`.

**Écart des sources observé :** Echos613Rules.h (+5/−1); EchosCombat613.cpp (+13/−12); EchosMenu.cpp (+10/−10); EchosMode.cpp (+80/−57); EchosMode.h (+12/−4); EchosWorld613.cpp (+3/−3)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.16 - Navigation, combat, progression  
Base requise: 0.6.15 (icones provisoires ou premiere archive, memes sources).  
Fermer Unreal et jeu. Lancer INSTALLER_ECHOS_0616.bat. En cas de succes lancer JOUER_ECHOS_0616.bat dans le projet. Aucun import audio requis.

Carte: clic gauche maintenu/glisser, WASD ou ZQSD et fleches, molette pour zoom, Recentrer. Nord +Y, est -X; la fleche utilise la direction de la camera. Brouillard conserve.  
Inventaire plein: avertissement centre, objet conserve au sol.  
Menus: survol et clic, y compris portails anciens; champ numerique du limitateur: cliquer, saisir chiffres, virgule ou point, Entree; Echap annule, Reset supprime le plafond. F5 sauvegarde les plafonds. Les valeurs sources restent intactes; certains plafonds/minima physiques existants restent en vigueur (PV minimum 1, caps esquive/critique, cadence physique et projectiles).  
Bouclier: nouvelle statistique, initiale 0, gains de niveau et certains equipements, certains ennemis et boss. Recharge apres 5 s sans degats, 10% max/s. Degats apres armure et Barriere consommes par bouclier avant les PV; poison, echo, ronce inclus. Ronce fixe = normale + 2x ancestrale, moins armure adverse, sans recursion. Vol de vie fixe par coup direct = normale + 2x ancestrale, plafonne aux PV max. Pas de soin par tick poison ni chaine secondaire.  
Vol: premiere victoire 25%, suivantes 1%; vitesse divisee par 100 dans les deux cas. Anciens gains non modifies. Le tableau des probabilites de butin 0.6.15 est conserve.  
Visibilite: boss prioritaires charges jusqu'a 260m, sortie a 290m, alerte a 200m de la limite; ennemis normaux jusqu'a 160m sous reserve de budget et du decor. Affichage de barre normale jusqu'a 110m (ligne de vue). Moyen 70% et 45 FPS par defaut, menus plafonnes a 30 FPS, animation distante moins frequente, streaming terrain espace. Profils superieurs conserves. Les reglages deja enregistres peuvent etre personnalises.  
Sauvegardes: nouvelle statistique ajoutee, migration par type des anciens tableaux d'heritage; anciens gains et exploration conserves en principe. Sauvegarde de secours par installateur. Ne pas ecraser votre sauvegarde avant verification.

Tests: formules C++ autonomes uniquement; compilation Unreal, interactions souris, migrations et FPS a tester sur PC. Aucun changement de pose des mains dans cette version. Le code original EchosWorld et les assets Fab ne sont pas inclus dans les archives, limites de streaming terrain non modifiees.



### 0.6.16a — Correctif C1083

**Archive :** `ECHOS_0.6.16a_Correctif_C1083.zip`. Intégrité ZIP : OK. 14 fichiers. Empreinte SHA-256 : `32afe731f394729184b90097ad11b80d9e1619167b75e744a03a9c9ba073defa`.

**Écart des sources observé :** EchosMode.cpp (+14/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

Correctif 0.6.16a : suppression de la dependance Misc/LexFromString.h (C1083). Validation de la saisie decimale et conversion avec FCString::Atod (Misc/CString.h). Le numero en jeu et les noms des lanceurs restent 0.6.16.

ECHOS 0.6.16 - Navigation, combat, progression  
Base requise: 0.6.15 (icones provisoires ou premiere archive, memes sources).  
Fermer Unreal et jeu. Lancer INSTALLER_ECHOS_0616.bat. En cas de succes lancer JOUER_ECHOS_0616.bat dans le projet. Aucun import audio requis.

Carte: clic gauche maintenu/glisser, WASD ou ZQSD et fleches, molette pour zoom, Recentrer. Nord +Y, est -X; la fleche utilise la direction de la camera. Brouillard conserve.  
Inventaire plein: avertissement centre, objet conserve au sol.  
Menus: survol et clic, y compris portails anciens; champ numerique du limitateur: cliquer, saisir chiffres, virgule ou point, Entree; Echap annule, Reset supprime le plafond. F5 sauvegarde les plafonds. Les valeurs sources restent intactes; certains plafonds/minima physiques existants restent en vigueur (PV minimum 1, caps esquive/critique, cadence physique et projectiles).  
Bouclier: nouvelle statistique, initiale 0, gains de niveau et certains equipements, certains ennemis et boss. Recharge apres 5 s sans degats, 10% max/s. Degats apres armure et Barriere consommes par bouclier avant les PV; poison, echo, ronce inclus. Ronce fixe = normale + 2x ancestrale, moins armure adverse, sans recursion. Vol de vie fixe par coup direct = normale + 2x ancestrale, plafonne aux PV max. Pas de soin par tick poison ni chaine secondaire.  
Vol: premiere victoire 25%, suivantes 1%; vitesse divisee par 100 dans les deux cas. Anciens gains non modifies. Le tableau des probabilites de butin 0.6.15 est conserve.  
Visibilite: boss prioritaires charges jusqu'a 260m, sortie a 290m, alerte a 200m de la limite; ennemis normaux jusqu'a 160m sous reserve de budget et du decor. Affichage de barre normale jusqu'a 110m (ligne de vue). Moyen 70% et 45 FPS par defaut, menus plafonnes a 30 FPS, animation distante moins frequente, streaming terrain espace. Profils superieurs conserves. Les reglages deja enregistres peuvent etre personnalises.  
Sauvegardes: nouvelle statistique ajoutee, migration par type des anciens tableaux d'heritage; anciens gains et exploration conserves en principe. Sauvegarde de secours par installateur. Ne pas ecraser votre sauvegarde avant verification.

Tests: formules C++ autonomes uniquement; compilation Unreal, interactions souris, migrations et FPS a tester sur PC. Aucun changement de pose des mains dans cette version. Le code original EchosWorld et les assets Fab ne sont pas inclus dans les archives, limites de streaming terrain non modifiees.



### 0.6.17 — Bestiaire Butin Equilibrage

**Archive :** `ECHOS_0.6.17_Bestiaire_Butin_Equilibrage.zip`. Intégrité ZIP : OK. 17 fichiers. Empreinte SHA-256 : `f3a286e052691dab750457da91dfe4609425fa52c8c9fe3730c4bf29a43de21f`.

**Écart des sources observé :** Echos613Rules.h (+6/−0); EchosCombat613.cpp (+6/−6); EchosEquipment.cpp (+7/−7); EchosMenu.cpp (+6/−6); EchosMode.cpp (+54/−39); EchosMode.h (+19/−7); EchosWorld613.cpp (+18/−7)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.17 - Bestiaire, butin, navigation et equilibrage  
Base: 0.6.16a fonctionnelle. Fermer Unreal et le jeu, lancer INSTALLER_ECHOS_0617.bat. L'installateur valide les SHA256, sauvegarde les sources et SaveGames, recompile et restaure en cas d'echec.  
Apres succes: JOUER_ECHOS_0617.bat (profil Moyen). Aucun import audio requis.  
TESTER_EQUILIBRAGE_0617.bat utilise le slot EchosBalance0617, independant du slot habituel EchosUE (F5/F9). Les reglages du jeu restent communs. Ne pas activer God Mode pour equilibrer.

Changements:  
- Bestiaire: 16 types, revele via DefeatedTypes; selection du type et de la profondeur par pas de 8. Les 30 valeurs correspondent aux attributs de spawn actuels, avec heritage du type, et non a la vie restante d'un acteur. Silhouettes provisoires. Les anciennes victoires sont conservees.  
- Indicateurs ennemis et loot non masques par les arbres (y compris autres obstacles); les collisions de tir ne changent pas. Loot a 110 m; creation AlwaysSpawn et conservation du loot legacy dans les sauvegardes.  
- NV dans XP, soin reel affiche vert sous degats, RawStat pour heritage a la mort, regeneration endurance 18/s au depart, zoom 100m a 12800m.  
- Fusils avec slot propre (6), meme modele Fab provisoire, rarete, niveau, bonus, recyclage. Armurerie continue a vendre des armures.  
- Premier boss vaincu par profondeur depuis cette MAJ: objet garanti. Ensuite probabilites de drop existantes (50% de base), raretes et chance inchangees. Si le spawn echoue, avertissement et premiere garantie non consommee.  
- Recompenses de boss calculees sur une reserve transferable bornee a deux fois le referentiel normal de niveau comparable pour les stats de combat, pas sur les PV/dmg amplifies. Les stats speciales propres au boss ont leur reserve. Les stats de base critiques et projectile ne sont pas des bonus volables. Les gains ordinaires sont bornes au referentiel natif pour eviter une boucle mort/heritage/farm. Taux 25% puis 1% conserves, vitesse /100. Ennemis ordinaires PV et degats x(1+0.12*(profondeur-1)). Les acquis precedents ne sont pas modifies.  
- Expeditions: deux portails aleatoires stables, hors arene. Carte originale: recherche de deux emplacements de meme profondeur hors arene a la premiere visite, positions enregistrees. Si la recherche echoue, journal d'avertissement, pas de garantie de deux. Portails legacy dangereux bloques a l'interaction et au voyage, mais leurs modeles d'origine restent en place.

LIMITES: La source EchosWorld.cpp du terrain original manque. Les rayures et UV du terrain legacy, et la suppression physique de ses portails dangereux, ne sont pas corrigees. Executer EXPORTER_SOURCES_TERRAIN.bat et transmettre le ZIP cree pour diagnostic. La pose des mains n'est pas modifiee. Compilation Unreal et verification en jeu non effectuees ici. Tests C++ autonomes des regles executes; les integrations UE restent a tester.



### 0.6.17a — Correctif Textures Terrain

**Archive :** `ECHOS_0.6.17a_Correctif_Textures_Terrain.zip`. Intégrité ZIP : OK. 5 fichiers. Empreinte SHA-256 : `8d141a41b854f5b6b291a7e7d930ee26a22b9f1d959dd8cec37d3ca82e68247e`.

**Écart des sources observé :** EchosWorld.cpp (+167/−0)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.17a - Correctif textures du terrain original  
Prerequis: 0.6.17 installee (sources conformes a l'export du 04.12.2026).  
Fermer Unreal et ECHOS. Lancer INSTALLER_TERRAIN_0617a.bat.  
Apres compilation reussie, lancer le lanceur habituel JOUER_ECHOS_0617.bat  
ou TESTER_EQUILIBRAGE_0617.bat. Le menu indique toujours 0.6.17.

Seul EchosWorld.cpp est remplace. Sauvegarde et restauration en cas d'echec.  
Les UV du sol proche et de l'horizon sont calculees localement par tuile,  
avec conservation de la phase entiere de repetition de la texture (220 cm).  
Le relief, les positions des arbres, les collisions et les portails ne changent pas.  
Aucun asset Fab, son ou fichier de sauvegarde n'est remplace.

Diagnostic: les UV globales atteignent plusieurs milliers; la conversion en  
float16 peut rendre identiques deux UV de sommets voisins, expliquant les bandes.  
Le test autonome simule ce cas et controle les nouvelles UV jusqu'a 10000 profondeurs.  
Les materiaux .uasset et Unreal Engine ne sont pas disponibles ici: la correction  
visuelle et les raccords de textures doivent etre verifies en jeu. Une texture  
utilisant un autre mode de repetition peut necessiter un ajustement de materiau.  
Tester aux profondeurs 6, 11, 12 et 19, en regardant le sol et les raccords.  
Ne pas reinstaller la 0.6.17 apres ce correctif sauf instruction contraire.



### 0.6.18 — Raretes Marchand Chronometre

**Archive :** `ECHOS_0.6.18_Raretes_Marchand_Chronometre.zip`. Intégrité ZIP : OK. 17 fichiers. Empreinte SHA-256 : `d29c7b0ad09bf8cd0becd90cb73d0f01bc41f595132f2c1da2bc7d7fa6730feb`.

**Écart des sources observé :** Echos613Rules.h (+14/−0); EchosCombat613.cpp (+4/−4); EchosMenu.cpp (+2/−2); EchosMode.cpp (+23/−19); EchosMode.h (+23/−6); EchosWorld613.cpp (+37/−9)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.18 - Raretes des ennemis, marchand et chronometre

Base attendue: 0.6.17 ou 0.6.17a. Le correctif UV 0.6.17a est inclus.  
Fermer Unreal et le jeu, extraire, lancer INSTALLER_ECHOS_0618.bat.  
Si succes, lancer JOUER_ECHOS_0618.bat ou TESTER_EQUILIBRAGE_0618.bat depuis le dossier du projet.  
Le lanceur test utilise une NOUVELLE sauvegarde EchosBalance0618, les anciennes sont conservees.  
F5 sauvegarde; F9 charge. Pas d'import audio. Si erreur, envoyer le journal.

- Degats infliges rouges, sans signe moins. Soins verts inchanges.  
- Chronometre de session depuis BeginPlay (temps reel, menus compris, remise a zero au relancement).  
- Endurance conserve l'icone batterie; regeneration = fleches circulaires et eclair.  
- Raretés normales: gris, vert, bleu, violet, orange, rose/rouge. Multiplicateur 1.5^rang; placement stable par cellule, repartition de six categories. Reapparition 15, 30, 45, 60, 75, 90 s. Boss 30 s.  
- Base normale profondeur 1: 42 PV, 4 degats, 2 armure. x100 a chaque profondeur, a la place de l'ancien facteur de niveau. Boss conservent leur puissance relative de base et suivent x100. Les stats speciales restent propres au biome. Les valeurs de reference projectiles 1 et critique 150% ne sont pas multipliees; les plafonds physiques/chances et limite numerique 1e120 existants sont conserves. Saturation des valeurs aux tres grandes profondeurs. Les gains des boss restent bases sur une reserve normale de la meme profondeur, pas sur la puissance de combat brute. Les gains normaux restent 25% premiere victoire par type et rarete, 1% ensuite; vitesse divisee par 100.  
- Bestiaire: boutons < et > pour changer rarete; 48 types normaux + 8 boss. Les anciens types communs et boss gardent leurs IDs. Les statistiques heritees des anciens types sont preservees.  
- B: ouvrir un batiment pour afficher les 6 onglets. Les autres batiments gardent leurs fonctions. Marchand: 30 stats affichees, seules les stats brutes >0 sont achetables. 5 offres aleatoires de stats acquises (soumises aux pertes a la mort), payees en or. Gain = pas de stat * 2.2^rarete * alea .85..1.15; prix = ceil(25*gain*(rang+1)). Raretés de stock provisoires: 48%, 27%, 15%, 7%, 2.5%, .5%. Aucune rotation au temps; renouvellement apres 5 achats ou 1 diamant. Les offres et achats sont sauvegardes via F5. Si une stat possedee est perdue, l'offre est verrouillee jusqu'a recuperation de la stat ou rafraichissement. Stock anterieur d'objets remplace une fois au chargement. 1 diamant tous les 100 kills, boss inclus, compteur a partir de cette version. Aucune attribution retroactive.  
- La progression x100 peut etre beaucoup trop difficile; aucune promesse d'equilibre. Tester une partie neuve. Compilation et rendu materiaux sur le vrai moteur a confirmer. Tests autonomes C++ uniquement, pas de compilation Unreal ici.



### 0.6.19 — Raretes Fontaine Sanctuaire

**Archive :** `ECHOS_0.6.19_Raretes_Fontaine_Sanctuaire.zip`. Intégrité ZIP : OK. 18 fichiers. Empreinte SHA-256 : `01291ad7ef51338ae43bf7d3587dd859abdf70dc8854fa7adeda46b49312e223`.

**Écart des sources observé :** Echos613Rules.h (+10/−0); EchosCombat613.cpp (+2/−2); EchosMenu.cpp (+1/−1); EchosMode.cpp (+9/−8); EchosMode.h (+4/−1); EchosWorld613.cpp (+43/−16)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.19 - Raretes, fontaine, sanctuaire  
Prerequis : 0.6.18 installee et compilee. Fermer Unreal et le jeu.  
1. Extraire le ZIP dans Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0619.bat. Compilation puis creation du materiau de rarete via Python Unreal. En cas d'echec, restauration automatique des sources et recompilation de secours.  
3. Lancer JOUER_ECHOS_0619.bat depuis le dossier du jeu. TESTER_EQUILIBRAGE_0619.bat utilise une nouvelle sauvegarde de test (EchosBalance0619).

- Texte ennemis normaux : NV. seul, blanc. PV et boss inchanges. Couleur du corps avec nouveau materiau compatible skeletal mesh. Palette de loot, commun gris. Rendu reel a verifier.  
- Six bandes de progression : dans monde legacy, distance radiale vers la prochaine profondeur; dans cartes procedurales, axe du portail entree vers sortie. Les raretes et temps de respawn restent x1.5 / 15 a 90 s. Or multiplie par x1.5 par rarete (boss inchange). Les boss et les portails ne sont pas modifies.  
- Fontaine : niveau 0, aucun soin ni disque. Achat 10 or -> 10 PV/s; ensuite 100, 200, 300... or, +5 PV/s a chaque achat. Rayon 5,2 m, ancien centre conserve. Meme les anciennes sauvegardes commencent avec fontaine non construite.  
- Sanctuaire : construction 100 or comme avant, puis 30 ameliorations distinctes, chacune a partir de 20 or puis +10 or par achat de cette stat; gain fixe de la valeur Step613 existante; achat permanent (BaseGains), plafond esquive 75%, critique 100%. Toutes les stats sont accessibles, meme a zero. Anciennes stats et gains refuge conserves; niveaux de ces nouveaux achats initialises a zero. Affichage brut avant/apres, sans limite personnelle. La forge et le marchand ne changent pas.  
- Les fichiers audio, atlas d'icones, terrain, Fab et sauvegardes sont conserves. Sauvegarder en jeu normalement (F5). Installer prend une copie des sauvegardes avant migration.  
- Tests autonomes : TESTS/rules_test.cpp. Compilation et materiau sous Unreal, interaction et rendu en jeu a verifier sur le PC.



### 0.6.20 — Lumiere Profondeurs Equipements

**Archive :** `ECHOS_0.6.20_Lumiere_Profondeurs_Equipements.zip`. Intégrité ZIP : OK. 18 fichiers. Empreinte SHA-256 : `1b8f95c93180587e2ab0fca2d7fc53d691ed2dce2e979db67d713d987552c1dd`.

**Écart des sources observé :** Echos613Rules.h (+9/−0); EchosCombat613.cpp (+7/−5); EchosMenu.cpp (+1/−1); EchosMode.cpp (+27/−21); EchosMode.h (+13/−1); EchosWorld.cpp (+3/−2); EchosWorld613.cpp (+34/−12)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.20 - Lumiere, securite des profondeurs, equipements et suffixes  
Prerequis : 0.6.19 installee et compilee. Fermer Unreal et le jeu.  
1. Extraire ce ZIP dans D:\Games\Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0620.bat. Verifie les SHA256, sauvegarde les sources et SaveGames, compile puis cree M_EnemyRarity0620 sans modifier le materiau 0619. Restauration automatique en cas d'echec.  
3. Lancer JOUER_ECHOS_0620.bat depuis le dossier du jeu. TESTER_EQUILIBRAGE_0620.bat utilise une sauvegarde de test distincte (EchosBalance0620). F5/F9 pour sauvegarder/charger.

- Lumiere : soleil existant x0.65, skylight 1.6 -> 0.85, lumiere de remplissage 3200 -> 650. Nouveau materiau de rarete plus sombre et sature, emission 0.12 -> 0.035. Mythique rouge dans les interfaces et sur les mannequins. Le rendu depend aussi de l'exposition de la carte; a confirmer en jeu.  
- Combat : les adversaires gardent leur profondeur d'apparition. Tirs, degats, deplacements et effets de combat ne peuvent plus engager le joueur depuis une autre profondeur. 3 s de transition sans combat (dans les deux sens), purge des effets hostiles a la transition. Avertissement 25 m avant la prochaine profondeur dans le monde radial. Delai initial des ennemis 2-3 s avant attaque a portee. Message de mort avec source si disponible. Peut encore etre attaque par un ennemi de la meme profondeur hors champ; le journal fourni ne contient pas la cause exacte de la mort precedente.  
- Nouveaux objets : 1 a 6 stats fixes, selon une liste ordonnee propre a chaque emplacement. Meme rarete, niveau et emplacement = memes valeurs fixes. 1 suffixe (commun/peu commun), 2 (rare/epique), 3 (legendaire/mythique). Chaque suffixe tire une rarete independante avec la meme distribution que les objets; la profondeur ajoute une chance de rarete (0 en P1, 10 en P2, 100 en P3, etc.). Le taux de drop reste inchange. Les boss conservent leur suffixe ancestral specifique sur le premier suffixe. Les suffixes peuvent partager une stat avec une ligne fixe, leurs bonus s'additionnent.  
- Armurerie (construction 150 or) : choisir un objet dans la liste, puis cliquer Ameliorer. Niveau +1, seules les lignes fixes augmentent (facteur de niveau 1+0.07*niveau); prix = 50*niveau*2^rarete. Les suffixes ne changent pas.  
- Forge (construction 200 or) : meme selection, +1 rang de forge, seuls les suffixes augmentent de 10% de leur valeur initiale par rang. Prix = 80*(rang+1)*2^rarete. Niveau et lignes fixes inchanges. Pas de relance de suffixes. Anciens achats permanents du refuge conserves. Les objets peuvent etre equipes ou dans le sac; ils ne quittent pas l'inventaire. Selection par clic, pas de glisser-deposer. Le fusil initial virtuel n'est pas un objet ameliorable; les fusils obtenus en loot le sont.  
- Migration : les objets anciens conservent leurs valeurs, deviennent des lignes fixes historiques sans suffixes. Ils sont ameliorables a l'armurerie mais pas a la forge. Nouveaux objets uniquement avec suffixes. Aucune suppression des sauvegardes, Fab, audio, atlas, fontaine ou sanctuaire.  
- Tests autonomes : TESTS/rules_test.cpp compile avec g++ C++17. Unreal 5.8, UHT, materiau, interaction et migration reelle non testes ici. Envoyer le journal si erreur, et les captures de la frontiere et des ateliers si compilation OK.



### 0.6.21 — Inventaire Comparaison Recyclage

**Archive :** `ECHOS_0.6.21_Inventaire_Comparaison_Recyclage.zip`. Intégrité ZIP : OK. 17 fichiers. Empreinte SHA-256 : `d4da5899c2137ea60cddc67e9c749c29e6ab180a76d28531202dfaca8c544c5e`.

**Écart des sources observé :** Echos613Rules.h (+11/−0); EchosEquipment.cpp (+7/−1); EchosMenu.cpp (+1/−1); EchosMode.cpp (+30/−11); EchosWorld613.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.21 - Inventaire : comparaison, suffixes et recyclage  
Prerequis : 0.6.20 installee et compilee. Fermer Unreal et le jeu.  
1. Extraire dans D:\Games\Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0621.bat. Validation SHA256 de la base 0.6.20, sauvegarde des sources et SaveGames, compilation et restauration automatique en cas d'echec.  
3. Lancer JOUER_ECHOS_0621.bat depuis le dossier du jeu. TESTER_EQUILIBRAGE_0621.bat reprend la sauvegarde de test EchosBalance0620 (pas de remise a zero). F5/F9 restent disponibles.

- Comparaison dans le panneau gauche : gains verts, pertes rouges, valeurs identiques grises. Somme des lignes fixes et des suffixes, y compris les stats qui disparaitraient en remplacant l'objet equipe du meme emplacement. Objet deja equipe : effet d'un desequipement. Emplacement vide : comparaison avec zero bonus d'objet. Les valeurs sont les variations brutes de bonus, avant les limites personnelles et les caps mecaniques. Le fusil de depart virtuel n'a pas de bonus d'objet. Le panneau droit conserve la liste des lignes fixes et des suffixes. Les anciens bonus equipes restent visibles en bas a gauche.  
- Barre de couleur verticale a gauche de chaque suffixe et nom de sa rarete. Les couleurs sont celles de la rarete du suffixe lui-meme, independamment de la rarete de l'objet.  
- Recycler selectionne l'objet suivant non equipe, sinon le precedent. Sac vide : aucune selection. Le fusil de depart virtuel et les objets equipes ne sont jamais selectionnes automatiquement pour le recyclage. Un clic recycle uniquement un objet.  
- Pas de modification du calcul des stats, de la generation des objets, des prix, des materiaux, de l'audio ni du format de sauvegarde (RulesVersion=620 conserve). L'archive contient les sources 0.6.20 inchangees pour reference, l'installateur ne copie que les fichiers modifies/nouveaux.  
- Tests autonomes : g++ -std=c++17 -O2 TESTS/rules_test.cpp. Formules de comparaison et selection apres recyclage testees, ainsi que les tests des versions precedentes. Compilation Unreal 5.8 et rendu du HUD a confirmer sur le PC.



### 0.6.22 — Menu Carte Combat

**Archive :** `ECHOS_0.6.22_Menu_Carte_Combat.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `7fc576402ec5fb13453c30d8e692bdcbafc4f1b20b25ac38c0e545f426be418b`.

**Écart des sources observé :** Echos613Rules.h (+5/−1); EchosCombat613.cpp (+7/−7); EchosEquipment.cpp (+20/−8); EchosMenu.cpp (+19/−9); EchosMode.cpp (+45/−30); EchosMode.h (+19/−3); EchosWorld.cpp (+1/−1); EchosWorld613.cpp (+28/−7)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.22 - Nouvelle partie, carte et combat  
Installer sur 0.6.21 uniquement. Fermer Unreal Engine. Lancer INSTALLER_ECHOS_0622.bat, puis JOUER_ECHOS_0622.bat.  
Nouvelle sauvegarde EchosCampaign0622 (test: EchosBalance0622). Les anciens slots restent intacts. Continuer apparait apres une sauvegarde. Nouvelle partie remplace uniquement le slot 0622 apres confirmation. Autosave toutes les 60 secondes et a la sortie normale. Les choix de niveau en cours sont enregistres.  
Les portails de profondeur utilisent le terrain continu, pas les anciennes cartes de test. Aucune nouvelle carte primitive n'est ouverte par le menu.  
Vie 32, degats 5, cadence 0.85/s, vitesse 4.5 m/s, endurance 60. Or bonus 0, +1 par amelioration au sanctuaire, bonus par kill.  
Boss: 300 secondes pendant que le jeu est ouvert (meme carte ouverte), arene toujours dessinee a proximite, timer carte si exploree.  
Menu de demarrage: image provisoire issue d'une capture du jeu. Statistiques: resume de la sauvegarde 0622.  
Les formules C++ autonomes sont testables avec TESTS/rules_test.cpp. Compilation Unreal, pose des mains, collisions, rendu et sauvegarde en jeu non testes dans cet environnement.



### 0.6.22a — Correctif C4456

**Archive :** `ECHOS_0.6.22a_Correctif_C4456.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `e34d9d093148450abfc9335b31885899c82870e3bfb168b6a05327e1f123aac3`.

**Écart des sources observé :** EchosEquipment.cpp (+2/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.22a - Correctif C4456  
Variable locale Along renommee FingerDirection dans la pose des doigts. Aucun changement de calcul.  
Archive complete pour 0.6.21 restauree. Les noms des lanceurs et la version affichee en jeu restent 0.6.22.

ECHOS 0.6.22 - Nouvelle partie, carte et combat  
Installer sur 0.6.21 uniquement. Fermer Unreal Engine. Lancer INSTALLER_ECHOS_0622.bat, puis JOUER_ECHOS_0622.bat.  
Nouvelle sauvegarde EchosCampaign0622 (test: EchosBalance0622). Les anciens slots restent intacts. Continuer apparait apres une sauvegarde. Nouvelle partie remplace uniquement le slot 0622 apres confirmation. Autosave toutes les 60 secondes et a la sortie normale. Les choix de niveau en cours sont enregistres.  
Les portails de profondeur utilisent le terrain continu, pas les anciennes cartes de test. Aucune nouvelle carte primitive n'est ouverte par le menu.  
Vie 32, degats 5, cadence 0.85/s, vitesse 4.5 m/s, endurance 60. Or bonus 0, +1 par amelioration au sanctuaire, bonus par kill.  
Boss: 300 secondes pendant que le jeu est ouvert (meme carte ouverte), arene toujours dessinee a proximite, timer carte si exploree.  
Menu de demarrage: image provisoire issue d'une capture du jeu. Statistiques: resume de la sauvegarde 0622.  
Les formules C++ autonomes sont testables avec TESTS/rules_test.cpp. Compilation Unreal, pose des mains, collisions, rendu et sauvegarde en jeu non testes dans cet environnement.



### 0.6.23 — Pas Visibilite PV

**Archive :** `ECHOS_0.6.23_Pas_Visibilite_PV.zip`. Intégrité ZIP : OK. 21 fichiers. Empreinte SHA-256 : `20e99fdd0389d99edb7785d77d0c24370e294b04d5cde66c4253b79d55a0ea5b`.

**Écart des sources observé :** Echos613Rules.h (+7/−0); EchosCombat613.cpp (+9/−3); EchosMenu.cpp (+3/−3); EchosMode.cpp (+28/−13); EchosMode.h (+5/−0); EchosWorld613.cpp (+2/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.23 - Pas, visibilite et persistance des PV  
Prerequis : 0.6.22a installee et compilee. Fermer le jeu et Unreal.  
Lancer INSTALLER_ECHOS_0623.bat puis JOUER_ECHOS_0623.bat (profil 1 Moyen).  
Le lanceur TESTER_EQUILIBRAGE_0623.bat conserve le slot de test de 0622.  
Les slots EchosCampaign0622 et EchosBalance0622 restent compatibles et ne sont pas effaces.  
Regeneration de base : 0.5 PV/s, y compris dans une partie existante (hors limite personnelle).  
Pas : contact des os ball_l/r ou foot_l/r, uniquement au sol, avec hysteresis et anti-double declenchement. Pas de minuterie periodique. Les assets audio restent inchanges.  
HUD : taille proche (jusqu'a 10m) = 2/3 de l'ancienne ; taille decroissante jusqu'a 40% de l'ancienne a la distance maximale. Petit indicateur de rarete ; teintes ennemies renforcees sans changement du materiau asset.  
PV ennemis : suppression du soin gratuit de boss hors arene. Les PV blesses sont conserves par cellule lors du dechargement, du retour au refuge, des portails et de la sauvegarde. Les ennemis charges recuperent selon leur propre regen ou vol de vie. Les PV des ennemis decharges restent figes. Mort du joueur : remise a zero des blessures memorisees. Un ennemi tue reapparait normalement avec ses PV complets selon le delai existant. Les blessures anterieures a cette MAJ ne peuvent pas etre reconstituees.  
Tests : regles C++ autonomes, pas de compilation Unreal ni de verification visuelle/audio sur cette machine.



### 0.6.24 — Butin Sanctuaire Portails

**Archive :** `ECHOS_0.6.24_Butin_Sanctuaire_Portails.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `678d77c7282d5de8abc68761c7e93f0b6c2a5d4a9c68c27aae354e1d9d5e4dc7`.

**Écart des sources observé :** Echos613Rules.h (+13/−4); EchosCombat613.cpp (+5/−4); EchosMenu.cpp (+3/−3); EchosMode.cpp (+9/−9); EchosMode.h (+2/−0); EchosWorld.cpp (+1/−1); EchosWorld613.cpp (+17/−12)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.24 - Butin, sanctuaire et portails  
Prerequis : 0.6.23 installee et compilee. Fermer le jeu et Unreal.  
Lancer INSTALLER_ECHOS_0624.bat puis JOUER_ECHOS_0624.bat (profil 1 Moyen).  
Les slots EchosCampaign0622 et EchosBalance0622 restent compatibles. Sauvegarde avant installation.  
Portails : uniquement le portail d'expedition du refuge pour profondeur 1. Les anciennes arches sont retirees; deux portails proceduraux restent recherches pour les profondeurs suivantes.  
Butin normal : 1% initial, anciens paliers de chance conserves. Boss 50% et premiere victoire garantie par profondeur inchanges. Nouveaux objets : x3 et x2.5 par rarete, pour stats fixes et suffixes. Les anciens objets gardent leurs valeurs. Niveaux et rangs de forge inchanges.  
Boss vivant hors arene : 15% des PV max par seconde au minimum, regen native pendant le combat. Le temps de partie hors chargement est comptabilise pour les boss blesses memorises par cette version. Pas de soin hors ligne. Les mobs normaux restent inchanges. Boss mort : 300s de reapparition.  
Sanctuaire : construction 100 or, puis niveau de batiment 200 x niveau actuel au carre. Deux stats debloquees par niveau (derniere au NV16); une amelioration par stat par niveau depuis son deblocage. Les anciens achats sont conserves mais peuvent depasser la nouvelle limite jusqu'a amelioration du batiment. Prix selon stat, +50% du prix initial par achat, gain au moins 1 (sauf dernier gain limite par plafond). Pas de changement au marchand ni aux autres sources de stats.  
Tests : regles C++ autonomes; compilation Unreal, execution de l'installateur Windows et rendu en jeu restent a verifier.



### 0.6.25 — Marchand Statistiques IA

**Archive :** `ECHOS_0.6.25_Marchand_Statistiques_IA.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `bc00eb3231d38b2949b109767f135924cd66932f34bc2978839c0bbc2587460d`.

**Écart des sources observé :** Echos613Rules.h (+22/−9); EchosCombat613.cpp (+4/−3); EchosMenu.cpp (+3/−3); EchosMode.cpp (+50/−34); EchosMode.h (+4/−4); EchosWorld613.cpp (+22/−19)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.25 - Marchand, statistiques et IA  
Prerequis : 0.6.24 installee et compilee. Fermer le jeu et Unreal.  
Lancer INSTALLER_ECHOS_0625.bat puis JOUER_ECHOS_0625.bat (profil 1 Moyen).  
Sauvegarde : les parties 0622-0624 sont lues (31 stats), puis sauvegardees au format 625 (32 stats). L'installateur copie les sauvegardes avant installation. Ne pas repasser a une ancienne version sans restaurer cette copie. Les gains et achats passes sont conserves. Le stock marchand est regenere une seule fois au chargement d'une sauvegarde ancienne; les anciens achats restent acquis.  
Sanctuaire : deux stats debloquees par niveau du batiment; chacune est ameliorable jusqu'au niveau du personnage. Les anciens achats au-dessus d'une limite sont conserves. XP est la 32e stat, debloquee au sanctuaire NV16, disponible dans les choix de niveau et les suffixes; bonus plat par elimination, initial 0.  
Chance de coup critique : 0% au depart comme avant, 100% max; chiffres critiques rouge vif, agrandis. Descriptions des 32 stats mises a jour.  
Ennemis : aggro naturel 55 m inchange, une touche reussie declenche l'aggro individuelle au-dela. Les limites de profondeur, refuge et arenes sont conservees. Detection de blocage 0.25 s, deplacements balayes et essais lateraux, reorientation si vue obstruee a courte distance. Evitement local, pas de navmesh complet. A tester en jeu.  
Marchand : stats possedees >0 uniquement lors du tirage. Les offres devenues non eligibles apres une perte de stats sont verrouillees. Minima 1 / 0.5 / 0.25 selon puissance, multiplicateurs 1, 10, 50, 250, 1250, 6250 avec variation +0 a +25%. Chances a chance zero : 85%, 11.5%, 2.9%, 0.52%, 0.075%, 0.005%; la chance augmente les probabilites de raretes superieures. Les plafonds mecaniques restent actifs. Prix par valeur normalisee, puissance et rarete. Construction conservee; premiere amelioration 1000 or, cout x1.6 ensuite; prix des offres -1% du prix courant par niveau (plancher 1 or). Aucun plafond d'achats lie au niveau du marchand. Stock fixe, renouvellement apres 5 achats ou 1 diamant. Liste de gauche retiree.  
Tests : TESTS/RESULTATS.txt contient les tests C++ autonomes. Compilation Unreal, migration reelle, rendu, IA et installateur Windows non testes ici.



### 0.6.26 — Aggro Incremental Cadence

**Archive :** `ECHOS_0.6.26_Aggro_Incremental_Cadence.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `07b7098a34ebfcd0f6e1688cc9ec3b45e9ad447757d02d6b9f83c66c5f939b77`.

**Écart des sources observé :** Echos613Rules.h (+10/−0); EchosCombat613.cpp (+14/−14); EchosMenu.cpp (+3/−3); EchosMode.cpp (+37/−29); EchosMode.h (+7/−6); EchosWorld613.cpp (+2/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.26 - Aggro, incremental, cadence et recyclage  
Base requise : 0.6.25 installee (SHA256 verifie).  
1. Fermer Unreal et le jeu. Decompresser le ZIP dans Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0626.bat. Attendre le resultat de compilation.  
3. En cas de succes lancer JOUER_ECHOS_0626.bat (ou TESTER_EQUILIBRAGE_0626.bat).  
Le patch sauvegarde les sources et les parties existantes avant compilation et restaure les sources en cas d'echec. Ne pas effacer les sauvegardes.

- Refuge : abandon de l'aggro et retour au point d'apparition, sans soin gratuit des ennemis normaux. Aggro naturelle 55 m et ligne de vue a l'acquisition; une cible provoquee peut poursuivre hors rayon. Les limites de profondeur et d'arene restent actives.  
- Contournement : pas lateral maximum cumule 100 cm par tentative, vitesse laterale max 2 m/s; retour vers le point de depart de la tentative si echec. Navigation locale, pas de NavMesh.  
- Incremental : 32 statistiques, entrainement par usage reel, pas de creation d'une statistique a zero. Gains conserves a la mort. L'esquive garde +0.0000001 par esquive. Gains existants conserves; coefficients provisoires, rendement decroissant.  
- Cadence joueur : aucun plafond fixe de gameplay; accumulateur de tirs, 8 groupes de traces max par image et effets audio/visuels a 20 Hz max. Les tirs groupes utilisent un jet de critique/esquive/echo par groupe, pas par balle; poison non cumulatif. L'armure est appliquee par tir. Le limitateur C reste la seule limite de cadence choisie par le joueur. Cadence des ennemis inchangee.  
- Recyclage : socle 50*NV*3^rarete, plus valeur normalisee de chaque ligne fixe et suffixe, ponderee par puissance et rarete. Bonus recycleur +20% conserve. Valeur appliquee aux anciens objets aussi. Aucun changement du taux de drop.  
- Densite : retire une cellule commune sur trois par motif spatial stable; boss et autres raretes inchanges. Nombre visible a l'ecran depend du streaming et de la limite d'acteurs existante.

Tests : TESTS/RESULTATS.txt contient les tests C++ autonomes executes sous Linux. Unreal/Windows non disponibles ici : compilation, collision, aggro, audio et rendu a valider sur le PC. Sauvegardes 625/626 reconnues (ainsi que 622 par migration existante); une sauvegarde ecrite en 626 n'est pas lisible par la 625, restaurer la copie si retour de version.



### 0.6.27 — Bestiaire Assaut Profondeurs

**Archive :** `ECHOS_0.6.27_Bestiaire_Assaut_Profondeurs.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `7d1883633fb73819dc1d42672de3252e3b845daeaf81350bc55950c408afd3a3`.

**Écart des sources observé :** Echos613Rules.h (+10/−0); EchosCombat613.cpp (+47/−10); EchosMenu.cpp (+3/−3); EchosMode.cpp (+25/−17); EchosMode.h (+13/−1); EchosWorld613.cpp (+5/−4)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.27 - Bestiaire, paliers de maitrise, assaut de profondeur  
Base requise : 0.6.26 installee (SHA256 verifie).  
1. Fermer Unreal et le jeu. Decompresser le ZIP dans Mises_a_jour_ECHOS.  
2. Lancer INSTALLER_ECHOS_0627.bat. Attendre le resultat de compilation.  
3. En cas de succes lancer JOUER_ECHOS_0627.bat (ou TESTER_EQUILIBRAGE_0627.bat).  
Les sources et sauvegardes sont sauvegardees avant compilation; restauration automatique des sources en cas d'echec.

- Statistiques : ordre d'affichage fixe; 24 normales avant 8 ancestrales dans C, bestiaire, sanctuaire, comparaisons et gains. Identifiants et ordre de deblocage du sanctuaire inchanges.  
- Bestiaire : compteur exact par profondeur et type/rarete, enregistre dans la sauvegarde. Les anciens kills par type/depth ne sont pas reconstructibles; compteurs a zero pour le suivi 0.6.27, types deja decouverts conserves. Aux kills 100, 1000, 10000 : 100% des attributs bruts actuels de la victime (remplace le gain ordinaire de 1%, inclut boss, vitesse, critiques, projectiles, inheritance), en acquis. Pas de nouveau palier au-dela de 10000. Premiere victoire et autres kills gardent leurs anciennes formules.  
- Reset : aggro, attaque, windup, mouvement, poison/givre et contournement remis a zero en traversant une profondeur. Ennemis replacés chez eux si necessaire; retour en marchant au refuge/hors arene, avec remise au point de depart apres 4 s de blocage. Les ennemis normaux gardent leurs PV, les boss regenerent hors arene, delais de respawn inchanges. Les arenes ne protegent que leur profondeur.  
- Assaut : apres 3600 s de jeu actif consecutif dans une profondeur hors zones sures; menus/choix ne comptent pas. Chrono sauvegarde; reset a la sortie, au refuge, a la mort. Tous les ennemis non-boss de cette profondeur sont eligibles sans distance ni ligne de vue a l'acquisition; les tirs exigent toujours les conditions habituelles. Les boss restent dans leur arene. Les autres profondeurs et le refuge restent proteges. Ennemis distants simules virtuellement puis charges a environ 125 m avec identite de cellule originale et delai de trajet; scan de 512 cellules par rafraichissement, max 4 arrivees par rafraichissement et plafond technique de 48 acteurs actifs pour limiter la charge. Les ennemis lointains arrivent en vagues, pas tous simultanement. Les obstacles et les profondeurs enormes peuvent retarder les arrivees; le trajet virtuel n'est pas un pathfinding complet.

TESTS : voir TESTS/RESULTATS.txt. Regles C++ autonomes compilees et testees sous Linux. Unreal Engine/Windows indisponibles ici : compilation, rendu, sauvegardes et trajet des ennemis a verifier en jeu. Les sauvegardes 0.6.22/25/26 sont reconnues; apres sauvegarde en 0.6.27, utiliser la copie de securite en cas de retour a 0.6.26.



### 0.6.28 — Coffres Assauts Marchand

**Archive :** `ECHOS_0.6.28_Coffres_Assauts_Marchand.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `34ab5c48f849b610724deed7dd5c4c68fd522b29b836516ddd6f9c6ced4c3658`.

**Écart des sources observé :** Echos613Rules.h (+8/−1); EchosCombat613.cpp (+7/−1); EchosMenu.cpp (+3/−3); EchosMode.cpp (+15/−11); EchosMode.h (+22/−1); EchosWorld.cpp (+1/−1); EchosWorld613.cpp (+113/−13)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.28 - Coffres / Assauts persistants / Marchand  
Base requise : 0.6.27 installee et compilee. Fermer Unreal et le jeu.  
Lancer INSTALLER_ECHOS_0628.bat, puis JOUER_ECHOS_0628.bat dans le projet si la compilation reussit. Le script verifie les SHA256, sauvegarde les sources et SaveGames, restaure les sources en cas d'echec de compilation. Aucun import audio.

3 coffres logiques par profondeur visitee, corps colore, ouverture avec la touche de loot. Rareté tiree avec la meme formule que le butin normal et +1 chance de coffre par ouverture dans cette profondeur. Chaque coffre contient 1+r objets de sa rarete et 2*(1+r) bonus de statistiques possedees (r=0..5). Suffixes selon les regles normales. Gains acquis. Prevoir assez de places dans le sac; sinon aucune ouverture ni perte. Les coffres sont petits (env. 65x42x40 cm), poses hors zone sure, arene et eau. Positions lointaines verifiees lors du chargement des collisions; si aucun point valide, nouvelle tentative sans perdre le coffre. Compteurs et positions sauvegardes.

Assaut : nouveau batiment independant 1000 or, onglet Mode assaut. Compteur cumulatif par profondeur hors refuge, sauvegarde. Le changement de profondeur, le refuge, la mort et la fermeture du jeu ne remettent pas a zero la progression. Le refuge reste protege. Reset payant = 1000 or x profondeur, activation = profondeur en diamants, uniquement profondeurs atteintes. Boss exclus. Les anciennes sauvegardes migrent leur dernier chronometre disponible; le temps ancien deja perdu dans la 0.6.27 ne peut pas etre reconstruit. Nouvelle partie : tous les compteurs a zero.

Marchand : construction 5000 or, offres environ 80% moins cheres, stock existant recalcule sans retirer les achats ni changer les gains. Batiments deja construits conserves. Armurerie et forge intactes.

Tests C++ autonomes : TESTS/RESULTATS.txt. Tests de formules uniquement, pas compilation Unreal ni execution Windows. A valider : chargement et placement des coffres, sauvegarde et migration, interface, persistance assaut apres mort/refuge/teleportation, prix affiches et achat.



### 0.6.29 — Equilibrage Coffres Progression

**Archive :** `ECHOS_0.6.29_Equilibrage_Coffres_Progression.zip`. Intégrité ZIP : OK. 20 fichiers. Empreinte SHA-256 : `24d297cdc48b524fad34263f56645474c348d3ed199798ddeb463cfa27e854eb`.

**Écart des sources observé :** Echos613Rules.h (+30/−12); EchosCombat613.cpp (+2/−2); EchosEquipment.cpp (+6/−5); EchosMenu.cpp (+11/−11); EchosMode.cpp (+51/−27); EchosMode.h (+15/−3); EchosWorld.cpp (+3/−3); EchosWorld613.cpp (+29/−25)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.29 - Equilibrage, coffres, progression  
Base requise : 0.6.28 (sources identiques a l archive officielle).  
Fermer Unreal et Echos. Extraire puis lancer INSTALLER_ECHOS_0629.bat.  
Si compilation OK : JOUER_ECHOS_0629.bat dans le dossier du projet.  
TESTER_EQUILIBRAGE_0629.bat : sauvegarde de test distincte, nouvelle courbe sans effacer la campagne.  
Sauvegarde des sources et SaveGames avant installation ; restauration des sources si echec.

Refuge : ordre des couts, recycleur 500 or ; extension de 5 places pour 100, 1000, 10000... or.  
Coffres : marqueur 100 m, son 10 m reglable, E pour ouvrir puis tout prendre ; glisser les objets vers le sac ou cliquer. Contenu non pris conserve. Respawn apres vidage complet.  
Maitrise : 1 % puis +1 point de pourcentage par palier de 100, 1000, 10000... ; pas de jackpot 100 %. Taux applique au pool de transfert, distinct des stats de combat. Premiere elimination 25 % du pool. Anciennes stats conservees.  
Profondeurs : ennemis normaux x1.45 ; rarete x1.4 ; pool transferable x1.2 par profondeur. Boss PV 8400 puis x1.75, gains bornes. Vitesse limitee par bandes de cinq profondeurs. Cadence joueur non plafonnee. Nouveaux objets reequilibres et respawn assaut ralenti.  
Migration : les blessures ennemies sont remises a zero une fois (nouvelles valeurs max), equipement et gains joueur conserves. Les compteurs existants restent actifs. Aucun retrait retroactif.  
Tests C++ autonomes et projection kill-only dans TESTS. La projection suppose 3 heures par profondeur et ne simule ni les deplacements, ni les combats complets, ni les autres gains. Objectif 60 h a affiner par playtests. Compilation UE et rendu non testes ici.



### 0.6.30 — Bestiaire Armure Assaut Absorption

**Archive :** `ECHOS_0.6.30_Bestiaire_Armure_Assaut_Absorption.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `1cc936ee7e753e7d1791c71dc7b6de0daf9d3ff88dd0b637495973f19f136366`.

**Écart des sources observé :** Echos613Rules.h (+9/−6); EchosCombat613.cpp (+7/−4); EchosMenu.cpp (+5/−5); EchosMode.cpp (+23/−19); EchosMode.h (+5/−1); EchosWorld613.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.30 - Bestiaire, armure, assaut et absorption  
Base requise : 0.6.29. Fermer Unreal et Echos, extraire puis lancer INSTALLER_ECHOS_0630.bat.  
Si compilation OK : JOUER_ECHOS_0630.bat dans le projet. TESTER_EQUILIBRAGE_0630.bat utilise une nouvelle sauvegarde de test separee.  
L installateur verifie SHA256, sauvegarde sources et SaveGames, restaure les sources si echec.

Bestiaire : saisir une profondeur puis Entree, choisir directement la rarete ou le boss.  
Armure : 1 point bloque 0,25 degat avant penetration ; joueur, ennemis et ronces.  
Densite : environ moitie des emplacements normaux profondeur 1, plafond actif local divise par deux ; boss et autres profondeurs inchanges.  
Commun de profondeur 1 : 30 PV, 0 armure, 2 degats, 0,5 attaque/s. Multiplicateurs 0.6.29 conserves.  
Joueur de base : 10 PV, 0 armure, 1 degat, 0,5 attaque/s ; autres stats conservees.  
Assaut : aucun delai de reapparition normal, sous reserve du chargement et des emplacements ; boss 300 s.  
Absorption : bonus premiere elimination conserve selon les types historiques. Ensuite reserve partagee par profondeur et type/rarete, reduction exacte du gain credite, minimum 50 % de la stat de base. Taux de maitrise conserve, gains reduits progressivement et nuls au plancher. Mort par ce type : reserve de ce type et profondeur restauree, vol de 10 % habituel conserve, sans reinitialiser compteurs ou bonus initial.  
Migration : statistiques acquises, compteurs, progression et inventaire conserves. Nouvelles bases appliquees aussi aux anciennes parties ; blessures ennemies remises a zero une fois, depletion nouvelle a zero.  
Tests autonomes C++ dans TESTS ; compilation Unreal, interface et sauvegarde reelle non testees.



### 0.6.30a — Correctif Compilation

**Archive :** `ECHOS_0.6.30a_Correctif_Compilation.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `854e88e1dce5a830bcc70e18011c458f555a832eefb6445b9758ff54da3cf2fe`.

**Écart des sources observé :** EchosMenu.cpp (+1/−0)

**Notice de livraison originale (historique, pas règle actuelle)**

CORRECTIF 0.6.30a : inclut la MAJ 0.6.30 complete depuis la 0.6.29 restauree.  
Ajout de Echos613Rules.h dans EchosMenu.cpp (C2653/C3861). Aucun changement de gameplay.  
Le jeu et les lanceurs conservent le numero 0.6.30.

ECHOS 0.6.30 - Bestiaire, armure, assaut et absorption  
Base requise : 0.6.29. Fermer Unreal et Echos, extraire puis lancer INSTALLER_ECHOS_0630a.bat.  
Si compilation OK : JOUER_ECHOS_0630.bat dans le projet. TESTER_EQUILIBRAGE_0630.bat utilise une nouvelle sauvegarde de test separee.  
L installateur verifie SHA256, sauvegarde sources et SaveGames, restaure les sources si echec.

Bestiaire : saisir une profondeur puis Entree, choisir directement la rarete ou le boss.  
Armure : 1 point bloque 0,25 degat avant penetration ; joueur, ennemis et ronces.  
Densite : environ moitie des emplacements normaux profondeur 1, plafond actif local divise par deux ; boss et autres profondeurs inchanges.  
Commun de profondeur 1 : 30 PV, 0 armure, 2 degats, 0,5 attaque/s. Multiplicateurs 0.6.29 conserves.  
Joueur de base : 10 PV, 0 armure, 1 degat, 0,5 attaque/s ; autres stats conservees.  
Assaut : aucun delai de reapparition normal, sous reserve du chargement et des emplacements ; boss 300 s.  
Absorption : bonus premiere elimination conserve selon les types historiques. Ensuite reserve partagee par profondeur et type/rarete, reduction exacte du gain credite, minimum 50 % de la stat de base. Taux de maitrise conserve, gains reduits progressivement et nuls au plancher. Mort par ce type : reserve de ce type et profondeur restauree, vol de 10 % habituel conserve, sans reinitialiser compteurs ou bonus initial.  
Migration : statistiques acquises, compteurs, progression et inventaire conserves. Nouvelles bases appliquees aussi aux anciennes parties ; blessures ennemies remises a zero une fois, depletion nouvelle a zero.  
Tests autonomes C++ dans TESTS ; compilation Unreal, interface et sauvegarde reelle non testees.



### 0.6.31 — Video Combat Ombre

**Archive :** `ECHOS_0.6.31_Video_Combat_Ombre.zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `e8a717c29212291dcfc39f2264ce625ee77d996c5dfe7d20ace89cf9f14bad12`.

**Écart des sources observé :** Echos613Rules.h (+11/−1); EchosCombat613.cpp (+57/−8); EchosMenu.cpp (+20/−15); EchosMode.cpp (+42/−31); EchosMode.h (+21/−4); EchosWorld613.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.31 - VIDEO, COMBAT ET OMBRE FUYARDE  
Base requise : 0.6.30a installee et compilee.  
1. Fermer le jeu et Unreal Engine.  
2. Extraire le ZIP dans D:\Games\Mises_a_jour_ECHOS.  
3. Lancer INSTALLER_ECHOS_0631.bat. Attendre le resultat de compilation.  
4. Si compilation reussie, lancer JOUER_ECHOS_0631.bat (profil 1 Moyen).  
Le script verifie SHA256, sauvegarde sources et SaveGames, compile, restaure les sources si echec.  
Le lanceur de test TESTER_EQUILIBRAGE_0631.bat utilise une sauvegarde de test distincte.

VIDEO: exposition +1.5 EV par defaut, contraste, saturation, exposition automatique, flou et bloom, restauration video. Ajustables depuis F1 / Video (molette pour parcourir). Les nouveaux reglages visuels sont persistants.  
COMBAT: armure de base des communs P1 a zero, autres >0; bonus de cadence absorbe divise par trois; vitesse effective x2 en assaut (hors boss et Ombre). Aucune stat ancestrale des ennemis avant P10. Les stats d'ennemis vivants sont figees, meme apres streaming et sauvegarde; le pool de transfert commun ne peut pas depasser le plancher de 50%. A la mort du joueur, les snapshots sont effaces avec les blessures. Les degats par tir affichent le total avant armure et critique; la base et les projectiles figurent dans la description. Les tirs groupes sont identifies par xN.  
OMBRE: une par profondeur et par partie, noire, sans arme, fuit a partir de 65 m ou apres avoir ete touchee. PV = 2x boss de base; vitesse 25+5*(D-1) m/s; regen 10+5*D*(D-1) PV/s. Navigation locale avec balayages anticipes; si bloquee 1.25 s, recherche un point de secours libre a 2-6 m. Animation de locomotion non armee du mannequin existant, cadence acceleree. Pas de garantie de navigation/animation parfaite sans tests en jeu. La vitesse physique a des limites de simulation pour les profondeurs extremes.  
Jackpot garanti: 50% deux objets (rarete commune aux deux), 50% trois stats distinctes; rarete tiree selon profondeur uniquement, y compris suffixes du loot. Jetons garantis 1 + (D-1)/5 (division entiere). Aucun magasin de jetons ajoute. Gains acquis, pas permanents. Le compteur de kills et diamants inclut l'Ombre. L'onglet C / Ombre affiche les probabilites conditionnelles et la profondeur editable. L'Ombre conserve ses PV/position si dechargee, sans regen hors chargement; sa mort est sauvegardee.

Tests C++ autonomes: TESTS/RESULTATS.txt. Pas de compilation Unreal ni test graphique/IA effectue ici. Tester en jeu: luminosite, tir normal et groupe, deux ennemis vivants identiques avant/apres mort de l'un, armure des raretes, assaut, Ombre, jackpot, reprise de sauvegarde. Aucun changement de prix, coffres, audio ou sanctuaire.



### 0.6.32 — Ricochets Progression Personnages(1)

**Archive :** `ECHOS_0.6.32_Ricochets_Progression_Personnages(1).zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `92010a4e96265ef95a3eb529d655db8d9685c084f04885d043295ff2873d86dc`.

**Écart des sources observé :** Echos613Rules.h (+19/−12); EchosCombat613.cpp (+8/−6); EchosMenu.cpp (+14/−12); EchosMode.cpp (+32/−26); EchosMode.h (+7/−4); EchosWorld613.cpp (+3/−3)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.32 — Ricochets, progression, personnages

Base requise : 0.6.31 installee. Fermer Unreal et ECHOS. Extraire le ZIP puis lancer INSTALLER_ECHOS_0632.bat. En cas de succes lancer JOUER_ECHOS_0632.bat dans le projet. TESTER_EQUILIBRAGE_0632.bat utilise des sauvegardes separees. L'installateur verifie SHA256 et sauvegarde les fichiers et SaveGames avant compilation.

1. Degats recus : projection pres de l'epaule, cumul par fenetre de 0,45 s.  
2. Mort : message rouge contour noir pendant 7 s, rarete, niveau et profondeur.  
3. Ricochet remplace Chaine, conserve les anciens IDs. Rayon 7 m + 0,001 m/point, ancestral x2. Un rebond de base, cibles distinctes autour de la cible initiale. Le rebond reprend les degats bruts de l'attaque et applique la defense de sa cible, sans cascades d'effets. Entrainement portee : environ 0,000000001 m par rebond au debut; nombre : environ 0,000000001 point.  
4. Nombre de ricochets : partie entiere; base 1. La regeneration de bouclier ajoute des points de bouclier/s a la recharge existante, apres 5 s sans degat.  
5. Perforation devient Penetration d'armure.  
6. Ordre : vie, degats, armure, regeneration, cadence, chance critique, degats critiques, projectiles, XP, or, chance, endurance, regeneration endurance, bouclier, regeneration bouclier, vitesse, esquive, ricochet, nombre ricochets, penetration, vol de vie, ronce, poison, givre, barriere, echo, puis 8 ancestrales. Absorption uniquement : quatre premieres libres, chaque boss debloque une stat pour sa profondeur et les suivantes. Reserve de transfert distincte pour certaines stats absentes de la fiche de combat. Jackpot Ombre independant. Les anciens gains restent acquis.  
7. Reglages video : actualisation camera et apercu transparent en pause.  
8. Quitter : choix menu principal (rechargement du niveau) ou bureau, sauvegarde prealable.  
9. Trois slots independants, ancien fichier principal conserve en slot 1. Continuer charge le seul personnage ou affiche les 3 cartes. Creation uniquement dans un slot libre, nom 1-20 caracteres (A-Z, chiffres, espaces; comparaison sans espaces et sans casse). Aucun ecrasement d'un slot occupe.

Verification : tests C++ autonomes passes (TESTS/RESULTATS.txt). Unreal Engine, UHT, interface, navigation, sauvegarde et rendu video non testes sur Windows. En cas d'erreur de compilation envoyer le journal, ne pas lancer la MAJ.



### 0.6.32a — Correctif Compilation(1)

**Archive :** `ECHOS_0.6.32a_Correctif_Compilation(1).zip`. Intégrité ZIP : OK. 19 fichiers. Empreinte SHA-256 : `b059162866f630e56815f0817a945d56f3e2632d898451ea9142f478a42312ac`.

**Écart des sources observé :** EchosMenu.cpp (+2/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.32a — Ricochets, progression, personnages

Base requise : 0.6.31 installee. Fermer Unreal et ECHOS. Extraire le ZIP puis lancer INSTALLER_ECHOS_0632a.bat. En cas de succes lancer JOUER_ECHOS_0632.bat dans le projet. TESTER_EQUILIBRAGE_0632.bat utilise des sauvegardes separees. L'installateur verifie SHA256 et sauvegarde les fichiers et SaveGames avant compilation.

1. Degats recus : projection pres de l'epaule, cumul par fenetre de 0,45 s.  
2. Mort : message rouge contour noir pendant 7 s, rarete, niveau et profondeur.  
3. Ricochet remplace Chaine, conserve les anciens IDs. Rayon 7 m + 0,001 m/point, ancestral x2. Un rebond de base, cibles distinctes autour de la cible initiale. Le rebond reprend les degats bruts de l'attaque et applique la defense de sa cible, sans cascades d'effets. Entrainement portee : environ 0,000000001 m par rebond au debut; nombre : environ 0,000000001 point.  
4. Nombre de ricochets : partie entiere; base 1. La regeneration de bouclier ajoute des points de bouclier/s a la recharge existante, apres 5 s sans degat.  
5. Perforation devient Penetration d'armure.  
6. Ordre : vie, degats, armure, regeneration, cadence, chance critique, degats critiques, projectiles, XP, or, chance, endurance, regeneration endurance, bouclier, regeneration bouclier, vitesse, esquive, ricochet, nombre ricochets, penetration, vol de vie, ronce, poison, givre, barriere, echo, puis 8 ancestrales. Absorption uniquement : quatre premieres libres, chaque boss debloque une stat pour sa profondeur et les suivantes. Reserve de transfert distincte pour certaines stats absentes de la fiche de combat. Jackpot Ombre independant. Les anciens gains restent acquis.  
7. Reglages video : actualisation camera et apercu transparent en pause.  
8. Quitter : choix menu principal (rechargement du niveau) ou bureau, sauvegarde prealable.  
9. Trois slots independants, ancien fichier principal conserve en slot 1. Continuer charge le seul personnage ou affiche les 3 cartes. Creation uniquement dans un slot libre, nom 1-20 caracteres (A-Z, chiffres, espaces; comparaison sans espaces et sans casse). Aucun ecrasement d'un slot occupe.

Verification : tests C++ autonomes passes (TESTS/RESULTATS.txt). Unreal Engine, UHT, interface, navigation, sauvegarde et rendu video non testes sur Windows. En cas d'erreur de compilation envoyer le journal, ne pas lancer la MAJ.

Correctif 0.6.32a : EchosMenu.cpp utilise uniquement la mise a jour publique de la camera, sans acces au membre protege du PlayerController (C2248). La variable de selection du menu est distincte des index de boucle (C4456). Aucun changement des regles de jeu ni du format de sauvegarde. Le rendu video pendant la pause reste a valider sous UE 5.8. Les lanceurs conservent leurs noms 0632.



### 0.6.32b — Creation Personnages(1)

**Archive :** `ECHOS_0.6.32b_Creation_Personnages(1).zip`. Intégrité ZIP : OK. 21 fichiers. Empreinte SHA-256 : `c131980a8275d1df35e7d8a2b221630e0023fdfe1964f3f808eddb3a853e6ff1`.

**Écart des sources observé :** Echos.Build.cs (+2/−0); EchosMenu.cpp (+71/−10); EchosMode.cpp (+34/−7); EchosMode.h (+4/−1); EchosWorld613.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.32b — Creation et remplacement des personnages

Base requise : 0.6.32a installee. Fermer ECHOS et Unreal Engine. Extraire le ZIP et lancer INSTALLER_ECHOS_0632b.bat. Si compilation OK, lancer JOUER_ECHOS_0632.bat dans le projet.

Nouvelle partie : choisir un emplacement libre ou un emplacement occupe. Pour un emplacement occupe, confirmer Remplacer ce personnage. Le formulaire natif Slate s'ouvre avec le champ Nom du personnage, deja focalise. Ecrire le nom, cliquer Creer et jouer / Remplacer et jouer, ou appuyer sur Entree. Annuler revient au choix des personnages sans toucher aux fichiers. Le nom est obligatoire, 1 a 20 caracteres, lettres A-Z, chiffres et espaces. Les noms des autres slots sont compares sans espaces et sans casse.

Avant tout remplacement, une copie binaire de l'ancienne sauvegarde est ecrite et relue. Elle reste dans Saved/SaveGames, sous <slot>_Backup_<GUID>.sav. En cas d'echec de copie, aucun remplacement. En cas d'echec d'enregistrement de la nouvelle partie, tentative de restauration automatique depuis les anciennes donnees. Les autres slots restent intacts. Le nouveau personnage repart avec les valeurs initiales.

Continuer : si un seul personnage existe, chargement direct; sinon choix des personnages. Format de sauvegarde 632 et noms des slots conserves. Aucune modification des regles de combat ou de progression.

L'installateur controle les empreintes SHA256 et sauvegarde les sources et SaveGames avant compilation. Echos.Build.cs ajoute les modules Slate et SlateCore; si son empreinte locale differe du fichier source connu, l'installation s'arrete sans modifier le projet. Envoyer le fichier si cela arrive.

Validation : tests C++ autonomes des regles existantes executes; controles statiques du correctif et empreintes du ZIP verifies. Compilation UE 5.8 et comportement Slate/sauvegardes sur Windows non testes. Voir TESTS/VERIFICATION_0632b.txt pour les tests en jeu.

**Complément : `TESTS/VERIFICATION_0632b.txt`**

Tests manuels a effectuer sous Unreal 5.8 (non executes ici)  
1. Nouvelle partie > slot libre : champ natif visible, focus, clavier AZERTY, effacer, selection, coller, Enter et bouton.  
2. Nom vide / espaces seuls / >20 / caracteres non autorises : refuse; aucune sauvegarde creee.  
3. Nom identique a un autre slot, casse et espaces differents : refuse.  
4. Slot occupe > Annuler : sauvegarde intacte. Confirmation > formulaire > Annuler : sauvegarde intacte.  
5. Slot occupe > confirmer > nom valide > Remplacer et jouer : sauvegarde de secours binaire verifiee, nouveau personnage niveau 1, autres slots intacts.  
6. Forcer un echec de backup en environnement de test : pas de remplacement. Forcer echec de la nouvelle sauvegarde : ancienne sauvegarde restauree si possible; copie de secours toujours presente.  
7. Retour menu principal > Continuer : selection/chargement corrects, 3 slots maximum.  
8. Quitter bureau et relancer : progression isolee par personnage.

Les tests C++ autonomes historiques de TESTS/rules_test.cpp ont ete reexecutes avec succes. Ils ne testent pas Slate ni le systeme de fichiers Unreal.

### 0.6.32c — Correctif Compilation(1)

**Archive :** `ECHOS_0.6.32c_Correctif_Compilation(1).zip`. Intégrité ZIP : OK. 21 fichiers. Empreinte SHA-256 : `cd6d17be7986c9b1bff046779bdfab713ca43625d96161e3542fc2fd5c29692d`.

**Écart des sources observé :** EchosMenu.cpp (+7/−7); EchosMode.cpp (+2/−2); EchosWorld613.cpp (+1/−1)

**Notice de livraison originale (historique, pas règle actuelle)**

Correctif C4458 : renommage de la couleur locale Gold en NameDialogAccent dans OpenCharacterName, sans modification du comportement. Le journal 0.6.32b confirme une seule erreur bloquante et le retour a 0.6.32a.

ECHOS 0.6.32c — Creation et remplacement des personnages

Base requise : 0.6.32a installee. Fermer ECHOS et Unreal Engine. Extraire le ZIP et lancer INSTALLER_ECHOS_0632c.bat. Si compilation OK, lancer JOUER_ECHOS_0632.bat dans le projet.

Nouvelle partie : choisir un emplacement libre ou un emplacement occupe. Pour un emplacement occupe, confirmer Remplacer ce personnage. Le formulaire natif Slate s'ouvre avec le champ Nom du personnage, deja focalise. Ecrire le nom, cliquer Creer et jouer / Remplacer et jouer, ou appuyer sur Entree. Annuler revient au choix des personnages sans toucher aux fichiers. Le nom est obligatoire, 1 a 20 caracteres, lettres A-Z, chiffres et espaces. Les noms des autres slots sont compares sans espaces et sans casse.

Avant tout remplacement, une copie binaire de l'ancienne sauvegarde est ecrite et relue. Elle reste dans Saved/SaveGames, sous <slot>_Backup_<GUID>.sav. En cas d'echec de copie, aucun remplacement. En cas d'echec d'enregistrement de la nouvelle partie, tentative de restauration automatique depuis les anciennes donnees. Les autres slots restent intacts. Le nouveau personnage repart avec les valeurs initiales.

Continuer : si un seul personnage existe, chargement direct; sinon choix des personnages. Format de sauvegarde 632 et noms des slots conserves. Aucune modification des regles de combat ou de progression.

L'installateur controle les empreintes SHA256 et sauvegarde les sources et SaveGames avant compilation. Echos.Build.cs ajoute les modules Slate et SlateCore; si son empreinte locale differe du fichier source connu, l'installation s'arrete sans modifier le projet. Envoyer le fichier si cela arrive.

Validation : tests C++ autonomes des regles existantes reexecutes; controles statiques du correctif et empreintes du ZIP verifies. Les tests autonomes ne compilent pas EchosMenu.cpp. Compilation UE 5.8 et comportement Slate/sauvegardes sur Windows non testes. Voir TESTS/VERIFICATION_0632c.txt pour les tests en jeu.

**Complément : `TESTS/VERIFICATION_0632c.txt`**

Tests manuels a effectuer sous Unreal 5.8 (non executes ici)  
1. Nouvelle partie > slot libre : champ natif visible, focus, clavier AZERTY, effacer, selection, coller, Enter et bouton.  
2. Nom vide / espaces seuls / >20 / caracteres non autorises : refuse; aucune sauvegarde creee.  
3. Nom identique a un autre slot, casse et espaces differents : refuse.  
4. Slot occupe > Annuler : sauvegarde intacte. Confirmation > formulaire > Annuler : sauvegarde intacte.  
5. Slot occupe > confirmer > nom valide > Remplacer et jouer : sauvegarde de secours binaire verifiee, nouveau personnage niveau 1, autres slots intacts.  
6. Forcer un echec de backup en environnement de test : pas de remplacement. Forcer echec de la nouvelle sauvegarde : ancienne sauvegarde restauree si possible; copie de secours toujours presente.  
7. Retour menu principal > Continuer : selection/chargement corrects, 3 slots maximum.  
8. Quitter bureau et relancer : progression isolee par personnage.

Les tests C++ autonomes historiques de TESTS/rules_test.cpp ont ete reexecutes avec succes. Ils ne testent pas Slate ni le systeme de fichiers Unreal.

### 0.6.33 — Graphismes Minicarte Combat(1)

**Archive :** `ECHOS_0.6.33_Graphismes_Minicarte_Combat(1).zip`. Intégrité ZIP : OK. 24 fichiers. Empreinte SHA-256 : `b30a490626d18e4bc73bb88afbe6d270529bd757f56447dea8a4460058ac6a77`.

**Écart des sources observé :** Echos613Rules.h (+9/−1); EchosCombat613.cpp (+15/−8); EchosMenu.cpp (+64/−16); EchosMode.cpp (+35/−11); EchosMode.h (+7/−1); EchosWorld.cpp (+3/−2); EchosWorld613.cpp (+2/−2)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.33 - Graphismes, Minicarte, Combat  
Base : 0.6.32c. Fermer ECHOS et Unreal Engine, extraire le ZIP et lancer INSTALLER_ECHOS_0633.bat. Si compilation reussie, lancer JOUER_ECHOS_0633.bat dans le dossier du jeu. Les anciens lanceurs 0632 sont egalement mis a jour. Le patch ne modifie pas les fichiers de sauvegarde. Le format 632 est conserve. Aucun import de son necessaire.

Graphiques : F1 > Graphiques. Profils Performance / Equilibre / Qualite / Ultra / Extreme, ombres, distance, Lumen, brouillard, AA (Off/FXAA/TAA/TSR), textures, effets, vegetation decoratives, post-traitement, reflets, eclairage indirect, eau et anisotropie. Les CVars sont appliquees si disponibles dans le moteur. Le ray tracing materiel Lumen est conditionnel au projet/RHI; DLSS/DLAA ne sont pas integres (plugin compatible requis). Les options Video et Graphiques sont translucides, et le compteur FPS n'est plus limite a 30 par la pause. La generation geometrique de base ne change pas pendant la calibration. Les reglages sauvegardes sont charges au prochain lancement.

Calibration : bouton AUTO / FPS, choisir l'objectif (qualite extreme 30, qualite 60, performance 30, extreme performance 60), puis CALIBRER. Chaque profil est teste 7 secondes, dont 2 de stabilisation, sans VSync ni plafond FPS. La moyenne et l'inverse du 95e percentile de temps de frame sont compares a la cible; les modes performance demandent une marge plus importante et commencent par un profil moins lourd. Le test descend progressivement les profils jusqu'a trouver un profil satisfaisant. Si aucun ne convient, il conserve le profil le plus leger et indique que la cible n'est pas atteinte. Le plafond est remis a la cible apres test. Annuler ou changer d'onglet restaure les reglages precedents. Il s'agit du rendu de la scene en pause, pas d'une garantie en combat ou dans tous les biomes.

Gameplay : icones ricochet (distance et trajectoire) et nombre (plusieurs points de rebond) distinctes; premier boss de chaque profondeur 1-30 : +1 point acquis de la statistique debloquee, une fois par personnage, pas de retroactivite. Ombre : echelle visuelle et capsule de tir x3, adaptation du decalage vertical et des sondes. Boucliers : regeneration continue (10% max/s + bonus), y compris en combat. Refuge : suppression de l'ancienne zone de securite vers Y=265 m; seul le rayon 60 m au refuge principal reste protege dans le monde radial. Les protections des portails des cartes isolees ne changent pas. Minicarte : active par defaut; F1 > Gameplay > Afficher la minicarte / Taille (60-150%). Brouillard partage avec M, orientation nord fixe, echelle 180 m, portails connus et frontieres revelees. Son du coffre : gain de base x10, portee 10 m et controle volume coffre conserve.

Validation : tests C++ autonomes des regles, controle du diff et des empreintes. Compilation UE 5.8, effet reel des CVars, animation et collision de l'Ombre, HUD, son et calibration sur Windows non valides ici. L'installateur compile et restaure les sources precedentes si echec. Voir TESTS/VERIFICATION_0633.txt.

**Complément : `TESTS/VERIFICATION_0633.txt`**

TESTS A REALISER SOUS UE 5.8 (non executes dans cet environnement)  
1. Depuis 0.6.32c installer et verifier compilation. Charger un personnage existant et verifier inventaire, temps, monnaie et progression; creer/remplacer un autre emplacement et verifier isolation.  
2. F1 > Graphiques: changer profil, textures, ombres, AA, vegetation, etc. Observer le rendu immediat. Verifier la sauvegarde apres relance. Les options RTX dependent du RHI; DLSS/DLAA non integres.  
3. AUTO / FPS: tester les quatre objectifs, annuler a mi-parcours, verifier restauration; verifier que le compteur FPS depasse 30 si le PC peut le faire. Tester en combat apres calibration (pas de garantie de FPS).  
4. Comparer les deux icones de ricochet, y compris origine, choix de niveau et sanctuaire.  
5. Sur un personnage n'ayant pas tue le boss 1, le vaincre: +1 cadence, debloque absorption. Le vaincre a nouveau: pas de deuxieme bonus fixe. Verifier boss 2 et autre sauvegarde.  
6. Ombre: visualiser a distance; verifier taille, pieds, collision de tir tete/torse/jambes, contournement des arbres et restauration apres dechargement.  
7. Bouclier: subir des degats puis mesurer la recharge immediatement; tester en combat, sans shield, et avec bonus regeneration. Tester aussi un ennemi bouclier.  
8. Profondeur 1: aller X=4,3 m / Y=271,5 m, verifier tirs, aggro, assaut, pas de refuge fantome; refuge reel doit rester protege. Carte et minicarte doivent conserver exploration et orientation. Verifier 3 profondeurs.  
9. Minicarte: taille 60 / 100 / 150%, desactivation et sauvegarde. Aucun chevauchement des notifications assaut dans les resolutions usuelles.  
10. Son des coffres: avec ambiance active, verifier a 9, 5 et 1 m, puis volume coffre a zero. Verifier absence de saturation et de son hors portee.

### 0.6.34 — Audio Carte Jackpot Ombre(2)

**Archive :** `ECHOS_0.6.34_Audio_Carte_Jackpot_Ombre(2).zip`. Intégrité ZIP : OK. 26 fichiers. Empreinte SHA-256 : `17148484d64d75dd882ceabae59e3f98a503aae426f5004eab682ff977b57d0e`.

**Écart des sources observé :** Echos613Rules.h (+11/−2); EchosCombat613.cpp (+16/−10); EchosEquipment.cpp (+1/−1); EchosMenu.cpp (+7/−7); EchosMode.cpp (+45/−24); EchosMode.h (+8/−0); EchosWorld613.cpp (+9/−5)

**Notice de livraison originale (historique, pas règle actuelle)**

ECHOS 0.6.34 - Audio spatial, Atlas et jackpot Ombre  
Base requise : 0.6.33. Fermer le jeu et Unreal Engine. Extraire le ZIP puis lancer INSTALLER_ECHOS_0634.bat. Si compilation reussie, lancer JOUER_ECHOS_0634.bat dans le dossier du jeu.

1. Coffres : source mono en 3D a la position du coffre le plus proche; portee 50 m; gain maximal identique a 0.6.33, reglage de volume conserve. Le panoramique natif suit la camera, mais une localisation avant/arriere binaurale parfaite depend du casque et du moteur audio.  
2. Carte et minicarte : textures mises en cache, grilles 192 et 96 au lieu de 96 et 32, filtrage bilineaire et contours adoucis. Brouillard et marqueurs conserves, aucun changement des donnees explorees.  
3. Sanctuaire : prix de cadence x3 a tous les niveaux, aucune modification des autres achats.  
4. Ombre fuyarde : evite les limites de profondeur et les zones de securite avec une marge de 12 m, anticipation et recuperation en cas de blocage. Deux objets OU trois stats, probabilites de stats et gains de stats inchanges. Equipement epique minimum; valeurs fixes et suffixes x3; or garanti 1000 et XP 900 en profondeur 1, x1.20 par profondeur, avec bonus Or/XP. Jetons inchanges. Fenetre de recompense en pause, stats et monnaies versees une fois, objets a prendre ou laisser au sol; les objets non pris sont sauvegardes comme butin au sol. Onglet Ombre : cliquer une rarete pour consulter la fourchette de chaque stat a la profondeur selectionnee.

Sauvegardes existantes conservees. Les Ombres deja vaincues ne sont pas ressuscitees, et aucun gain retroactif n'est ajoute. Aucun nouvel asset externe ni plugin requis.  
Validation : tests de regles C++ avec GCC et Clang, controle des structures et des empreintes. La compilation UE 5.8 et les tests en jeu restent necessaires (audio spatial, rendu, IA, fenetre et persistance).

**Complément : `TESTS/VERIFICATION_0634.txt`**

Tests autonomes rules_test.cpp passes avec GCC et Clang, sorties identiques. 10000 profondeurs testees pour raretes et limites. Controle des delimiters C++ hors commentaires/chaines; verification des empreintes SHA256 des fichiers. Pas de compilation Unreal ni de test Windows/jeu dans cet environnement. Tests manuels: coffre a 0/10/45/50/51 m et rotation camera 360 degres; zoom/pan carte et deplacement minimap; prix cadence; Ombre pres du refuge et frontiere, jackpot stats et objets, sac plein, fermeture, sauvegarde/rechargement avec fenetre ouverte, absence de doublon, XP et niveau apres fermeture.

# PARTIE C — Audit et reprise professionnelle

## C01 — Registre des livraisons contrôlées

| Version / variante | Fichiers ZIP | Dans PATCH | Modifiés* | 1re présence* | SHA interne |
|---|---:|---:|---:|---:|---|
| 0.6.10 | 9 | 6 | 0 | 6 | non fourni |
| 0.6.10 — récupération C1001 | 9 | 6 | 0 | 0 | non fourni |
| 0.6.11 | 10 | 6 | 5 | 1 | non fourni |
| 0.6.12 | 11 | 6 | 5 | 1 | non fourni |
| 0.6.13 | 18 | 8 | 4 | 4 | non fourni |
| 0.6.13a | 18 | 8 | 1 | 0 | non fourni |
| 0.6.13b | 19 | 8 | 0 | 0 | non fourni |
| 0.6.14 | 15 | 8 | 7 | 1 | non fourni |
| 0.6.15 | 13 | 9 | 7 | 2 | non fourni |
| 0.6.15 — pictogrammes provisoires | 15 | 9 | 1 | 0 | non fourni |
| 0.6.16 | 14 | 8 | 6 | 2 | non fourni |
| 0.6.16a | 14 | 8 | 1 | 0 | non fourni |
| 0.6.17 | 17 | 9 | 7 | 2 | non fourni |
| 0.6.17a | 5 | 1 | 0 | 1 | non fourni |
| 0.6.18 | 17 | 11 | 6 | 3 | non fourni |
| 0.6.19 | 18 | 11 | 6 | 2 | non fourni |
| 0.6.20 | 18 | 11 | 7 | 2 | non fourni |
| 0.6.21 | 17 | 11 | 5 | 2 | non fourni |
| 0.6.22 | 19 | 12 | 9 | 3 | non fourni |
| 0.6.22a | 19 | 12 | 1 | 0 | non fourni |
| 0.6.23 | 21 | 14 | 6 | 2 | non fourni |
| 0.6.24 | 19 | 12 | 7 | 2 | non fourni |
| 0.6.25 | 19 | 12 | 7 | 2 | non fourni |
| 0.6.26 | 19 | 12 | 6 | 2 | non fourni |
| 0.6.27 | 19 | 12 | 6 | 2 | non fourni |
| 0.6.28 | 19 | 12 | 7 | 2 | non fourni |
| 0.6.29 | 20 | 12 | 8 | 2 | non fourni |
| 0.6.30 | 19 | 12 | 6 | 2 | non fourni |
| 0.6.30a | 19 | 12 | 1 | 0 | non fourni |
| 0.6.31 | 19 | 12 | 6 | 2 | non fourni |
| 0.6.32 | 19 | 12 | 6 | 2 | non fourni |
| 0.6.32a | 19 | 12 | 1 | 0 | non fourni |
| 0.6.32b | 21 | 13 | 6 | 1 | non fourni |
| 0.6.32c | 21 | 13 | 5 | 0 | non fourni |
| 0.6.33 | 24 | 15 | 9 | 2 | 15/15 conformes |
| 0.6.34 | 26 | 17 | 11 | 2 | 17/17 conformes |

* Comparaison des membres PATCH avec la dernière occurrence du même chemin dans le corpus ordonné ; une archive corrective peut viser une base plus ancienne. L’installateur de chaque ZIP, et non cette comparaison indicative, détermine la base admissible. Les preuves CSV comportent les chemins et empreintes complets.

## C02 — Changements de règles à ne pas réintroduire

| Système | Ancien comportement observé dans les notices | Référence 0.6.34 |
|---|---|---|
| Armure | Absorption fixe 1 pour 1 (0.6.14). | 0,25 par point avant pénétration (0.6.30). |
| Butin normal | 20 % de base (0.6.15). | 1 % (0.6.24) ; progression par chance. |
| Boss | Multiplication ×100 (0.6.15). | PV initiaux 8 400, échelle ×1,75, transfert séparé (0.6.29+). |
| Bouclier | Attente de 5 s sans dégâts (0.6.16 / 0.6.32). | Recharge continue (0.6.33). |
| Chaîne | Ancienne propagation d’effet. | Ricochet, rayon 7 m + 0,001 m/point, nombre distinct, aucune récursion (0.6.32). |
| Absorption | Premier 25 %, suivants 1 % ; anciennes courbes par kill. | Maîtrise par puissances de dix, réserve de transfert et plancher 50 %, snapshots (0.6.29–32). |
| Respawn en assaut | Plusieurs réglages temporaires (0.6.27–29). | Immédiat hors boss, sous réserve du chargement (0.6.30). |
| Assaut | Chronomètre unique, ancien temps perdu en changement. | Cumul persistant par profondeur (0.6.28). |
| Coffres | Son 10 m (0.6.29), réglages ultérieurs. | Source mono spatiale 50 m, volume maximum préservé (0.6.34). |
| Cadence | Cadence bornée dans les anciens prototypes. | Débit joueur agrégé, sans plafond de gameplay ; prix sanctuaire ×3 en 0.6.34. |
| Personnages | Sauvegarde initialement unique. | Trois slots indépendants, nom Slate, backup remplacement (0.6.32–32c). |
| Carte | Carte simple, grille ancienne et minicarte 32. | Grilles 192/96 et texture filtrée mise en cache (0.6.34). |
| Ombre | Jackpot initial deux objets de rareté commune au tirage OU trois stats (0.6.31). | Objets au moins épiques, affixes ×3, or/XP garantis, fenêtre persistante et absence de doublons (0.6.34). |

## C03 — Procédure de validation à effectuer avant une nouvelle version

Chaque essai doit consigner version, profil, slot, sauvegarde, préconditions, résultat observé et preuve. Les résultats ci-dessous sont des critères attendus, pas des tests Windows déjà réalisés.

| ID | Scénario | Critère de réussite |
|---|---|---|
| V01 | Installer depuis 0.6.33, puis démarrer 0634 | Hashes pré/post conformes, aucun échec UBT/UHT ; numéro affiché correct, aucune confusion avec un rollback. |
| V02 | Base invalide ou compilation volontairement en échec sur copie | Refus avant écriture ou restauration des fichiers, sauvegardes intactes, journal utile. |
| V03 | Créer 3 slots, annuler remplacement, puis confirmer | Nom valide, collision sans casse/espaces refusée, backup binaire relu, autres slots intacts. |
| V04 | Sauvegarde, mort, quitter menu/bureau, relancer | Progression persistante, pertes conformes, aucun transfert entre personnages. |
| V05 | Ennemi commun P1, tir, critique, esquive, armure, barrière | 30 PV de départ ennemi ; calcul de défense cohérent, aucun dégât négatif, soins plafonnés. |
| V06 | Bouclier, regen, ricochets à plusieurs cibles | Recharge immédiate ; rayon et nombre conformes ; aucune cascade ou répétition de la même cible. |
| V07 | Boss 1–30, ancienne et nouvelle zone | Déblocage d’absorption dans la bonne zone seulement, aucun changement des IDs, gains première victoire uniques. |
| V08 | Répéter un type d’ennemi et recharger | Réserve décroît jusqu’au plancher, stats des vivants figées ; restauration de la réserve du tueur à la mort. |
| V09 | Assaut, changement de zone, refuge, mort | Temps accumulé conservé ; assaut normal immédiat, boss 300 s ; refuge sûr. |
| V10 | Refuge et point X4,3/Y271,5 en P1 | Pas de fausse zone de sécurité hors du périmètre ; IA et dégâts cohérents. |
| V11 | Coffre 0/10/45/50/51 m et rotation caméra | Son spatialisé, volume maximal inchangé, nul hors portée ; sans boucle résiduelle. |
| V12 | Carte, minicarte, zoom, pan, rechargement | Brouillard exact, marqueurs persistants, mouvements du joueur neutralisés en carte, rendu lissé. |
| V13 | Ombre près d’une limite ou du refuge | Fuite valide, dégagement si bloquée, aucune réapparition après victoire sauvegardée. |
| V14 | Deux jackpots, sac plein, quitter pendant fenêtre | Deux objets OU trois stats ; or/XP/jetons une fois ; objets laissés au sol persistants. |
| V15 | Achats, sanctuaire, marché, recyclage | Prix cadence ×3 seulement, plafonds, comparaisons et sélection stables, pas de double paiement. |
| V16 | Calibration graphique et options vidéo | Profil persisté, minimum FPS mesuré, retour arrière possible, réglage en jeu sans masquage. |
| V17 | Session longue et montée jusqu’à P20 | Pas de fuite mémoire apparente, stabilité, progression mesurée sur plusieurs stratégies ; cible 60 h / intérêt 100 h à confirmer. |

## C04 — Résultats des tests autonomes reproduits sur l’archive 0.6.34

Commande GCC : `g++ -std=c++17 -O2 TESTS/rules_test.cpp -o rules_gcc`, puis exécution. Même commande avec `clang++`. Les assertions restent activées. Les sorties sont identiques. Aucun test Unreal ou PowerShell Windows n’a été exécuté ici.

- PASS 0633: refuge perimeter, boss unlock mapping, continuous shield, chest volume max preserved, calibration targets and pass criteria.
- PASS 0634: 50m audio curve, cadence cost x3, 10000 depth loot distributions, jackpot economy and ring clearance.
- PASS: 56 types, 6 raretes, grille 10000 profondeurs, facteur x1.45, respawn, prix/gains marchand, diamants.
- PASS: taux de loot, vol, pertes, esquive, critique, effets, armure, XP, niveaux, boss, 8 biomes, 16 types, 8 ancestrales, tailles (10000 profondeurs), raretes et recyclage.
- PASS 0619: 10000 depths, 6 progression bands, gold, fountain, sanctuary and caps.
- PASS 0620: depth guards, fixed lines, suffix counts, independent upgrade scaling and depth rarity.
- PASS 0622: flat gold bonus, boss cooldown 300s, initial 30 hits versus common.
- PASS 0621: equipment deltas (fixed + suffix, lost lines, unrelated slots), all recycle selection cases.
- PASS 0623: base regeneration, bounded enemy regeneration, wounded HP restore, monotonic HUD scale, foot contact hysteresis.
- PASS 0624: drop 1%, rarity scaling, unlock order/caps/prices, gate policy, boss retreat healing.
- PASS 0625: player-level sanctuary cap, 34 stats, XP reward, merchant odds, disjoint price tiers, discounts and local AI predicates.
- PASS 0626: range/refuge predicate, deterministic common density, sidestep budget, uncapped rate credit, armor per hit, all 34 training rules, recycling monotonicity.
- PASS 0627: all 34 display IDs, milestone thresholds and cumulative rates, one-hour timer, 64 siege eligibility cases, virtual arrival delays.
- PASS 0628: 6 chest tiers, 34 stat gains, loot odds parity, monotonic chest luck, per-depth timer model, activation/reset costs, lower merchant prices.
- PASS 0629: mastery through 10^18, transfer pool, speed bands, backpack costs, chest range/volume, siege respawn.
- PASS 0630: quarter armor, starting stats, half density, siege cooldown, depletion floor and cycle reset.
- PASS 0631: armor, cadence, assault sprint, damage, fugitive probabilities (10000 depths), reward and snapshot reserve.
- PASS 0632: 34 stable stat IDs, per-boss gates, depth restrictions, ricochet range/count, new training coefficients.

## C05 — Contenu et limites du dossier de preuves

Le ZIP documentaire complémentaire contient le présent cahier PDF/Markdown et les pièces d’audit suivantes : inventaire de chaque membre des archives (SHA-256), inventaire des archives, deltas par chemin PATCH, différences textuelles `.diff`, notices originales et rapports de test d’époque, extrait numéroté de l’historique 0.6.2–0.6.9c, résultats GCC et Clang. Les diffs sont des éléments de lecture et de traçabilité, **pas des patchs à appliquer**. Les fichiers binaires ne sont pas reproduits dans les diffs. Les ZIP de jeu originaux restent à conserver séparément. Les licences et crédits restent dans les archives source ; aucun asset Fab ou banque audio n’est redistribué par le dossier documentaire.

Pour compléter ultérieurement le registre, importer les ZIP 0.6.2–0.6.9c s’ils sont retrouvés, les journaux UBT, les fichiers réellement installés, et les conversations manquantes. Ne pas inventer un numéro de version, une correction ou un résultat de test absent des preuves.

## C06 — Contrat technique de compatibilité et données persistantes

### Chaînage vérifié des deux dernières archives

Le script `INSTALLER_ECHOS_0634.ps1` contient 17 couples d’empreintes avant/après. La comparaison des fichiers fournis dans les ZIP 0.6.33 et 0.6.34 donne **17/17 couples conformes** (une empreinte vide signifie un nouveau fichier absent du ZIP antérieur). Ce contrôle est indépendant de la compilation et ne démontre pas que les fichiers sont déjà installés sur le PC.

Fichiers C++/en-têtes effectivement différents entre les deux derniers ZIP : `Echos613Rules.h`, `EchosCombat613.cpp`, `EchosEquipment.cpp`, `EchosMenu.cpp`, `EchosMode.cpp`, `EchosMode.h`, `EchosWorld613.cpp`. Les deux images UI, `Echos.Build.cs` et `EchosWorld.cpp` sont inchangés. Les anciens lanceurs 0632/0633 sont actualisés, ainsi que les lanceurs 0634 et les scripts de test. Le patch conserve le format de sauvegarde 632.

### Identité des sauvegardes dans EchosMode.cpp

`AEchosHero::SaveSlotFor` utilise les noms suivants. Ce sont les identifiants exacts de fichiers sans extension ; ne pas renommer ni réutiliser les slots de campagne pour l’équilibrage.

| Slot | Campagne | Équilibrage |
|---|---|---|
| 1 | `EchosCampaign0622` | `EchosBalance0632` |
| 2 | `EchosCampaign0622_Character2` | `EchosBalance0632_Character2` |
| 3 | `EchosCampaign0622_Character3` | `EchosBalance0632_Character3` |

`Save()` écrit `RulesVersion=632`. `Load()` accepte 622, 625, 626, 627, 628, 629, 630, 631 et 632, sous réserve des longueurs de tableaux et de l’état de session. Acquired doit contenir 31 valeurs pour 622, 32 pour les versions ultérieures antérieures à 632, puis 34 pour 632 ; Protected et Training doivent avoir la même taille. Les nouveaux tableaux sont redimensionnés, les anciennes données sont migrées selon le code. Les versions non listées ne doivent pas être annoncées compatibles sans un test ou une migration spécifique.

| Domaine | Principaux champs persistants (noms exacts) |
|---|---|
| Gains et pertes | `Acquired`, `Protected`, `Training`, `Temporary`, `LevelAcquired`, `LostTotal`, `LostLast`, `bOriginsTracked`, `StatCaps` |
| Ennemis et boss | `DefeatedTypes`, `EnemyKillCounts`, `EnemyInheritance`, `EnemyDepletion`, `EnemySnapshots`, `WoundedEnemyHP`, `BossWoundTimes`, `RespawnRemaining`, `FirstBossDepths`, `AbsorptionBosses` |
| Ombre | `FugitivePositions`, `FugitiveHealth`, `FugitiveDefeated`, `Tokens` |
| Assaut | `SiegeDepth`, `SiegeSeconds`, `SiegeByDepth` |
| Monde | `ActiveDepth`, `MaxDepth`, `ExploredCells`, `LegacyGatesA`, `LegacyGatesB`, `UnlockedPortals`, `Position`, `Revealed` |
| Butin / inventaire | `ChestOpened`, `ChestRecords`, `DepthDrops`, `Items`, `BackpackUpgrades`, `bWeaponEquipped` |
| Refuge et économie | `BuildingLevels`, `SanctuaryLevels`, `BaseGains`, `MerchantClock`, `MerchantCycle`, `MerchantSold`, `MerchantOffer`, `MarketOffers`, `Gold`, `Essence`, `Diamonds`, `DiamondProgress` |
| Personnage | `CharacterName`, `RulesVersion`, `SavedKills`, `PlayedSeconds`, `Known`, `Level`, `XP`, `Health`, `ShieldNow`, `PendingStage`, `PendingChoices`, `PendingRarities` |

Les types et valeurs initiales exactes sont conservés dans `preuves/Schema_sauvegarde_0634.txt`. La sauvegarde transforme les objets non pris du jackpot temporaire (clé de coffre Y=3) en `FEchosDepthDrop` ; ces entrées ne restent pas comme coffre ordinaire dans le fichier. Les monnaies/statistiques déjà attribuées doivent rester uniques. Les réglages de profils et entrées doivent être vérifiés séparément dans leurs fichiers de configuration ; ne pas déduire leur stockage des seuls champs UEchosSave.

### Index pour une IA

`statistiques_0634.json` fournit le rang, l’ID interne, le nom, la valeur de base et le boss de déblocage. `index_fonctions_0634.csv` localise les définitions repérées dans les huit fichiers sources ; c’est un index textuel, non un analyseur C++ exhaustif. Utiliser les lignes et symboles comme point de départ puis lire le code réel. `chainage_0633_0634.csv` conserve les hashes attendus et calculés pour la migration finale.

# PARTIE D — Direction créative postérieure à la 0.6.34 (non implémentée)

## D01 — Décisions confirmées par le créateur après la version de référence

Le terme « profondeur » sera remplacé dans l’expérience utilisateur par « secteur ». Il y aura un spawn/tutoriel et sept secteurs de progression. L’ordre et les noms ci-dessous sont validés dans la conversation de reprise. Cette nouvelle nomenclature ne change pas rétroactivement les formules, données ni sauvegardes de la 0.6.34.

| Secteur | Nom validé | Rôle / intention |
|---|---|---|
| 0 | Forêt des Titans | Spawn, refuge et tutoriel : apprendre les mécaniques, améliorations et fonctionnement des bâtiments. |
| 1 | Val des Aurores | Premier secteur d’aventure. |
| 2 | Désert des Éternités | Décor désertique ; chaleur/refroidissement envisagés. |
| 3 | Terres du Silence | Identité glaciale ; froid/thermorégulation envisagés. |
| 4 | Terres de Cendres | Cendres, toxicité/corrosion envisagées. |
| 5 | Abysses Cristallins | Exploration cristalline et aquatique envisagée. |
| 6 | Evolaris : l’évolution perpétuelle | Mégapole futuriste technologique, digne de l’an 3777. |
| 7 | Confins de l’Infini | Verticalité, vol et exploration aérienne envisagés. |

Chaque secteur doit apporter un changement de gameplay, nouvelles compétences, nouveaux dangers, nouvelles mécaniques et sentiment d’évolution, pas seulement un autre décor. La structure exacte de l’infini au-delà du secteur 7, les fusions de concepts, les mécaniques définitives et les déblocages restent à récupérer ou à définir. Le robot est une direction de conception discutée, pas un modèle définitif intégré à la 0.6.34.

## D02 — Idées retrouvées, non validées comme règles finales

Le bloc-notes `Texte collé(3).txt` décrit des propositions intermédiaires : module de refroidissement/dissipateurs, thermorégulation/adhérence, protection anticorrosion/autoréparation, module amphibie/hydrojet, ailes/propulseurs, piratage de systèmes et contrôle d’accès, blindage magnétique et contrôle de polarité, éventuelles distorsions temporelles. Les noms intermédiaires Cité Fractale, Toundra des Aurores, Champs Magnétiques Brisés et Zone Magnétique ne sont pas les noms définitifs des secteurs. Ne pas présumer à quel secteur les mécaniques fusionnées ont été affectées. Le créateur a exprimé son souhait d’écarter marais et nécropole et de limiter les statues, sans imposer une règle technique non discutée.

Pour le tutoriel, parcours proposé (à préciser avec le créateur) : caméra/déplacements → combat et sécurité → statistiques, XP et absorption → loot et inventaire → bâtiments, économie et améliorations → accès au Val des Aurores. Le parcours doit apprendre par l’action sans imposer une longue lecture. Les modalités de répétition, récompenses et déblocages précis sont à valider.

**Règle de reprise :** ne pas convertir `depth` en huit indices bornés sans concevoir la migration des 30 boss, 34 statistiques, compteurs, sauvegardes, formules infinies, carte et économie. Conserver la 0.6.34 fonctionnelle comme point de retour. Créer une nouvelle branche de conception pour les secteurs et valider un plan d’intégration avant de coder.

Sources de cette partie : confirmations directes du créateur dans la conversation de reprise, bloc-notes `Texte collé(3).txt` et révision R1 du 18 décembre. Ces éléments sont postérieurs au périmètre logiciel demandé.
