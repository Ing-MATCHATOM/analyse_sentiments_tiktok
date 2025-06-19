# 🔍 Analyse de Sentiments des Commentaires TikTok

Ce projet vise à analyser automatiquement les commentaires d'une vidéo TikTok à l'aide de techniques NLP (traitement du langage naturel) et de machine learning.

## 🧾 Objectif

Déterminer si un commentaire TikTok est :
- **Positif** (ex. : intérêt pour un produit)
- **Négatif** (critiques, plaintes)
- **Neutre** (questions, infos)

Ce pipeline est pensé pour être réutilisé dans des projets e-commerce, bots conversationnels, ou monitoring de campagnes sociales.

---

## 🛠️ Stack utilisée

- Python
- pandas, numpy
- scikit-learn (modèle Random Forest)
- spaCy (lemmatisation française)
- nltk (stopwords)
- matplotlib, wordcloud (visualisation)
- [Apify TikTok Commenters Scraper](https://apify.com/stapion/tiktok-commenters-scraper) (extraction des commentaires)

---

## 📁 Organisation

| Fichier/Dossier | Description |
|------------------|-------------|
| `data/` | Contient les fichiers CSV de commentaires |
| `scripts/analyse_sentiment.py` | Script exécutable pour tout le pipeline |
| `notebooks/analyse_sentiment_tiktok.ipynb` | Notebook détaillé avec explications |
| `images/` | Visuels générés : graphes, wordclouds |
| `requirements.txt` | Dépendances à installer |
| `.gitignore` | Pour éviter de pousser les fichiers sensibles |

---

## 🚀 Résultats obtenus

- Classification automatique de plus de 100 commentaires TikTok
- Visualisation claire des sentiments par catégorie
- Nuages de mots pour interpréter les tendances
- Base exploitable pour du chatbot ou monitoring de produit

---

## ▶️ Exécution rapide

1. Cloner le dépôt :
```bash
git clone https://github.com/tonusername/analyse-sentiments-tiktok.git
cd analyse-sentiments-tiktok
