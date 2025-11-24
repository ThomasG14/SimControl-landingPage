# SimControl - Showcase Website

Site vitrine moderne pour boîtiers de commande de simulation, développé avec Vue.js 3 et Tailwind CSS 4.

/!\ Développer avec Antigravity /!\

## 🚀 Fonctionnalités

- ✨ Design moderne et minimaliste
- 🌓 Mode sombre / clair avec persistance
- 📱 Responsive (mobile, tablette, desktop)
- 🎨 Couleur d'accentuation cyan-turquoise
- ⚡ Performance optimisée avec Vite
- 🎯 One-page avec navigation fluide
- 🏗️ Architecture propre pour intégration backend future

## 📦 Technologies

- **Vue.js 3** - Framework JavaScript progressif
- **Vite** - Build tool ultra-rapide
- **Tailwind CSS 4** - Framework CSS utility-first
- **PostCSS** - Transformation CSS

## 🛠️ Installation

```bash
# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev

# Build pour la production
npm run build

# Prévisualiser le build de production
npm run preview
```

## 📁 Structure du Projet

```
src/
├── assets/          # Ressources statiques
├── components/      # Composants Vue
│   ├── layout/      # Navbar, Footer
│   ├── sections/    # Sections de la page
│   └── ui/          # Composants UI réutilisables
├── composables/     # Logique réutilisable (theme, scroll)
├── services/        # Services API (pour intégration future)
├── App.vue          # Composant principal
├── main.js          # Point d'entrée
└── style.css        # Styles globaux
```

## 🎨 Sections

1. **Landing** - Hero section avec CTA
2. **Home** - Présentation de l'entreprise
3. **Features** - Fonctionnalités du produit
4. **Gallery** - Galerie photos avec lightbox
5. **Pricing** - Deux offres (Kit / Plug & Play)
6. **Contact** - Formulaire de contact
7. **Footer** - Informations et liens

## 🔌 Intégration Backend

Le projet est structuré pour faciliter l'intégration d'un backend (Symfony API) :

- Dossier `src/services/` prévu pour les appels API
- Composables pour la gestion d'état
- Formulaire de contact prêt pour connexion API

## 📝 Personnalisation

### Couleurs

Modifiez `tailwind.config.js` pour ajuster la palette de couleurs.

### Contenu

Éditez les composants dans `src/components/sections/` pour modifier le contenu.

### Thème

Le système de thème est géré par `src/composables/useTheme.js`.

## 📄 Licence

Tous droits réservés - SimControl 2024
