# Notre Renaissance V0.3 — Portail & livre animé

## Contenu
- Portail lumineux à ouverture progressive et particules dorées.
- Phénix qui apparaît, papillons flottants, livre dont les pages s’ouvrent.
- Drapeaux LGBTQIA+ ondulants, reflets lumineux, transitions entre chapitres.
- Bouton « Revoir l’ouverture » depuis l’accueil et les paramètres.
- Respect de « Réduire les animations » du système et du réglage dans l’application.
- PWA autonome (manifest + service worker), sans backend, sans SQL, sans données médicales réelles.

## Publication GitHub Pages
Décompresser l’archive, ouvrir le dossier `Notre_Renaissance_V0.3`, puis **envoyer les fichiers et le dossier `assets` à la racine du dépôt** `notre-renaissance` (pas le dossier parent). Sur téléphone, il est parfois plus simple de sélectionner tous les fichiers via le gestionnaire de fichiers ou de passer sur ordinateur.

Les fichiers `index.html`, `style.css`, `app.js`, `manifest.webmanifest` et `sw.js` doivent remplacer leurs anciennes versions. Garder `assets/embleme.webp`, `assets/icon-192.png`, `assets/icon-512.png`. Le fichier `.nojekyll` peut être ajouté à la racine. GitHub Pages utilise la branche `main` et `/ (root)`.

Si l’ancienne version reste visible, fermer puis rouvrir l’application ; une actualisation peut être nécessaire pour que le nouveau service worker prenne le relais.

## Limites
Cette version est un prototype d’interface : les rappels sont des simulations manuelles. Aucun stockage médical, compte utilisateur, voix, notification en arrière-plan ou synchronisation réelle n’est implémenté. Ne jamais saisir de données médicales sensibles dans cette démo publique.
