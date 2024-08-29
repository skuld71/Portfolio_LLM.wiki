# Bienvenue sur le wiki Portfolio_LLM de Damien Follet!

Ici vous pourrez trouver une liste des projets LLM que j'ai réalisé récemment.

Les 12 prototypes fonctionnels sont notés **PF**, les 4 Proof-of-Concept sont notés **PoC**.

A venir: Sécurité des systèmes LLM, et Evaluation et monitoring des systèmes LLM.

# Sommaire
1. [**Systèmes LLM élémentaires**](#elementaries)
    1. [PF système LLM propriétaire: ChatGPT-3.5](#proprietary)
    2. [PF système LLM "non-propriétaire": Mixtral-8x7B](#non-proprietary)
    3. [PF système LLM hébergé en cloud](#cloud)
    4. [PF système LLM hébergé en local](#local)
    5. [PoC système LLM avec prompt engineering caché](#hidden-pe)
    6. [PF système LLM avec cache](#my-cache)
    7. [PF Speech-to-text en français/anglais sans entrainement](#stt)
    8. [PF Text-to-speech en français/anglais](#tts)
2. [**Systèmes LLM avec module RAG**](#rag)
    1. [PF RAG avec informations statiques (fixes)](#rag-static)
    2. [PoC RAG avec informations dynamiques](#rag-dynamic)
3. [**Systèmes LLM complets avec applications pratiques directes**](#my-practical)
    1. [PF synthèse de texte sans limite de taille](#unboundedsummary)
    2. [PF assistant SQL](#sql)
    3. [PF chatbot expert générique](#chatbot)
    4. [PoC assistant autonome de prise de rendez-vous dans les calendriers Teams et Google](#calendar)
    5. [PoC assistant autonome de rédaction et envoi de mails](#mail)
    6. [PF interface vocale immédiate avec n'importe quel système LLM textuel, en français/anglais](#vocal)
<!--
4. [Sécurité des systèmes LLM](#security)
    1. Typologie des attaques sur systèmes LLM
    2. Typologie des contre-mesures
5. [Evaluation et monitoring des systèmes LLM](#monitoringevaluation)
    1. [Evaluation quantitative des performances d'un système LLM orienté business](#evaluation)
    2. [Monitoring en temps réel d'un système LLM](#monitoring)
-->
***

### **Systèmes LLM élémentaires** <a name="elementaries"></a>
Ces systèmes permettent de mettre en lumière des fonctionnalités ou situations spécifiques d'utilisation.


- prototype fonctionnel : système LLM propriétaire, ici openAI ChatGPT-3.5 turbo/4o/4o-mini <a name="proprietary"></a>

Permet de disposer d'un système LLM performant rapidement, mais avec un coût récurrent.
![proprietary!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/basic/proprietary.png)


- prototype fonctionnel : système LLM "non propriétaire" (utilisable & modifiable librement et gratuitement), ici mistralai Mixtral-8x7B <a name="non-proprietary"></a>

Permet de disposer d'un système LLM dont les performances approchent ceux des systèmes propriétaires, mais gratuitement (utilisation commerciale gratuite possible) et avec la possibilité de fonctionner en local, c'est-à-dire sans risque de sécurité ou de confidentialité.
![non-proprietary!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/basic/non-proprietary.png)


- prototype fonctionnel : système LLM hébergé en cloud. <a name="cloud"></a>

Permet d'interagir avec un système LLM distant. Supprime les besoins matériels pour faire fonctionner un système LLM, mais entraine un risque de sécurité et de confidentialité. Peut être gratuit ou payant.
![inference!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/basic/inference.png)


- prototype fonctionnel : système LLM hébergé en local. <a name="local"></a>
Permet d'interagir avec un système LLM local, c'est-à-dire hébergé sur un serveur privé ou sur notre propre ordinateur. 

Supprime la plupart des risques de sécurité et de confidentialité, mais nécessite un matériel à la hauteur du système utilisé (parfois besoin de RAM, GPU et CPU adaptés, parfois possibilité de fonctionner sur n'importe quel ordinateur de bureau).
![local!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/basic/local.png)


- PoC : système LLM avec prompt engineering caché <a name="hidden-pe"></a>
Permet d'utiliser les techniques avancées de prompt engineering de manière transparente pour l'utilisateur. 

Augmente la qualité des réponses du système LLM et réduit le risque d'attaque en occultant le type d'instructions internes auxquels le système répond (sécurité accrue).


- prototype fonctionnel : système LLM avec cache. <a name="my-cache"></a>

Permet de réduire significativement le temps de réponse moyen d'un système LLM dans le cas de requêtes basées sur des données temporellement fixes ou localement stables.

![graphique!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/cache/graphique.png)

Dans l'exemple utilisé, le système LLM permet de réaliser une synthèse de texte ; les mesures montrent un temps de calcul supplémentaire faible lors de la première requête (<15%) et un gain important de temps lors des requêtes suivantes : plus de 6 fois plus rapide!

Plus le traitement sera long et le nombre de requêtes redondantes sera élevé, plus la réduction moyenne du temps de calcul sera important.
![tableau!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/cache/tableau.png)


- prototype fonctionnel : Speech-to-text en français/anglais sans entrainement préalable.<a name="stt"></a>

Permet de transcrire des instructions orales données par microphone, sans entrainement préalable pour reconnaitre une voix spécifique.


- prototype fonctionnel :  Text-to-speech en français/anglais.<a name="tts"></a>

Permet de vocaliser n'importe quel texte dans la langue choisie.


***

### **Systèmes LLM avec module RAG** <a name="rag"></a>
Pour illustration, l'image ci-dessous montre la différence de qualité de réponse entre système sans RAG et avec RAG (même modèle LLM).
<img src="https://github.com/skuld71/Portfolio_LLM/blob/main/images/rag/both-rag.png" alt="RAG vs no RAG" width="600"/>

Les systèmes avec RAG permettent de répondre à des questions pointues **sans risques d'hallucinations**. Ils sont basés sur un module spécifique RAG (Retrieval-Augmented Generation) et un prompt engineering adapté. 

- prototype fonctionnel : système LLM avec module RAG, utilisant des informations fixes <a name="rag-static"></a>
![rag!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/rag/rag.png)

- PoC : système LLM avec module RAG, utilisant des informations modifiables à la volée et extensibles jusqu'à plusieurs milliers d'informations <a name="rag-dynamic"></a>

***

### **Systèmes LLM complets avec applications pratiques directes** <a name="my-practical"></a>
- prototype fonctionnel : synthèse de texte sans limite de taille.<a name="unboundedsummary"></a>

Permet de réaliser une synthèse d'un texte de taille quelconque, même supérieure à la taille maximale de la fenêtre de contexte des modèles LLM de synthèse : réalise une découpe automatique du texte d'origine, plusieurs synthèses en parallèle, et une fusion jusqu'à ce que la taille totale soit inférieure à une taille pré-spécifiée dans le code ou dans l'interface.
![boundless-summarization!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/boundless-summarization.png)


- prototype fonctionnel : assistant SQL qui analyse les besoins clients, crée la structure de la base de données (requêtes SQL de création), remplit la base de données (insert de valeurs) et effectue des recherches complexes dans les données.<a name="sql"></a>

Compatible avec tous les principaux dialectes SQL (MySQL, PostgreSQL, MongoDB, SQLite, ...), peut être modifié en moins d'une ligne de code. Les résultats sont de meilleure qualité que ChatGPT 'SQL expert'. 
![assistant sql!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/assistant%20sql.png)


- prototype fonctionnel : chatbot expert générique qui répond à des questions pointues en se basant sur les informations extraites automatiquement d'un wiki, d'un pdf ou d'une base de données.<a name="chatbot"></a>

Compatible avec tout domaine dont l'expertise peut être exprimée textuellement.
![chatbot expert!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/rag/rag.png)


- PoC : assistant autonome qui note un rendez-vous dans votre calendrier Google ou Teams (compatibilité supérieure à 'calendar GPT')<a name="calendar"></a>


- PoC : assistant autonome capable de rédiger le contenu d'un mail selon un thème donné, d'identifier l'adresse mail de destination dans une liste de contact et d'envoyer le mail indépendamment du fournisseur <a name="mail"></a>


- prototype fonctionnel : interface vocale (entrée/sortie) avec n'importe quel système LLM textuel, en français/anglais et sans entrainement préalable.<a name="vocal"></a>

Dans l'exemple ci-dessous, permet d'enregistrer des paroles, de les transcrire automatiquement et sans entrainement préalable avec la voix de la personne ciblée, de modifier éventuellement la transcription (simule un traitement automatique quelconque comme un correcteur orthographique, un monitoring, une fonction de recherche, ... peut être remplacé l'utilisation d'un LLM QA à qui l'on pose une question et dont on récupère la réponse), et enfin prononce le texte obtenu à l'oral. 
![interface vocale!](https://github.com/skuld71/Portfolio_LLM/blob/main/images/interface-vocale.png)


***