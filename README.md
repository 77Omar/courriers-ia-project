# ORBUS IA — Guide d'installation FastAPI
**À exécuter sur la machine du développeur après `git clone`**

---

## Prérequis système

```bash
# Ubuntu 22.04 / Debian — vérifier la version
lsb_release -a
python3 --version  # Python 3.10+ requis
```

---

## 1. Dépendances système

```bash
sudo apt-get update

# OCR Tesseract (français + anglais)
sudo apt-get install -y \
  tesseract-ocr \
  tesseract-ocr-fra \
  tesseract-ocr-eng

# PDF → image (pour OCR des PDFs scannés)
sudo apt-get install -y poppler-utils

# OpenCV (traitement images)
sudo apt-get install -y \
  libgl1 \
  libglib2.0-0

# Build tools Python
sudo apt-get install -y \
  python3-pip \
  python3-venv \
  python3-dev \
  build-essential

# Vérifications
tesseract --version
pdftoppm -v
```

---

## 2. Environnement virtuel Python

```bash
cd python-api

# Créer le venv
python3 -m venv venv

# Activer
source venv/bin/activate

# Mise à jour pip
pip install --upgrade pip
```

---

## 3. Dépendances Python

```bash
pip install -r requirements.txt
```

---

## 4. Modèle CamemBERT (fichier lourd — hors GitHub)

Le fichier `model.safetensors` (~500MB) n'est pas sur GitHub.

**Demander à Omar FAYE** le fichier et le placer ici :

```
python-api/models/camembert_courrier_classifier/model.safetensors
```

**Structure attendue après placement :**
```
models/
└── camembert_courrier_classifier/
    ├── config.json                sur GitHub
    ├── model.safetensors          à récupérer manuellement
    ├── tokenizer.json             sur GitHub
    ├── tokenizer_config.json      sur GitHub
    ├── label_mapping.json         sur GitHub
    ├── sentencepiece.bpe.model    sur GitHub
    └── special_tokens_map.json    sur GitHub
```

---

## 5. Modèle d'embeddings (téléchargement automatique)

Le modèle `dangvantuan/sentence-camembert-base` se télécharge automatiquement depuis HuggingFace au **premier démarrage** (~500MB).

```bash
# Première fois — peut prendre 5-10 minutes
uvicorn main:app --host 0.0.0.0 --port 8002
# Le modèle sera mis en cache dans ~/.cache/huggingface/
```

---

## 6. Variables d'environnement

```bash
# Copier le template
cp .env.example .env

# Éditer et ajouter votre clé Groq
nano .env
```

**Contenu `.env` :**
```env
GROQ_API_KEY=gsk_votre_cle_ici
```

**Obtenir une clé Groq gratuite :**
```
https://console.groq.com → Sign up → API Keys → Create API Key
Limite gratuite : 30 req/min, 6000 req/jour
```

---

## 7. Créer les dossiers nécessaires

```bash
mkdir -p documents
mkdir -p chroma_db
```

---

## 8. Démarrage

```bash
# Activer le venv
source venv/bin/activate

# Démarrer l'API
uvicorn main:app --host 0.0.0.0 --port 8002 --reload
```

**Vérifier que tout fonctionne :**
```bash
# Dans un autre terminal
curl http://localhost:8002/api/health
```

**Réponse attendue :**
```json
{
  "status": "healthy",
  "device": "cpu",
  "categories_count": 4
}
```

---

## 9. Commandes utiles

```bash
# Indexer tous les documents
curl -X POST "http://localhost:8002/api/rag/indexer?force=true"

# Stats ChromaDB
curl http://localhost:8002/api/rag/stats

# Vider ChromaDB (reset complet)
rm -rf chroma_db/
rm -f chroma_db/indexed_files.json

# Vider les documents indexés
rm -f documents/*.pdf documents/*.docx documents/*.txt
```

---

## Résumé en une commande

```bash
# Tout installer d'un coup (Ubuntu/Debian)
sudo apt-get update && \
sudo apt-get install -y tesseract-ocr tesseract-ocr-fra tesseract-ocr-eng \
  poppler-utils libgl1 libglib2.0-0 python3-pip python3-venv python3-dev && \
python3 -m venv venv && \
source venv/bin/activate && \
pip install --upgrade pip && \
pip install -r requirements.txt && \
cp .env.example .env && \
mkdir -p documents chroma_db && \
echo " Installation terminée — placer model.safetensors et remplir .env"
```