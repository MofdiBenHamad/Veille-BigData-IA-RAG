# 🔍 Système de veille technologique, d’analyse intelligente et Assistant RAG

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-orange?logo=googlecolab)
![Ollama](https://img.shields.io/badge/Ollama-Qwen%202.5-black)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20Search-green)
![Gradio](https://img.shields.io/badge/Gradio-Interface-orange)

## 📌 Présentation du projet

Ce projet consiste à développer un système de veille technologique consacré à l’écosystème **Big Data et Intelligence Artificielle Générative en entreprise**.

Il permet de collecter automatiquement des articles provenant de différentes sources, de les analyser à l’aide de modèles d’intelligence artificielle et de construire un assistant conversationnel capable de répondre aux questions de l’utilisateur à partir des informations collectées.

L’objectif est de transformer un ensemble d’articles technologiques en une base documentaire intelligente, consultable en langage naturel.

**Type de projet :** Projet académique individuel  
**Domaine :** Big Data, Intelligence Artificielle et NLP

---

## 🎯 Problématique

Les technologies Big Data et l’intelligence artificielle évoluent rapidement. Pour une PME Tech, il devient difficile de suivre les nouvelles solutions, d’identifier les technologies pertinentes et de prendre des décisions adaptées.

La question de décision étudiée est :

> Quels nouveaux modèles d’IA Open Source, frameworks Big Data/MLOps et solutions d’IA générative une PME Tech devrait-elle étudier pour améliorer ses performances, réduire ses coûts d’infrastructure et optimiser ses traitements de données ?

## 🧭 Axes thématiques

La veille est organisée autour de trois axes principaux :

| Axe | Thématique | Exemples |
|---|---|---|
| A1 | IA générative et modèles Open Source | Qwen, Llama, Mistral, RAG, Agents IA |
| A2 | Big Data et Data Engineering | Apache Spark, Hadoop, Kafka, DuckDB, Polars |
| A3 | MLOps, LLMOps et infrastructures | Docker, Kubernetes, MLflow, Cloud, GPU |

---

## ⚙️ Architecture générale

Le système est organisé en plusieurs étapes :

```text
Sources technologiques
        |
        v
Collecte des données
 RSS + Web Scraping
        |
        v
Nettoyage et préparation
        |
        v
Corpus documentaire
     115 articles
        |
        v
Analyse intelligente
 Résumé - Classification
 Tendances - Extraction des faits
        |
        v
Préparation des documents RAG
        |
        v
Sentence Transformers
    Embeddings
        |
        v
FAISS
 Recherche sémantique
        |
        v
Ollama + Qwen 2.5
 Génération de réponses
        |
        v
Gradio
Interface conversationnelle
```

## 📥 1. Collecte des données

La collecte repose sur deux méthodes complémentaires :

### A. Collecte par flux RSS

- Utilisation d’Inoreader pour centraliser et organiser les sources.
- Suivi de plusieurs flux RSS technologiques.
- Exportation des abonnements au format OPML.
- Extraction des articles avec Python et la bibliothèque `feedparser`.

### B. Web Scraping

Un script Python utilise :

- `Requests` pour récupérer le contenu des pages Web.
- `BeautifulSoup` pour analyser le HTML et extraire les informations utiles.

La collecte a notamment été réalisée à partir de la page d’actualités d’Apache Spark :

https://spark.apache.org/news/

### Résultat de la collecte

| Source | Nombre d’articles |
|---|---:|
| Flux RSS | 100 |
| Web Scraping | 15 |
| **Corpus final** | **115** |

Les données sont organisées autour des champs suivants : titre, date, description, URL et type de source.

## 🧹 2. Nettoyage et préparation des données

Cette étape consiste à :

- Supprimer les doublons.
- Éliminer les entrées sans titre.
- Nettoyer les descriptions.
- Compléter les descriptions manquantes.
- Uniformiser la structure des données.
- Préparer les textes pour l’analyse automatique.

Le corpus final contient 115 articles exploitables.

## 🧠 3. Analyse intelligente

L’analyse est organisée en quatre traitements :

### R — Résumé

Utilisation du modèle Qwen 2.5 pour générer automatiquement des résumés en français.

### C — Classification

Chaque article est affecté à l’un des trois axes thématiques : A1, A2 ou A3.

Une vérification et des corrections manuelles ont été effectuées pour améliorer la qualité de la classification.

**Répartition finale :**

| Axe | Nombre d’articles |
|---|---:|
| A1 — IA générative | 58 |
| A2 — Big Data | 42 |
| A3 — MLOps et infrastructure | 15 |
| **Total** | **115** |

### T — Tendances

Utilisation de la méthode **TF-IDF** pour identifier les mots-clés importants et analyser les thèmes présents dans le corpus.

### F — Extraction des faits

Le modèle extrait les informations importantes des articles, notamment les technologies, les entreprises, les dates et les chiffres mentionnés.

## 🤖 4. Construction de l’assistant RAG

La partie centrale du projet est un assistant conversationnel basé sur l'approche **Retrieval-Augmented Generation (RAG)**.

Le fonctionnement repose sur trois étapes :

1. **Retrieval :** recherche des articles les plus pertinents par rapport à la question.
2. **Augmentation :** préparation d’un contexte à partir des articles retrouvés.
3. **Generation :** génération d’une réponse par le modèle de langage en utilisant ce contexte.

### Technologies utilisées

| Technologie | Rôle |
|---|---|
| Sentence Transformers | Transformation des textes en embeddings |
| paraphrase-multilingual-MiniLM-L12-v2 | Modèle d'embedding multilingue |
| FAISS | Indexation et recherche vectorielle |
| Ollama | Exécution du modèle de langage |
| Qwen 2.5 (3B) | Génération des réponses |
| Gradio | Interface conversationnelle |

### Recherche sémantique

Les textes des articles et les questions de l’utilisateur sont transformés en vecteurs numériques.

Le système utilise ensuite FAISS avec une recherche basée sur la similarité cosinus, obtenue par normalisation des embeddings et utilisation de `IndexFlatIP`.

Les articles les plus pertinents sont transmis au modèle pour produire une réponse contextualisée.

### Fiabilité des réponses

Des instructions spécifiques ont été ajoutées aux prompts afin de :

- Utiliser uniquement les informations présentes dans le contexte récupéré.
- Éviter l’invention de chiffres ou d’informations.
- Signaler clairement les informations absentes.
- Présenter les sources utilisées lorsque cela est possible.

Les réponses générées doivent néanmoins être vérifiées à partir des articles originaux.

## 💬 5. Interface utilisateur

Une interface conversationnelle a été développée avec **Gradio**.

Elle permet à l’utilisateur de :

- Poser des questions en langage naturel.
- Obtenir des réponses générées par le modèle Qwen.
- Consulter les articles utilisés comme sources.
- Interroger les informations disponibles dans le corpus.

---

## 🛠️ Technologies et bibliothèques

| Outil | Utilisation |
|---|---|
| Python | Langage principal |
| Google Colab | Environnement de développement |
| Requests | Requêtes HTTP |
| BeautifulSoup | Web Scraping |
| feedparser | Lecture des flux RSS |
| Pandas | Manipulation des données |
| Scikit-learn | Analyse TF-IDF |
| Sentence Transformers | Embeddings |
| FAISS | Recherche vectorielle |
| Ollama | Exécution du LLM |
| Qwen 2.5 | Génération de texte |
| Gradio | Interface utilisateur |

## 📂 Structure du projet

```text
Veille-BigData-IA-RAG/
│
├── notebooks/
│   └── Analyse_Intelligente_RAG.ipynb
│
├── data/
│   ├── corpus_RAG_final.csv
│   └── Veille_BigData_IA_Generative.opml
│
├── reports/
│   └── Rapport_Ameliore.pdf
│
├── presentation/
│   └── Presentation_Veille_IA_BigData.pptx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 Installation et exécution

### 1. Environnement

Le développement a été réalisé principalement sur Google Colab.

Ouvrir le notebook :

`notebooks/Analyse_Intelligente_RAG.ipynb`

### 2. Installation des bibliothèques Python

Dans une cellule Google Colab :

```python
!pip install -q requests beautifulsoup4 feedparser pandas
!pip install -q sentence-transformers faiss-cpu gradio
```

### 3. Installation et démarrage d’Ollama

Dans Google Colab :

```python
!apt-get update -qq
!apt-get install -y zstd
!curl -fsSL https://ollama.com/install.sh | sh
```

Démarrer le serveur :

```python
import subprocess
import time

ollama_process = subprocess.Popen(
    ["ollama", "serve"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)

time.sleep(8)
```

Télécharger le modèle :

```python
!ollama pull qwen2.5:3b
```

### 4. Chargement des données

Placer le fichier `corpus_RAG_final.csv` dans l’environnement Colab, puis charger les données avec Pandas.

```python
import pandas as pd

df_rag = pd.read_csv("corpus_RAG_final.csv")
```

**Remarque :** le notebook contient les étapes de préparation, d’analyse et de construction de l’assistant. Certaines cellules doivent être exécutées dans l’ordre pour initialiser les données, le modèle et l’index FAISS.

---

## 📊 Résultats obtenus

Le projet a permis d'obtenir :

- Un corpus final de 115 articles.
- Une classification en trois axes thématiques.
- Des résumés automatiques en français.
- Une extraction des faits importants.
- Une analyse des mots-clés et des tendances.
- Un moteur de recherche sémantique basé sur FAISS.
- Un assistant RAG accessible à travers une interface Gradio.
- Des réponses accompagnées des sources disponibles dans le corpus.

## ⚠️ Limites du projet

Certaines limites doivent être prises en compte :

- Le corpus est limité à 115 articles et ne couvre pas toutes les publications du domaine.
- Les résultats de la classification automatique nécessitent parfois une vérification humaine.
- Un modèle de langage peut produire des informations incorrectes malgré les consignes de grounding.
- Les résultats de recherche dépendent de la qualité des articles collectés et des embeddings.
- L’environnement Google Colab peut réinitialiser son Runtime, ce qui nécessite de relancer les processus et de recharger certaines données.

## 🔮 Perspectives d’amélioration

Plusieurs évolutions sont envisageables :

- Augmenter le nombre et la diversité des sources RSS.
- Automatiser régulièrement la mise à jour du corpus.
- Ajouter une base vectorielle persistante.
- Améliorer l'évaluation de la pertinence des réponses RAG.
- Ajouter un système de filtrage avancé par date, technologie et axe.
- Développer une interface plus complète.
- Comparer plusieurs modèles de langage Open Source.

## 👨‍💻 Auteur

**Projet académique individuel**

**Domaine :** Licence Big Data / Analyse de Données et Big Data

**Thème :** Veille technologique, Big Data et Intelligence Artificielle Générative.

---

⭐ *Ce projet représente une mise en pratique des techniques de collecte, de traitement, d'analyse intelligente et de recherche documentaire augmentée par l'intelligence artificielle.*