# Guide de mise en ligne et d'utilisation

Ce guide explique comment installer sa propre version de Cookillardet, puis comment l'alimenter. Pour la présentation du projet, voir le [README](README.md).

Tant que `js/config.js` est vide, le site tourne en **mode démonstration** : les anciens avis s'affichent, les commentaires sont désactivés et rien n'est enregistré dans l'espace auteur.

## 1. Créer la base Supabase

1. Créer un compte sur <https://supabase.com>, puis **New project** (région : Paris / `eu-west-3`). Conserver le mot de passe de la base.
2. Menu **SQL Editor** → **New query** → coller tout le contenu de `supabase/schema.sql` → **Run**.

Le script peut être relancé sans risque, y compris pour mettre à jour une base existante : il n'efface aucune donnée.

## 2. Relier le site à la base

1. Menu **Project Settings → API** : copier **Project URL** et la clé publique (**anon** ou **publishable**).
2. Les coller dans `js/config.js` :

```js
window.COOKILLARDET_CONFIG = {
  SUPABASE_URL: "https://xxxxxxxx.supabase.co",
  SUPABASE_ANON_KEY: "sb_publishable_..."
};
```

Cette clé est faite pour être publique. **Ne jamais y mettre la clé `service_role`.**

## 3. Créer le compte de l'auteur

1. Menu **Authentication → Users → Add user → Create new user** : saisir l'email et le mot de passe de l'auteur, et cocher *Auto Confirm User*.
2. Menu **Authentication → Sign In / Providers** : désactiver **Allow new users to sign up**.
3. Dans **SQL Editor**, exécuter avec le bon email :

```sql
insert into public.admins (user_id)
select id from auth.users where email = 'email.auteur@exemple.fr';
```

## 4. Publier sur GitHub Pages

1. Envoyer le contenu du projet dans un dépôt GitHub public, avec `index.html` à la racine. Depuis la page web de GitHub, un envoi est limité à 100 fichiers : envoyer le dossier `photos` en plusieurs fois.
2. **Settings → Pages** : *Source* = **Deploy from a branch**, *Branch* = **main** / **(root)** → **Save**.
3. Après une à deux minutes, l'adresse du site s'affiche en haut de cette même page.

Mettre à jour le code ne touche ni aux avis ni aux commentaires : ils sont stockés dans Supabase.

## 5. Premier lancement

1. Ouvrir `admin.html` et se connecter.
2. Cliquer sur **Importer les 46 anciens avis**, une seule fois.
3. Dans l'onglet **Photos à trier**, associer chaque ancienne photo à une enseigne, ou créer une nouvelle enseigne à partir de la photo.

## Utilisation au quotidien

Sur le téléphone, ouvrir `admin.html` (à ajouter à l'écran d'accueil), puis **Nouvelle enseigne** :

1. Renseigner le nom, le lieu, la note globale (ou « Pas de note ») et l'avis sur l'enseigne.
2. Pour chaque cookie goûté, ajouter une photo, un nom, une note et un avis. **Ajouter un cookie** permet d'en saisir plusieurs.
3. **Publier l'avis**, ou décocher « Visible sur le site » pour garder un brouillon.

Tout reste modifiable avec le bouton **Modifier**. L'onglet **Commentaires** permet de supprimer les messages indésirables.

## Bon à savoir

- Un projet Supabase gratuit **se met en pause après environ une semaine sans activité**. Il se relance depuis le tableau de bord.
- Les commentaires sont publiés immédiatement, sans validation préalable. Un même navigateur doit attendre 15 secondes entre deux messages.
- Les notes d'origine des avis n° 16 (« 3,5/10 ») et n° 46 (« 4,5/10 ») de l'import ont été interprétées comme des notes sur 5.
- Les textes des anciens avis ont été légèrement corrigés (orthographe, ponctuation), sans changer le fond.
