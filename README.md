# HistoScan - Plateforme d'analyse intelligente des tissus d'organes

## 🚀 **Fonctionnalités principales**

- **Authentification sécurisée** avec JWT
- **Gestion des rôles** : ADMIN et USER (Étudiant)
- **Redirection automatique** selon le rôle de l'utilisateur
- **Interface adaptative** selon les permissions
- **Protection des routes** avec composant ProtectedRoute

## 🔐 **Système d'authentification**

### **Rôles utilisateur**
- **ADMIN** : Accès complet au panneau d'administration
- **USER** : Accès à l'espace utilisateur pour l'analyse d'images

### **Flux d'authentification**
1. **Inscription** : Création de compte avec choix du rôle
2. **Connexion** : Authentification avec email/mot de passe
3. **Redirection automatique** vers l'espace approprié
4. **Protection des routes** selon le rôle

## 🛠️ **Installation et démarrage**

### **Prérequis**
- Node.js 18+
- npm ou yarn
- Backend Spring Boot en cours d'exécution sur le port 8000

### **Installation des dépendances**
```bash
npm install
```

### **Configuration de l'environnement**
Créez un fichier `.env` à la racine du projet :
```env
VITE_API_URL=http://localhost:8000/api
```

### **Démarrage du frontend**
```bash
npm run dev
```

Le frontend sera accessible sur `http://localhost:5173`

## 🧪 **Test du système**

### **1. Test de l'inscription**
1. Accédez à `http://localhost:5173/login?tab=register`
2. Remplissez le formulaire d'inscription
3. Choisissez un rôle (ADMIN ou USER)
4. Cliquez sur "Créer le compte"

### **2. Test de la connexion**
1. Utilisez les identifiants créés lors de l'inscription
2. Cliquez sur "Se connecter"
3. Vérifiez la redirection automatique

### **3. Test des redirections**
- **ADMIN** → Redirigé vers `/admin`
- **USER** → Redirigé vers `/dashboard`

### **4. Test de la protection des routes**
- Essayez d'accéder directement à `/admin` en tant qu'utilisateur USER
- Essayez d'accéder directement à `/dashboard` en tant qu'administrateur ADMIN
- Vérifiez que les redirections automatiques fonctionnent

## 🔒 **Sécurité et protection**

### **Composant ProtectedRoute**
- Vérifie l'authentification de l'utilisateur
- Valide le rôle requis pour la page
- Redirige automatiquement en cas d'accès non autorisé
- Affiche un loader pendant la vérification

### **Composant AutoRedirect**
- Redirige automatiquement les utilisateurs connectés
- Évite l'accès à la page de connexion pour les utilisateurs authentifiés
- Redirection intelligente selon le rôle

### **Gestion du localStorage**
- Stockage sécurisé du token JWT
- Stockage du rôle utilisateur
- Indicateur d'authentification

## 🎨 **Interface utilisateur**

### **Page de connexion/inscription**
- Interface unifiée avec onglets
- Design moderne avec fond d'image
- Validation des formulaires
- Messages d'erreur contextuels

### **Espace utilisateur (Dashboard)**
- Interface d'analyse d'images
- Historique des analyses
- Informations sur les formats supportés
- Navigation intuitive

### **Panneau d'administration**
- Gestion des organes et descriptions
- Gestion des images de référence
- Gestion des utilisateurs
- Interface complète de modération

## 🔧 **Structure des composants**

```
src/
├── components/
│   ├── ProtectedRoute.tsx      # Protection des routes
│   ├── AutoRedirect.tsx        # Redirection automatique
│   ├── AuthStatus.tsx          # Statut d'authentification
│   ├── Navbar.tsx              # Navigation principale
│   └── ui/                     # Composants UI réutilisables
├── pages/
│   ├── Home.tsx                # Page d'accueil
│   ├── Login.tsx               # Connexion/inscription
│   ├── Dashboard.tsx           # Espace utilisateur
│   └── Admin.tsx               # Panneau d'administration
├── api/
│   └── client.js               # Client API
└── hooks/
    └── use-toast.ts            # Notifications toast
```

## 🚨 **Dépannage**

### **Problèmes courants**

#### **Erreur CORS**
- Vérifiez que le backend Spring Boot est démarré
- Vérifiez la configuration CORS dans `application.yml`
- Assurez-vous que l'URL de l'API est correcte dans `.env`

#### **Redirection en boucle**
- Vérifiez la configuration des routes dans `App.tsx`
- Assurez-vous que `ProtectedRoute` fonctionne correctement
- Vérifiez la logique de redirection dans `AutoRedirect`

#### **Problèmes d'authentification**
- Vérifiez que le token JWT est valide
- Assurez-vous que le rôle est correctement stocké
- Vérifiez la configuration JWT dans le backend

### **Logs et débogage**
- Ouvrez la console du navigateur pour voir les erreurs
- Vérifiez les requêtes réseau dans l'onglet Network
- Utilisez le composant `AuthStatus` pour diagnostiquer l'état d'authentification

## 📱 **Responsive design**
- Interface adaptée aux mobiles et tablettes
- Navigation tactile optimisée
- Composants adaptatifs selon la taille d'écran

## 🔄 **Mise à jour et maintenance**
- Redémarrez le serveur de développement après modification des variables d'environnement
- Vérifiez la compatibilité des dépendances
- Testez régulièrement les fonctionnalités d'authentification

## 📞 **Support**
Pour toute question ou problème :
1. Vérifiez ce README
2. Consultez la console du navigateur
3. Vérifiez la configuration du backend
4. Testez avec le composant `AuthStatus`
