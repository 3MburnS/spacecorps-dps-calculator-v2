# SpaceCorps Arsenal Lab 2.0.0 — installation iPhone

## Contenu

- `index.html` : application complète (calculs, inventaire, configurations et optimiseur).
- `manifest.webmanifest` : déclaration de l’application installable.
- `sw.js` : cache de l’application pour permettre son ouverture hors ligne après le premier chargement.
- La page Cibles inclut 11 raccourcis pour créer des cibles DV-1 personnalisées ; leurs HP doivent être renseignés depuis le Traveler’s Guide, avec l’absorption de 90 % préremplie.
- `icons/` : icônes de l’application.

Les captures du jeu sont chargées depuis le wiki officiel SpaceCorps : une connexion Internet est nécessaire pour les afficher. Les calculs et les données personnelles restent gérés localement dans le navigateur.

## Publier sur GitHub Pages

1. Décompresse l’archive sur ton ordinateur.
2. Ouvre ton dépôt GitHub. Fais une copie de sauvegarde de la version actuelle avant de remplacer ou d’ajouter des fichiers.
3. Envoie **le contenu** du dossier `SpaceCorps_Arsenal_Lab_2_0_0` à la racine du dépôt : `index.html`, `manifest.webmanifest`, `sw.js` et le dossier `icons`.
4. Dans GitHub, ouvre **Settings → Pages**.
5. Dans **Build and deployment**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`, puis valide.
6. Attends la publication GitHub Pages et ouvre l’adresse HTTPS du site.

## Installer sur iPhone

1. Ouvre l’adresse publiée dans **Safari** (pas dans le navigateur intégré de GitHub).
2. Appuie sur **Partager**.
3. Choisis **Sur l’écran d’accueil**.
4. Active **Ouvrir comme app web** si l’option apparaît, puis appuie sur **Ajouter**.

L’icône Arsenal Lab apparaît sur l’écran d’accueil. La sauvegarde des équipements et configurations reste dans le stockage local de Safari : utilise régulièrement **Paramètres → Exporter JSON** pour garder une copie transférable.

## Références de version

- Jeu : SpaceCorps 2027 **0.5.12**, 28/11/2026.
- Catalogue d’équipements : **0.5.11**, 22/11/2026. La mise à jour 0.5.12 ajoute le Deep Void et ses mécaniques, mais n’annonce pas de rééquilibrage des équipements ; le catalogue reste donc étiqueté 0.5.11.
- Captures : wiki officiel SpaceCorps.
