---
title: "Grace : comment nous repensons la revue de code à l’ère de l’IA"
date: 2026-12-14T15:25:00.782Z
description: "Chez HoppR, nous avons pris le virage de l’intelligence artificielle très tôt. Nous l’utilisons régulièrement pour développer nos produits et ceux de nos clients. En travaillant avec des agents sur d"
image: ./assets/cover-image.webp
alt: "Logo de Grace, le nouvel outil pour le développement avec IA, construit par HoppR"
ogImage: ./assets/cover-image.webp
tags: ['grace', 'craft', 'ia', 'mcp']
published: true
authors:
  - id: 67adfd77-4b84-4496-b55d-3391541f59c5
    name: Michaël Bernasinski
    image: ./assets/author-michael-bernasinski.webp
    linkedin: https://www.linkedin.com/in/michael-bernasinski
    x: 
    jobTitle: "Principal Lead - Software Engineer"
    bio: "Principal Lead - Software Engineer - HoppR Lyon"
  - id: 838dec96-f9fc-404f-a302-07719225d785
    name: Maxime Deroullers
    image: ./assets/author-maxime-deroullers.webp
    linkedin: https://www.linkedin.com/in/maxime-deroullers-1b5791137/
    x: https://x.com/mderoullers
reviewers:
  - id: 188f4462-cd38-80d5-b9e6-ec28a94d11e5
    name: Bastien Dufour
    image: ./assets/reviewer-bastien-dufour.webp
    linkedin: https://www.linkedin.com/in/b-dufour/
    x: 
    jobTitle: "Senior Software Engineer"
    bio: "I use vim btw"
---

<!-- markdownlint-disable-file -->


# **L’IA écrit du code plus vite. Comment garder confiance dans ce qu’on livre ?**

Chez HoppR, nous avons pris le virage de l’intelligence artificielle très tôt. Nous l’utilisons régulièrement pour développer nos produits et ceux de nos clients. En travaillant avec des agents sur des projets que nos équipes devaient ensuite maintenir, nous avons vu ce que l’IA pouvait accélérer.

La relecture, elle, gardait son rythme. Une modification pouvait être prête en quelques minutes, puis attendre qu’une personne qui connaissait bien le projet ait le temps de la relire. Sans les bons outils, le goulot d’étranglement est ainsi seulement déplacé.

## Écrire plus vite, relire à quel rythme ?

Dans une [enquête Sonar publiée en novembre 2026](https://www.sonarsource.com/developer-survey-report-2027.pdf), **76 % des développeurs et responsables techniques interrogés disent produire du code avec l’IA plus vite qu’ils ne peuvent le vérifier**. Une PR peut passer les tests tout en reprenant une approche abandonnée. À force, plusieurs façons de faire coexistent et le code devient plus difficile à maintenir, **augmentant la dette technique et l’entropie logicielle**.

L’IA peut aussi oublier une règle d’une session à l’autre ou la perdre de vue dans un long échange. Dans l’enquête [Stack Overflow 2026](https://survey.stackoverflow.co/2026/knowledge), lorsqu’on demande aux développeurs de quel contexte l’IA a besoin pour travailler, **85 %** citent les objectifs ou les exigences du projet et **73 %** le code, les dépôts ou la documentation. L’enjeu est ainsi de donner à l’agent la bonne règle dès le début de la tâche, sans avoir à la répéter à chaque fois.

### Mais pourquoi ?

Cela a trait au fonctionnement même de ces modèles.

Pendant son entraînement, un modèle de langage apprend des régularités du texte et du code, qu’il encode dans ses paramètres. Une règle donnée en conversation, elle, reste dans sa **fenêtre de contexte**. À la session suivante, c’est à l’outil de la retrouver et de la transmettre à nouveau. Même quand elle est présente, sa position compte. [Une étude montre par exemple](https://aclanthology.org/2024.tacl-1.9/) que les modèles testés exploitaient moins bien une information placée au milieu d’un long contexte.

Le modèle **génère le code morceau par morceau**, en s’appuyant sur le contexte et sur ce qu’il vient d’écrire. Une [étude sur la capacité des LLM à corriger des bugs dans des projets existants](https://arxiv.org/abs/2602.16069) montre que les modèles testés ont du mal à produire un correctif dans un contexte long, même lorsque tous les fichiers pertinents leur étaient fournis.

Par exemple, sur un projet, l’agent peut prendre un ancien export pour exemple, et ainsi reprendre une approche que l’équipe avait abandonnée. Si les tests vérifient uniquement le contenu du CSV généré, ils peuvent passer même si l’export bloque la requête. Il faut donc une revue plus poussée pour vérifier que le changement respecte aussi les conventions du projet, en plus de fournir la bonne manière de faire à l’agent en amont.

Donc si vous avez déjà dû rappeler à votre agent une règle expliquée la veille, ou reprendre une PR dont tous les tests passaient pourtant, vous n’êtes pas seul·e. Tout le monde, y compris chez HoppR, vit ces mêmes situations. Le code arrive plus vite, mais le travail de vérification, lui, reste à faire.

### Quelles solutions ?

Ainsi, nous constatons que certaines problématiques reviennent régulièrement d’un projet à l’autre :

- Un tech lead voit les demandes de revue s’accumuler.

- Une développeuse qui vient d’arriver suit une suggestion de l’IA, et découvre deux jours plus tard pourquoi l’équipe avait auparavant écarté cette approche.

- Côté métier, on se demande comment faire respecter une règle une fois le développement lancé.

Il nous faut donc trouver une solution à ces problèmes. Nous avons bien étudié les outils présents sur le marché pour guider les agents, et d’autres pour relire leur code, mais aucun ne réunit les deux comme nous en avons besoin. Nous voulons effectivement aller au-delà des skills ou de la simple revue de code par IA.

De plus, nous souhaitons que l’équipe puisse centraliser ses règles métier et ses conventions techniques. Il est également pertinent que les règles utiles soient transmises à l’agent dès le début de la tâche, puis que la revue s'assure de leur respect. **La même règle guide le développement et permet d’en vérifier la conformité.**

Dans les trois cas cités plus haut, quelqu’un connaît la règle. La difficulté, c’est de la centraliser, de la retrouver au bon moment, et de pouvoir vérifier et prouver qu’elle a été appliquée. Alors nous avons lancé la conception d’un nouvel outil : **Grace**.

## Quand l’équipe code plus vite que le tech lead ne peut relire

À 9h, Florian, tech lead, ouvre la première revue de la journée. À midi, il a relu cinq pull requests, et vient d’écrire pour la troisième fois le même commentaire : _"On a testé le cas où la facture appartient à une autre organisation ?"_. Par manque de temps, le schéma d’architecture qu’il devait préparer avec l’équipe est toujours au même endroit, dans un onglet à côté des PR.

Avec l'adoption de Grace, Florian inscrit cette règle dans un talent du projet. Quelques jours plus tard, Anaïs, développeuse, demande à son agent d’ajouter le téléchargement des factures. Grace lui transmet la règle dès le début de la tâche. L’agent intègre le contrôle d’accès et écrit deux tests, l’un pour le téléchargement autorisé, l’autre pour le refus lorsque la facture appartient à une autre organisation. **Lors de la revue Grace, ce contrôle d’accès est vérifié et les résultats des deux tests sont consignés**.

À la réunion de l’après-midi, Florian arrive avec un schéma qu’il a eu le temps de reprendre à tête reposée. C’est là que son travail de tech lead apporte le plus de valeur au produit : il aide l’équipe à choisir une solution qui répond aux besoins d’aujourd’hui et qu’elle pourra faire évoluer demain.

![Florian apporte sa valeur là où elle compte, au lieu de perdre du temps à relire des pull requests](./assets/img1.webp)

## Mais qu’est-ce que Grace exactement ?

Grace est un SaaS permettant aux organisations de standardiser les pratiques de développement agentiques. Pour cela, Grace s’occupe de la revue live du code en donnant du feedback continu aux LLM. Ainsi la livraison du produit en production se fait de manière fluide et en toute sécurité.

### Mais comment ça fonctionne sous le capot ?

Grace possède un serveur [MCP](https://blog.hoppr.tech/blogs/2026-08-19-prompt-tokens-mcp-harness-le-lexique-ia-a-connaitre-en-2026#les-mcp) distant qui est piloté par des [skills](https://blog.hoppr.tech/blogs/2026-08-19-prompt-tokens-mcp-harness-le-lexique-ia-a-connaitre-en-2026#les-skills) locales. Ça permet au [harness](https://blog.hoppr.tech/blogs/2026-08-19-prompt-tokens-mcp-harness-le-lexique-ia-a-connaitre-en-2026#le-harness) du développeur de savoir quand appeler Grace et quels [tools](https://blog.hoppr.tech/blogs/2026-08-19-prompt-tokens-mcp-harness-le-lexique-ia-a-connaitre-en-2026#les-tools) choisir pour quel usage.

![Schéma qui montre le système de revue de Grace](./assets/img2.webp)

### Et comment fonctionnent les tools de Grace ?

À travers les tools du MCP, Grace permet de faire du _context engineering_ en délivrant des **talents**. Ces talents sont un ensemble de consignes expliquant un concept d’ingénierie logicielle. Ils se différencient des skills en plusieurs points :

- Ils ne sont pas délivrés de la même façon au harness. Nos talents sont délivrés via notre serveur MCP.

- Nos talents sont découpés en plusieurs couches qui permettent de donner plus ou moins de contexte au LLM en fonction de son besoin, et donc d’économiser du contexte et des tokens.

- Un talent appartient à un arbre de dépendances qui le lie à d’autres talents. En parcourant cet arbre, Grace est capable d’expliquer à l’IA des concepts avancés décomposés en briques simples.

- Les talents sont bidirectionnels : ils peuvent être travaillés depuis une IA via le MCP ou depuis l’interface web de Grace permettant ainsi à l’ensemble de l’équipe ou de l’organisation (dev / PO / PM / CTO / etc.) de travailler ensemble. Ils peuvent ainsi créer des **talents custom** pour encadrer l’IA selon leurs standards et leurs besoins.

Grace vous fournit une liste complète de talents prédéfinis, fruit de l’expertise en ingénierie logicielle des équipes [HoppR](https://www.hoppr.tech/). Vous bénéficiez ainsi, dès le démarrage de votre projet avec Grace, de standards reconnus, qui sont enrichis et affinés en continu.

![Un exemple de talents prédéfinis proposés sur Grace](./assets/img3.webp)

## Ce que ça a changé pour nous

Aujourd’hui, **nous utilisons Grace pour développer Grace**. Sur le produit, nous avons suffisamment confiance dans les tests et dans la revue effectuée avec Grace pour avoir arrêté la revue manuelle systématique. Quand on modifie une partie sensible du code, nous pouvons revenir sur les vérifications effectuées, comprendre un écart et décider de la suite. **Cette façon de travailler a considérablement réduit la charge mentale des développeurs, et grandement accéléré le développement du produit.**

**Vous avez une règle que votre équipe doit répéter à chaque revue ? Vous voulez augmenter la valeur produit livrée ? Essayez Grace !**