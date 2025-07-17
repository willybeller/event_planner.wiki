# 🚀 Getting Started - Guide de démarrage

Ce guide vous accompagne dans l'installation et la configuration complète d'Event Planner.

## 📋 Prérequis

### Backend (API)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Un éditeur de code (Visual Studio, VS Code)

### Frontend
- Navigateur web moderne (Chrome, Firefox, Safari, Edge)
- Serveur web local (optionnel mais recommandé)

## 🔧 Installation Backend

### 1. Cloner le repository
```bash
git clone https://github.com/willybeller/event_planner.git
cd event_planner/EventPlannerAPI
```

### 2. Restaurer les packages
```bash
dotnet restore
```

### 3. Configurer la base de données
```bash
dotnet ef database update
```

### 4. Lancer l'API
```bash
dotnet run
```

🎉 **API disponible** : `http://localhost:5021`  
📖 **Documentation Swagger** : `http://localhost:5021/swagger`

## 🎨 Installation Frontend

### 1. Naviguer vers le frontend
```bash
cd ../EventPlannerFront
```

### 2. Lancer un serveur local (Possibilité de double cliquer sur index.html)
```bash
# Option 1: Python
python -m http.server 3000

# Option 2: Node.js
npx live-server --port=3000

# Option 3: VS Code Live Server
# Clic droit sur index.html > "Open with Live Server"
```

🎉 **Frontend disponible** : `http://localhost:3000`

## ✅ Test de l'installation

### 1. Vérifier l'API
- Ouvrir `http://localhost:5021/swagger`
- Tester l'endpoint `/api/auth/signup`

### 2. Vérifier le Frontend
- Ouvrir `http://localhost:3000`
- Créer un compte
- Se connecter

## 🔄 Premier événement

1. **Se connecter** sur le frontend
2. **Cliquer** "Créer un événement"
3. **Remplir** le formulaire
4. **Choisir** public ou privé
5. **Sauvegarder** ✨

## 📚 Prochaines étapes

- **[🔧 API Documentation](API-Documentation)** - Explorer les endpoints
- **[🎨 Frontend Documentation](Frontend-Documentation)** - Comprendre l'interface
- **[🔒 Private Events System](Private-Events-System)** - Système d'invitations
```