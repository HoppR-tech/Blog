---
title: "DevFest Paris 2026 - Retour sur la journée"
date: 2026-11-30T13:25:04.699Z
description: "Cette année j’ai été sélectionné pour donner mon talk: “Coupable! Le procès d’un container malveillant dans Kubernetes”. Et j’ai été très heureux de cette journée à Paris. Un retour sur cette journée,"
image: ./assets/cover-image.webp
alt: "Bannière DevFest Paris 2026 au style steampunk, logo doré sur fond d'engrenages et tour Eiffel, avec le logo HoppR et l'encart « Retour sur la journée, 27 novembre, La Fabrique de la Connaissance, Nanterre »"
ogImage: ./assets/cover-image.webp
tags: ['2026', 'devfest', 'rex', 'cloud-platform', 'craft', 'architecture']
published: true
authors:
  - id: 45c76823-ab7d-4c1f-84b3-0bad16ab91e1
    name: Paul-Alexandre Chrétien
    image: ./assets/author-paul-alexandre-chretien.webp
    linkedin: https://www.linkedin.com/in/paulalexandrechretien/
    x: 
reviewers:
  - id: 838dec96-f9fc-404f-a302-07719225d785
    name: Maxime Deroullers
    image: ./assets/reviewer-maxime-deroullers.webp
    linkedin: https://www.linkedin.com/in/maxime-deroullers-1b5791137/
    x: https://x.com/mderoullers
  - id: 67adfd77-4b84-4496-b55d-3391541f59c5
    name: Michaël Bernasinski
    image: ./assets/reviewer-michael-bernasinski.webp
    linkedin: https://www.linkedin.com/in/michael-bernasinski
    x: 
    jobTitle: "Principal Lead - Software Engineer"
    bio: "Principal Lead - Software Engineer - HoppR Lyon"
---

<!-- markdownlint-disable-file -->


Cette année j’ai été sélectionné pour donner mon talk: “Coupable! Le procès d’un container malveillant dans Kubernetes”. Et j’ai été très heureux de cette journée à Paris. Un retour sur cette journée, à la fois en tant que speaker, mais aussi en tant que spectateur.

## Un très beau lieu

Cette année le DevFest Paris se déroule dans un nouveau lieu: **La Fabrique De La Connaissance** à Nanterre, une ancienne papeterie réhabilitée pouvant accueillir des événements. Le lieu est beau et spacieux. Les équipes de Comet, qui gèrent le lieu, sont vraiment à l’écoute et accueillantes.

![Façade de La Fabrique de la Connaissance à Nanterre, ancienne papeterie réhabilitée aux bandes orange, enseigne Comet, avec pelouse et jeunes arbres au premier plan](./assets/img1.webp)

## Retour sur les talks

### La Keynote

![Keynote du DevFest Paris 2026 : trois personnes sur scène devant un grand écran qui projette l’affiche de l’édition, un robot rétro dans un atelier à engrenages](./assets/img2.webp)

J’ai particulièrement apprécié l’introduction de Nicolas Guillot avec l’application [We Spot Turtles!](https://www.wespotturtles.org/)

Une très belle histoire : tout part d'un volontariat en Polynésie française pour recenser les tortues marines. Pour faciliter ce travail, Nicolas développe une application mobile, jusqu'à la publier sur les stores. Aujourd'hui, elle est utilisée dans plusieurs pays et elle est devenue la référence pour ce recensement. C'est la preuve qu'un projet concret, porté par des développeurs, peut avoir un vrai impact sur l'environnement.

Cette application a emmené Nicolas jusqu'en Australie, sur les sites de ponte, pour une campagne #WeArePlay de Google (une série qui met en avant les créateurs d'applications publiées sur le Play Store).

Je retiens surtout deux choses de ce talk:

- Qu’on peut toutes et tous avoir un impact avec une idée qui nous tient à cœur

- L’humilité et l’engagement du créateur de cette application, j’ai adoré le discours tenu et la manière de présenter.

### **Astro GitOps - Press** **ⓧ** **to start**

![Kevin Davin présente « Astro GitOps – Press ⓧ to start » devant une slide colorée façon jeu vidéo, peuplée de petits robots et de planètes](./assets/img3.webp)

Un talk de Kevin Davin, qui m’a énormément plu. L’idée: On fait du GitOps, on met tout dans Git, mais est-ce la bonne idée ?

La réponse globalement est oui. Avec quelques limitations. 

Personnellement, je suis plutôt convaincu qu’une infrastructure doit être déployée de manière déclarative. On connait bien évidemment Terraform (ou OpenTofu and Co) qui permet de déclarer son infrastructure, autrement dit, mon code déclare une base de données, cette dernière est créée; dans mon code je supprime cette base, elle est supprimée de mon infrastructure. 

Mais, on peut aller encore plus loin. Grâce à des outils comme [Crossplane](https://www.crossplane.io/), la déclaration de notre infrastructure peut vivre en tant que ressource Kubernetes, et surtout elle peut vivre à côté du code applicatif (#MonoRepo?). On peut manager cette infra comme un produit, avec des features, des pull requests, des reviews etc…

Également avec [SOPS](https://getsops.io/docs/), on peut stocker nos secrets de manière chiffrée directement dans Git. On ne dépend pas d’une grosse infrastructure comme Hashicorp Vault, et nous profitons du redémarrage natif des pods K8s lorsque le secret change (puisque le hash change dans Git).

Kevin a également parlé de [Cluster API](https://cluster-api.sigs.k8s.io/), permettant de déclarer la configuration de clusters Kubernetes depuis un cluster central. Un outil intéressant que j’aimerais tester et éventuellement mettre en place.

Enfin, une remarque que j’ai appréciée: “DRY (Don’t Repeat Yourself) n’est pas forcément la meilleure solution”. En effet, le fait de mutualiser des configurations entre plusieurs environnements peut conduire à des incidents en production. À l'ère de l’IA, où cette dernière écrit le plus souvent le code, nous pouvons peut-être nous accorder le droit de nous répéter un peu pour éviter le doute en production. Et puis comme le dit si bien Kevin: “On ne paye pas Git à la ligne ou au volume de code”.

### **Ne dessinez plus vos architectures : codez-les**

![Alexis Scolan, micro en main, présente « Ne dessinez plus vos architectures : codez-les » devant un diagramme d’architecture projeté, intitulé « La pull request : voir ce qui change »](./assets/img4.webp)

Un talk d’Alexis Scolan, qui m’a convaincu d’essayer l’outil [LikeC4](https://likec4.dev/).

Alexis part du principe qu’on crée des diagrammes d’architecture (ici des diagrammes C4 pour l’exemple), mais que ces derniers sont bien souvent oubliés au fond d’une documentation interne sur Confluence, ou alors non mis à jour alors que l’architecture a évolué.

Et sincèrement, qui n’a pas déjà vécu ça dans son entreprise ? Un schéma obsolète, non maintenu, et plus du tout aligné avec ce qui tourne réellement en production. Mais aussi, des règles de design changeantes selon les architectes (Un carré vert pour l’un, un rond bleu pour l’autre).

Avec l’outil LikeC4, tout se fait “As code” et dans le repository de l’application directement. C’est en fait, à première vue, une dépendance qui peut s’installer avec _npx_ (à creuser). La proposition est la suivante, on peut gérer les diagrammes d’architecture comme du code applicatif, c’est auditable, critiquable par pull request. Les règles de design sont centralisées, le placement des flèches, des box est automatique.

Une très belle découverte, que je vais certainement tester dans peu de temps et certainement pousser chez HoppR !

### “Coupable! Le procès d’un container malveillant dans Kubernetes”

![Paul-Alexandre Chrétien présente « Coupable ! » devant la slide « L’acte d’accusation », qui liste les chefs d’accusation d’un pod Kubernetes vulnérable](./assets/img5.webp)

C'était la deuxième fois que je donnais ce talk officiellement en conférence. J’ai eu de très bons retours et de très bonnes discussions à la suite de la session. Les questions étaient très pertinentes, notamment sur l’orchestration des différents outils que je mets en lumière dans ce talk. Comment Trivy, Kyverno, Falco et Policy Reporter s’interfacent entre eux ?

En 20 minutes, impossible d'entrer dans tous les détails. Je prépare donc un article dédié pour ouvrir le dossier pièce par pièce : comment Trivy repère les vulnérabilités, comment Kyverno bloque (ou laisse passer) le déploiement, comment Falco détecte le comportement suspect à l'exécution, et comment Policy Reporter rassemble les preuves pour rendre le verdict. L'audience reprend bientôt, restez dans le coin !

### Remerciements

Tout d’abord un grand merci à l’organisation du DevFest Paris, je sais à quel point cette journée peut être stressante en tant qu’orga, mais l’équipe ainsi que les bénévoles ont vraiment bien géré !

Merci aux “attendees”, vraiment de très belles rencontres avec des personnes passionnantes, les moments de pause étaient remplis de conversations intéressantes.

Ah et surtout, dernier point, mais pas des moindres: J’ai très bien mangé ! Et pour un nordiste c’est important !



Merci pour cette édition 2026 du DevFest Paris !

