***

<div align="center">

# 🏗️ ARCHITECTURE — HealthEducation

**Architecture et organisation du cursus d'informatique de santé**

</div>

---

## 📐 Vue d'ensemble

HealthEducation est un **curriculum open-source** (licence CC0) qui reproduit les 2 dernières années d'une licence en informatique de santé (L2 → L3),
aligné sur le référentiel [CAHIIM 2023](https://www.cahiim.org/docs/default-source/accreditation/process-forms/mhi-process-forms/the-bachelor-health-informatics-curriculum-2023.pdf).

Le projet repose sur **4 couches pédagogiques séquentielles** :

```text
📘 Prérequis → 🏛️ Tronc commun → 🎯 Spécialité → 🧪 Projets → 💼 Expérience
```

---

## 🗺️ Architecture du parcours

```mermaid
flowchart LR
    A["📘 Prérequis"] --> B["🏛️ Tronc commun"]
    B --> C{"🎯 Spécialité"}
    C --> D1["💊 Pharmaco"]
    C --> D2["🏥 Clinique"]
    C --> D3["🩺 Médical / Infirmier"]
    C --> D4["🧠 Psycho"]
    C --> D5["📱 Grand public"]
    C --> D6["🌍 Santé publique"]
    C --> D7["🧬 Bioinfo"]
    D1 & D2 & D3 & D4 & D5 & D6 & D7 --> E["🧪 Projets"]
    E --> F["💼 Stage / Expérience"]
    F --> G["🚀 Carrière"]
```

---

## 🧱 Composants du cursus

### 1. 📘 Prérequis (couche d'entrée)

Base technique et scientifique à acquérir avant le tronc commun. Durée variable selon le profil.

| Bloc | Contenu |
| :-- | :-- |
| Mathématiques | Précalcul & modélisation, calcul pour le ML, algèbre linéaire pour le ML |
| Statistiques & données | Statistiques (Stanford) |
| Programmation | Python, R |
| Domaine médical | Terminologie médicale, anatomie & physiologie I |
| Communication | Communication technique, rédaction technique |
| Culture générale | Histoire d'Internet |

### 2. 🏛️ Tronc commun (cœur du cursus)

13 cours obligatoires couvrant les fondamentaux de l'informatique de santé :

| # | Thématique | Cours |
| :-- | :-- | :-- |
| 1–3 | Fondamentaux | Introduction à l'informatique de santé, perspective historique, bioéthique |
| 4–6 | Données | Analyse & visualisation en santé, bases de données, entrepôts de données |
| 7–8 | Sécurité & ML | Sécurité & gestion des risques, fouille de données en santé |
| 9–12 | Approfondissement | Analyse & conception de systèmes, science des données de santé, HI-FIVE, ML en santé |
| 13 | Synthèse | Projet final (culminating project) |

### 3. 🎯 Spécialisations (7 concentrations)

L'apprenant choisit **une seule concentration** (3 à 5 cours) :

| Domaine | Axes principaux | Volume |
| :-- | :-- | :-- |
| 💊 Pharmacoinformatique | Découverte, développement, commercialisation de médicaments | 3 cours |
| 🏥 Clinique | Données cliniques, gestion, NLP clinique, qualité | 5 cours |
| 🩺 Médical / Infirmier | **A :** Cancer informatics & reproductibilité · **B :** Informatique infirmière | 3 cours (au choix A ou B) |
| 🧠 Psychoinformatique | Psychologie, neurosciences, données comportementales, génétique | 4 cours |
| 📱 Santé grand public | IHM I & II, télésanté, UX | 5 cours |
| 🌍 Santé publique | Biostatistique, épidémiologie, analyse de données, SIG | 5 cours |
| 🧬 Bioinformatique | Intro + **A :** ADN & génome · **B :** bioinformatique végétale | 3 à 5 cours |

### 4. 🧪 Projets (portfolio)

8 projets guidés à intégrer dans un **portfolio public** (1 à 2 h chacun) :

| Catégorie | Projets |
| :-- | :-- |
| Deep learning | Météo par réseaux de neurones |
| ML no-code (Azure) | Forêts aléatoires, retards de vols |
| Régression | Espérance de vie, coût d'assurance santé |
| Santé / déploiement | Prédiction d'AVC (R), réadmissions (Tidymodels) |
| MLOps | Automatisation R + GitHub Actions |

### 5. 💼 Expérience (couche de sortie)

Stages, bénévolat, ateliers, emplois — valorisés via GitHub, rapports et démos publiques.

---

## 🔄 Flux d'apprentissage type

1. **Valider les prérequis** (stats, Python/R, terminologie médicale).
2. **Suivre le tronc commun** dans l'ordre des 13 cours.
3. **Choisir une spécialité** et la compléter (3 à 5 cours).
4. **Rérealiser les projets** et les publier en ligne.
5. **Accumuler de l'expérience** (stage, bénévolat, ateliers).
6. **Construire sa carrière** : reconversion, master, ou autodidaxie.

---

## 🤝 Structure de contribution

```
feature/ma-contribution  →  commit (feat: …)  →  pull request  →  relecture
```

- Branches : `feature/<nom>` pour chaque ajout.
- Commits conventionnels : `feat:`, `fix:`, `docs:`…
- Toute PR (nouveau cours, correction de lien, nouveau projet) est bienvenue.

---

## 📄 Métadonnées

| Élément | Valeur |
| :-- | :-- |
| Licence | [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) |
| Niveau | Licence (L2 → L3) |
| Référentiel | CAHIIM — Health Informatics Curriculum 2023 |
| Inspiration | [OSSU](https://github.com/ossu) |
| Plateformes | Coursera · edX · Udemy · YouTube |
| Coût | Gratuit |
```

***
