---
title: "Retour DevFest Lyon 2026 2/2"
date: 2026-12-09T13:20:47.687Z
description: "Une journée aussi riche méritait bien deux articles ! Après celui évoquant les talks du matin, voici donc la seconde partie de notre retour d’expérience de l’édition 2026 du DevFest Lyon.    Par Matth"
image: ./assets/cover-image.webp
alt: "Photo intérieure du Palais de la Bourse, lieu du DevFest Lyon 2026"
ogImage: ./assets/cover-image.webp
tags: ['événement', 'devfest', '2026', 'ia', 'veille tech', 'plateform engineering', 'craft']
published: true
authors:
  - id: 42cf4462-cd38-804d-bcf0-f6caa0145bbb
    name: Vanille Dubois
    image: ./assets/author-vanille-dubois.webp
    linkedin: https://www.linkedin.com/in/vanille-dubois/
    x: 
    jobTitle: "Talent People"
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
  - id: 42ff4462-cd38-808a-86b5-dd4c6d9a27d6
    name: Kevin Delbegue
    image: ./assets/author-kevin-delbegue.webp
    linkedin: https://linkedin.com/in/kevin-delbegue
    x: 
    github: https://github.com/keviiin38
    jobTitle: "Platform Engineer"
reviewers:
  - id: 0bb914a6-f882-4951-bee6-53e8e8abb807
    name: Emmanuelle Gouvart
    image: ./assets/reviewer-emmanuelle-gouvart.webp
    linkedin: https://www.linkedin.com/in/emmanuellegouvart-182b6ab2/
    x: 
  - id: f09c2e62-135b-40c0-a141-b239e8e1e761
    name: Elisa Degobert
    image: ./assets/reviewer-elisa-degobert.webp
    linkedin: https://www.linkedin.com/in/degobert/
    x: 
    jobTitle: "Software Engineer"
---

<!-- markdownlint-disable-file -->


Une journée aussi riche méritait bien deux articles ! Après [celui évoquant les talks du matin](https://blog.hoppr.tech/blogs/2026-12-08-retour-devfest-lyon-2026-12), voici donc la seconde partie de notre retour d’expérience de l’édition 2026 du DevFest Lyon. 

## **Fini le "install.v37.4.1.docx", bienvenue le Workstation-as-code !**

_Par Matthieu Vincent - 20 minutes - Cloud, Infra & DevOps_

Quelqu’un arrive dans l’équipe et on lui envoie le fameux document d’installation. Quelle version de Node faut-il déjà pour ce projet ? Et si le dépôt d’à côté en demande une autre ? Pendant la pause déjeuner, Matthieu Vincent sort son terminal et nous montre comment il règle le problème avec [**mise**](https://mise.jdx.dev/).

Sur sa machine, Node 24 est la version par défaut. Il entre dans le répertoire d’un projet configuré pour Node 26, vérifie la version, puis ressort du dossier. Il est revenu en 24. Tout tient dans un fichier de configuration à la racine du dépôt, [mise.toml](https://mise.jdx.dev/configuration.html). Le collègue qui récupère le projet récupère du même coup la version attendue, sans avoir à retrouver le bon paragraphe dans la doc.

![Matthieu Vincent passe au terminal pour sa démonstration de mise.](./assets/img1.webp)

Matthieu pousse la démo un peu plus loin. La même configuration peut aussi décrire les tâches du projet et l’environnement dans lequel elles tournent. Lors de la démo et aussi celle du JUG Summer Camp qui a été filmée, on peut le suivre au terminal quand il [change de version de Node en entrant dans un répertoire](https://www.youtube.com/watch?v=gt1TxXhTiro&t=312s), puis quand il [lance les tâches du projet](https://www.youtube.com/watch?v=gt1TxXhTiro&t=542s). C’est ce que je retiens du quickie. Quand un outil ou une commande change, on peut relire la modification dans la même PR que le code qui en dépend.

> 💬 **L’avis de** **Maxime**  
> J’utilise beaucoup mise et j’ai pris plaisir à suivre Matthieu dans son terminal. Si vous découvrez l’outil, son quickie est une très bonne porte d’entrée. De mon côté, j’aurais volontiers suivi un workflow plus complexe pour voir une utilisation plus avancée de mise. Je pense que ça aurait encore mis plus en valeur l’outil.



## Extensions de runtime cross-language : utiliser Go pour étendre PHP

_Par Alexandre Daubois - 45 minutes - Software Architecture_

Quand on me parle de faire du C ou du PHP, je ne suis pas toujours partant… Mais quand on m'annonce qu'il est possible d'étendre PHP avec un autre langage que le C, qui plus est avec du Go, là, je suis intrigué !

Membre très actif de l'écosystème PHP, FrankenPHP et Symfony, Alex nous présente les possibilités offertes par ces extensions.

Il commence par un rappel du fonctionnement de PHP : le rôle du serveur web, des SAPI (les interfaces entre PHP et son environnement d'exécution) et le cycle de vie d'une requête HTTP. Dans le modèle classique, tout ce que l'application a chargé en mémoire « meurt » à la fin de chaque requête.

Vient ensuite FrankenPHP. Là où une application PHP nécessite généralement deux composants, un serveur web et PHP-FPM, ce qui peut compliquer le déploiement (deux conteneurs à gérer, par exemple), FrankenPHP réunit le tout dans un seul binaire. Son mode « worker » permet en plus de garder l'application en mémoire, et d'éviter ainsi de la redémarrer à chaque requête.

Alex aborde alors les extensions PHP. Traditionnellement écrites en C, elles demandent de bien comprendre PHP et son moteur, le Zend Engine, avec peu ou pas de documentation… et un code source qui réserve quelques pratiques et commentaires plutôt "étonnants".

C'est là que Go entre en jeu. FrankenPHP étant lui-même écrit en Go, il s'appuie sur cgo, qui permet à Go et au C de s'appeler mutuellement. On peut ainsi profiter dans PHP des atouts de Go : ses bibliothèques de qualité, le partage de données en mémoire et la concurrence avec les goroutines.

Une couche de C reste nécessaire pour enregistrer l'extension, déclarer les classes et les constantes, et faire le lien entre PHP et Go. Bonne nouvelle : pas besoin de l'écrire à la main ! Alexandre présente le générateur d'extensions : on annote son code Go avec les signatures à exposer à PHP, et l'outil produit le code boilerplate.

Les démonstrations commencent par un exemple basique, puis passent à un cas plus concret de cache en mémoire. Une fois l'extension compilée avec FrankenPHP, ses fonctions s'utilisent comme si elles faisaient nativement partie de PHP. D'autres cas d'usage sont évoqués : WebSockets, gRPC avec Protobuf ou encore workers asynchrones.

Le gros avantage à retenir : l'interopérabilité, qui permet de combiner la simplicité de PHP avec la puissance de l'écosystème Go.

> 💬 **L’avis de Kevin**  
> Malheureusement, le public était un peu moins nombreux que pour les autres sujets. Est-ce le terme « PHP » qui en fait encore fuir certains ? Possible…  
>   
> Même si mon profil est plus « Ops » que « Dev », ce talk a été l'occasion de (re)découvrir l'écosystème FrankenPHP : le vent de fraîcheur qu'il apporte à PHP, et toutes les possibilités qu'il ouvre, avec ses extensions et son intégration.  
>   
> Le tout accompagné, bien sûr, d'une petite piqûre de rappel sur les raisons pour lesquelles je ne fais pas de C ni de PHP « brut » au quotidien 🙃 Et surtout, sur l'importance d'avoir des frameworks bien maintenus et des communautés actives autour de ces sujets : ce sont eux qui nous permettent d'innover sans tout réinventer.



## Rejouer une partie, rejouer le système de la matrice : des replays de jeux vidéo à l’event sourcing

_Par Pierre Fervel - 50 minutes - Software Architecture_

Dans le jeu vidéo, une mécanique existe depuis longtemps : le [replay](https://fr.wikipedia.org/wiki/Replay_(jeu_vid%C3%A9o)). Ce principe d’enregistrement d’une partie a plusieurs utilisations : démo au début du jeu ([Doom](https://fr.wikipedia.org/wiki/Doom)), analyse d’une partie ([StarCraft](https://fr.wikipedia.org/wiki/StarCraft_(jeu_vid%C3%A9o))), debug ou encore [killcam](https://callofduty.fandom.com/wiki/KillCam) pour frimer.

Mais concrètement, comment ce replay est construit ? Une vidéo est bien trop lourde, et est moins exploitable en termes de data. Ces replays sont composés de :

- Un état initial, composé d’une position de départ du joueur, d’une configuration, d’une [seed](https://en.wikipedia.org/wiki/Procedural_generation#Map_seed), et

- D’une liste d’évènements, comme des changements d’inputs (signal envoyé par le joueur) ou des évènements système (victoire, mort du joueur, etc.)

Il est ainsi possible de reconstruire de manière déterministe ce qu’il s’est passé dans la partie. On peut par exemple citer StarCraft et ses fichiers `.rep`. Avec ce fichier au format texte, vous pouvez ainsi revoir une partie d’une heure du championnat du monde (où les joueurs font pourtant en moyenne 400 actions par minute), le tout pour un fichier pesant moins d’1 Mo !

![Pierre nous présente des exemples concrets de replays dans les jeux vidéo, notamment les légendaires Doom et Starcraft](./assets/img2.webp)

Après cette présentation, Pierre nous emmène sur une démonstration : un [plateformer](https://fr.wikipedia.org/wiki/Jeu_de_plateforme) en TypeScript qu’il a créé pour l’occasion. Après avoir fait un tour des briques principales de ce jeu, notamment l’enregistrement des inputs, ils nous montre qu’il est possible de rejouer sa partie.

Derrière ce principe se cache [**l’event sourcing**](https://martinfowler.com/eaaDev/EventSourcing.html). On enregistre chaque changement d'état sous forme d'événement immuable dans un journal chronologique. Un autre exemple d’utilisation de cette approche est [Git](https://dev.to/devcorner/git-as-an-event-sourced-system-understanding-event-sourcing-through-git-271p). 

Les cas d’usage identifiés par Pierre sont :

- **Time travel** : post-mortem (comme une killcam dans un jeu)

- **Audit trail** : log brut toujours disponible (comme un replay dans un jeu)

- **Reconstruction & migration** : migration de schéma, reconstruction sur une nouvelle architecture

Mais il existe des limites à cette architecture, qui est complexe en comparaison avec le [CRUD](https://fr.wikipedia.org/wiki/CRUD). Pierre cite notamment cinq éléments, qui permettent de mieux comprendre quand utiliser l’event sourcing  :

- **Coût de relecture** : Tout relire systématiquement peut être coûteux. Pour pallier, on peut faire un _snapshot_, mais il trouver le bon équilibre entre ce qui est reconstruit et ce qui est récupéré du snapshot

- **Correction impossible** : Pour “corriger”, il faut un évènement compensatoire

- **Versionning des events** : Les anciens snapshots peuvent devenir incompatibles si le schéma de l’évènement change

- **Outillage complexe** : Le _tooling_ est moins mature que pour le CRUD

- **Courbe d'apprentissage** : l'équipe doit maîtriser le principe, moins courant que le CRUD

Pierre nous donne cet indice, pour décider si nous devons utiliser l’event sourcing ou non :

> Si le client ne demande pas "Qu'est-ce qui s'est passé ici ?", l'event sourcing n’est probablement pas nécessaire

> 📖 Si vous voulez d’autres ressources sur le sujet, je vous propose l’article d’Edouard Cattez : [**Sauvegarder l’état final d’un agrégat par ses événements**](https://blog.hoppr.tech/blogs/2024-09-27-sauvegarder-ltat-final-dun-agrgat-par-ses-vnements)

> 💬 **L’avis de Michaël**  
> Contrairement à ce que je pensais en y allant, ce talk s’adresse plutôt à des personnes qui ne connaissent pas (ou peu) l’event sourcing. J’ai trouvé la première partie, sur le lien avec les jeux vidéo, très intéressante. La seconde a surtout servi à présenter l’event sourcing de manière plus scolaire. Mais l’approche via le replay du jeu vidéo est pertinente.



## Understanding Prompt Injection - Techniques, Challenges, and Advanced Escalation

_Par Brian Vermeer - 50 minutes - Data & AI_

Lundi matin, un café à la main, quelqu’un vous attend à la porte du bureau. Il vient réparer l’imprimante. Ça tombe bien, elle est toujours en panne. Est-ce que vous le laissez entrer ? Brian Vermeer ouvre son talk sur la [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) avec cette scène pour poser une question qu’on retrouve chez les agents IA. Une demande peut être parfaitement crédible sans que la personne qui la formule ait le droit de la faire exécuter.

Dans sa démo, l’assistant d’une bibliothèque a accès aux coordonnées de ses usagers. Il refuse de les communiquer, mais la conversation suffit à faire apparaître des informations qu’il était censé protéger. Si l’assistant peut lire toute la table, la confidentialité des données repose sur sa capacité à tenir cette consigne à chaque échange. Dans la version enregistrée à Devoxx France, on retrouve [l’anecdote du réparateur](https://www.youtube.com/watch?v=SIfYive6nOA&t=17s) et [la démo de la bibliothèque](https://www.youtube.com/watch?v=SIfYive6nOA&t=1038s).

![Brian Vermeer termine son talk par les protections à mettre en place autour d’un agent.](./assets/img3.webp)

La discussion devient alors très concrète pour qui branche des outils à un agent. De quelles données a-t-il vraiment besoin pour faire son travail ? Quelles opérations veut-on faire valider par un humain ? Brian conseille de [réduire les permissions de chaque outil](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) et de contrôler aussi les résultats qu’il renvoie. Il garde la validation humaine pour les actions qui ont de vraies conséquences. À force de demander une confirmation pour tout, on finit surtout par entraîner les gens à cliquer sur « Oui ».

> 💬 **L’avis de Maxime**  
> Je connaissais mal le prompt injection. Brian a une énergie incroyable et il explique le sujet avec une telle clarté que je vais prendre le temps de réécouter son talk. Rien que pour sa façon d’expliquer pourquoi on ouvrirait la porte au réparateur d’imprimante, je vous le recommande.



## Tout le monde peut créer : donner aux non-ingénieurs les moyens de contribuer

_Par Sofia Lescano - 50 minutes - Data & AI_

La question qui se pose ici est celle-ci : **Les** **non-ingénieurs** **devraient-ils contribuer au code ?**

Nous avons toutes et tous, dans le backlog de nos projets, de petites modifications à mettre en production, sans avoir la bande passante nécessaire pour s’en occuper. Cela apporte une frustration au quotidien : un designer qui a demandé une retouche de l’interface voit son ticket traîner dans les limbes. Une Product Manager qui souhaite un nouveau graphique dans un dashboard ne verra peut-être jamais celui-ci.

C’est en partant de ce constat que naît l’initiative **Everybody can build**. Une équipe de quelques personnes décide de réfléchir à une manière de faire contribuer les non-devs directement au code du produit. Mais on ne fait pas ça n’importe comment : hors de question de faire du simple [vibe coding](https://fr.wikipedia.org/wiki/Vibe_coding), on ne veut pas de code jetable, et ces modifications doivent passer dans le même pipeline que celles des devs.

![Sofia nous explique les difficultés rencontrées par l’initiative “Everybody can build”. Tout n’est pas aussi parfait que sur les posts de vibe coders sur LinkedIn…](./assets/img4.webp)

Premier constat : l’onboarding est difficile pour celles et ceux qui découvrent la technique. Les choses qui nous paraissent évidentes au quotidien ne le sont pas pour une personne qui n’a jamais écrit de ligne de code, et il faut donc l’accompagner.

Pour cette première expérimentation, une règle est établie : seul le frontend pourra être modifié, sur des [PR](https://docs.github.com/fr/pull-requests/reference/pull-requests) avec un tag spécifique, accompagné d’un buddy. Cela nécessite également un meilleur outillage : [Cursor](https://cursor.com/), des templates pour les PR, ou encore des previews facilement accessibles. L’avantage, c’est que la mise en place de ces outils permet également d’améliorer le quotidien des équipes de développement classiques.

Ensuite, un premier assistant IA est créé. L’enthousiasme grandit, et on peut voir apparaître de nombreuses nouvelles utilisations, comme par exemple :

- Designer qui a améliore l’UX/UI de la page de login

- Product Manager qui expérimente avant de soumettre une feature

- Customer Support qui améliore ses outils

- Ingénieure (Sofia en l’occurrence) qui lance des tâches pour de petites corrections/retouches, en background et en même temps que d’autres travaux

Mais tout cela n’est pas magique, il a fallu mettre en place :

- Un panel de règles et de skills pour l’agent

- Un design system

- Des tutoriels et du pair programming

- Et tout une culture : confiance, itération, support du management

Ainsi, tout le monde veut maintenant créer, jusqu’au plus haut niveau de la société. Mais malheureusement, tout cela n’est pas tenable dans le temps. Les techs sont trop sollicités pour l’accompagnement et la relecture de ces nouveaux développements. Le setup est fragile, et des risques de sécurité se posent.

Alors une nouvelle initiative est née : un assistant de code du nom de Hopper (non, rien à avoir avec [HoppR](https://www.hoppr.tech/)).

![Sofia nous présente Hopper, petite boule de poils qui est en fait un agent de code. ](./assets/img5.webp)

Pour permettre à toutes et à tous de créer en toute sécurité, Hopper intègre des serveurs MCP, permet une sécurité totale, et facilite la collaboration entre devs et non-devs. Une interface web est aussi mise à disposition, ainsi que des interactions avec Slack.

Grâce à ce nouvel outil, l’entreprise dans son ensemble peut maintenant contribuer au code, et atteint 100% d’adoption de l’IA. Sofia donne ainsi un exemple d’un commercial au Canada, qui peut en toute autonomie analyser un problème et proposer une solution pour le résoudre.

Cela s’insère dans une culture de partage et d’apprentissage des autres, vu que tout ce qui est créé est visible de toute l'organisation. Ainsi, il arrive que des devs seniors récupèrent des outils créés par leurs collègues non devs. 25% des PR mergées sont générées par Hopper actuellement. Côté parallélisme, chaque session tourne dans un environnement isolé sur les serveurs Alan.

Du point de vue des relectures, même si les devs continuent à les faire et ont le dernier mot, Hopper leur facilite la tâche : tests automatisés dans la sandbox, pipeline classique, demande de correction par Hopper directement via la PR.

Et voici le dernier mot de la fin de Sofia sur le sujet, sur la vision portée par l’organisation :

> Le travail sur les produits change, il faut l’accepter et avancer avec ce changement

> 💬 **L’avis de Michaël**  
> Cette présentation de Sofia était vraiment intéressante, et démontre à quel point la culture d’une organisation peut influer sur sa capacité à innover et expérimenter. Cela dit, je reste pour le moment encore un peu dubitatif sur le principe, même si l’idée derrière “Everybody can build” est bonne. Je suivrai le futur de Hopper avec attention, pour voir si je me trompe à son sujet !

> 💬 **L’avis de Maxime**  
> Je suis sorti du talk de Sofia avec plein d’idées sur les factories IA et merci pour ça. Imaginer qu’une personne non développeuse puisse corriger elle-même un problème qu’elle rencontre sur le produit, je trouve ça assez inspirant. Je me demande quand même si ça se passe aussi bien au quotidien que dans les exemples qu’elle nous a montrés. Qui sait, je serai peut-être surpris.

> 💡 En plus du sujet principal, nous aurons appris une information ô combien importante : la [mascotte d’Alan](https://alan.com/en/blog/discover-alan/a/how-our-mascot-came-to-life) est une marmotte, pas un ours.



## L'arme secrète d'Uber, Tinder et Slack : Buildkite

_Par Julien Haumont - 20 minutes - Cloud, Infra & DevOps_

Julien demande à la salle ce qui arrive à la CI quand une centaine de développeurs poussent leurs changements, puis qu’on ajoute leurs agents de code dans l’équation. Avant même qu’un test échoue, il faut déjà attendre qu’une machine se libère. Et quand le build finit par passer au rouge, encore faut-il savoir où on a perdu son temps. Dès lors, la CI devient un goulot d'étranglement.

Buildkite sépare les deux côtés du problème. La plateforme orchestre les jobs et en affiche les résultats. Les [agents Buildkite](https://buildkite.com/docs/agent) qui récupèrent le code et exécutent les commandes peuvent tourner sur les machines de l’équipe. On choisit ainsi où compiler, où tester et quelles ressources donner à chaque job.

![Julien nous énonce les cas d’utilisation de Buildkite](./assets/img6.webp)

Ce que j’ai retenu de la présentation, ce sont les [pipelines dynamiques](https://buildkite.com/docs/pipelines/configure/dynamic-pipelines). Dans un monorepo, par exemple, une première étape peut regarder quels modules ont changé et générer la suite du pipeline dans le langage de l’équipe. Dans l’interface, on retrouve les dépendances entre les jobs, leur durée et leur temps d’attente. Pratique pour distinguer un test qui prend 5 minutes d’un test qui a passé 5 minutes dans la file. Dans son quickie filmé au JUG Summer Camp, Julien revient sur [la génération du pipeline](https://www.youtube.com/watch?v=b27A7jkkS-A&t=206s) et sur [les temps d’attente et d’exécution](https://www.youtube.com/watch?v=b27A7jkkS-A&t=406s).

Chez [Elastic](https://www.elastic.co/fr/), le pipeline CI/CD de Kibana est [passé de 3 heures à 55 minutes](https://buildkite.com/resources/case-studies/elastic/) après la migration de Jenkins vers Buildkite. Pour comparer avec GitHub Actions dans sa propre équipe, il faut aussi regarder le nombre de jobs qu’on lance et ce que coûtent les machines qui les exécutent.

Et si vous souhaitez passer à Buildkite, il existe des [converters pour migrer vos pipelines facilement](https://buildkite.com/docs/pipelines/converter).

> 💬 **L’avis de Maxime**  
> Buildkite m’a donné envie de creuser, surtout les pipelines dynamiques. Je suis resté un peu sur ma faim avec les slides. J’aurais aimé voir un commit déclencher un build et suivre les jobs dans l’interface. Même une courte vidéo de démo aurait permis de voir comment tout ça s’enchaîne de manière plus concrète.

> 💬 **L’avis de Michaël**  
> Je ne connaissais pas l’outil, et comme Julien je reste traumatisé d’expériences passées avec Jenkins. La pipeline qui devient un goulot d’étranglement est un sujet d’actualité, à l’ère du développement avec l’IA, et l’idée des pipelines dynamiques est intéressante.



## Pour conclure

Que ce soit pour l'environnement de travail, la CI ou les agents IA, les talks de cette journée allaient presque tous dans le même sens : rendre les choses explicites, traçables et bien encadrées.

Merci aux organisateur·ices et aux bénévoles du DevFest Lyon pour cette deuxième édition réussie au Palais de la Bourse, aux speakers pour leurs excellents talks, et à toutes celles et ceux qui sont passé·es nous voir sur le stand. À l'année prochaine !