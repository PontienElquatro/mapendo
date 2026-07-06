# Rapport d'Analyse du Projet Mapendo

## 1. Présentation Générale
Mapendo est une application web permettant de générer des déclarations d'amour personnalisées (images et vidéos) via l'IA (Google Gemini/Imagen). Le projet met l'accent sur la robustesse technique (SRE) et une expérience utilisateur fluide.

## 2. Stack Technique
*   **Frontend :**
    *   Framework : React 19
    *   Outil de Build : Vite 6
    *   Langage : TypeScript
    *   Styles : Tailwind CSS 4
    *   Animations : Framer Motion (motion/react)
*   **Backend (Serverless) :**
    *   Environnement : Vercel Functions
    *   Framework : Express
    *   SDK IA : `@google/genai` (v1.29.0)
*   **Qualité :**
    *   Tests : Vitest
    *   Linting : TypeScript (`tsc --noEmit`)

## 3. Architecture
L'architecture est de type client-serveur moderne :
*   **Frontend :** Gère l'interface, la sélection des paramètres et la prévisualisation.
*   **Backend :** Une fonction unique (`api/generate.ts`) gère la validation, la construction des prompts et la communication avec les API Google.
*   **Résilience :** Utilisation d'une chaîne de fallback pour les modèles d'image (7 niveaux) pour garantir la génération même en cas d'indisponibilité d'un modèle spécifique.

## 4. Fonctionnalités
*   **Personnalisation :** Thèmes visuels, styles artistiques et polices d'écriture.
*   **Gestion des Médias :** Support de l'upload d'images personnelles comme base de génération.
*   **Monétisation :**
    *   Simulations d'abonnements Premium.
    *   Système de paiement à l'acte avec réductions dynamiques.
    *   Accès gratuit via partage social.
*   **Sécurité & Observabilité :** Rate-limiting, logs structurés JSON, validation stricte des entrées.

## 5. Dette Technique & Recommandations
1.  **Paiements :** Actuellement simulés côté client. Nécessite une intégration réelle (Stripe).
2.  **Stockage :** Les images sont gérées en Base64. Un stockage permanent (Vercel Blob/S3) est nécessaire pour le passage à l'échelle.
3.  **Vidéos :** Risque de timeout sur Vercel pour la génération vidéo synchrone. Passer à un modèle asynchrone avec webhooks.
4.  **Authentification :** Le statut Premium est stocké en local. Une base de données utilisateur est requise pour sécuriser les abonnements.
