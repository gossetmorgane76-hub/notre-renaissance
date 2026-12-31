# Notre Renaissance — Décision d’architecture V1 (31 décembre 2026)

**Objectif : application PWA gratuite pour les personnes MtF et FtM, sans monétisation obligatoire ni hébergement de dossiers médicaux.**

Cette décision remplace le projet SQL serveur V0.1 pour toutes les données personnelles médicales. Le prototype V0.3 existant reste une démonstration ; le présent dossier ne rend pas les rappels ni le stockage médical fonctionnels.

## Principes non négociables

1. **Données de santé exclusivement sur l'appareil :** traitements, doses prescrites, dates de prise/injection, rendez-vous, résultats saisis manuellement, historique, notes et préférences privées. Aucune API ne les reçoit.
2. **Pas d'import de documents médicaux**, pas de dépôt de PDF, ordonnance, photo, examen ou analyse.
3. **Pas de compte cloud médical**, pas de synchronisation serveur, pas d'analytics sur les pages de santé, pas de suivi publicitaire, pas de transmission de données personnelles à des outils de synthèse vocale externes.
4. **Ressources publiques distinctes :** guides généraux, listes d'associations et professionnels, contrôlés et publiés sans données de santé personnelle.
5. **Application gratuite pour l'utilisateur :** aucune publicité ciblée, abonnement obligatoire ou vente de données. Le budget zéro concerne un prototype statique dans les limites du service d'hébergement, pas les coûts humains ni le futur service communautaire.
6. **Parcours personnalisé :** MtF ou FtM sur l'accueil selon le choix de la personne ; le parcours ne détermine pas automatiquement la prescription, les doses ou les messages vocaux. Le prénom choisi et le ton des messages sont personnalisables.

## Modèle technique

- **GitHub Pages** : fichiers statiques de la PWA (HTML, CSS, JS, SVG, images, manifeste et service worker). Pas de secrets, de comptes ou de données personnelles médicales dans GitHub.
- **IndexedDB** : stockage privé des événements et paramètres sur chaque appareil ; privilégier des enregistrements chiffrés avant un vrai lancement. IndexedDB seul ne chiffre pas les données au niveau applicatif.
- **Web Crypto** : à concevoir pour chiffrement authentifié AES-GCM, clé dérivée d'une phrase secrète avec KDF calibré, sel aléatoire et versionnement ; clé absente du stockage permanent, verrouillage et déverrouillage local. Audit de sécurité obligatoire avant toute donnée réelle.
- **Service worker** : met en cache *uniquement les ressources publiques nécessaires*, jamais des réponses privées, pièces jointes de santé, API d'authentification ni journaux sensibles.
- **Moteur de rappels local** : calcul de dates selon les consignes saisies ; ne calcule pas de posologie ni ne suggère de modifier un traitement. Attention : les PWA web ne garantissent pas des alarmes précises en arrière-plan sur tous les téléphones. Ne pas présenter ces rappels comme un dispositif de sécurité médicale.
- **Voix féminine douce facultative** : synthèse vocale locale lorsque possible, après ouverture de l'app ; alternative texte/vibration. Jamais de noms de traitements sur écran verrouillé par défaut.
- **Sauvegarde locale** : futur export chiffré volontaire par l'utilisateur, avec avertissement sur la perte possible en cas de réinstallation/nettoyage du stockage. Aucun envoi automatique vers le cloud.

## Ce qui sera retiré de la proposition SQL serveur V0.1

Les tables `profiles`, `notification_preferences`, `treatment_plans`, `treatment_logs`, `appointments`, `lab_results`, `surgeries`, `journey_entries`, etc., **ne doivent pas être déployées sur un service en ligne pour la V1 locale**. Le schéma SQL original demeure une archive, pas une migration à exécuter. Ne pas exécuter de `DROP` en production sur une base déjà utilisée sans sauvegarde et revue.

## Communauté : deux options sans coût serveur initial

- **Phase A (V1)** : annuaire statique JSON versionné dans GitHub, avec ajouts proposés par *issues ou formulaire externe évalué séparément*. Les commentaires publics, avis et contributions libres ne sont pas inclus au démarrage ; ne pas demander au public de soumettre des informations médicales dans une issue GitHub.
- **Phase B** : petite API distincte pour propositions, signalements et modération. Vérifier RGPD, sécurité, vérification des professionnels, conditions d'utilisation, coûts et absence de données médicales collectées. S'il s'avère nécessaire de recevoir des données de santé, revoir la qualification réglementaire et l'hébergement.

## Limites à déclarer à l'utilisateur

- Changement de téléphone : données non synchronisées ; sauvegarde/export chiffré requis.
- Effacement de l'historique du navigateur, désinstallation, stockage purgé : perte de données possible.
- PWA fermée : les rappels à heure fixe et la lecture vocale ne sont pas garantis par Android/iOS.
- Le contenu de l'annuaire est informatif et non une certification ou recommandation médicale ; pas d'orientation automatique de traitement.

## Ordre de réalisation

1. Charte produit, audit vie privée et sécurité, suppression de tous les champs de santé côté serveur.
2. Écrans PWA locaux, démonstration avec données fictives, design et accessibilité.
3. IndexedDB + chiffrement, verrouillage de session et tests d'absence de requêtes externes privées.
4. Traitements, rendez-vous, historique et calcul local des échéances prescrites.
5. Notifications best-effort, choix de ton, lecture vocale locale après ouverture, alternatives fiables (calendrier du téléphone) clairement proposées.
6. Annuaire public statique et mises à jour éditoriales.
7. Sauvegardes chiffrées, restauration, tests de perte de données et audit avant ouverture réelle.

## Critères d'acceptation critiques

- Test réseau : aucune valeur de traitement, rendez-vous, identité de genre, résultat ou note privée n'est envoyée vers GitHub, analytics, crash reports, TTS, serveur de communauté, URLs ou logs réseau.
- Test multi-profils : impossible de lire les données d'une autre personne sans la phrase secrète et les éléments requis ; audit du modèle de menace (notamment appareil compromis et session déverrouillée).
- Test mode avion : toutes les fonctions locales hors synchronisation restent utilisables après installation et cache initial.
- Test Android/iPhone : performances et accessibilité ; mode mouvements réduits et notifications discrètes.
- Test sécurité : chiffrement avant utilisation réelle, mises à jour de sécurité, dépendances, CSP et XSS, export/restauration chiffrés.

## Point réglementaire

La CNIL distingue l'utilisation strictement personnelle et locale, sans connexion extérieure pour les données concernées, de la collecte par un éditeur ou par un tiers. Un serveur HDS n'est pas nécessaire simplement pour servir le code statique, mais cette conclusion doit être revue si la PWA ou des services liés externalisent ou reçoivent des données de santé. Le cadre juridique précis dépend des fonctionnalités réelles et du traitement effectif, pas seulement du retrait des pièces jointes.

Sources officielles :
- CNIL — applications mobiles en santé : https://www.cnil.fr/fr/applications-mobiles-en-sante-et-protection-des-donnees-personnelles-les-questions-se-poser
- ANS — hébergement HDS : https://esante.gouv.fr/labels-certifications/hebergement-des-donnees-de-sante
