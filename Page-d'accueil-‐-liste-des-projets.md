# Bienvenue sur le wiki Portfolio_LLM de Damien Follet!

Ici vous pourrez trouver une liste des projets LLM que j'ai réalisé récemment :

# Sommaire
1. [Systèmes LLM élémentaires](#elementaries)
    1. [Système LLM propriétaire: ChatGPT-3.5](#proprietary)
    2. [Système LLM "non-propriétaire": Mixtral-8x7B](#non-proprietary)
    3. [Système LLM hébergé en cloud](#cloud)
    4. [Système LLM hébergé en local](#local)
    5. [Système LLM avec prompt engineering caché](#hidden-pe)
    6. [Système LLM avec cache](#my-cache)
2. [Systèmes LLM avec module RAG](#rag)
    1. [RAG avec informations statiques (fixes)](#rag-static)
3. [Sécurité des systèmes LLM : attaques, défenses, métriques](#security)
4. [Systèmes LLM avec applications pratiques directes](#my-practical)
    1. [Assistant SQL](#sql)

***

### Systèmes LLM élémentaires <a name="elementaries"></a>
Ces systèmes permettent de mettre en lumière des fonctionnalités ou situations spécifiques d'utilisation.

- système LLM propriétaire : openAI ChatGPT-3.5 <a name="proprietary"></a>
![proprietary!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/proprietary.png)
- système LLM "non propriétaire" (utilisable & modifiable librement et gratuitement) : mistralai Mixtral-8x7B <a name="non-proprietary"></a>
![non-proprietary!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/non-proprietary.png)
- système LLM hébergé en cloud <a name="cloud"></a>
![inference!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/inference.png)
- système LLM hébergé en local <a name="local"></a>
![local!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/local.png)
- système LLM avec prompt engineering caché <a name="hidden-pe"></a>
- système LLM avec cache <a name="my-cache"></a>

***

### Systèmes LLM avec module RAG <a name="rag"></a>
Ces systèmes permettent de répondre à des questions techniques sans risques d'hallucinations. Ils sont basés sur un module RAG et un prompt engineering adapté.
<img src="https://github.com/skuld71/Portfolio_LLM/blob/main/images/both-rag.png" alt="RAG vs no RAG" width="600"/>

- système LLM avec module RAG, utilisant des informations fixes <a name="rag-static"></a>
![rag!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/rag.png)
- système LLM avec module RAG, utilisant des informations modifiables à la volée et extensibles jusqu'à plusieurs milliers d'informations

***

### Sécurité des systèmes LLM : attaques, défenses, métriques <a name="security"></a>
- attaques
- defenses
- métriques

***

### Systèmes LLM avec applications pratiques directes <a name="my-practical"></a>
- un assistant SQL qui génère les requêtes SQL de création, insert de valeurs et recherche de valeurs.
Le dialecte SQL (MySQL, PostgreSQL, MongoDB, SQLite, ...) peut être modifié en moins d'une ligne de code. Les résultats sont de meilleur qualité que ChatGPT SQL expert. <a name="sql"></a>
![assistant sql!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/assistant%20sql.png)

- un chatbot expert qui répond à des questions pointues en se basant sur les informations extraites automatiquement d'un wiki, d'un pdf ou d'une base de données
- un assistant autonome qui note un rendez-vous dans votre calendrier (réécriture de calendar GPT)
