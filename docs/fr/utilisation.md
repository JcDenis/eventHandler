# eventHandler : guide d'utilisation

_eventHandler_ ajoute à Dotclear un nouveau type de contenu : les **événements** (réunion, concert, atelier…). Un événement a une date de début, une date de fin et un lieu. Des billets peuvent lui être liés. Le plugin fournit aussi des pages publiques (liste, calendrier, carte, flux) et des widgets.

## Sommaire

1. [Activer le plugin](#activer-le-plugin)
2. [Configurer le plugin](#configurer-le-plugin)
3. [La liste des événements](#la-liste-des-événements)
4. [Créer ou modifier un événement](#créer-ou-modifier-un-événement)
5. [Lier des billets et des événements](#lier-des-billets-et-des-événements)
6. [Pages publiques](#pages-publiques)
7. [Widgets](#widgets)
8. [Avec un assistant IA](#avec-un-assistant-ia)

## Activer le plugin

Allez dans **Système › Gestion des plugins**, déroulez _eventHandler_ puis cliquez sur **Configurer le plugin**. Cochez **Activer le plugin** et enregistrez : les autres réglages apparaissent.

![Configuration avant activation](img/configuration-inactif.png)

Un menu **Gestionnaire d'événements** apparaît alors dans la barre latérale.

![Menu](img/menu-evenements.png)

## Configurer le plugin

![Configuration](img/configuration.png)

- **Contenus** : où afficher les billets liés sur un événement, et les événements liés sur un billet (avant le contenu, après le contenu, ou cacher). Vous choisissez aussi le champ de tri et l'ordre par défaut de la liste publique.
- **Cartes** : fournisseur (OpenStreetMap ou GoogleMaps), zoom et type de carte par défaut.
- **Catégories** : cochez les catégories dont les événements ne doivent s'afficher que sur leur page de catégorie.
- **Feuille de style additionnelle** : votre CSS pour les pages publiques.

## La liste des événements

Le menu **Gestionnaire d'événements** affiche tous les événements.

![Liste des événements](img/liste-evenements.png)

Le bouton **Afficher les filtres et options d'affichage** permet de filtrer par période, catégorie, statut, etc.

![Filtres](img/filtres.png)

La couleur de fond des dates indique la période : vert pour un événement à venir, jaune pour un événement en cours, orange pour un événement terminé.

Les colonnes affichées (dont **Localisation**, masquée par défaut, et **État**) se choisissent dans **Mes préférences**, comme pour les billets.

Sélectionnez des événements pour appliquer une action : changer le statut, la catégorie, l'auteur, supprimer, dupliquer, ou séparer les entrées liées.

## Créer ou modifier un événement

Cliquez sur **Nouvel événement**. L'écran ressemble à celui d'un billet (titre, contenu, catégorie, statut), avec en plus les dates de début et de fin et la localisation (adresse ou carte). Comme pour un billet, si vous changez le titre ou la date d'un événement non publié, une fenêtre propose de réinitialiser son URL : elle sera recréée à l'enregistrement.

![Édition d'un événement](img/edition-evenement.png)

### Dupliquer un événement

Le bouton **Dupliquer**, sous le formulaire d'un événement enregistré, crée une copie et l'ouvre. L'action **Dupliquer les événements** de la liste fait de même pour plusieurs événements.

La copie reprend le contenu, la catégorie, les tags, les fichiers joints, les dates de l'événement et le lieu. Elle n'est pas publiée, elle est datée du moment de la copie et elle ne reprend pas les billets liés. Les modifications en cours non enregistrées ne sont pas copiées.

## Lier des billets et des événements

Depuis un événement, le bloc de liaison permet de lui attacher des billets.

![Lier des billets à un événement](img/lier-evenements.png)

Depuis un billet, le bloc d'événements permet de l'attacher à des événements.

![Billet : événements liés](img/billet-evenements.png)

Depuis la liste des billets, l'action **Attacher des événements** lie plusieurs billets d'un coup.

![Action sur la liste des billets](img/lier-depuis-billets.png)

Les billets liés apparaissent sur la page de l'événement.

![Billets liés](img/billets-lies.png)

## Pages publiques

La liste publique des événements est accessible à l'adresse `/days` de votre blog ; elle propose le fil Atom, iCalendar, hCalendar et une carte.

![Liste publique](img/page-publique-liste.png)

Chaque événement a sa page, avec ses dates, son lieu et ses billets liés.

![Page d'un événement](img/page-publique-evenement.png)

## Widgets

Dans **Apparence du blog › Widgets**, trois widgets sont disponibles : prochains événements, calendrier des événements et événements par catégorie.

![Widgets dans l'administration](img/widgets-admin.png)

![Widgets sur le blog](img/widgets-public.png)

## Avec un assistant IA

Avec le plugin [ClaudetteMcp](https://github.com/JcDenis/ClaudetteMcp), un assistant IA connecté au blog peut gérer les événements,
si le plugin est activé sur le blog :

* `list_events` : lister les événements avec leurs dates et leur lieu (à venir, en cours, passés…) ;
* `set_event` : changer les dates de début et de fin, le lieu et ses coordonnées d'un événement ;
* les outils des billets (`create_post`, `update_post`, `set_post_status`…) connaissent le type « eventhandler » :
  l'assistant crée un événement, le modifie ou le publie comme un billet.

Un événement créé par l'assistant n'est pas publié, et il commence et finit à la date du billet tant que `set_event` n'a pas fixé ses dates.
Les commentaires et les rétroliens y sont fermés, comme pour un événement créé dans l'administration.
_ClaudetteMcp_ n'est pas nécessaire au fonctionnement d'_eventHandler_.
