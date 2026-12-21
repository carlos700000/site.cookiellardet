# Cookillardet

Journal de dégustation de cookies : un site web qui recense, note et cartographie les cookies goûtés dans différentes enseignes, avec avis, photos, commentaires des visiteurs et espace d'administration réservé à l'auteur.

**Démo en ligne : <https://carlos700000.github.io/site.cookiellardet/>**

## Fonctionnalités

- **Journal d'avis** : podium des meilleures enseignes et liste complète, avec note, adresse, ville, prix, texture et commentaires de dégustation.
- **Commentaires des visiteurs** sur chaque avis, modérés par l'auteur.
- **Carte du monde** : vue cartographique (Leaflet, avec regroupement des marqueurs) et vue globe 3D, avec liste des villes.
- **Statistiques** : synthèse chiffrée des dégustations.
- **Espace auteur** (`admin.html`) : authentification, création, modification et suppression des avis, envoi et masquage de photos, modération des commentaires.
- **Reprise de l'existant** : 46 anciens avis et 97 photos intégrés au site.

## Architecture

Site statique, sans étape de compilation, hébergé sur GitHub Pages, avec une base de données Supabase pour les données dynamiques.

```
.
├── index.html          Journal public (avis, podium, commentaires)
├── carte.html          Carte du monde et globe
├── stats.html          Statistiques
├── admin.html          Espace auteur (non référencé par les moteurs de recherche)
├── css/                Feuilles de style
├── js/                 Scripts de chaque page et configuration
├── img/, photos/       Images du site et photos des avis
├── supabase/schema.sql Schéma de la base et règles de sécurité
└── docs/               Guide de mise en ligne
```

## Technologies

| Domaine | Choix |
|---|---|
| Front-end | HTML, CSS et JavaScript natifs, sans framework |
| Données | Supabase : PostgreSQL, authentification, stockage de fichiers |
| Cartographie | Leaflet, Leaflet.markercluster, globe.gl, OpenStreetMap et Nominatim pour le géocodage |
| Hébergement | GitHub Pages |

## Sécurité

- Les droits d'écriture sont contrôlés côté base par des politiques **Row Level Security** (voir `supabase/schema.sql`) : le public peut lire les avis publiés et poster des commentaires, seul le compte auteur peut créer, modifier ou supprimer des avis, des photos et des commentaires.
- Seule la clé publique « anon » de Supabase figure dans `js/config.js`. Elle est conçue pour être exposée côté navigateur. La clé `service_role` ne doit jamais être ajoutée au dépôt.
- La création de comptes est désactivée sur le projet Supabase : personne d'autre ne peut devenir administrateur.

## Installation et mise en ligne

Le guide pas à pas (création du projet Supabase, configuration, compte auteur, publication sur GitHub Pages) est dans [`docs/mise-en-ligne.md`](docs/mise-en-ligne.md).

Pour tester en local, il suffit de servir le dossier avec un serveur statique, par exemple :

```bash
python3 -m http.server 8000
```

puis d'ouvrir <http://localhost:8000>. Sans configuration Supabase, le site fonctionne en mode aperçu : les anciens avis s'affichent, les commentaires sont désactivés et l'espace auteur est en mode démo.
