# Devis Solaires IA ☀️

![GitHub repo size](https://img.shields.io/github/repo-size/Ayodi/devis-Solaires-IA)
![GitHub last commit](https://img.shields.io/github/last-commit/Ayodi/devis-Solaires-IA)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Angle** : Génère un devis d'installation solaire complet en 30s depuis ton téléphone, adapté au contexte du Bénin.

Projet soumis au `GitLab Transcend Hackathon` sur Devpost.

## 1. Architecture du projet

L'application utilise une architecture serverless pour être rapide et peu coûteuse.

![Architecture Devis Solaires IA](docs/architecture.jpg)

**Flux de données** : 
`Frontend Vercel` -> `API AWS Lambda` -> `Base de données AWS DynamoDB`

## 2. Ce que fait le projet

`Devis Solaires IA` aide les particuliers et PME au Bénin à chiffrer leur projet solaire sans passer par un commercial.

**Fonctionnalités principales :**
1.  **Calcul automatique** : Entre ta facture SBEE mensuelle en FCFA ou ta conso en kWh.
2.  **Dimensionnement IA** : L'app calcule le nombre de panneaux, la puissance onduleur, la capacité batterie.
3.  **Devis détaillé** : Prix total estimé, main d'œuvre à Cotonou, retour sur investissement sur 5 ans.
4.  **Export PDF** : Télécharge ton devis pour le montrer à un installateur.

**Formule clé utilisée :**
$$P_{panneaux} = \frac{Conso_{journalière} \times 1.3}{Irradiation_{Bénin}}$$
Avec `Irradiation_Bénin` ≈ 5.5 kWh/m²/jour

## 3. Technologies utilisées

**Construit avec :**
- **Frontend** : Next.js 14, React, TypeScript, TailwindCSS
- **Backend** : AWS Lambda, Node.js, API Routes Next.js
- **Base de données** : AWS DynamoDB 
- **Déploiement** : Vercel pour le frontend, GitLab CI/CD pour le versioning
- **Autres** : Zod pour la validation, Recharts pour les graphiques

## 4. Installation et Lancement en local

```bash
# 1. Cloner le repo
git clone https://github.com/Ayodi/devis-Solaires-IA.git
cd devis-Solaires-IA

# 2. Installer les dépendances
npm install

# 3. Configurer les variables d'environnement
cp .env.example .env.local
# Renseigner AWS_ACCESS_KEY_ID et AWS_SECRET_ACCESS_KEY

# 4. Lancer en dev
npm run dev
devis-Solaires-IA/
├── app/                # Pages Next.js App Router
├── components/         # Composants React UI
├── docs/               # Documentation + Schémas
│   └── architecture.jpg
├── lib/                # Logique calcul solaire
├── public/             # Images statiques
├── README.md
└── package.json

