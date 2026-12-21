<div align="center">

# Cookillardet

**Journal de dégustation de cookies — avis, carte interactive et espace auteur**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-Carte-199900?logo=leaflet&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-En%20ligne-222222?logo=githubpages&logoColor=white)

**[→ Voir le site en ligne](https://carlos700000.github.io/site.cookiellardet/)**

</div>

---

## Sommaire

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Sécurité](#sécurité)
- [Structure du dépôt](#structure-du-dépôt)
- [Installation & mise en ligne](#installation--mise-en-ligne)

---

## Aperçu

Cookillardet est une application web qui recense, note et cartographie les cookies goûtés dans différentes enseignes. Chaque dégustation donne lieu à un avis (note, prix, texture, adresse), que les visiteurs peuvent commenter, et l'auteur gère l'ensemble depuis un espace d'administration protégé.

Le site est construit en **pages statiques** (HTML, CSS, JavaScript natifs, sans framework), adossées à une base de données **Supabase** pour les données dynamiques, et hébergé gratuitement sur **GitHub Pages**.

---

## Fonctionnalités

- **Journal d'avis** — podium des meilleures enseignes et liste complète, avec note, adresse, ville, prix, texture et commentaires de dégustation.
- **Commentaires des visiteurs** — chaque avis peut être commenté ; l'auteur modère.
- **Carte du monde** — visualisation cartographique (Leaflet, avec regroupement des marqueurs) et vue globe 3D des villes où un cookie a été goûté.
- **Statistiques** — synthèse chiffrée des dégustations.
- **Espace auteur** (`admin.html`) — authentification, création / modification / suppression des avis, envoi et masquage de photos, modération des commentaires.
- **Reprise de l'existant** — 46 anciens avis et 97 photos intégrés au site.

---

## Architecture

```
Navigateur (pages statiques)
        │
        │  API REST / Auth / Storage
        ▼
   Supabase (PostgreSQL)
   ├── reviews           avis publiés
   ├── comments          commentaires des visiteurs
   ├── admins            comptes auteur autorisés
   ├── photos_masquees   photos masquées par l'auteur
   └── Storage           photos des avis
```

Tant que la configuration Supabase n'est pas renseignée, le site fonctionne en **mode aperçu** : les anciens avis s'affichent, les commentaires sont désactivés et l'espace auteur est en mode démonstration.

---

## Technologies

| Domaine | Choix |
|---|---|
| Front-end | HTML, CSS et JavaScript natifs, sans framework |
| Base de données | Supabase : PostgreSQL, authentification, stockage de fichiers |
| Cartographie | Leaflet, Leaflet.markercluster, globe.gl, OpenStreetMap et Nominatim (géocodage) |
| Hébergement | GitHub Pages |

---

## Sécurité

- Les droits d'écriture sont contrôlés **côté base** par des politiques **Row Level Security** (voir [`supabase/schema.sql`](supabase/schema.sql)) : le public lit les avis publiés et poste des commentaires ; seul le compte auteur peut créer, modifier ou supprimer des avis, des photos et des commentaires.
- Seule la clé publique « anon » de Supabase figure dans le code front-end : elle est conçue pour être exposée côté navigateur. La clé `service_role` n'est jamais versionnée.
- La création de comptes est désactivée sur le projet Supabase : personne d'autre ne peut devenir administrateur.

---

## Structure du dépôt

```
.
├── index.html          Journal public (avis, podium, commentaires)
├── carte.html          Carte du monde et globe 3D
├── stats.html          Statistiques
├── admin.html          Espace auteur (non référencé par les moteurs de recherche)
├── css/                Feuilles de style
├── js/                 Scripts de chaque page et configuration
├── img/, photos/       Images du site et photos des avis
├── supabase/           Schéma de la base et règles de sécurité (schema.sql)
└── LISEZMOI.md         Guide de mise en ligne pas à pas
```

---

## Installation & mise en ligne

Le guide détaillé (création du projet Supabase, configuration, compte auteur, publication sur GitHub Pages) se trouve dans [`LISEZMOI.md`](LISEZMOI.md).

Pour tester en local, il suffit de servir le dossier avec un serveur statique :

```bash
python3 -m http.server 8000
```

puis d'ouvrir <http://localhost:8000>. Sans configuration Supabase, le site tourne en mode aperçu.
