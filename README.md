
# ✅ Check-list TodoApp – Montée en Compétence React

## 🚀 Phase 1 – Fondations React (Core)
- [x] Initialiser un projet React avec Vite (JS ou TS)
- [ ] Créer un composant `TodoApp`
- [ ] Afficher une liste de tâches
- [ ] Ajouter une tâche via un formulaire contrôlé
- [ ] Supprimer une tâche
- [ ] Cocher/décocher une tâche (toggle done)
- [ ] Utiliser `props` pour passer des données aux composants enfants
- [ ] Extraire des composants (`TodoItem`, `TodoList`, `TodoForm`)
- [ ] Appliquer du style (Tailwind, CSS Modules, ou CSS simple)

## ⚙️ Phase 2 – Structure & Navigation
- [ ] Créer une structure de dossier modulaire (par fonctionnalités)
- [ ] Installer et configurer `react-router-dom`
- [ ] Créer 2 vues (ex: `Tous`, `Complétés`)
- [ ] Gérer les routes avec `BrowserRouter` + `Route`
- [ ] Ajouter une barre de navigation avec `Link` / `NavLink`
- [ ] Protéger une route (simuler une auth)

## 🧠 Phase 3 – Gestion d’état avancée
- [ ] "Lifting state up" (remonter l’état dans les composants parents)
- [ ] Utiliser `useContext` pour le partage d’état global
- [ ] Implémenter `useReducer` pour un état structuré
- [ ] Mettre en place Redux Toolkit ou Zustand
- [ ] Organiser les actions / reducers / slices
- [ ] Intégrer le DevTools Redux (extension navigateur)

## 🌐 Phase 4 – Connexion API / Backend
- [ ] Installer `axios`
- [ ] Simuler un backend avec `json-server` ou `mockapi.io`
- [ ] Effectuer les appels API dans `useEffect`
- [ ] Créer un service (fichier d’API isolé)
- [ ] Gérer les erreurs réseau
- [ ] Afficher un spinner / état de chargement

## 📄 Phase 5 – Formulaires & Validation
- [ ] Gérer les formulaires avec `useState`
- [ ] Utiliser `useRef` pour un champ non contrôlé
- [ ] Créer un hook personnalisé `useForm`
- [ ] Valider un formulaire manuellement
- [ ] Ajouter une lib de validation (`yup`, `react-hook-form`)

## 🔐 Phase 6 – Authentification / Sécurité
- [ ] Simuler une authentification avec un token
- [ ] Stocker un token dans `localStorage`
- [ ] Créer un `PrivateRoute` pour protéger les pages
- [ ] Ajouter une fonction `logout`
- [ ] Gérer la persistance d’auth entre refreshs

## 🌍 Phase 7 – i18n / Accessibilité
- [ ] Installer `react-i18next`
- [ ] Créer des fichiers `en.json`, `fr.json`
- [ ] Basculer la langue dynamiquement
- [ ] Ajouter les attributs ARIA et roles
- [ ] Tester avec un outil comme axe-core

## 🧪 Phase 8 – Tests
- [ ] Installer Jest + React Testing Library
- [ ] Tester un composant simple
- [ ] Tester une interaction utilisateur (ex: ajout de tâche)
- [ ] Mock de l’API avec `msw` (Mock Service Worker)
- [ ] (optionnel) Tester des hooks personnalisés

## 🎯 Phase 9 – Optimisation & Patterns avancés
- [ ] Utiliser `React.memo` pour éviter les rerenders inutiles
- [ ] Découper les composants lourds avec `React.lazy` + `Suspense`
- [ ] Appliquer un pattern Container / Presentational
- [ ] Créer un design system (boutons, inputs réutilisables)
- [ ] Utiliser un pattern type Adapter / Mapper

## 🧩 Phase 10 – CI / CD / Déploiement
- [ ] Ajouter ESLint + Prettier + Husky
- [ ] Créer un build de prod (`npm run build`)
- [ ] Déployer sur Vercel ou Netlify
- [ ] Ajouter un fichier `.env`
- [ ] Ajouter un badge de build ou de couverture
