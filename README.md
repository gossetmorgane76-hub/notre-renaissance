# Notre Renaissance V1.0 — BÊTA DE DÉMONSTRATION

## Inclus dans un seul paquet
- Charte graphique : phénix-papillon, portail, livre, drapeaux animés, menu mobile.
- Profil fictif local, traitements fictifs, rendez-vous fictifs.
- Journal fictif, checklist de démarches, carnet de contacts fictifs, ressources publiques.
- Alertes locales consultées **uniquement quand la PWA est ouverte**, sans garantie en arrière-plan.
- Aperçu vocal via Web Speech API **après clic**. La voix et son genre dépendent des voix installées sur l'appareil.
- IndexedDB et mode discret visuel ; effacement des exemples locaux.

## IMPORTANT — NE PAS SAISIR DE VRAIES DONNÉES DE SANTÉ
La V1.0 est une **bêta**, pas une application médicale validée. IndexedDB n'est pas chiffrée par cette application et le navigateur peut effacer les données. Il n'existe pas de sauvegarde chiffrée, d'authentification sécurisée, de rappel médical fiable en arrière-plan ou de revue de sécurité. N'utiliser que des données fictives.

L'annuaire participatif en ligne et la modération multi-utilisateurs ne sont pas réalisés : un backend sera nécessaire ultérieurement, sans données médicales personnelles.

## Installation depuis GitHub Pages
1. Faire une copie du dépôt GitHub actuel si des modifications ont été ajoutées depuis V0.4.
2. Décompresser ce ZIP sur ordinateur.
3. Envoyer **son contenu** à la racine du dépôt (`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `assets/`).
4. Ne pas supprimer le dossier assets, ne pas téléverser le ZIP seul.
5. Commit, vérifier le déploiement GitHub Pages, actualiser la PWA installée.

## Tests d'acceptation
- Accueil animé, navigation/menu, affichage hors ligne après chargement.
- Ajouter/recharger/supprimer des exemples de profil, traitement, RDV, journal, contact.
- Coche de démarche persistante ; ajouter une alerte fictive et vérifier son affichage lorsque l'application est ouverte.
- Lire un message vocal après avoir appuyé sur le bouton.
- Tester le mode discret et l'effacement total.
- Contrôler Android et iOS, dont le cache de mise à jour.
