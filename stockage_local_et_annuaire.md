# Modèle de données V1 — Local + annuaire public

## Stockage local (IndexedDB, **pas du SQL**)

Base logique : `notre_renaissance_private`, version 1. Les champs privés doivent être chiffrés au niveau applicatif avant enregistrement pour une utilisation avec des données réelles.

| Magasin (object store) | Clé | Usage |
|---|---|---|
| `vault_metadata` | `key` | Version du schéma, sel/KDF, informations non médicales nécessaires au déverrouillage ; jamais de phrase secrète |
| `encrypted_records` | `id` | Objets chiffrés : profil privé, traitements, journaux de prise, rendez-vous, notes, suivis, préférences |
| `local_reminder_index` | `id` | Échéances techniques minimales ; considérer que même une échéance peut révéler des informations sensibles ; à protéger ou recalculer au déverrouillage |
| `public_content_cache` | `key` | Copies non personnelles de ressources et annuaire public |

Structure indicative d'un enregistrement chiffré :
```json
{
  "id": "uuid-local",
  "schemaVersion": 1,
  "nonce": "base64(12 octets aléatoires)",
  "ciphertext": "base64(AES-GCM(...))"
}
```

Ne pas utiliser les données privées en `localStorage`, URL, requêtes HTTP, console ou stockage cache du service worker. Attention : IndexedDB est propre à l'origine web et peut être vidé par le navigateur.

## Annuaire public

L'annuaire V1 est un fichier JSON statique, relu et publié par l'équipe. Ne contient aucune information personnelle de patients, ni commentaires libres.

Données d'une fiche professionnelle : `id`, `name`, `specialty`, `public_city`, `public_website`, `public_booking_url` (lien vérifié), `source_url`, `verified_at`, `updated_at`, `status`. Aucune note automatique « recommandé » sans politique de modération et fondement.

Données d'une fiche associative : `id`, `name`, `public_city`, `region`, `public_contact_url`, `support_types`, `verified_at`, `source_url`, `status`.

Les contributions communautaires interactives sont **reportées** à une seconde phase, avec service et coût à valider.

## Objectif tarifaire

V1 statique : coût d'hébergement pouvant être nul sur GitHub Pages dans les limites d'usage. Non compris : domaine personnalisé, assistance, temps de modération, sauvegardes personnelles, audit de sécurité, éventuel backend communautaire et solutions externes. Éviter la promesse « zéro coût garanti ».
