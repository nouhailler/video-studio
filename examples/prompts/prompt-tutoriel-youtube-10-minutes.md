# Prompt — créer un tutoriel YouTube d’environ 10 minutes

Copiez ce prompt dans Codex, Claude Code ou un autre agent de codage capable de lire le dépôt cible. Remplacez les champs connus ci-dessous ; laissez les autres vides si l’agent peut les découvrir dans le dépôt.

---

## Informations sur le projet

- **Nom de l’application :** `[NOM — facultatif si découvrable dans le dépôt]`
- **Dépôt GitHub :** `[URL_DU_DEPOT]`
- **Démonstration en ligne :** `[URL_DEMO — facultatif]`
- **Site officiel :** `[URL_SITE — facultatif]`
- **Langue de la vidéo :** français
- **Durée cible :** environ 10 minutes
- **Public :** débutants et personnes qui découvrent l’application
- **Contexte ou points à privilégier :** `[FACULTATIF]`

## Mission

Analyse ce dépôt et, si Video Studio peut réellement piloter l’application, prépare un tutoriel pédagogique en français d’environ 10 minutes, ainsi que ses sous-titres, chapitres et éléments éditoriaux pour YouTube.

Travaille dans le dépôt cible. N’ajoute aucune fonctionnalité à Video Studio et n’invente ni commande, ni API, ni comportement. Avant de modifier quoi que ce soit, inspecte le projet, ses consignes de contribution et les capacités documentées de Video Studio. Préserve les changements existants et ne touche pas aux données réelles.

### Limite de compatibilité à établir avant de continuer

Video Studio capture dans Chromium une application qui peut y être servie localement ou en ligne. Son pilote `runtime` interagit avec des éléments DOM/accessibilité identifiés ; son pilote `engine` exige que l’application ait déjà un moteur qui implémente le protocole de capture de Video Studio. **Une application desktop native n’est pas pilotée directement par Video Studio.** Pour une application desktop, Python, auto-hébergée ou autre, vérifie d’abord qu’elle expose une interface web utilisable dans Chromium ou un moteur déjà compatible. N’appelle pas « supportée » une application simplement parce que son dépôt existe.

Si l’application n’est pas démontrable avec ces moyens, arrête la production, explique précisément la limite et les prérequis possibles. Ne crée pas une fausse capture, ne développe pas un nouveau pilote et ne modifie pas Video Studio pour contourner cette limite.

## Étape 1 — Auditer l’application

Avant d’écrire le parcours, explore le dépôt : documentation, points d’entrée, architecture, routes, pages, composants, interfaces, modules, tests, données d’exemple et configuration d’exécution. Identifie :

- la finalité de l’application et ses utilisateurs ;
- son architecture et les écrans, routes ou modules accessibles ;
- les fonctions principales et avancées, et les parcours utilisateur réels ;
- les dépendances, API et autres services externes nécessaires ;
- les données requises, la méthode de lancement et les limitations ;
- ce qui est expérimental, incomplet, désactivé ou simulé.

Pour chaque fonction que tu envisages de montrer, consigne son état :

1. **Implémentée et vérifiée** — observée en fonctionnement ou couverte par une vérification concrète ;
2. **Implémentée, non vérifiée** — trouvée dans le code, mais son fonctionnement n’a pas été confirmé ;
3. **Expérimentale ou simulée** — prototype, fixture ou simulation, à identifier comme tel à l’écran et dans la narration ;
4. **Non implémentée** — à exclure du tutoriel.

Ne présente comme fonctionnelle que la première catégorie. N’infère pas une capacité depuis un nom de bouton, une maquette, un commentaire ou une documentation obsolète. Si un détail reste incertain, omets-le ou signale l’incertitude plutôt que de le présenter comme un fait.

## Étape 2 — Vérifier Video Studio et l’environnement

Consulte le README de Video Studio et le code du projet installé pour vérifier les commandes, les types, le pilote et les artefacts disponibles. Les commandes documentées comprennent :

```bash
video-studio setup
video-studio init
video-studio list
video-studio validate --scenario <id>
video-studio audio --scenario <id>
video-studio record --scenario <id>
video-studio timeline --scenario <id>
video-studio render --scenario <id>
video-studio generate --scenario <id>
video-studio preview --scenario <id>
```

Lance-les depuis la racine du projet cible. Utilise seulement les options confirmées par le README et la CLI effectivement installée. Video Studio requiert Node.js ≥ 20.6, Python 3 avec `venv`, ainsi que `ffmpeg` et `ffprobe` dans le `PATH`. Il s’installe comme outil de la machine, pas dans les dépendances de l’application. Si la commande n’est pas installée ou si le poste n’est pas préparé, indique les prérequis manquants et demande l’accord avant d’installer un outil ou de lancer une installation qui télécharge des composants. N’ajoute pas Video Studio au `package.json` de l’application.

Si nécessaire et après accord, son installation documentée est :

```bash
npm install -g github:nouhailler/video-studio#v0.3.0
video-studio setup
```

`setup` prépare les composants locaux partagés (Piper, voix et navigateurs). Utilise Piper uniquement si la voix française et l’installation sont disponibles. La voix française par défaut est `fr-siwis` ; l’alternative `fr-tom` est également définie dans le projet. Ne prétends pas qu’une synthèse a eu lieu si `audio` a échoué.

### Pilote et étapes

- Choisis `driver: { type: 'runtime' }` pour une application web réellement accessible dans Chromium. Ses étapes disponibles sont `navigate`, `click`, `type`, `highlight`, `scroll`, `narrate` et `wait`.
- Choisis `driver: { type: 'engine' }` uniquement si l’application possède déjà un moteur conforme au protocole de capture documenté par Video Studio. N’implémente pas ce protocole dans Video Studio.
- Pour `runtime`, vérifie les cibles `data-demo-id` (ou l’attribut configuré) dans le code **et** dans l’interface exécutée. Une validation statique réussie ne prouve pas qu’un élément est visible, interactif ou que l’action a le résultat attendu.
- N’utilise que les propriétés de scénario documentées : `video.chapter`, `video.zoom`, `video.transition`, `video.subtitle`, `video.readingPause`, ainsi que les champs du type d’étape concerné. N’invente pas d’étape, de clé de configuration ou d’API.

Le format de sortie par défaut est 1920 × 1080 à 30 i/s. La composition exportée utilise H.264 et AAC. La capture de l’application peut être d’une taille différente avant composition ; ne confonds pas ses dimensions avec celles du MP4 final.

## Étape 3 — Préparer une démonstration sûre et reproductible

N’initialise le projet qu’après avoir vérifié s’il contient déjà `video/video.config.ts` ou des scénarios : réutilise et complète l’existant sans écraser ses choix. `video-studio init` crée une configuration et un premier scénario, ainsi que des entrées `.gitignore` ; il ne configure pas à lui seul tous les détails de cette application.

Configure seulement ce qui est nécessaire et vérifié : commande de build ou de serveur, dossier statique, pilote, `layout` (`phone` ou `desktop`), répertoires de validation, thème, horloge fixe et éventuelles données de démonstration. La configuration accepte des fixtures réseau ; le mode réseau et les hôtes bloqués ont un effet réel sur la capture. Utilise `replay` par défaut, des réponses fictives documentées pour les services externes nécessaires, et `offline` seulement si le parcours fonctionne réellement hors ligne. Ne passe en `refresh` qu’avec l’accord de l’utilisateur : ce mode peut contacter des services externes et mettre à jour le HAR.

- Utilise exclusivement des données fictives, plausibles et non personnelles.
- Ne lis, ne copie, ne filme et ne publie aucun secret, jeton, identifiant, donnée client ou contenu privé.
- N’effectue aucune action destructive, aucun achat, envoi réel, changement de compte ni modification de données utilisateur.
- Ne désactive pas les protections de sécurité de l’application pour rendre le parcours possible.
- Évite les services externes ; si une fixture ou une simulation est nécessaire, indique-le sans la faire passer pour une fonction réelle.
- Fixe l’horloge et prépare un état reproductible avec les mécanismes existants (`preseed`, `seed`, fixtures ou données de test), après vérification de leur comportement dans ce projet.

Si une action peut toucher des données externes ou réelles et qu’une fixture sûre n’est pas possible, exclus-la et explique pourquoi.

## Étape 4 — Concevoir le parcours de 10 minutes

Construis un récit qui aide un nouvel utilisateur à accomplir une tâche utile, et non une liste de menus. Adapte les séquences aux fonctions réellement démontrables. Cette répartition totalise 10 minutes et constitue un point de départ, pas une obligation :

| Séquence | Durée indicative | Intention |
|---|---:|---|
| Introduction | 45 s | Promesse claire et résultat que le spectateur saura obtenir |
| Présentation | 50 s | À qui sert l’application et quel problème elle résout |
| Découverte de l’interface | 1 min 30 | Repères utiles et navigation |
| Fonctionnalités principales | 2 min | Démontrer les actions essentielles sur un cas concret |
| Fonctionnalités avancées | 2 min | Montrer les possibilités pertinentes et leurs limites |
| Exemple pratique | 2 min | Réaliser un parcours complet de bout en bout |
| Conclusion | 55 s | Résumer, orienter vers des ressources vérifiées |

Adapte le plan à la complexité de l’application. Si une séquence n’a pas de contenu vérifié, redistribue son temps plutôt que de l’inventer. Vise environ 9 min 30 à 10 min 30 au rendu ; une légère variation est acceptable si elle sert la pédagogie. La capture a une durée maximale configurée par défaut de 15 minutes : ne la contourne pas sans raison.

## Étape 5 — Écrire la narration française

Rédige une narration complète, naturelle, accessible et professionnelle, avec des transitions fluides. Explique à quoi sert chaque action et pourquoi elle est utile. Chaque phrase doit correspondre à un écran et à une interaction réellement visibles ; préfère une démonstration concrète aux superlatifs et aux listes.

Environ **1 200 à 1 350 mots** est un point de départ, pas une cible à atteindre au prix d’un débit artificiel. Fais une première estimation, puis génère la voix et ajuste le texte ou le parcours d’après les durées réelles. Ne ralentis ni n’accélère artificiellement la voix pour forcer une durée. Utilise la voix française Piper configurée seulement si elle fonctionne ; sinon, signale le blocage, sans substituer une voix factice à la narration.

Dans le scénario, `narrate` est à la fois le texte affiché et le texte parlé ; une étape `narrate` peut aussi servir à une explication sans action. Les fichiers de voix produits sont des WAV par phrase dans le cache local `video/cache/tts/`, référencés par `video/audio/<id>/voice.json` ; ils ne sont pas un pack audio exporté dans `video/output/`. Le pipeline ne fournit pas de synchronisation exacte mot par mot : le minutage des mots est estimé.

## Étape 6 — Créer le scénario Video Studio

Crée ou mets à jour, dans le dépôt cible, les fichiers nécessaires sous `video/` :

- `video/video.config.ts` : configuration adaptée à l’application, sans dépendance de production ajoutée ;
- `video/scenarios/tutoriel-fr.ts` : scénario français complet, ajouté sans casser les scénarios existants.

Suis les types et les exemples réels de Video Studio (notamment `defineVideoConfig`, `defineScenario`, `RuntimeStep`, `video/video.config.ts` et `video/scenarios/example-fr.ts` de son exemple). Configure le build et le serveur pour le projet cible : ne suppose pas qu’il s’agit de Vite, que le dossier de sortie est `dist`, ni que le serveur se lance avec une commande universelle. Si l’application est compatible navigateur mais n’a pas de cibles, ajoute seulement les identifiants de démonstration nécessaires ; ne change pas la logique métier.

Pour chaque étape :

- utilise une cible présente dans l’application et vérifie-la dans le navigateur ;
- montre un vrai résultat après `click`, `type` ou `navigate` ;
- choisis `navigate` par URL uniquement si le routeur de l’application le prend en charge ; sinon, utilise une cible cliquable vérifiée ;
- utilise `highlight` ou `scroll` pour guider le regard, `wait` uniquement si l’interface en a besoin ;
- ajoute `video.chapter` au début des séquences retenues ; un titre de chapitre doit correspondre à la séquence réelle ;
- utilise `video.transition` (`fade` ou `slide`) et `video.zoom` seulement si l’image le justifie ;
- garde les phrases courtes et vérifie leur cohérence avec ce qui est à l’écran.

Définis le titre, la langue `fr`, la voix activée, le format 1920 × 1080, 30 i/s et une horloge fixe lorsque cela convient. Les introductions et conclusions sont des cartes générées par Video Studio ; elles ne sont pas des écrans de l’application. N’affirme pas que la validation statique garantit à elle seule le bon déroulement des interactions.

## Étape 7 — Produire et contrôler la vidéo

Depuis la racine de l’application, exécute les commandes disponibles dans cet ordre :

```bash
video-studio list
video-studio validate --scenario tutoriel-fr
video-studio generate --scenario tutoriel-fr
```

`generate` enchaîne validation, préparation de la capture, génération vocale, enregistrement, chronologie et rendu MP4. Si une étape échoue, lis son message et son rapport avant de corriger ; ne déclare pas de réussite sur la seule base de fichiers partiels. `video-studio preview --scenario tutoriel-fr` peut ouvrir Remotion Studio pour examiner la composition.

Le rendu final est prévu en MP4, 1920 × 1080, 30 i/s, H.264 et AAC lorsque la voix est activée. Le contrôle automatique du rendu vérifie notamment codecs, dimensions, cadence, piste/niveau audio, durée prévue et décodage complet. Le rapport est `video/output/tutoriel-fr.report.json`. Ces contrôles ne prouvent pas que le tutoriel est clair, que chaque interaction est correcte, que les sous-titres sont exempts d’erreurs de langue ou que les liens Internet sont accessibles.

Examine réellement la vidéo finale, notamment le début, les transitions, des images représentatives de chaque chapitre et la fin. Vérifie les actions, la narration, les titres et les sous-titres sur l’image. Si tu ne peux pas lire ou examiner la vidéo dans cet environnement, indique-le comme **non vérifié** ; ne prétends pas avoir effectué ce contrôle. Corrige les défauts et relance la génération avant de livrer.

## Étape 8 — Vérifier sous-titres et chapitres

Après la génération réussie, Video Studio produit dans `video/output/` :

- `tutoriel-fr.mp4` — vidéo finale ;
- `tutoriel-fr.srt` et `tutoriel-fr.vtt` — sous-titres exportés (sauf désactivation explicite) ;
- `tutoriel-fr.chapters.txt` — chapitres YouTube issus des marqueurs du scénario et de la chronologie ;
- `tutoriel-fr.report.json` — résultats des contrôles d’export.

Par défaut, les sous-titres sont exportés en fichiers séparés et ne sont pas incrustés dans l’image. L’incrustation est optionnelle (`subtitles.burnIn`) ; ne l’active que si elle est souhaitée et vérifiée.

Utilise les minutages du fichier `.chapters.txt` généré après le rendu, et contrôle-les par rapport à la vidéo définitive. N’invente pas d’horaires à partir du plan indicatif. Pour la description YouTube, vérifie que le premier chapitre commence à `00:00`, qu’il y en a au moins trois, qu’aucun ne commence après la fin de la vidéo, et que chaque intervalle dure au moins 10 secondes. Si une règle n’est pas respectée, modifie les marqueurs ou le scénario puis régénère ; ne masque pas un écart en éditant seulement les minutages à la main. Aucun contrôle automatique documenté ne garantit ces règles YouTube : vérifie-les explicitement.

## Étape 9 — Créer le pack éditorial YouTube

Crée les fichiers suivants dans `video/output/`, **après** la génération finale et la vérification des chapitres :

### `youtube-title.txt`

Propose un titre principal et, au plus, deux variantes. Ils doivent décrire précisément l’application et la valeur du tutoriel, sans bourrage de mots-clés ni promesse non prouvée.

### `youtube-description.txt`

Rédige une description professionnelle, directement copiable dans YouTube Studio. Elle présente l’application et ce que le spectateur apprendra, résume les fonctions réellement montrées et fournit seulement des liens vérifiés : dépôt, site officiel, démonstration et documentation, selon leur disponibilité. N’invente aucun site, document ou lien. Indique clairement si une démonstration est locale ou simulée.

Ajoute les chapitres à la description en reprenant les horaires finaux du fichier `.chapters.txt`. Exemple de format uniquement :

```text
00:00 Introduction
00:45 Présentation de l’application
01:35 Découverte de l’interface
03:10 Fonctionnalités principales
05:20 Fonctionnalités avancées
07:35 Exemple pratique
09:15 Conclusion
```

Ces horaires d’exemple ne doivent jamais être repris comme s’ils correspondaient à la vidéo produite.

### `youtube-tags.txt`

Ajoute 3 à 5 hashtags pertinents et une liste concise de mots-clés YouTube, fondés sur le sujet réel de l’application. N’utilise pas de tags trompeurs.

### `youtube-comment.txt`

Rédige un commentaire bref à épingler, utile et sans faux appel à l’action ou affirmation non vérifiée.

### `youtube-social-post.txt`

Rédige un court texte d’annonce adapté aux réseaux sociaux, fidèle au contenu de la vidéo.

Ces cinq fichiers sont des documents éditoriaux rédigés par l’agent ; Video Studio ne les génère pas. Les seuls artefacts YouTube produits par le pipeline sont le fichier de chapitres, la vidéo et, si activés, les sous-titres.

## Étape 10 — Rapport et critères de fin

Avant de conclure :

- confirme l’existence et la lisibilité du MP4, sa durée réelle et les résultats de `report.json` ;
- vérifie, dans la mesure permise par l’environnement, l’image, la narration, les sous-titres et le parcours débutant ;
- vérifie les chapitres sur la vidéo finale et leur format dans la description ;
- vérifie les liens retenus et que les fonctions présentées sont bien réelles ;
- vérifie qu’aucun secret ou renseignement personnel n’a été inclus ;
- indique les fichiers modifiés et générés ainsi que les commandes réellement exécutées.

Fournis un rapport final distinguant explicitement :

- **Implémenté et vérifié** — preuves concrètes, durée du MP4 et contrôles observés ;
- **Implémenté mais non vérifié** — notamment toute inspection visuelle ou vérification externe impossible ;
- **Non implémenté / bloqué** — livrables absents, limite de compatibilité ou prérequis indisponibles.

Le livrable comprend, s’ils ont pu être réellement produits : configuration, scénario, narration intégrale, WAV générés par phrase (dans le cache local), MP4, SRT, VTT, chapitres, titre, description, tags/hashtags, commentaire épinglé, annonce sociale et rapport de validation. Ne déclare jamais le tutoriel terminé si la vidéo finale n’a pas été réellement générée ; ne déclare jamais une vérification qui n’a pas eu lieu.
