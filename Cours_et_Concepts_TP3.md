# TP3 — RAG multimodal agentique : les concepts expliqués simplement

**MADE BY ASSAAD ELKHANFARI**

Ce document complète `Rapport_TP3.md` : définitions simples et ce que tu dois retenir.

---

## 1. Les concepts, en langage simple

### LLM et ses limites
Un grand modèle de langage (GPT, Llama…) répond en devinant le mot suivant. Il a deux défauts : il peut **inventer** (hallucination) et il ne connaît pas tes documents privés. Le RAG sert à lui donner des sources fiables.

### RAG — Retrieval Augmented Generation
« Génération augmentée par récupération ». En clair :
1. on découpe tes documents en petits morceaux ;
2. on les stocke dans une base de vecteurs ;
3. quand tu poses une question, on récupère les morceaux les plus proches ;
4. on les donne au LLM avec la question : « réponds en utilisant ces extraits ».

Le modèle ne devine plus seul : il **s'appuie sur des sources**, et on peut afficher d'où vient la réponse.

### Embedding
Un **embedding** est une liste de nombres (un vecteur) qui représente le sens d'un texte ou d'une image. Deux textes qui veulent dire la même chose ont des vecteurs proches. On mesure cette proximité avec la **similarité cosinus** (1 = très proche, 0 = pas lié).

### CLIP
CLIP est un modèle qui encode **le texte et les images dans le même espace de 512 dimensions**. Grâce à ça, on peut chercher dans une base d'images avec une phrase, ou chercher du texte avec une image. C'est le cœur du côté « multimodal » du TP.

### ChromaDB — base vectorielle
Une base de données spéciale qui stocke les vecteurs et permet de demander : « donne-moi les 3 vecteurs les plus proches de ma question ». Chaque résultat garde les **métadonnées** (nom du PDF, numéro de page, type texte/image).

### Chunking (découpage)
On ne stocke pas un PDF entier d'un bloc : on le coupe en morceaux de taille raisonnable. Un bon découpage respecte les limites naturelles (paragraphes, sections) pour que chaque morceau garde un sens. `RecursiveCharacterTextSplitter` fait ça automatiquement.

### Extraction PDF (PyMuPDF)
On lit le PDF page par page, on récupère le texte **et** les images intégrées. Les images sont sauvegardées avec un nom qui indique leur page (ex. `page_003_image_94.png`) pour retrouver la source ensuite.

### Indexation et recherche
- **Indexer** : calculer l'embedding de chaque morceau (texte ou image) et l'insérer dans ChromaDB ;
- **Rechercher** : transformer la requête en vecteur puis demander les plus proches voisins. On peut filtrer par type (`texte` ou `image`).

### Grounding et citations
Le fait de **lier la réponse à des sources** (`[S1]`, `[S2]`… avec la page). C'est ce qui rend le RAG fiable et vérifiable.

### Agent et outils
Un **agent** est un LLM auquel on donne des **outils** (fonctions Python) et une boucle : il décide quel outil appeler, lit le résultat, puis décide s'il doit continuer ou répondre. Ici, le RAG est transformé en outil `consulter_pdf` : l'agent peut décider d'aller chercher dans le PDF avant de répondre. C'est le **RAG agentique**.

### LangChain
Une bibliothèque qui fournit les briques : chargeurs de documents, découpeurs, modèles, agents, outils. Elle permet d'assembler un pipeline sans réécrire tout le code.

---

## 2. Ce que fait ce TP

Le TP construit un pipeline complet sur l'article *Attention Is All You Need* :
1. charger le modèle CLIP et le PDF ;
2. extraire texte + images ;
3. découper le texte et encoder chaque morceau ;
4. indexer le tout dans ChromaDB ;
5. rechercher par texte **ou** par image ;
6. envoyer les sources trouvées à un LLM pour générer une réponse ;
7. tester le système (contribution principale, attention multi-têtes, encoding positionnel, français vs anglais, information absente) ;
8. transformer le RAG en outil et le brancher sur un agent LangChain.

---

## 3. Ce que tu dois apprendre de ce TP

- [ ] expliquer pourquoi un LLM seul peut halluciner et comment le RAG aide ;
- [ ] définir un embedding et la similarité cosinus ;
- [ ] expliquer ce que CLIP apporte par rapport à un encodeur de texte seul ;
- [ ] décrire les étapes : extraction → chunking → embedding → indexation → retrieval → génération ;
- [ ] expliquer pourquoi on garde le numéro de page dans les métadonnées ;
- [ ] comparer une recherche par texte et une recherche par image ;
- [ ] expliquer ce qu'est un agent et pourquoi transformer le RAG en outil ;
- [ ] dire comment on évalue un RAG (pertinence des sources, réponse fondée, tests multilingues).

**À retenir :** le RAG ne rend pas le modèle plus intelligent, il le rend **mieux informé**. La qualité du RAG dépend surtout de la qualité de l'indexation (découpage + embeddings) et de la pertinence des sources récupérées.
