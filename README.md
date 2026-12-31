# Notre Renaissance — prototype PWA v0.1

Première base **réelle** d'une Progressive Web App installable, créée à partir de la direction artistique validée : phénix, papillon, livre, fond violet/rose/doré et boutons-drapeaux ondulants.

## Lancer localement

Décompresser l'archive, ouvrir un terminal dans le dossier, puis lancer :

```bash
python -m http.server 8000
```

Ouvrir `http://localhost:8000` dans un navigateur. Ne pas ouvrir le fichier `index.html` directement : le service worker requiert un contexte sécurisé (`localhost` ou HTTPS).

## Installer sur téléphone

Déployer le dossier sur un site HTTPS (par exemple un hébergement statique), puis ouvrir l'URL dans Chrome Android et choisir « Installer » / « Ajouter à l'écran d'accueil ». Sur iPhone, utiliser Safari puis le menu de partage et « Sur l'écran d'accueil ».

## Inclus dans la version 0.1

- Page d'accueil mobile et navigation fonctionnelle, panneau latéral.
- Logo validé adapté au web et palette graphique cohérente.
- Quatre boutons illustrant des drapeaux LGBTQIA+ ondulants (animation CSS).
- Écrans Parcours, Traitements, Rappels, Ressources, Annuaire et Paramètres.
- Personnalisation de l'accueil (prénom d'usage et préférence de parcours) stockée **uniquement dans le navigateur**.
- Démonstration textuelle de messages de rappels personnalisables.
- Mode discret visuel et option de réduction des animations.
- Manifeste PWA et service worker pour accès hors ligne aux pages statiques après installation.

## Non inclus (à développer)

- Aucune prise de traitement, dossier médical, donnée biologique, rendez-vous réel ou injection enregistrée.
- Pas de notifications push, d'alarmes automatiques, de lecture vocale, ni de fonctionnement garanti en arrière-plan.
- Pas de serveur, de compte, de synchronisation, de base de données ni d'annuaire médical vérifié.
- Pas de chiffrement des données personnelles locales ni de conformité RGPD/HDS démontrée.

**Important :** ne saisir aucune donnée médicale réelle dans ce prototype. Ne pas s'y fier pour un traitement ou un rendez-vous. Les textes de rappel ne sont que des exemples.

## Suite recommandée

Tester la charte sur les téléphones réels, fiabiliser la navigation et l'accessibilité, intégrer les animations et l'identité sonore, puis spécifier les usages médicaux et l'architecture sécurisée avant toute collecte de données de santé.


## V0.2 — animations visuelles
- Portail lumineux animé et rayonnement subtil
- Phénix flottant doucement et papillons décoratifs en mouvement
- Livre d’accueil s’ouvrant au chargement
- Drapeaux ondulants, transitions de chapitres et lueurs sur les cartes
- Respect de `prefers-reduced-motion` et option **Réduire les animations** dans Paramètres
- Cache PWA versionné `v0.2.0` pour remplacer l’ancienne interface

**Attention :** prototype visuel uniquement. Aucun système fiable de rappel médical ou de données de santé réelles.

### Mise à jour GitHub depuis un téléphone
Décompresser l’archive, ouvrir le dossier `notre-renaissance-pwa`, puis remplacer `index.html`, `app.js`, `style.css`, `manifest.webmanifest`, `sw.js` et les fichiers du dossier `assets` dans le dépôt GitHub. Vérifier la publication Pages, puis fermer et rouvrir l’application installée. Les changements de service worker peuvent nécessiter une actualisation supplémentaire.
