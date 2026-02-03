# SecuGuard - Application de Gardiennage et Sécurité

SecuGuard est une application web moderne construite avec React et Vite, conçue pour une entreprise de sécurité et de gardiennage professionnelle.

## 🚀 Fonctionnalités

- **Accueil** : Présentation des atouts et statistiques de l'entreprise.
- **Services** : Liste détaillée des prestations (gardiennage, surveillance, événementiel, etc.).
- **À Propos** : Informations sur l'expertise et les valeurs de SecuGuard.
- **Contact** : Formulaire de contact dynamique avec validation.

## 🛠️ Technologies utilisées

- React 18
- Vite
- React Router DOM
- CSS3 (Responsive Design)

## 📦 Installation et Développement

1. Clonez le dépôt :
   ```bash
   git clone https://github.com/jeremieCoder/securityAppWeb.git
   ```
2. Installez les dépendances :
   ```bash
   npm install
   ```
3. Lancez le serveur de développement :
   ```bash
   npm run dev
   ```

## 🚀 Déploiement sur Render

Vous pouvez déployer cette application sur Render en un seul clic :

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/jeremieCoder/securityAppWeb)

### Configuration manuelle sur Render :

1. Créez un nouveau **Static Site**.
2. Connectez votre dépôt GitHub.
3. Utilisez les paramètres suivants :
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
4. Ajoutez une règle de redirection (Rewrite) pour les SPA :
   - **Source**: `/*`
   - **Destination**: `/index.html`
   - **Action**: `Rewrite`
