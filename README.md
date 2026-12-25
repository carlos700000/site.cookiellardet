<div align="center">

# Cookillardet

**Un journal de dégustation de cookies : avis notés, carte interactive, statistiques et espace d'administration.**

![JavaScript](https://img.shields.io/badge/JavaScript-natif-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)

### [Voir le site en ligne →](https://carlos700000.github.io/site.cookiellardet/)

<a href="https://carlos700000.github.io/site.cookiellardet/"><img src="docs/captures/accueil.jpg" alt="Page d'accueil de Cookillardet : 108 enseignes testées, 140 cookies goûtés" width="850"></a>

</div>

## Le projet

Cookillardet est parti d'une blague. Au début, j'envoyais à ma sœur les meilleurs cookies de Paris par message, puis dans une note. La liste s'allongeant, j'ai décidé d'en faire un site web, que je peux alimenter depuis mon téléphone sans toucher au code.

J'ai imaginé le site et choisi ses fonctionnalités ; le code a été développé avec l'aide de Claude (IA).

En décembre 2026, le site compte **108 enseignes testées** et **140 cookies goûtés**, de Paris à l'île de Cat Ba, au Vietnam.

## Fonctionnalités

**Pour les visiteurs**

- **Journal** : podium, recherche (enseigne, cookie, ville) sans tenir compte des accents, tri par date, note ou nombre de commentaires.
- **Fiches** : note de l'enseigne, détail de chaque cookie, lien direct partageable et commentaires.
- **Carte** : globe 3D et carte à plat avec regroupement des repères.
- **Statistiques** : répartition des notes, moyennes par ville, évolution dans le temps, top et flop 5.

**Pour l'auteur**

- Connexion sécurisée, création et modification des avis, brouillons.
- Envoi de photos depuis le téléphone, tri des anciennes photos, modération des commentaires.

| Carte du monde | Statistiques |
|---|---|
| [![Carte des cookies goûtés](docs/captures/carte.jpg)](https://carlos700000.github.io/site.cookiellardet/carte.html) | [![Page de statistiques](docs/captures/statistiques.jpg)](https://carlos700000.github.io/site.cookiellardet/stats.html) |

## Architecture

```mermaid
flowchart LR
    V[Visiteur] --> P[Pages statiques<br>GitHub Pages]
    A[Auteur] --> E[admin.html<br>GitHub Pages]
    P -->|lecture, commentaires| S
    E -->|connexion, avis, photos| S
    subgraph S[Supabase]
        DB[(PostgreSQL<br>+ règles d'accès)]
        AU[Authentification]
        ST[Stockage des photos]
    end
    P -->|adresses inconnues| N[Nominatim<br>OpenStreetMap]
```

Il n'y a ni serveur à maintenir, ni étape de compilation : les pages interrogent directement Supabase, et c'est la base qui décide de ce que chacun peut lire ou écrire.

## Choix techniques

- **JavaScript natif.** Le site n'a que quatre pages : un framework aurait ajouté des dépendances et une compilation pour peu de bénéfice.
- **Droits contrôlés par la base.** Les règles *Row Level Security* de PostgreSQL ([`schema.sql`](supabase/schema.sql)) limitent le public à la lecture des avis publiés et à l'ajout de commentaires. Seuls les comptes de la table `admins` peuvent modifier le reste.
- **Mode démonstration.** Sans base configurée, le site affiche les anciens avis et l'espace auteur fonctionne en mémoire. Les deux modes partagent la même interface d'accès aux données ([`admin.js`](js/admin.js)).
- **Géocodage économe.** Les lieux connus sont intégrés au code. Les nouvelles adresses sont cherchées sur OpenStreetMap, au plus une par seconde, puis conservées dans le navigateur.
- **Graphiques en SVG**, dessinés sans bibliothèque ([`stats.js`](js/stats.js)).
- **Photos allégées avant l'envoi** : redimensionnées à 1 600 px dans le navigateur.
- **Thème sombre** appliqué selon les réglages de l'appareil.

> La clé Supabase présente dans [`config.js`](js/config.js) est la clé *publishable*, prévue pour être visible côté navigateur. Elle ne donne aucun droit au-delà des règles d'accès ci-dessus.

## Limites et pistes d'amélioration

- Le délai entre deux commentaires et le piège à robots sont vérifiés dans le navigateur : un contrôle côté serveur serait plus robuste.
- Le projet n'a pas encore de tests automatisés.
- La reconnaissance des villes repose sur une liste écrite à la main, à compléter pour de nouvelles destinations.

## Lancer le projet en local

```bash
git clone https://github.com/carlos700000/site.cookiellardet.git
cd site.cookiellardet
python3 -m http.server 8000
```

Le site est alors disponible sur <http://localhost:8000>.

> Tel quel, il lit la base en ligne. Pour utiliser le mode démonstration, videz les deux valeurs de `js/config.js`.

Pour installer votre propre version avec sa base de données, suivez le [guide de mise en ligne](LISEZMOI.md).

## Organisation du dépôt

```
├── index.html          Journal public
├── carte.html          Globe et carte
├── stats.html          Statistiques
├── admin.html          Espace auteur
├── css/                Styles
├── js/                 Un script par page, plus common.js (partagé) et config.js
├── img/, photos/       Images du site et anciennes photos
├── supabase/           Schéma de la base et règles d'accès
├── docs/captures/      Captures d'écran de ce README
└── LISEZMOI.md         Guide de mise en ligne et d'utilisation
```

## Crédits

Fonds de carte © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright). Cartographie : [Leaflet](https://leafletjs.com), [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) et [globe.gl](https://github.com/vasturiano/globe.gl).
