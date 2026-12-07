# Éischt Schrëtt – application (prototype)

Prototype de l'application mobile du cours « Éischt Schrëtt – Lëtzebuergesch fir Ufänger (Pre-A1) », leçons 1 à 5.
L'application fonctionne sur téléphone, tablette et ordinateur. On peut aussi l'installer sur l'écran d'accueil ; c'est une PWA, sans App Store.

## Contenu du dossier

| Élément | Rôle |
|---|---|
| `index.html` | L'application (mise en page et fonctionnement) |
| `data/lektiounen.json` | **Tout le contenu des leçons** (mots, dialogues, quiz…). C'est le seul fichier à modifier pour corriger ou ajouter du contenu. |
| `img/` | Illustrations et icônes |
| `audio/` | Enregistrements MP3 (vide pour l'instant) |
| `manifest.webmanifest`, `sw.js` | Installation sur le téléphone et fonctionnement hors ligne |

## Mettre l'application en ligne avec GitHub Pages (gratuit)

1. Créez un compte sur github.com (par exemple « allingua »).
2. Cliquez sur **New repository**, nommez-le `eischt-schrett` et choisissez **Public**. Avec un compte gratuit, Pages exige un dépôt public.
3. Cliquez sur **uploading an existing file** et glissez *le contenu* de ce dossier, c'est-à-dire index.html, data, img, audio, etc., pas le dossier lui-même. Cliquez ensuite sur **Commit changes**.
4. Ouvrez **Settings → Pages**, puis choisissez *Source : Deploy from a branch*, *Branch : main*, */ (root)*, et cliquez sur **Save**.
5. Après 1 à 2 minutes, l'application est disponible à l'adresse `https://allingua.github.io/eischt-schrett/`.
   - Sur iPhone, ouvrez l'adresse dans Safari, puis **Partager → Sur l'écran d'accueil**.
   - Sur Android, ouvrez-la dans Chrome, puis **⋮ → Installer l'application**.

## Ajouter les enregistrements audio

Les noms des fichiers suivent les numéros de piste du script d'enregistrement.

| Fichier | Contenu |
|---|---|
| `audio/track-01.mp3` | Piste 1 entière (bouton « Alles lauschteren » / « Ganzen Dialog ») |
| `audio/track-01-01.mp3`, `track-01-02.mp3`… | Optionnel : une réplique ou un mot par fichier (petits boutons ▶ à côté de chaque ligne) |

- Les numéros s'écrivent toujours sur deux chiffres : `track-05-03.mp3` correspond à la piste 5, ligne 3.
- Pour la piste 2, le dialogue 2 commence à la ligne 5, comme dans le script.
- Format conseillé : MP3 mono, 64–96 kbit/s.
- Si un fichier manque, l'application affiche simplement « Audio kënnt geschwënn ».

Pistes utilisées dans le prototype :

- Leçon 1 : pistes 1, 2 et 3.
- Leçon 2 : pistes 4 et 5.
- Leçon 3 : pistes 6 à 9.
- Leçon 4 : pistes 10 à 12.
- Leçon 5 : pistes 13 à 16.

Après chaque mise à jour du contenu, changez la version dans `sw.js` (par exemple `eischt-schrett-v3` → `v4`). Sinon, les téléphones garderont l'ancienne version en mémoire.

## Ajouter une leçon

Dans `data/lektiounen.json`, copiez le bloc d'une leçon existante, changez `id` (`l3`), `nr`, `titel`, `zil` et `bild`, puis remplissez les parties (`deeler`).

Chaque partie a un onglet (`tab`) et un type (`typ`).

**Onglets possibles :**

- `wierder` (Wierder)
- `lauschteren` (Lauschteren)
- `ueben` (Üben)
- `kann` (Dat kann ech!)

**Types disponibles :**

- `kaarten` : cartes de vocabulaire avec image et son
- `chips` : expressions
- `tipp` : encadré
- `dialog` : dialogue en bulles. Avec `"verstoppt": true`, le texte est caché jusqu'au clic.
- `bild` : grande image (carte…)
- `stëmmung` : visages d'humeur
- `quiz` : choix multiples avec correction immédiate
- `tabell` : tableau
- `profiler` : portraits à écouter
- `zouuerdnen` : tableau à compléter avec correction
- `badge` : badge personnalisé
- `cours` : activités à faire en classe
- `check` : liste « Dat kann ech! », qui fait avancer la barre de progression

La progression et les réponses sont enregistrées sur le téléphone de l'apprenant. Il n'y a ni compte ni donnée envoyée sur Internet.
