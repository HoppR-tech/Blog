---
title: "Retour DevFest Lyon 2026 1/2"
date: 2026-12-08T09:44:48.104Z
description: "Le vendredi 4 décembre se tenait la deuxième édition du DevFest Lyon, dans le cadre sublime du Palais de la Bourse. Après avoir participé à la première édition l'an dernier, HoppR était cette année s"
image: ./assets/cover-image.webp
alt: "Photo de l’équipe HoppR présente au DevFest Lyon 2026"
ogImage: ./assets/cover-image.webp
tags: ['événement', 'devfest', '2026', 'ia', 'veille tech', 'plateform engineering', 'front-end']
published: true
authors:
  - id: 42cf4462-cd38-804d-bcf0-f6caa0145bbb
    name: Vanille Dubois
    image: /default-author-image.webp
    linkedin: 
    x: 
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
  - id: 33bf4462-cd38-80da-845c-c63b2fd024bf
    name: Florian Hirson
    image: ./assets/reviewer-florian-hirson.webp
    linkedin: https://www.linkedin.com/in/florian-hirson/
    x: 
---

<!-- markdownlint-disable-file -->


# DevFest Lyon 2ème édition, la grande classe ! 

Le vendredi 4 décembre se tenait la deuxième édition du DevFest Lyon, dans le cadre sublime du Palais de la Bourse. Après avoir participé à la [première édition l'an dernier](https://blog.hoppr.tech/blogs/2025-12-23-alors-ctait-comment-ce-premier-devfest-lyon-la-suite), **HoppR était cette année sponsor**, pour soutenir ce bel événement et l'écosystème tech lyonnais. Et cerise sur le gâteau, [Paco](https://blog.hoppr.tech/auteurs/paul-alexandre-chretien) est monté sur scène pour présenter « Coupable ! Le procès d'un container malveillant dans Kubernetes ».

Nous vous proposons de revenir avec nous sur les talks qui nous ont marqués et sur les rencontres de cette journée.

## L'IA devant soi

_Par Matthias Dugué Cercy - 45 minutes - Keynote d’ouverture_

Le DevFest proposait trois talks d’ouverture, mon choix s’est porté sur celui de Matthias, qui évoque l’écriture de romans et l’IA.

Tout commence avec un bond dans le passé, à la rencontre de [Romain Gary](https://fr.wikipedia.org/wiki/Romain_Gary), écrivain qui remporta le [prix Goncourt](https://www.academiegoncourt.com/tous-les-laureats-prix-goncourt) en 1956 pour son œuvre “Les Racines du ciel”. Mais dans les années 70, il est considéré comme un auteur dépassé, _has-been_.

Un nouvel auteur, sorti de nulle part et s’appelant Émile Ajar, remporte le prix Goncourt en 1975. La supercherie sera révélée des années plus tard : en vérité Émile Ajar **est** Romain Gary, lui permettant d’avoir remporté deux Goncourt dans sa carrière, ce qui est normalement interdit.

> Je me suis bien amusé. Au revoir et merci. - Romain Gary, Vie et mort d'Émile Ajar, 1980

Depuis lors, l’académie Goncourt n’a eu de cesse de tout faire pour éviter une nouvelle affaire Ajar. Et c’est une question d’actualité en 2026, avec notamment :

- L’exclusion du roman “_C'était ça ou mourir_” de la sélection, après des soupçons de recours à l’IA

- Philippe Jaenada, le gagnant de ce même prix Goncourt 2026, qui avouera avoir utilisé ChatGPT

> Aucun d'entre nous n'est armé pour repérer une utilisation de ChatGPT, on n'est pas à l'abri de se faire piéger. - Pierre Assouline, membre de l'Académie Goncourt en 2026

![Matthias présentant la citation de Pierre Assouline, dans la magnifique salle Tony Garnier du Palais de la Bourse](./assets/img1.webp)

Cela pose ainsi beaucoup de questions. Utiliser l’IA, est-ce forcément “tricher” ? L’éditeur Gallimard, par exemple, décide que l'œuvre cédée soit une création exclusivement humaine, sans recours à une IA générative. Mais où est la frontière entre l’auteur et l'œuvre ?

Justement, Matthias s'est lancé dans l'écriture, assisté par l'IA. Il a créé un véritable atelier d’écriture, une fabrique qui tourne en local sur sa machine. Nul doute que L'Académie Goncourt considèrerait que cet atelier est de la tricherie. Mais ces questions historiques l’inspirent à améliorer son outil :

- **1943 - Ern Malley**, poète avant-gardiste, est considéré comme un génie par le rédacteur en chef d’une revue qui publiera ces poèmes. Mais Ern Malley n’existe pas : il s’agit d’un canular d’auteurs détestant la poésie moderniste qui ont envoyé des écrits volontairement absurdes.

- **1844 - Publication de** [**Les Trois Mousquetaires**](https://fr.wikipedia.org/wiki/Les_Trois_Mousquetaires) **de Dumas**. Maquet fait tout le travail de fond, Dumas réécrit par dessus, et seul Dumas est sur la couverture. Maquet intentera un procès pour être reconnu comme co-auteur, mais la justice le déboutera.

- **1961 - Publication de** [**Cent mille milliards de poèmes**](https://fr.wikipedia.org/wiki/Cent_mille_milliards_de_po%C3%A8mes) **de Raymond Queneau**, un livre découpé en languettes permettant de composer des vers. Techniquement, il a créé une machine à créer des poèmes. Dès lors, qui est l’auteur des poèmes ?

- **1981 - Publication de** [**Parlez-moi d'amour**](https://en.wikipedia.org/wiki/What_We_Talk_About_When_We_Talk_About_Love) **de Raymond Carver**. Celui-ci est connu pour son style minimaliste, mais ce style provient de son éditeur Gordon Lish.

- **1984 - Publication de** [**The Policeman's Beard Is Half Constructed**](https://www.goodreads.com/book/show/2123898.The_Policeman_s_Beard_is_Half_Constructed). Il s’agit du premier livre produit par un programme informatique, en l’occurrence [Racter](https://en.wikipedia.org/wiki/Racter) de Mindscape. Surprenamment, la seule polémique à l’époque est que l’humain a trop sélectionné les sorties du programme, rendant le livre trop… humain !

Tous ces éléments permettent à Matthias de penser sa fabrique : style, orchestration, simplification, cohérence, etc. Il est ainsi l’auteur de cette machine. Mais qui est l’auteur de ce qui sort de cet atelier d’écriture IA ?

Pour Matthias, la réponse est claire : c’est SON texte, résultat de tout un travail en amont, qu’il a fait à sa manière. D’ailleurs, sa fabrique a écrit un chapitre pendant la présentation, nous avons ainsi eu l’occasion de le découvrir à la fin du talk.

![Découverte du chapitre généré par l’atelier d’écriture automatisé pendant le talk de Matthias](./assets/img2.webp)

Les débats sur le plagiat, et sur ce qui fait l’auteur d’une œuvre existent depuis que l’art existe. L’écriture avec une IA n’échappe pas à cette règle.

> L'académie a déjà perdu. Elle ne le sait pas encore. - Matthias Dugué Cercy 

> 💬 **L’avis de Michaël**  
> Voici une très belle entrée en matière avec le talk de Matthias. La partie technique était très intéressante, et la forme de la présentation était nickel. Mais surtout, cela amène beaucoup de réflexions. Où sont les frontières de l’art ? Qu’est-ce qui fait de nous un·e artiste ? En quoi utiliser une machine ou non change quelque chose ? Je ne fais que me poser des questions depuis ce talk, la preuve qu’il était passionnant !



## Coupable ! Le procès d'un container malveillant dans Kubernetes

_Par Paul-Alexandre Chrétien - 20 minutes - Cloud, Infra & DevOps_

Place maintenant au procès d’un pod Kubernetes, raconté par l’avocat de la partie civile, Paul-Alexandre (que l’on connaît [sous le nom de Paco chez HoppR](https://fr.linkedin.com/posts/hopprtech_aujourdhui-on-laisse-la-parole-%C3%A0-paul-alexandre-activity-7485227273726443520-nJUZ)).

L’accusé est un pod dénommé _vuln-app_, qui fait face à cinq chefs d’accusation : négligence grave, usurpation d’identité, atteinte à la sûreté, espionnage et exfiltration de données.

![Paco nous présente l’acte d’accusation du pod vuln-app, qui fait face à cinq chefs d’accusation, en introduction du procès](./assets/img3.webp)

Il est maintenant temps de faire connaissance avec toutes les parties prenantes de l’affaire :

- **La police scientifique** : [Trivy Operator](https://github.com/aquasecurity/trivy-operator), qui analyse en temps réel tout ce qu’il se passe sur les différents composants, permet de relever des [CVE](https://fr.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures) et de générer des rapports

- **Le juge** : [Kyverno](https://github.com/kyverno/kyverno), qui régit la loi du cluster. Il applique des _policies_ strictes, interdit l'escalade de privilèges, et inscrit les violations au casier

- **La brigade** : [Falco](https://github.com/falcosecurity/falco), qui prend en flagrant délit des comportements anormaux. Il sait ce qui se passe dans nos clusters, écoute les appels systèmes, et enregistre les composants déviants

- **Le greffier** : [Policy Reporter](https://github.com/kyverno/policy-reporter), qui centralise les rapports des autres protagonistes, et permet la visualisation du dossier complet pour le procès

Paco nous emmène ensuite à une démonstration, qui sert de reconstitution des faits. On y apprendra par exemple que Kyverno a été laxiste avec l'accusé, le laissant devenir _root_ sans broncher. Mais se pourrait-il qu’il y ait des complices du crime ?

![Paco nous présente d’autres coupables : l'équipe de dev, l'équipe SRE, l'équipe sécu](./assets/img4.webp)

En effet, l’équipe de développement, l’équipe [SRE](https://fr.wikipedia.org/wiki/Site_Reliability_Engineering) et l’équipe sécurité ont toutes trois leurs torts dans cette affaire. On peut ici parler de négligence partagée, qui a par exemple mené à l’utilisation de librairies [EOL](https://fr.wikipedia.org/wiki/Fin_de_vie_(produit)) et à des secrets en clair.

Le verdict du tribunal est qu’il faut une défense en profondeur. Inspecter, juger, surveiller, auditer sont les quatre verbes d’action liés aux quatre protagonistes cités. 

> Ne laissez pas votre production devenir une zone de non-droit - Paul-Alexandre Chrétien / Paco

> 💬 **L’avis de Michaël**  
> J’étais un des rares HoppR à ne pas encore avoir eu la chance de voir le talk de Paco.  Celui-ci était très clair, grâce à son format “procès”. J’ai déjà indiqué au speaker que j’avais hâte d’avoir une suite : quid de la réhabilitation de ce pod, coupable mais aussi victime dans cette affaire ?



## Hold My Beer: Cursed Experiments in the MCP App Ecosystem

_Par Frédéric Barthelet - 20 minutes - Data & AI_

Pendant que Paco défend son dossier en salle Tony Garnier, Frédéric demande à un modèle de lui fabriquer un formulaire pour recueillir les avis sur son talk. Le formulaire apparaît directement dans la conversation grâce aux [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) (si vous ne connaissez pas les MCP Apps, [voici un exemple](https://mintcdn.com/mcp/jbEkS7m9mV8aY_kB/images/apps/excalidraw.gif?s=c783b088f3c687e4dd4cf05c0d20f325)). 

Frédéric présente aussi [Skybridge](https://github.com/alpic-ai/skybridge), le framework de son équipe pour construire ces applis. On peut entrer son nom, donner une note et, si on relance exactement la même demande, tomber sur une interface complètement différente. Pour une démo, c’est plutôt drôle. Pour une appli qu’on doit maintenir, un peu moins.

Au deuxième essai, Frédéric donne au modèle un catalogue de composants avec [json-render](https://json-render.dev/). Le modèle choisit les champs et leur ordre, l’appli se charge de les afficher. Ça change deux choses très concrètes. Si le modèle invente un composant, on peut lui signaler l’erreur et lui faire corriger sa proposition. Sur ce formulaire, le modèle génère environ trois à quatre fois moins de tokens puisqu’il n’a plus à écrire tout le HTML. Frédéric revient sur le fonctionnement de Skybridge dans [une autre présentation, enregistrée à MCP Connect Berlin](https://www.youtube.com/watch?v=BwhoHmnnnNY&t=323s).

L’expérience finit sur une toile de pixels partagée, façon r/place. Comment demander à un agent de dessiner la basilique de Fourvière sans lui faire énumérer les coordonnées et la couleur de chaque pixel ? Frédéric lui donne un point de départ et une petite palette où chaque couleur tient en un caractère. Même problème que pour le formulaire, mais cette fois le résultat se voit de loin !

> 💬 **L’avis de Maxime**  
> Je vais prendre le temps de creuser Skybridge. Les MCP Apps sont un sujet encore jeune, et la démo de Frédéric m’a donné envie d’en construire une. Le fait que son framework soit open source me plaît bien, je vais pouvoir regarder comment il s’y prend.



## Strava, mon Kiné et Moi : Survivre à l’upgrade vers Google ADK 2.0

_Par Chrys Le Gall - 50 minutes - Data & AI_

Chrys a deux versions de la même histoire. Pour elle, elle a suivi son plan d’entraînement à la lettre. Pour son kiné, elle a augmenté les kilomètres un peu trop vite. Les données qui permettraient de les départager sont déjà dans [Strava](https://developers.strava.com/docs/reference/), éparpillées dans son historique de sorties.

Ça tombe bien, Chrys s’est bricolé un agent avec le kit de développement de Google, l’[ADK](https://adk.dev/2.0/), pour pouvoir interroger ses données de sport. Elle lui demande de regrouper ses sorties semaine par semaine et de comparer les distances. Les kilomètres accumulés pendant les vacances au bord de la mer sautent aux yeux. Sur ce coup-là, le kiné avait vu juste. Pour entrer dans le code, Chrys raconte [comment elle a migré son coach Strava vers ADK 2.0](https://medium.com/@chrys.legall/breaking-and-working-changes-how-i-upgraded-my-strava-ai-coach-to-adk-2-0-d66bf2846ea2).

![Chrys Le Gall détaille les rôles du modèle, du moteur et des outils dans son agent Strava.](./assets/img5.webp)

> 💬 **L’avis de Maxime**  
> J’aurais aimé voir davantage Google ADK en action. Chrys a surtout montré l’application qu’elle avait vibe codée. Comment son agent passe-t-il d’une question sur son entraînement à une réponse tirée de Strava ? C’est la partie que j’aurais aimé la voir expliquer plus en détail. Je pense que ça aurait aussi intéressé une bonne partie de la salle.



## Intégrez l'accessibilité à votre routine de développement : des gestes simples pour améliorer la navigation au clavier

_Par Marion Curtil - 20 minutes - Frontend_

Changement de salle pour assister au talk de Marion, qui va nous parler d’accessibilité, sujet ô combien important.

Plusieurs situations de handicap peuvent nous pousser à devoir utiliser la navigation au clavier sur le web. C’est le cas par exemple des personnes atteintes de la maladie de Parkinson (tremblements), mais aussi de personnes blessées : un simple bras dans le plâtre peut vous conduire à la navigation au clavier. Dès lors, comment fait-on pour faciliter celle-ci ?

Le [WCAG](https://www.w3.org/TR/WCAG22/#keyboard-accessible) et le [RGAA](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) portent une douzaine de critères d’accessibilité liés à la navigation au clavier. On peut ainsi construire une checklist clavier basée sur les critères du RGAA, comprenant par exemple :

- [12.8](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.8) : L’ordre de tabulation est-il logique ?

- [12.9](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.9) : Puis-je toujours en sortir ? Aucun “piège” ?

- Multi-critères : Puis-je tout atteindre avec la tabulation ?

![Présentation de la checklist clavier par Marion, nous permettant de vérifier que notre site est accessible à la navigation au clavier](./assets/img6.webp)

Mettons cela en pratique : place à une session de live coding, sur un site de réservation de séjours à la montagne. Le site est propre et fonctionnel en apparence, et la navigation à la souris se fait aisément. Mais plusieurs problèmes d'accessibilité lors d’une navigation au clavier, par exemple :

- Tout le menu du header est parcouru avant de pouvoir accéder au contenu de la page (critère [RGAA 12.7](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/#12.7))

- On ne peut pas aller dans le détail d’un séjour pour réserver

- Même si on arrive à la dialog de réservation, le focus est mal fait : les appuis sur `Tab` parcourent la page en dessous de la dialog

![Marion effectue les modifications nécessaires pour rendre notre site navigable au clavier](./assets/img7.webp)

Et pour résoudre ces trois problématiques, voici respectivement les solutions que Marion met en place :

- Mise en place d’un lien caché dans le layout. Astuce CSS : le lien est caché en dehors de l'écran (`position: absolute` et `top: -999px`)

- Utilisation d’un `[routerlink]` sur le lien de la carte + modification du CSS pour focus toute la carte

- Le dialog est réadapté. Construit à la base avec des [div](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/div) bricolés, on va plutôt utiliser l’élément HTML [dialog](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Elements/dialog).

Nous testons ensuite le site, et il est maintenant bien navigable au clavier. Les corrections ont demandé très peu de temps, en plus d’avoir mené à un code plus propre pour la dialog. Ce dernier point est important et doit devenir un réflexe, il faut utiliser au maximum le HTML sémantique.

Marion nous évoque les [APG](https://www.w3.org/WAI/ARIA/apg/), véritables design patterns de l’accessibilité. Elle nous fournit également une [cheatsheet accessibilité clavier](https://ocunidee.github.io/a11y-demo/antiseche) très propre, qui comprend toutes les informations présentées et plus encore, ainsi que la démonstration du talk. Alors nous n’avons plus d’excuse, faisons des sites facilement navigables au clavier !

> 💬 **L’avis de Michaël**  
> Ce talk prend tout son sens au lendemain de la [Journée mondiale des personnes handicapées](https://lnkd.in/p/ecmqzrgP). Marion a parfaitement illustré le fait que quelques retouches simples du code peuvent avoir un impact énorme, et permettre de rendre facilement accessibles un site à toutes et tous. Simple et efficace !



## J’ai « Vibe Codé » un roman : appliquer l’ingénierie logicielle à la narration assistée par IA

_Par Raphaël Semeteys - 20 minutes - Data & AI_

À 11 h 45, on retrouve l’IA et la littérature, cette fois avec un architecte qui avait déjà commencé plusieurs romans sans jamais en terminer un. Dans [sa présentation](https://talks.raphiki.net/fr/talks/ai-novels), Raphaël raconte une expérience assez proche de son métier. Dans son roman [The Human Protocol: Synthesis](https://www.amazon.com/Human-Protocol-Synthesis-Raphiki-Yogeek-ebook/dp/B0GX347M5C/), il imagine deux IA rivales qui fusionnent en 2036, fixe les règles de son univers et choisit même d’écrire en anglais pour se tenir au rôle qu’il s’est donné. À lui de décider où va l’histoire, au modèle de lui proposer le texte.

Pour écrire un chapitre, le modèle repart du synopsis et des fiches des personnages qui entrent en scène. Raphaël relit, demande de développer un passage ou freine le modèle quand il prend trop d’avance. C’est lui qui donne le feu vert pour passer au chapitre suivant. On le voit détailler [sa méthode (youtube Devoxx Belgium](https://www.youtube.com/watch?v=496nv8jsWhQ&t=602s)). Une fois le manuscrit assemblé, il répartit la relecture entre plusieurs modèles, avec une question différente pour chacun. Est-ce que l’histoire respecte les règles de l’univers ? Est-ce que la tension dramatique tient jusqu’au bout ?

![Raphaël Semeteys montre où interviennent l’écriture, la relecture et la validation d’un chapitre.](./assets/img8.webp)

Et comme dans un projet logiciel, il reste la livraison. Raphaël utilise [Pandoc](https://pandoc.org/) pour tirer du même manuscrit le PDF destiné à l’impression et l’EPUB du livre numérique. Raphaël raconte avoir découvert un tout autre métier au moment de publier sur Amazon, entre la vérification du rendu, la couverture et le choix de la catégorie dans laquelle un lecteur pourrait bien tomber sur son roman.

Au détour d’un chapitre, un QR code invite le lecteur à explorer les [archives du Cenobium](https://the-human-protocol.com/). On y résout des énigmes pour découvrir d’autres pans de l’histoire. Raphaël raconte qu’il a déjà en tête les tomes 2 et 3 et qu’il a commencé à tester une adaptation en BD. Les personnages et les règles de son monde sont là. Il peut maintenant choisir comment raconter la prochaine histoire.

> 💬 **L’avis de Maxime**  
> J’ai adoré ce talk, et l’énergie de Raphaël y est pour beaucoup. Ce qui m’a le plus plu, c’est sa façon d’appliquer des réflexes d’ingénieur à un roman. Il fixe les règles de son univers, donne à l’IA les contraintes de chaque scène et décide quand le chapitre tient la route. Ça donne une idée très concrète de ce que veut dire « cadrer l’IA ». Et quand je vois tout ce qu’il tire déjà du même univers, j’ai l’impression que sa seule limite, désormais, c’est son imagination.



## Fin de cette matinée

Cette matinée de DevFest nous aura fait voyager, de l'IA à Kubernetes en passant par l'accessibilité. Un grand merci aux speakeuses et speakers pour la grande qualité de leurs talks, et la passion avec laquelle ils ont partagé sur leur sujet respectif.

Nous continuerons ce retour de conférence dans un second article à paraître, où nous parlerons de jeux vidéo, d’agent IA de code, de marmotte et de plateforme CI/CD. Alors à très bientôt !