🔥 Analyseur Financier IA – Version Ollama (100% Local & Gratuit)

📌 Vue d’ensemble

Cette application analyse automatiquement des documents financiers PDF (rapports annuels, bilans, comptes, annexes…) grâce à un modèle IA Llama 3.1 exécuté entièrement en local via Ollama.

🎯 Objectif :
Transformer un PDF financier complexe en résumés clairs, chiffrés, structurés et professionnels, sans envoyer aucune donnée à l’extérieur (confidentialité totale).


---

🚀 Fonctionnalités

📥 Import PDF

Drag & drop intuitif

Extraction intelligente du texte

Nettoyage automatique

Support des PDF longs (découpage automatique)


🤖 IA Générative (Llama 3.1 – Local)

Résumés au format Markdown

Analyse financière détaillée

Références aux pages du PDF

Questions interactives (ex : “Quelle est la dette nette ?”)


🎨 Interface Moderne (Streamlit)

UI responsive

Boutons et couleurs personnalisés

Export des résultats

Historique de la session



---

🛠 Installation et Dépannage

1️⃣ Vérifier Ollama

# Vérifier que le service est démarré
ollama serve

# Vérifier les modèles disponibles
ollama list

# Redémarrer le service si nécessaire
pkill ollama
ollama serve

2️⃣ Si le modèle n’est pas trouvé

# Télécharger Llama 3.1 (8B)
ollama pull llama3.1:8b

# Vérifier
ollama list

3️⃣ Performance lente ?

Utilisez llama3.1:8b (recommandé)

Réduisez la longueur maximale d’entrée

Température : 0.1 → réponses rapides et précises



---

🐍 Gestion de l’environnement virtuel

Activer / désactiver

deactivate
source ollama_env/bin/activate

Problèmes de dépendances

pip install --upgrade pip
pip install -r requirements.txt
which python
pip show streamlit


---

📁 Structure du Projet

01_Application_Analyseur_Financier_OpenSource_Ollama/
├── app.py
├── requirements.txt
├── .streamlit/
│   └── config.toml
├── data/
│   └── teslafinancialreport.pdf
└── README.md


---

🎨 Personnalisation (Branding)

Modifier le style CSS

Dans app.py :

st.markdown("""
<style>
    .main-header {
        background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
        /* Couleurs modifiables */
    }
</style>
""", unsafe_allow_html=True)

Ajouter de nouveaux modèles IA

model = st.selectbox(
    "Modèle Ollama",
    ["llama3.1:8b", "llama3.1:70b", "llama3.1:latest", "mon-modele-personnalise"],
    index=0
)


---

📝 Exemples de Questions

“Quel est le chiffre d’affaires ?”

“Quels sont les risques majeurs identifiés ?”

“Quelle est la marge brute ?”

“Résumé du rapport en 5 points clés.”



---

🚀 Workflow de Développement

1️⃣ Première installation

git clone <votre-repo>
cd 01_Application_Analyseur_Financier_OpenSource_Ollama

python -m venv ollama_env
source ollama_env/bin/activate

pip install -r requirements.txt

streamlit run app.py

2️⃣ Utilisation quotidienne

source ollama_env/bin/activate
streamlit run app.py

3️⃣ Mettre à jour les dépendances

source ollama_env/bin/activate
pip install --upgrade -r requirements.txt


---

🤝 Contribution

1. Fork


2. Nouvelle branche


3. Commit


4. Push


5. Pull Request




---

📜 Licence

Projet sous MIT License.


---

🆘 Support – Dépannage rapide

✔️ Ollama ne démarre pas → ollama serve
✔️ Le modèle n’est pas trouvé → ollama pull llama3.1:8b
✔️ Streamlit plante → vérifier environnement virtuel
✔️ Problème API → (aucun, car tout est local)


---

🔗 Liens utiles

Documentation Ollama

Documentation Streamlit

Bibliothèque des modèles

Installation Ollama
