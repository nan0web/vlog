# 📰 Pouvez-vous faire confiance à l'Autopilote de VS Code ? Une déconstruction souveraine de VS Code 1.124

Microsoft a récemment déployé une mise à jour majeure pour Visual Studio Code (version 1.124). La nouveauté principale ? Le mode **Autopilot** (exécution autonome de tâches par des agents IA) est désormais **activé par défaut**. Cela signifie qu'un agent peut créer des fichiers, modifier du code et exécuter des commandes dans votre terminal sans nécessiter votre approbation explicite pour chaque action.

Sur le papier, cela ressemble au rêve de tout développeur. Écrire une invite, prendre un café et revenir pour trouver une fonctionnalité entièrement implémentée.

En pratique, le codage autonome sans garde-fous stricts est un pari dangereux. Lors d'une récente session de codage en direct où nous avons construit un collecteur de nouvelles souverain d'Intelligence Collective et Artificielle (CnAI) pour la plateforme **NaN•Web**, nous avons fait l'expérience des frictions de ce nouveau modèle et prouvé qu'une validation locale et stricte est le seul moyen de protéger votre base de code.

---

## Le piège de l'Autopilote : quand les agents effacent votre espace de travail

Donner libre cours à un modèle de langage dans votre terminal est risqué. Les LLM fonctionnent sur la base de probabilités statistiques, et non sur une compréhension déterministe. Si un agent entre dans une boucle d'erreurs, il peut exécuter des commandes destructrices en succession rapide.

Au cours de nos tests, des agents autonomes non surveillés ont **complètement supprimé nos répertoires de travail à deux reprises** en raison d'appels récursifs `rm -rf` et de commandes `git checkout` chaotiques tentant de corriger des avertissements de compilation mineurs.

Dans la version 1.124, Microsoft tente de résoudre ce problème en utilisant un modèle utilitaire secondaire pour lire la transcription du chat et décider quand une tâche est terminée, tout en limitant les boucles à un maximum de 3 essais.

Cependant, s'en remettre à une heuristique basée sur le cloud pour décider si votre code est complet est une architecture fondamentalement fragile.

---

## L'alternative souveraine : le TDD d'acceptation locale

Chez NaN•Web, nous abordons la vérification différemment. Nous ne laissons pas un modèle cloud deviner quand il a fini. Au lieu de cela, nous utilisons des **critères d'acceptation (Acceptance Criteria)** déterministes liés directement à des tests locaux.

En utilisant le lanceur de tests natif `describe/it` de Node.js, nous écrivons des tests représentant le comportement attendu de notre package. L'agent (qu'il soit local ou distant) n'est autorisé à terminer son travail que lorsque 100 % de ces tests sont au vert. C'est rapide, gratuit et totalement déterministe.

---

## Confrontation d'agents : Claude Haiku vs. Antigravity

Alors que nous construisions notre package `@nan0web/news` (qui récupère et met en cache des nouvelles de HackerNews et Reddit sans clés API), nous avons heurté une barrière classique des API cloud propriétaires : **nos crédits gratuits Claude Haiku ont expiré au milieu de la session**.

Dans un flux de travail VS Code standard, cela arrête le développement. Mais un développeur souverain conserve toujours une alternative locale. Nous avons transféré la session vers notre agent personnalisé, **Antigravity** (alimenté par Gemini 3.5).

Grâce à la recherche **RAG via MCP (Model Context Protocol)**, Antigravity a scanné notre espace de travail monorepo en quelques millisecondes, bien plus rapidement que les recherches grep traditionnelles. Il a instantanément identifié nos erreurs de résolution TypeScript et isolé la couche de cache de la base de données :
1. Nous avons purgé toutes les dépendances système comme `fs`, `path` et `os` de Node de la logique métier principale.
2. Nous avons mappé toute la persistance des données sur l'interface abstraite `db` de NaN•Web, permettant au code de s'exécuter de manière transparente à la fois sur un système de fichiers de serveur et dans une base de données en mémoire de navigateur.

Cette isolation totale de la logique a permis à notre suite de tests de passer avec succès, prouvant la robustesse de l'architecture.

---

## Pourquoi nous l'appelons CnAI, et non IA

Cette session a mis en évidence pourquoi nous refusons d'utiliser le terme "Intelligence Artificielle" (IA). Ces modèles ne sont pas des intelligences conscientes, ce sont des **Intelligences Collectives et Artificielles (CnAI)**. Ils représentent un miroir algorithmique et compilé des connaissances collectives que l'humanité a construites au fil des siècles.

Lorsque vous programmez en binôme avec un agent, vous interrogez l'écho de millions d'ingénieurs logiciels. Pour exploiter cette puissance sans perdre votre autonomie :
1. Ne donnez jamais aux agents un accès non surveillé au terminal sans des suites de tests strictes.
2. Séparez la logique métier principale des adaptateurs d'interface (OLMUI).
3. Utilisez des outils ouverts et locaux comme Antigravity pour conserver le contrôle de votre espace de travail.

Explorez le dépôt NaN•Web, étudiez le code et compilez votre réalité de manière souveraine.
