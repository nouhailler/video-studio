# video-studio

Génération **automatique** de tutoriels vidéo à partir de vos applications web réelles.

Un scénario TypeScript, versionné avec l'application, est joué dans un vrai navigateur, filmé,
doublé par une voix de synthèse **locale**, sous-titré, chapitré et exporté en MP4 prêt pour YouTube.
Aucune API payante ni service cloud.

```text
VIDEO STUDIO
[1/6] Validation du scénario          OK
[2/6] Préparation des données         OK
[3/6] Génération de la voix           OK
[4/6] Enregistrement du parcours      OK
[5/6] Composition de la vidéo         OK
[6/6] Exportation MP4                 OK
```

Sorties : `<id>.mp4` (H.264 1920×1080 30 i/s, AAC), `<id>.srt`, `<id>.vtt`, `<id>.chapters.txt`
(chapitrage YouTube) et `<id>.report.json` (vérifications de l'export).

Né du projet [Astror](https://github.com/nouhailler/astror), puis extrait pour servir à toutes les applications.

---

## Installation

video-studio est un **outil de votre machine**, pas une dépendance de vos applications : on
l'installe une fois, globalement, et il ne s'ajoute jamais au `package.json` d'un projet. Les
déploiements (Cloudflare Pages, etc.) n'installent donc rien de plus.

Prérequis : Node ≥ 20.6, Python 3 avec `venv`, FFmpeg (`ffmpeg` et `ffprobe` dans le PATH).

```bash
npm install -g github:nouhailler/video-studio#v0.3.0
```

(L'avertissement npm sur le script d'installation d'esbuild est sans conséquence.)
Mise à jour : la même commande avec la nouvelle étiquette.

Une fois par machine — venv Piper, voix FR/EN, Chromium pour Playwright et navigateur de rendu de
Remotion, partagés par tous les projets dans `~/.cache/video-studio` :

```bash
video-studio setup
```

Dans un projet (React, Vue, HTML statique, Flutter Web…) :

```bash
video-studio init
```

`init` crée `video/video.config.ts`, un premier scénario `video/scenarios/presentation-fr.ts` et
les entrées `.gitignore` des fichiers générés. Il ne touche ni au `package.json` ni aux
dépendances ; le projet n'a même pas besoin d'en avoir un. Les imports
`'@nouhailler/video-studio'` des fichiers `video/` sont résolus par la CLI elle-même. Seul ce
dossier `video/` (configuration et scénarios, quelques Ko) est versionné avec l'application.

### Projets qui avaient video-studio en dépendance (≤ 0.2)

```bash
npm uninstall @nouhailler/video-studio
```

Puis retirer les scripts `video:*` du `package.json` et lancer `video-studio <commande>`
directement. Le dossier `video/` reste tel quel. Un dossier `node_modules/.remotion` laissé par
l'ancienne version peut être supprimé.

## Commandes

| Commande | Rôle |
|---|---|
| `video-studio list` | Scénarios du projet et ce qui a été produit |
| `video-studio validate --scenario <id>` | Contrôle statique (cibles présentes dans le code, voix, horloge…) |
| `video-studio audio --scenario <id> [--force]` | Narration (cache par empreinte) |
| `video-studio record --scenario <id>` | Joue et filme le scénario |
| `video-studio timeline --scenario <id>` | Construit la chronologie et les sous-titres/chapitres |
| `video-studio render --scenario <id>` | Chronologie + rendu + vérification de l'export |
| `video-studio generate --scenario <id>` | Toutes les étapes, dans l'ordre |
| `video-studio preview --scenario <id>` | Remotion Studio sur la dernière capture |
| `video-studio setup [voix]` | Installation (voix supplémentaire possible, ex. `de_DE-thorsten-medium`) |
| `video-studio init [--layout desktop]` | Initialise un projet |

Toutes les commandes se lancent depuis la racine du projet. Options : `--config <fichier>`
(défaut `video/video.config.ts`), `--no-build`, `--headed`, `--network replay|refresh|offline`.

## Configuration (`video/video.config.ts`)

```ts
import { defineVideoConfig } from '@nouhailler/video-studio'
import presentation from './scenarios/presentation-fr'

export default defineVideoConfig({
  name: 'Mon app',
  app: { build: 'npm run build', staticDir: 'dist' },     // ou app.command: 'npm run preview -- --port {port}'
  driver: { type: 'runtime' },                            // voir « Pilotes »
  layout: 'phone',                                        // 'phone' (PWA mobile) ou 'desktop'
  scenarios: [presentation],
  validation: { sourceDirs: ['src'] },
  theme: {
    brand: 'Mon app', logo: 'assets/logo.svg', url: 'mon-app.exemple.org',
    colors: { accent: '#d9b36c', accentLight: '#efce8c', accentDark: '#b8924c' },
    fontCss: ['@fontsource/inter/400.css'], fonts: { sans: "'Inter', sans-serif" },   // police installée dans le projet
    labels: { chapter: 'Chapitre', tutorial: 'Tutoriel', intro: 'Introduction', outro: 'Conclusion' },
  },
  // Données de démonstration posées avant le chargement (jamais vos données réelles) :
  preseed: () => ({ 'monapp_onboarded': '1' }),
  network: {
    fixtures: [{ id: 'meteo', match: /api\.open-meteo\.com/, file: 'meteo.json', contentType: 'application/json', nature: 'simulé' }],
  },
  pronunciations: { fr: [[/mon-app\.exemple\.org/g, 'mon app point exemple point org']] },
})
```

Autres réglages (valeurs par défaut entre parenthèses) : `capture` (viewport selon `layout`,
`stepTimeoutMs` 10000, `breathMs` 650, `tailMs` 1200, `locale` fr-FR, `timezone` Europe/Paris),
`output` (1920×1080, 30 i/s, `crf` 18, `concurrency` 2, `timeoutMs` 120000 ; en cas de délai dépassé, le
rendu est relancé une fois avec un seul onglet), `narration` (pauses 300 / 550 ms),
`voices` / `defaultVoice` (fr-siwis, fr-tom, en-alba), `voicesDir`, `subtitles`
(42 caractères × 2 lignes, incrustation désactivée), `verifyRestore`.

## Scénarios

```ts
import { defineScenario, type RuntimeStep } from '@nouhailler/video-studio'

export default defineScenario<RuntimeStep>({
  id: 'presentation-fr',
  video: {
    title: 'Découvrez Mon app', language: 'fr', voiceEnabled: true,
    resolution: { width: 1920, height: 1080 }, fps: 30,
    clock: '2026-11-20T21:30:00+01:00',                 // heure simulée → prises reproductibles
    location: { city: 'Paris', lat: 48.8566, lng: 2.3522 },
    intro: { title: 'Découvrez Mon app', tagline: '…', narration: 'Texte parlé de l’intro.' },
    outro: { title: '…', bullets: ['…'], links: [{ label: 'Application', url: 'https://…' }], narration: '…' },
    firstChapter: 'Premiers pas',
  },
  scenario: {
    name: 'presentation-fr', label: 'Présentation',
    steps: [
      { type: 'highlight', target: 'liste', narrate: 'Affiché et parlé.', video: { zoom: 1.2 } },
      { type: 'type', target: 'recherche', text: 'Lune', narrate: '…' },
      { type: 'click', target: 'objet-lune', narrate: '…' },
      { type: 'navigate', target: 'menu-carnet', narrate: '…', video: { chapter: 'Le carnet', transition: 'fade' } },
      { type: 'navigate', url: '/reglages', narrate: '…' },   // pushState + popstate (routeurs SPA)
      { type: 'narrate', text: '…' },
      { type: 'wait', ms: 1500 },
    ],
  },
})
```

- `narrate` est à la fois affiché et parlé ; `video.narration.text` surcharge le texte parlé ;
  `video.narration: false` rend une étape muette.
- Métadonnées d'étape : `chapter`, `zoom` (1 – 1,6), `transition` (`fade` | `slide`), `subtitle`, `readingPause`.
- `voiceEnabled: false` : durées estimées, sous-titres conservés, vidéo sans narration.
- Une langue par tutoriel (`presentation-fr`, `presentation-en`).

## Pilotes

### `runtime` — pour toute application

video-studio injecte son propre moteur dans la page. Il suffit de poser des attributs
`data-demo-id="…"` (configurable : `driver.targetAttribute`) sur les éléments à montrer. Étapes :
`navigate` (`url` ou `target`), `click`, `type` (compatible React/Vue), `highlight`, `scroll`,
`narrate`, `wait`. Après une navigation, le moteur attend que le DOM soit calme (et que
`driver.loadingSelector` ait disparu, si fourni).

- `click` : si la cible ne porte pas d'action elle-même mais contient un élément actionnable
  (bouton, lien, rôle ARIA, nœud Flutter `flt-tappable`) qui la recouvre presque entièrement, c'est
  lui qui reçoit le clic. Un petit bouton à l'intérieur d'une carte n'est jamais choisi.
- `type` : la cible peut être le champ lui-même ou un conteneur qui contient le champ.
- `navigate` par `target` échoue si le clic n'a rien changé (ni DOM, ni URL) : pas de vidéo fausse.

### Applications Flutter Web

Flutter dessine dans un canvas : pas de `data-demo-id`. On cible l'arbre d'accessibilité.

1. Envelopper les widgets à montrer : `Semantics(identifier: 'recherche', child: …)`.
2. Activer l'arbre d'accessibilité **seulement en capture**, avant `runApp` :

   ```dart
   if (Uri.base.queryParameters['capture'] == '1') {
     SemanticsBinding.instance.ensureSemantics();   // import 'package:flutter/semantics.dart'
   }
   ```

3. Configuration :

   ```ts
   app: { build: 'flutter build web --release', staticDir: 'build/web' },
   driver: { type: 'runtime', url: '/?capture=1', targetAttribute: 'flt-semantics-identifier' },
   validation: { sourceDirs: ['lib'] },   // lit les Semantics(identifier: …) des fichiers .dart
   preseed: () => ({ 'flutter.ma_cle': 'true' }),   // SharedPreferences web : préfixe « flutter. », valeur JSON
   ```

Ce qui a été vérifié sur une vraie application (Boulangeor) : surbrillance, clic (onglets, cartes),
saisie dans un `TextField`, défilement jusqu'à un élément hors écran, attente après navigation.
Conseils : poser l'identifiant sur le widget cliquable ou **sous** lui (par exemple dans l'`InkWell`
d'une carte) ; une navigation `Navigator` ne change pas l'URL, utiliser `navigate` avec `target`.

### `engine` — l'application a son propre moteur de démo

C'est le cas d'Astror (`src/demo/`). Le moteur de l'app doit parler le **protocole de capture** :

1. lire la requête injectée dans `window[globals.request]` avant le chargement
   (`{ scenario, options: { holdMs, speed, syncMark, stepTimeoutMs, breathMs }, seed }`) ;
2. afficher une mire magenta plein écran (`#ff00ff`) ~500 ms et émettre `sync:mark` au moment où elle est peinte ;
3. pousser les événements `{ type, t, epoch, step?, data? }` dans `window[globals.events]` :
   `scenario:start|end`, `step:start|end`, `narration:show|hide`, `navigation:complete`,
   `cursor:move`, `action:click|type`, `highlight:show|hide` (avec `rect` et `viewport`), `action:error` ;
   `t` vient de l'horloge réelle `window[globals.realClock].now()` (l'horloge de la page est simulée) ;
4. tenir chaque étape au moins `holdMs[i]` ms après `narration:show` ;
5. publier `{ ok, error?, step? }` dans `window[globals.result]` ; exposer `window[globals.stop]()`
   qui restaure l'application (vérifiable avec `verifyRestore`).

Le moteur de `src/runtime/engine.ts` est une implémentation de référence.

## Créer son premier tutoriel YouTube de 10 minutes

L'exemple de référence guide un agent de codage pour analyser une application, construire un parcours pédagogique démontrable, préparer la narration française et produire la vidéo, les sous-titres, les chapitres et le pack éditorial YouTube. Il distingue les fonctions vérifiées des simulations et des limites du projet.

Ouvrez et copiez le [prompt complet](examples/prompts/prompt-tutoriel-youtube-10-minutes.md), renseignez les informations connues sur le dépôt cible, puis transmettez-le à Codex, Claude Code ou un agent capable d'inspecter ce dépôt. Les renseignements déjà présents dans le dépôt peuvent rester vides.

Video Studio s'installe une fois sur la machine avec Node.js ≥ 20.6, Python 3 avec `venv` et FFmpeg :

```bash
npm install -g github:nouhailler/video-studio#v0.3.0
video-studio setup
```

Dans le projet cible, `video-studio init` initialise `video/` sans modifier son `package.json`. Adaptez ensuite la configuration et le scénario à l'application, vérifiez les cibles et lancez :

```bash
video-studio validate --scenario tutoriel-fr
video-studio generate --scenario tutoriel-fr
video-studio preview --scenario tutoriel-fr
```

`generate` enchaîne validation, préparation, voix, capture, chronologie et export. Les commandes et options disponibles sont décrites dans la section [Commandes](#commandes). Le pilote `runtime` nécessite une interface accessible dans Chromium ; le pilote `engine` n'est approprié que si l'application implémente déjà son protocole. Une application desktop native n'est pas directement pilotée.

Les artefacts générés sont dans `video/output/` : `tutoriel-fr.mp4`, `.srt`, `.vtt`, `.chapters.txt` et `.report.json`. Les fichiers audio WAV par phrase se trouvent dans le cache local `video/cache/tts/` et sont référencés par `video/audio/tutoriel-fr/voice.json`. Les contrôles automatiques d'export sont consignés dans le rapport ; l'inspection visuelle, la qualité pédagogique et les liens externes doivent être vérifiés séparément.

Le prompt demande aussi à l'agent de rédiger `youtube-title.txt`, `youtube-description.txt`, `youtube-tags.txt`, `youtube-comment.txt` et `youtube-social-post.txt` dans `video/output/`. Ces éléments éditoriaux ne sont pas générés par Video Studio ; la description doit reprendre les chapitres calculés après la vidéo finale. Exemple de forme (horaires fictifs) :

```text
00:00 Introduction
00:45 Présentation de l'application
01:35 Découverte de l'interface
03:10 Fonctionnalités principales
05:20 Fonctionnalités avancées
07:35 Exemple pratique
09:15 Conclusion
```

## Garanties

- **Synchronisation** : la voix est générée avant la capture ; chaque étape est tenue la durée réelle
  de sa voix ; la mire est repérée image par image ; chaque phrase est posée à l'instant exact de sa
  narration. Bornes de phrases exactes ; minutage mot à mot estimé si le TTS ne fournit pas d'alignement.
- **Déterminisme** : horloge et position simulées, service workers bloqués, notifications refusées,
  fixtures réseau + cache HAR rejoué, APIs d'IA (OpenRouter, Anthropic, OpenAI, Gemini, Mistral) toujours bloquées.
- **Arrêt explicite** plutôt qu'une vidéo incomplète : élément introuvable, écran non stabilisé, page
  plantée, voix obsolète ou manquante, narration absente ou superposée, mire introuvable, store non
  restauré… Rapport dans `capture.json` / `report.json` (+ `failure.png`).
- **Export vérifié** : H.264, résolution, cadence, piste AAC non muette, durée exacte, décodage complet.

## Exemple

`example/` contient une application HTML statique et sa configuration (pilote runtime, mise en page bureau) :

```bash
npm run example
```

## Licences

Code : MIT. Dépendances notables : [Remotion](https://www.remotion.dev/license) (gratuit pour les
particuliers et structures ≤ 3 personnes, licence d'entreprise au-delà), Playwright (Apache-2.0),
`piper-tts` (GPL-3.0, installé dans un venv et exécuté comme programme externe), voix Piper (voir les
fiches des modèles sur rhasspy/piper-voices), polices Fontsource (OFL-1.1).

## Limites

- Format vertical 9:16 non encore proposé (mises en page : `phone`, `desktop`).
- Navigation `url` : SPA à base de `history`/`popstate` ; un rechargement complet de page interrompt le moteur injecté.
- Capture d'écran en pixels CSS : le screencast de Chromium ignore `deviceScaleFactor` (en `phone`,
  430×932). La taille réelle est mesurée et inscrite dans `capture.json`.
- Minutage mot à mot estimé avec les voix Piper actuelles.
