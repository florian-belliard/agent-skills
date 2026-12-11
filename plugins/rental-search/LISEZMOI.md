# rental-search : démarrage rapide

> [!WARNING]
> **Version bêta, testée par son auteur seulement.** L'agent n'a tourné de bout en bout que sur le compte Claude et l'ordinateur (un Mac) de son auteur. Il est tout à fait possible que quelque chose ne marche pas chez vous. Dans ce cas, ou pour toute remarque, n'hésitez pas à le lui dire, en français ou en anglais : voir [En cas de problème](#en-cas-de-problème).

*In English: [README.md](README.md), the full documentation.*

## Ce que c'est

Un plugin gratuit pour Claude, en version bêta : un agent qui cherche pour vous un appartement à louer en France, optimisé pour Paris. Plusieurs fois par jour, il lit les nouvelles annonces (les alertes des sites par mail, les pages de résultats de SeLoger et Bien'ici), écarte celles qui ne respectent pas vos critères, classe les autres dans Notion et vous envoie un mail quand il y a du nouveau. Il prépare vos candidatures : rien ne part chez une agence ou un propriétaire sans votre accord.

## Pour qui

- **Pour** la location d'un appartement entier en France, seul, en couple ou à plusieurs.
- **Pas pour** une chambre en colocation, une maison, un achat, ni une recherche hors de France.
- **Seulement dans Claude, avec un abonnement payant** : il ne fonctionne ni dans ChatGPT ni dans un autre assistant, ni avec l'offre gratuite de Claude.

## Ce qu'il vous faut

- Un abonnement Claude payant : Pro, Max, Ultra, Team ou Enterprise ([tarifs](https://claude.com/pricing)).
- L'app Claude pour ordinateur, sur Mac ou Windows (Linux en bêta) : https://claude.com/download. Son navigateur intégré, qui sert à lire les sites, est inclus.
- Une adresse Gmail : l'agent ne lit que Gmail. Vous pouvez en créer une pour la recherche.
- Un compte Notion gratuit (https://www.notion.com), dans un espace personnel, pas celui de votre employeur. L'agent y construit votre tableau d'annonces : rien à apprendre.
- Recommandé : un compte sur les sites dont vous voulez les alertes (SeLoger, Bien'ici, Leboncoin, PAP…) et un dossier DossierFacile (https://www.dossierfacile.logement.gouv.fr).

Comptez environ 30 minutes de conversation ; vous pouvez vous arrêter et reprendre plus tard.

Les menus sont nommés ici en anglais : si votre app Claude est en français, vous y voyez leur équivalent français.

## Les étapes, depuis zéro

Sur votre ordinateur :

1. **Installez l'app Claude** depuis https://claude.com/download et connectez-vous avec votre compte Claude.
2. **Autorisez les skills** : dans **Settings > Capabilities**, activez **Code execution and file creation** (parfois nommé **Create and edit files**). Sans cela, le plugin ne se charge pas.
3. **Ajoutez le plugin.** Dans la barre latérale, choisissez **Customize**, puis **Plugins** (la barre peut afficher **Plugins** ou **Explore** à la place ; ou ouvrez https://claude.ai/customize/plugins). Choisissez **Add > Add marketplace**, puis **Add from a repository** si on vous le demande, saisissez `florian-belliard/agent-skills`, ouvrez `rental-search` et choisissez **Add** (ou **Install**). C'est bon si `rental-search` apparaît dans vos plugins. Activez aussi **Sync automatically** pour la marketplace `florian-belliard`, pour recevoir les corrections.
4. **Connectez Notion et Gmail**, maintenant ou quand l'agent vous le demande : dans **Customize > Connectors** (https://claude.ai/customize/connectors), cherchez chacun, choisissez **Connect to Claude** ou **Add**, connectez-vous et acceptez.
5. **Lancez la configuration.** Dans l'app pour ordinateur, ouvrez une nouvelle conversation (si la zone de saisie propose **Chat** et **Cowork**, choisissez **Cowork**) et écrivez :

   > Je cherche un appartement à louer, aide-moi à configurer l'agent.

   Ne la faites pas sur claude.ai dans un navigateur web, ni sur téléphone : il n'y a pas de navigateur intégré.

## Ce qui se passe ensuite

Claude vous présente l'agent, vous dit ce qui est prêt et ce qui manque, et propose de commencer par vos critères ; si Notion n'est pas encore connecté, il vous demande d'abord si vous avez déjà configuré l'agent. La configuration compte sept étapes : présentation, critères, dossier et message de candidature, espace Notion, alertes, horaires des passages, puis une première recherche en direct. Si vous fermez la fenêtre, redites la même phrase dans une nouvelle conversation : une fois Notion connecté, l'agent reprend où vous vous étiez arrêté.

C'est réussi quand vous avez votre page de recherche dans Notion, un premier récapitulatif dans votre boîte mail, et les tâches de la recherche sous **Scheduled** dans la barre latérale.

Ensuite, aux heures de passage, gardez l'ordinateur allumé et sans veille, avec l'app Claude ouverte : c'est là que l'agent fait son meilleur travail. Ordinateur éteint ou en veille, un passage de secours lit seulement vos mails, depuis le cloud. Chaque passage compte dans l'usage de votre abonnement : la configuration vous demande lequel vous avez et propose deux passages par jour avec Pro (9 h et 18 h), quatre avec Max et au-delà (9 h, 12 h, 15 h et 18 h). Vous pouvez choisir d'autres horaires à ce moment-là, ou plus tard.

## En cas de problème

- **Claude répond comme dans une conversation ordinaire** : vérifiez l'étape 2, puis tapez `/` dans la zone de saisie, puis `rental-search`, et choisissez `rental-search:setup`.
- **Plus aucun mail** : c'est normal quand il n'y a rien de nouveau. Deux jours sans rien à Paris, non. Demandez à l'agent « ma recherche tourne encore ? » : il lit son journal et vos tâches, puis vous dit ce qui ne va pas et où cliquer. Vous pouvez aussi vérifier vous-même sous **Scheduled** que les tâches de la recherche sont actives et qu'aucune n'attend une approbation (sinon, ouvrez-la et mettez son mode d'approbation sur **Auto**), que Gmail et Notion sont toujours connectés dans **Customize > Connectors**, et que la limite d'usage n'est pas atteinte (**Settings > Usage**).

Si cela ne suffit pas, écrivez à l'auteur, en français ou en anglais, à support@florianbelliard.com, ou ouvrez une [issue GitHub](https://github.com/florian-belliard/agent-skills/issues/new/choose) (publique : n'y mettez aucune donnée personnelle). Si l'agent fait quelque chose que vous n'avez pas demandé : mettez ses tâches en pause sous **Scheduled**, puis écrivez à security@florianbelliard.com.

## Pour le reste

Ce que l'agent touche, vos données, la pause, la désinstallation, les limites : [README.md](README.md), en anglais. Ce qui change à chaque mise à jour : [CHANGELOG.md](CHANGELOG.md), en anglais ; pour ajouter à votre page « Settings » les lignes apparues depuis votre configuration, dites « mets à jour ma recherche ».
