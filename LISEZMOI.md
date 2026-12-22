# LUVORA sur Netlify — lien et QR code réels

## Les fichiers
- `index.html` : page d'accueil. `creer.html` : éditeur de lettres, et page que le destinataire ouvre (`/l/<code>`).
- `netlify/functions/letters.mjs` : le serveur (enregistre et renvoie les lettres, avec Netlify Blobs).
- `netlify.toml` et `package.json` : la configuration. Ne les supprime pas.

## Mettre en ligne (méthode recommandée : GitHub + Netlify)
1. Crée un compte gratuit sur github.com, puis un nouveau dépôt (« New repository ») nommé `luvora`.
2. Envoie-y les fichiers :
   - **Ordinateur** : « Add file » → « Upload files », glisse tout le contenu du dossier (y compris le dossier `netlify`).
   - **Téléphone** : téléverse `index.html`, `creer.html`, `netlify.toml`, `package.json` avec « Upload files ». Puis « Create new file », tape `netlify/functions/letters.mjs` comme nom de fichier, colle le contenu du fichier `letters.mjs`, et valide.
3. Crée un compte sur netlify.com (connecte-le avec GitHub).
4. « Add new project » → « Import an existing project » → GitHub → choisis `luvora`. Laisse la commande de build vide. Clique sur « Deploy ».
5. Ouvre l'adresse `xxx.netlify.app` affichée. Crée une lettre, publie-la à l'étape 6, puis ouvre le lien dans un onglet de navigation privée pour vérifier.
Chaque modification envoyée sur GitHub redéploie le site automatiquement.

## Variante avec ordinateur : Netlify CLI
`npm install -g netlify-cli`, puis `npm install`, puis `netlify login`, puis `netlify deploy --prod` (accepte de créer un nouveau projet). Pour tester avant : `netlify dev`.

## À éviter
Le « glisser-déposer » (Netlify Drop) : d'après les réponses du support Netlify que j'ai lues, il ne prend pas bien en charge les fonctions. La documentation a peut-être changé depuis : si tu essaies, vérifie que la fonction `letters` apparaît dans l'onglet Functions.

## Quand ça ne marche pas
- « Impossible de publier » à l'étape 6 : ouvre Netlify → ton projet → Logs → Functions, et regarde l'erreur de la fonction `letters`.
- Lien « introuvable » : vérifie que `netlify.toml` est bien à la racine du dépôt.
- Les lettres enregistrées se voient dans Netlify → ton projet → Blobs.

## Avant d'annoncer le site
- **Quotas** : vérifie les limites actuelles du plan gratuit de Netlify (appels de fonctions, stockage, bande passante). Netlify a changé son système de tarification récemment.
- **Une lettre fait au maximum environ 1 Mo** (les photos sont réduites automatiquement). La musique en fichier n'est pas enregistrée, seuls les liens YouTube et Spotify le sont.
- **Confidentialité** : chaque lettre n'est accessible qu'avec son lien (12 caractères aléatoires). Le code et le message du coffre restent lisibles pour quelqu'un qui inspecte la page.
- **Abus** : pas encore de limite de débit ni de bouton de suppression ou de signalement. À ajouter avant le lancement.
- **Pages légales** : mentions légales et politique de confidentialité à rédiger (les photos sont des données personnelles).
- **Nom de domaine** : tu pourras brancher le tien (par exemple luvora.com, si disponible) dans les paramètres du projet Netlify.
