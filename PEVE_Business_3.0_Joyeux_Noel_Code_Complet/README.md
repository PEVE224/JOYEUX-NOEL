# PEVE Business 3.0 — Site Joyeux Noël

## Contenu
- `index.html` : site complet prêt à être ouvert dans un navigateur ou publié avec GitHub Pages.
- `assets/joie_au_ciel_source.mp3` : copie MP3 de l'audio fourni, conservée comme source de travail.
- `assets/audio_original_recu.m4a` : fichier audio original reçu.

## Fonctionnement
Le HTML est autonome : le logo et la piste audio utilisée par la page sont intégrés directement dans `index.html` (données embarquées). Les styles CSS et le JavaScript sont également inclus dans ce fichier. Il n'est donc pas nécessaire de charger les fichiers du dossier `assets` pour afficher la page actuelle.

## Tester
Ouvrir `index.html` avec Chrome, Edge ou Safari. La musique démarre après l'action volontaire du visiteur (validation du formulaire), selon les règles des navigateurs.

## Publier avec GitHub Pages
1. Créer un dépôt GitHub public.
2. Ajouter `index.html` à la racine du dépôt.
3. Dans Settings → Pages, choisir `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Enregistrer et attendre la publication GitHub Pages.

Vérifier les droits nécessaires avant toute diffusion publique de l'enregistrement musical.
