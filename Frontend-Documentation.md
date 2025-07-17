# 🎨 Frontend Documentation - Interface utilisateur

Interface web moderne d'Event Planner développée avec Alpine.js et Tailwind CSS.

## 🎯 Vue d'ensemble

Le frontend Event Planner offre une interface utilisateur intuitive et responsive pour la gestion d'événements avec un système complet d'authentification et d'invitations privées.

## 🛠️ Technologies utilisées

- **Alpine.js 3.x** - Framework JavaScript réactif
- **Tailwind CSS 2.2.19** - Framework CSS utilitaire
- **Font Awesome 6.0** - Icônes vectorielles
- **HTML5 sémantique** - Structure moderne
- **CSS3 avancé** - Animations et transitions

## 🚀 Démarrage rapide

### 1. Prérequis
- Serveur web local (Live Server, Python, Node.js)
- API Event Planner en cours d'exécution

### 2. Installation
```bash
# Naviguer vers le dossier frontend
cd EventPlannerFront

# Lancer un serveur local
python -m http.server 3000
# OU
npx live-server --port=3000
# OU
double clique sur index.html
```

### 3. Configuration
Modifier l'URL de l'API dans `app.js` :
```javascript
const API_BASE_URL = 'http://localhost:5021/api';
```

## 🎨 Interface utilisateur

### 🔐 Authentification
- **Page de connexion/inscription** avec validation
- **Gestion automatique des tokens** JWT
- **Redirection intelligente** après connexion
- **Déconnexion sécurisée** avec nettoyage du localStorage

### 📅 Gestion des événements
- **Calendrier visuel** avec navigation mensuelle
- **Cartes d'événements** avec informations détaillées
- **Filtres avancés** : publics/privés, créés/participés
- **Création/modification** via modals responsives

### 🔒 Événements privés
- **Interface dédiée** pour la création d'événements privés
- **Gestion des invitations** avec ajout/suppression d'emails
- **Indicateurs visuels** pour différencier public/privé
- **Contrôle d'accès** automatique côté interface

### 📱 Design responsive
- **Mobile-first** avec breakpoints adaptatifs
- **Modals optimisées** pour tous écrans
- **Navigation tactile** pour smartphones/tablettes
- **Scroll intelligent** avec headers collants

## 🎮 Fonctionnalités

### 🗓️ Calendrier interactif
```javascript
// Navigation entre les mois
previousMonth(), nextMonth()

// Affichage des événements par jour
getEventsForDay(date)

// Indicateurs visuels selon le type
isEventPrivate(event) // Badge privé/public
```

### 📝 Modals dynamiques
- **Modal de création** avec formulaire complet
- **Modal de détails** avec informations étendues
- **Modal d'édition** avec pré-remplissage
- **Animations fluides** avec transitions Alpine.js

### 🔍 Système de filtrage
```javascript
// Filtres disponibles
filterEvents = {
  search: '',        // Recherche textuelle
  type: 'all',       // 'all', 'public', 'private'
  participation: 'all' // 'all', 'created', 'joined'
}
```

### 🎨 Thème et couleurs
- **Palette cohérente** avec Tailwind CSS
- **Icônes contextuelles** Font Awesome
- **Feedback visuel** pour toutes les actions
- **États de chargement** avec spinners

## 📱 Composants principaux

### 🏠 Dashboard
```html
<!-- Vue principale avec calendrier et liste -->
<div class="dashboard-container">
  <div class="calendar-section">
    <!-- Calendrier mensuel -->
  </div>
  <div class="events-list">
    <!-- Liste filtrée des événements -->
  </div>
</div>
```

### 📅 Carte d'événement
```html
<!-- Carte responsive avec informations -->
<div class="event-card" :class="event.isPrivate ? 'private' : 'public'">
  <div class="event-header">
    <!-- Titre + badge privé/public -->
  </div>
  <div class="event-details">
    <!-- Date, heure, participants -->
  </div>
  <div class="event-actions">
    <!-- Boutons d'action selon les permissions -->
  </div>
</div>
```

### 🔒 Section événements privés
```html
<!-- Interface de gestion des invitations -->
<div x-show="eventForm.isPrivate" class="private-section">
  <div class="invite-input">
    <!-- Champ d'ajout d'email -->
  </div>
  <div class="invited-list">
    <!-- Liste des invités avec suppression -->
  </div>
</div>
```

## 🎯 États de l'application

### 📊 Données principales
```javascript
// État global de l'application
{
  user: null,              // Utilisateur connecté
  events: [],              // Liste des événements
  selectedEvent: null,     // Événement sélectionné
  eventForm: {},          // Formulaire d'événement
  filterEvents: {},       // Filtres actifs
  loading: false,         // État de chargement
  currentDate: new Date() // Date du calendrier
}
```

### 🔄 Cycle de vie
1. **Initialisation** : Vérification du token stocké
2. **Chargement** : Récupération des événements
3. **Interaction** : Gestion des actions utilisateur
4. **Synchronisation** : Mise à jour des données
5. **Persistance** : Sauvegarde locale du token

## 📚 Ressources

- **[Alpine.js Docs](https://alpinejs.dev/)** - Documentation officielle
- **[Tailwind CSS](https://tailwindcss.com/)** - Framework CSS
- **[Font Awesome](https://fontawesome.com/)** - Bibliothèque d'icônes
- **[MDN Web Docs](https://developer.mozilla.org/)** - Références web