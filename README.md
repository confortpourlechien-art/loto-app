# 🎲 Application d'Analyse et Simulation Loto

Une application **Streamlit** pour analyser les tirages passés et générer des combinaisons optimisées.

## 🚀 Fonctionnalités
- Import de tirages (CSV ou Excel)
- Analyse des fréquences, retards et co-occurrence
- Générateur de combinaisons Hot/Cold paramétrable
- Simulation Monte-Carlo (probabilité d'obtenir ≥ r bons numéros)
- Backtest sur les tirages passés
- Export CSV des combinaisons générées

## 📦 Installation locale
```bash
git clone https://github.com/ton-compte/loto-app.git
cd loto-app
pip install -r requirements.txt
streamlit run app.py
```

## 🌐 Déploiement en ligne
### 1. Streamlit Cloud
1. Crée un dépôt GitHub avec ces fichiers  
2. Connecte ton compte à [Streamlit Cloud](https://streamlit.io/cloud)  
3. Déploie ton repo → l'app sera en ligne 🎉  

### 2. Hugging Face Spaces
1. Va sur [Hugging Face Spaces](https://huggingface.co/spaces)  
2. Crée un "Space" → choisis **Streamlit**  
3. Uploade ton repo → app déployée gratuitement  

## 📊 Exemple de données
Fichier CSV `data/tirages_exemple.csv` :
```csv
Tirage,N1,N2,N3,N4,N5,N6,N7
1,3,7,15,21,28,33,42
2,1,9,14,25,30,38,44
3,2,10,18,22,29,37,45
```
