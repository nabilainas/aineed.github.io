---
title: "Mon blog s'est mis à vendre des machines à sous : anatomie d'un détournement de domaine sur GitHub Pages"
groupByYear: false
date: 2026-12-27
description: "Comment un dépôt GitHub Pages supprimé a laissé un domaine à l'abandon, récupéré par du spam SEO de casino, et comment le reprendre et le verrouiller."
summary: "Un dépôt supprimé, un DNS oublié, et mon domaine s'est retrouvé à servir du spam de casino dans Google. Retour sur le diagnostic, la récupération et la prévention."
tags: ["securite", "dns", "github-pages", "seo"]
categories: ["securite"]
technos: ["github-pages", "dns", "hugo"]
series: []
keywords: ["subdomain takeover", "domain takeover", "GitHub Pages", "DNS orphelin", "spam SEO", "domaine vérifié"]
showComments: true
showTableOfContents:
  article: true
draft: false
---
{{< lead >}}
Un jour, Google Search Console m'a appris que mes pages les plus cliquées parlaient de machines à sous en indonésien. Je n'avais rien publié de tel. Personne n'avait piraté mon code non plus.
{{< /lead >}}

## Le symptôme

En ouvrant Search Console, deux de mes pages affichaient des titres que je n'avais jamais écrits : des promesses de jackpots, de « slot gacor » et de sites « resmi », le tout avec une jolie vignette de casino. Les clics, eux, étaient en hausse de plusieurs centaines de pourcents. Pour une fois que mon trafic décollait, ce n'était pas grâce à moi.

Ce type de contenu a un nom : du **spam SEO**. Le principe est de parasiter la réputation d'un domaine existant pour faire remonter des pages de jeux d'argent dans les résultats de recherche. Les URL étaient bien les miennes, le contenu ne l'était pas.

## Le diagnostic

Le premier réflexe est de penser à un piratage classique : un mot de passe volé, un CMS troué, un fichier injecté. Sauf que mon blog est un site statique généré avec Hugo et hébergé sur GitHub Pages. Il n'y a ni base de données, ni interface d'administration, ni plugin à exploiter.

J'ai donc regardé ce que le domaine servait réellement :

```bash
curl -sI https://exemple.dev/
dig +short exemple.dev A
dig +short www.exemple.dev CNAME
```

Résultat : une belle page « Site not found · GitHub Pages » en 404, sur toutes les URL. Et pourtant, le DNS pointait toujours vers les adresses IP de GitHub Pages.

C'est là que tout s'est éclairci. Quelques mois plus tôt, j'avais **supprimé le dépôt** qui hébergeait le blog, en faisant du ménage. Le site avait disparu, mais j'avais oublié un détail : les enregistrements DNS, eux, étaient restés en place.

## Comment ça marche

GitHub Pages sert des milliers de sites depuis les mêmes adresses IP. Pour savoir quel site afficher, il regarde le nom de domaine demandé et cherche le dépôt qui l'a déclaré comme domaine personnalisé.

Tant que mon dépôt existait, c'était lui qui répondait. Une fois supprimé, le domaine pointait toujours chez GitHub, mais plus aucun dépôt ne le revendiquait. Or, par défaut, **n'importe quel compte GitHub peut déclarer un domaine que personne ne revendique**. Il suffit de créer un dépôt, d'activer Pages et de saisir le nom de domaine.

C'est exactement ce qu'a fait un spammeur. Il n'a rien eu à pirater :

1. il a repéré un domaine dont le DNS pointait vers GitHub Pages sans site derrière ;
2. il l'a rattaché à son propre dépôt ;
3. il a publié ses pages de casino sur mes anciennes URL, celles que Google connaissait déjà ;
4. Google est repassé, a trouvé du nouveau contenu, et l'a indexé sous mon nom.

Cette attaque s'appelle un **domain takeover** (ou *subdomain takeover* quand elle touche un sous-domaine). Elle ne repose sur aucune faille technique, seulement sur un enregistrement DNS orphelin.

## La récupération

### 1. Remettre le site en ligne

Par chance, j'avais encore le code source en local, avec tout l'historique git. J'ai recréé le dépôt, poussé les branches et réactivé Pages. Le site est revenu... à l'adresse technique de GitHub uniquement.

Quand j'ai voulu y rattacher mon domaine, GitHub a refusé :

```
The custom domain is already taken.
```

Le spammeur le détenait toujours. C'était au passage la confirmation du diagnostic.

### 2. Prouver que le domaine est à moi

GitHub propose un mécanisme prévu pour ce cas : la **vérification de domaine**. Dans les réglages du compte (*Settings → Pages → Add a domain*), GitHub fournit un enregistrement TXT à ajouter dans la zone DNS :

```
_github-pages-challenge-<utilisateur>.exemple.dev   TXT   "<code fourni par GitHub>"
```

Une fois l'enregistrement en place et la vérification validée, deux choses se produisent :

- le domaine est **retiré** à quiconque l'utilisait sans l'avoir vérifié ;
- plus aucun autre compte ne peut le revendiquer à l'avenir.

J'ai ensuite pu rattacher le domaine à mon dépôt, et après quelques minutes de propagation, mon blog répondait de nouveau sur ses URL d'origine.

{{< alert >}}
Si vous modifiez votre zone DNS par API, vérifiez comment votre registrar gère l'écriture. Certains remplacent **toute** la zone à chaque appel : il faut relire les enregistrements existants et les renvoyer tous, sous peine d'en perdre au passage.
{{< /alert >}}

### 3. Nettoyer côté Google

Le site réparé, il restait les résultats de recherche. Dans Search Console :

- **Problèmes de sécurité** et **Actions manuelles** : rien à signaler, Google n'avait pas pénalisé le domaine ;
- **Utilisateurs et autorisations** : j'ai vérifié que personne ne s'était ajouté comme propriétaire, une pratique courante pour garder la main sur un site détourné ;
- **Inspection de l'URL** : j'ai demandé une réindexation des pages concernées pour que Google remplace les titres de casino par les vrais.

## Le bonus : un deuxième enregistrement orphelin

En relisant ma zone DNS, j'ai trouvé un autre CNAME qui pointait vers une application cloud supprimée depuis longtemps. Même cause, même risque : le jour où quelqu'un recrée une ressource portant ce nom chez le même fournisseur, il récupère mon sous-domaine.

C'est la vraie leçon de cette histoire. Le blog n'était pas un cas isolé, c'était le premier à avoir été trouvé.

## Ce que j'en retiens

- **Supprimer un service ne supprime pas son DNS.** L'ordre compte : on retire d'abord les enregistrements, ensuite la ressource.
- **Vérifier ses domaines chez l'hébergeur.** Sur GitHub Pages, la vérification prend cinq minutes et ferme définitivement cette porte. Je l'aurais fait dès le départ, rien de tout cela ne serait arrivé.
- **Auditer sa zone DNS de temps en temps.** Chaque CNAME ou A qui pointe vers une ressource qui n'existe plus est un détournement en attente.
- **Garder un œil sur Search Console.** C'est elle qui m'a alerté. Sans ce rapport, le spam aurait pu rester en place des mois.
- **Garder une copie locale de ses sources.** Sans elle, récupérer le domaine n'aurait servi qu'à afficher une page vide.

Le plus déroutant, dans cette affaire, c'est qu'il n'y a jamais eu d'intrusion. Aucun mot de passe compromis, aucune faille exploitée. Juste un ménage fait à moitié, et quelqu'un qui passait par là.

{{< related >}}
