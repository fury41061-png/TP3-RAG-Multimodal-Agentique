# Rapport — TP3 « RAG multimodal agentique »

**MADE BY ASSAAD ELKHANFARI** — Module IA Générative Multi-Modale — Encadrant : Pr. Mohamed YOUSSFI

## 1. Les fichiers source analysés
- `rag_multimodal_agentique.ipynb` : support de cours de 121 cellules (48 code / 73 markdown, 124 sorties) — CLIP, extraction de texte/images d'un PDF, ChromaDB, RAG, tests et agent LangChain.
- `TP3_METTIRGANE_Salah_Eddine_G2.ipynb` : rendu étudiant de 123 cellules (49 code / 74 markdown, 125 sorties), référence conservée.
- Supports : `RAG Multi Modal Agentique.pdf`, `attention is all you need.pdf`, `TP3_Streamlit_RAG_…py` (interface Streamlit), non nécessaires au rendu.

## 2. Différences entre les versions
Le rendu reprend le support section par section et ajoute 2 cellules (tests et synthèse). Les sorties du rendu contiennent de vrais résultats de recherche : extraits du PDF « Attention Is All You Need », scores de similarité, sources `[S1]…[S3]`, appels de l'outil `consulter_pdf`, comparaisons français/anglais. C'est ce rendu, complet et lisible sans services externes, qui a été gardé.

## 3. Ce qui a été corrigé / changé
- Titre et signature remplacés par « **MADE BY ASSAAD ELKHANFARI** ».
- Les occurrences de l'ancien nom de fichier `TP3_Streamlit_RAG_METTIRGANE_Salah_Eddine_G2.py` ont été remplacées par `TP3_Streamlit_RAG_ASSAAD_ELKHANFARI.py` dans le code **et** dans les sorties enregistrées.
- Aucun autre code modifié ; les 125 sorties conservées.

## 4. Résultats visibles dans le notebook
- Embeddings CLIP texte et image de dimension **512**.
- Extraction du PDF : texte paginé et images extraites, avec aperçu.
- Recherche ChromaDB : ex. texte page 2, similarité cosinus **0,630** ; recherche par image page 3, similarité **1,000**.
- Pipeline RAG : sources `[S1]` à `[S3]` transmises au modèle génératif pour répondre aux questions.
- Agent : journal des appels à l'outil `consulter_pdf`, tests en français et en anglais, batterie de tests.

## 5. Pour relancer le notebook
Dépendances : `open_clip`, `chromadb`, `pymupdf`, `langchain`, `langchain-openai`, `openai`, `torch`, `PIL`. Une **clé API OpenAI** est demandée via `getpass`/variables d'environnement (aucune clé en dur dans le fichier). Le chemin du PDF et le dossier de sortie doivent être adaptés à votre machine : les sorties conservées contiennent des chemins de l'environnement d'origine.
