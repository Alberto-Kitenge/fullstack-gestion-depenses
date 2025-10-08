# 💰 Gestion de Dépenses - Application Fullstack

Application web moderne de gestion de dépenses personnelles permettant de suivre vos revenus et dépenses en temps réel.

## 🚀 Technologies

### Backend
- **Django 5.2.7** - Framework web Python
- **Django REST Framework** - API REST
- **SQLite** - Base de données
- **CORS Headers** - Gestion des requêtes cross-origin

### Frontend
- **Next.js 15.5.4** - Framework React avec Turbopack
- **React 19.1.0** - Bibliothèque UI
- **TypeScript** - Typage statique
- **TailwindCSS 4** - Framework CSS
- **DaisyUI 5.1.27** - Composants UI
- **Axios** - Client HTTP
- **Lucide React** - Icônes
- **React Hot Toast** - Notifications

## 📋 Fonctionnalités

- ✅ Ajout de transactions (revenus/dépenses)
- ✅ Suppression de transactions
- ✅ Calcul automatique du solde
- ✅ Suivi des revenus et dépenses
- ✅ Ratio dépenses/revenus avec barre de progression
- ✅ Affichage chronologique des transactions
- ✅ Interface utilisateur moderne et responsive
- ✅ Notifications en temps réel

## 🛠️ Installation

### Prérequis
- Python 3.8+
- Node.js 20+
- npm ou yarn

### Backend

```bash
cd backend

# Créer un environnement virtuel
python -m venv venv

# Activer l'environnement virtuel
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Installer les dépendances
pip install django djangorestframework django-cors-headers

# Appliquer les migrations
python manage.py migrate

# Lancer le serveur
python manage.py runserver
```

Le backend sera accessible sur `http://localhost:8000`

### Frontend

```bash
cd frontend

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

Le frontend sera accessible sur `http://localhost:3000`

## 📁 Structure du Projet

```
fullstack-gestion-depenses/
├── backend/
│   ├── api/                    # Application Django pour l'API
│   │   ├── models.py          # Modèle Transaction
│   │   ├── views.py           # ViewSets API
│   │   ├── seralizers.py      # Sérialiseurs DRF
│   │   └── urls.py            # Routes API
│   ├── src/                    # Configuration Django
│   │   └── settings.py        # Paramètres du projet
│   ├── db.sqlite3             # Base de données SQLite
│   └── manage.py              # Script de gestion Django
│
└── frontend/
    ├── app/
    │   ├── page.tsx           # Page principale
    │   ├── api.ts             # Configuration Axios
    │   └── layout.tsx         # Layout de l'application
    ├── package.json           # Dépendances Node.js
    └── next.config.ts         # Configuration Next.js
```

## 🔌 API Endpoints

- `GET /api/transactions/` - Liste toutes les transactions
- `POST /api/transactions/` - Créer une nouvelle transaction
- `DELETE /api/transactions/{id}/` - Supprimer une transaction

## 📝 Modèle de Données

### Transaction
- `id` (UUID) - Identifiant unique
- `text` (String) - Description de la transaction
- `amount` (Decimal) - Montant (positif pour revenus, négatif pour dépenses)
- `created_at` (DateTime) - Date de création

## 🎨 Captures d'écran

L'interface affiche :
- **Solde actuel** avec icône portefeuille
- **Revenus totaux** en vert
- **Dépenses totales** en rouge
- **Ratio dépenses/revenus** avec barre de progression
- **Liste des transactions** avec possibilité de suppression
- **Modal d'ajout** de transaction

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📄 Licence

Ce projet est libre d'utilisation pour des fins éducatives et personnelles.
