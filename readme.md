# 🌐 SeekNow - Guide de navigation du site

## Pages disponibles

### 1. 🏠 Page d'accueil (/)
**URL**: `http://localhost:5000/`

**Contenu**:
- Header sticky avec navigation
- Hero section avec appel à l'action
- Barre de recherche OSINT
- Section fonctionnalités (6 features)
- Statistiques de la plateforme
- Footer avec liens

**Utilisateurs**: Public (authentification optionnelle)

**Actions possibles**:
- Cliquer sur "S'inscrire" pour créer un compte
- Cliquer sur "Connexion" pour se connecter
- Effectuer une recherche (nécessite authentification)
- Parcourir les fonctionnalités
- Accéder aux autres pages via le menu

**Sections cliquables**:
```
[Logo SeekNow]
  ├─ Accueil (current)
  ├─ Fonctionnalités (section)
  ├─ Tarifs (/pricing)
  ├─ À propos (/about)
  ├─ Contact (section)
  ├─ [Connexion] (modal)
  └─ [S'inscrire] (modal)

[Search Tabs]
  ├─ 📧 Email
  ├─ 👤 Username
  ├─ 🌐 IP
  ├─ 🔗 Domaine
  └─ 💬 Discord ID

[Features Cards]
  ├─ 🔍 Recherche de fuites
  ├─ 🧬 Analyse multi-sources
  ├─ ✉️ Vérification Email
  ├─ 🗺️ Analyse d'IP
  ├─ 👥 Recherche d'identifiant
  └─ 📊 Historique sécurisé
```

---

### 2. 🔐 Tableau de bord (/dashboard)
**URL**: `http://localhost:5000/dashboard`

**Accès**: Authentification requise (redirection vers accueil sinon)

**Contenu**:
- Menu latéral de navigation
- Aperçu du compte (stats utilisateur)
- Interface de recherche intégrée
- Historique des recherches
- Paramètres du compte

**Sections du menu**:

#### a) 📊 Aperçu (Overview)
**Affiche**:
- Nombre de crédits disponibles
- Plan actuel (Free/Pro/Enterprise)
- Nombre de recherches ce mois
- Nom d'utilisateur
- Email du compte
- Date d'inscription
- Dernière connexion
- Bouton pour mettre à niveau le plan

**Actions**:
- Cliquer "Mettre à niveau" pour accéder aux plans

#### b) 🔍 Recherche (Search)
**Affiche**:
- Tabs de sélection du type de recherche
- Barre de recherche
- Bouton de recherche
- Affichage des résultats
- Affichage du solde de crédits

**Actions**:
- Sélectionner un type (Email/Username/IP/Domain/Discord)
- Entrer la requête
- Cliquer "Rechercher"
- Voir les résultats
- Voir le solde de crédits mis à jour

**Types de recherche**:
```
Email (5 crédits, gratuit)
Username (5 crédits, gratuit)
IP (20 crédits, Pro+ requis)
Domain (15 crédits, Pro+ requis)
Discord (12 crédits, Pro+ requis)
```

#### c) 📜 Historique (History)
**Affiche**:
- Liste complète des recherches antérieures
- Pour chaque recherche:
  - Type (EMAIL, USERNAME, IP, etc.)
  - Requête (ce qui a été recherché)
  - Date et heure
  - Crédits utilisés

**Actions**:
- Parcourir l'historique
- Cliquer sur un résultat pour le voir
- Voir le coût en crédits de chaque recherche

#### d) ⚙️ Paramètres (Settings)
**Affiche**:
- Section Sécurité:
  - Bouton "Changer le mot de passe"
  - Bouton "Authentification 2FA" (à venir)

- Section Notifications:
  - Checkbox "Notifications par email"
  - Checkbox "Alertes de sécurité"

- Section Zone de danger:
  - Bouton "Supprimer le compte" (irréversible)

**Actions**:
- Changer le mot de passe
- Activer/désactiver notifications
- Supprimer le compte

---

### 3. 💰 Page de tarification (/pricing)
**URL**: `http://localhost:5000/pricing`

**Contenu**:
- Titre et description
- 3 plans d'abonnement
- Tableau de comparaison
- FAQ
- Footer

**Les 3 plans**:

#### Gratuit (0€)
```
100 crédits/mois
5 recherches/jour
Features:
  ✓ Email search
  ✓ Username search
  ✗ IP search
  ✗ Domain search
  ✗ Discord search

Support: Communauté
Bouton: [Commencer]
```

#### Professionnel (49€/mois) ⭐ POPULAIRE
```
5000 crédits/mois
100 recherches/jour
Features:
  ✓ Email search
  ✓ Username search
  ✓ IP search
  ✓ Domain search
  ✓ Discord search
  ✓ API access

Support: Email prioritaire
Bouton: [Souscrire maintenant]
```

#### Entreprise (199€+/mois)
```
Crédits illimités
Recherches illimitées
Features:
  ✓ Tous les types
  ✓ Sources privées
  ✓ API complète
  ✓ Webhooks
  ✓ Priorité support

Support: 24/7 Dédié
Bouton: [Nous contacter]
```

**Tableau de comparaison**:
- Crédits mensuels
- Recherches par jour
- Email search
- IP search
- Domain search
- Discord search
- Historique
- API access
- Support technique

**FAQ** (4 questions):
1. Comment fonctionnent les crédits?
2. Puis-je changer de plan?
3. Existe-t-il une période d'essai?
4. Que se passe-t-il si je manque de crédits?

---

### 4. 📖 Page À propos (/about)
**URL**: `http://localhost:5000/about`

**Contenu**:
- Mission de SeekNow
- 6 valeurs fondamentales
- Description technologique
- Statistiques équipe
- Engagements de sécurité
- Section contact
- Footer

**Sections**:

#### Mission
Texte expliquant la raison d'être de SeekNow et sa vision

#### 6 Valeurs
```
🔐 Sécurité - Confidentialité sacrée
✨ Transparence - Méthodes claires
⚖️ Conformité légale - Respect des lois
🚀 Innovation - Recherche continue
🤝 Accessibilité - Tools pour tous
📊 Exactitude - Données vérifiées
```

#### Technologie
- Architecture distribuée
- Chiffrement end-to-end
- Machine learning
- Mises à jour temps réel

#### Équipe
```
50+ Experts en sécurité
15+ Années d'expérience moyenne
100+ Certifications de sécurité
24/7 Support client
```

#### Engagements sécurité
```
✓ Audits tiers réguliers
✓ Programme bug bounty
✓ Conformité SOC 2 Type II
✓ 2FA obligatoire
✓ Chiffrement AES-256
✓ TLS 1.3
✓ Incident response 24/7
✓ Transparent reporting
```

#### Contact
```
📧 Email:
  - support@seeknow.io
  - security@seeknow.io

💬 Support:
  - Chat live 24/7
  - Ouvrir un ticket

🌐 Réseaux sociaux:
  - Twitter
  - Discord
  - GitHub
```

---

## 🔐 Modales (Popups)

### Modal de connexion
**Déclenché par**: Clic sur "Connexion"

**Contenu**:
```
┌─────────────────────────┐
│ Connexion             ✕ │
├─────────────────────────┤
│                         │
│ Nom d'utilisateur:      │
│ [________________]      │
│                         │
│ Mot de passe:           │
│ [________________]      │
│                         │
│ [Se connecter]          │
│                         │
│ Pas de compte?          │
│ [S'inscrire]            │
│                         │
└─────────────────────────┘
```

**Champs**:
- Username (texte)
- Password (password)

**Actions**:
- [Se connecter] - Valide et se connecte
- [S'inscrire] - Switch vers modal signup
- [✕] - Ferme la modal

**Validation**:
- Vérifie les credentials
- Affiche erreur si invalide
- Redirige vers dashboard si succès

### Modal d'inscription
**Déclenché par**: Clic sur "S'inscrire"

**Contenu**:
```
┌──────────────────────────┐
│ Créer un compte        ✕ │
├──────────────────────────┤
│                          │
│ Nom d'utilisateur:       │
│ [_________________]      │
│                          │
│ Email:                   │
│ [_________________]      │
│                          │
│ Mot de passe:            │
│ [_________________]      │
│ (Minimum 8 caractères)   │
│                          │
│ [S'inscrire]             │
│                          │
│ Déjà un compte?          │
│ [Se connecter]           │
│                          │
└──────────────────────────┘
```

**Champs**:
- Username (texte)
- Email (email)
- Password (password, min 8 chars)

**Actions**:
- [S'inscrire] - Crée le compte
- [Se connecter] - Switch vers modal login
- [✕] - Ferme la modal

**Validation**:
- Username unique
- Email valide et unique
- Password min 8 caractères
- Affiche erreur si problème
- Affiche succès et switch login

---

## 🎯 Flux de navigation

### Utilisateur non authentifié
```
Accueil (/)
├─ Voir les features
├─ Voir les stats
├─ Cliquer "S'inscrire"
│  └─ Créer compte
│     └─ Redirection vers Accueil
│        └─ Cliquer "Connexion"
│           └─ Se connecter
│              └─ Redirection Dashboard
├─ Cliquer "Connexion"
│  └─ Se connecter
│     └─ Redirection Dashboard
├─ Cliquer "Tarifs"
│  └─ Voir les plans
│     └─ Cliquer "Souscrire" (nécessite login)
└─ Cliquer "À propos"
   └─ Voir la mission et sécurité
```

### Utilisateur authentifié
```
Accueil (/)
├─ Effectuer une recherche
│  └─ Voir les résultats
│     └─ Crédits déduits
│        └─ Résultat sauvé
├─ Cliquer "Dashboard"
│  └─ Voir ses stats
│  └─ Voir son historique
│  └─ Faire une recherche
│  └─ Changer les paramètres
│  └─ Voir le solde de crédits
│     └─ Cliquer "Mettre à jour"
│        └─ Aller à /pricing
│           └─ Souscrire (intégration paiement)
├─ Cliquer "Tarifs"
│  └─ Voir les plans
│     └─ Cliquer "Souscrire"
│        └─ Intégration paiement
└─ Cliquer "Déconnexion"
   └─ Redirection vers Accueil
      └─ Modal connexion disparait
```

---

## 🎨 Éléments interactifs par page

### Accueil
- [Connexion] - Modal login
- [S'inscrire] - Modal signup
- [Tabs de recherche] - Changent le placeholder
- [Bouton Rechercher] - Déclenche recherche OSINT
- [Feature cards] - Hover glow effect
- [Liens menu] - Navigation
- [Footer links] - Navigation secondaire

### Dashboard
- [Navigation sidebar] - Change la section affichée
- [Search tabs] - Change le type de recherche
- [Search form] - Déclenche recherche
- [Settings buttons] - Actions paramètres
- [Logout button] - Déconnexion

### Pricing
- [Plan buttons] - Action achat (à intégrer)
- [Links footer] - Navigation

### About
- [Contact buttons] - Email/support
- [Social links] - Réseaux sociaux

---

## 📊 Données affichées

### Sur la page d'accueil
- Nombre de crédits (si connecté)
- Nombre de recherches (historique)
- Solde de crédits (après recherche)

### Sur le dashboard
- Username
- Email
- Crédits disponibles
- Plan actuel
- Historique complet avec dates
- Stats de recherche (par mois)

### Sur la page tarif
- Prix de chaque plan
- Features incluses
- Tableau de comparaison

---

## 🔄 Cycles d'action

### Cycle de recherche
```
1. Sélectionner un type
2. Entrer la requête
3. Cliquer "Rechercher"
4. Validation
5. Appel API
6. Affichage résultats
7. Déduction crédits
8. Historique sauvé
```

### Cycle d'authentification
```
1. Cliquer "Connexion"
2. Entrer credentials
3. Cliquer "Se connecter"
4. Validation
5. Session créée
6. Redirection Dashboard
7. UI mise à jour
```

---

**SeekNow** est une plateforme navigation intuitive et complète! 🌐
