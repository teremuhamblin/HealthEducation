```text
Section **Arborescence du dépôt** à intégrer dans votre STRUCTURE.md (par exemple juste après « Vue d'ensemble » ou avant « Métadonnées ») :
```

***

## 📂 Arborescence du dépôt

```text
HealthEducation/
│
├── README.md                        # Page principale : présentation, parcours, cours, projets
├── STRUCTURE.md                     # Architecture du cursus et organisation du dépôt
├── LICENSE                          # Licence CC0 1.0 Universal
├── CONTRIBUTING.md                  # Guide de contribution (branches, commits, PR)
├── CODE_OF_CONDUCT.md               # Charte de comportement de la communauté
│
├── docs/                            # Documentation du projet
│   ├── parcours.md                  # Guide détaillé du parcours étape par étape
│   ├── referentiel-cahiim.md        # Correspondance cursus ↔ référentiel CAHIIM 2023
│   └── faq.md                       # Questions fréquentes des apprenants
│
├── prerequisites/                   # 📘 Couche 1 — Prérequis
│   ├── mathematiques.md             # Précalcul, calcul ML, algèbre linéaire
│   ├── programmation.md             # Python, R
│   ├── statistiques.md              # Statistiques
│   ├── terminologie-medical.md      # Terminologie médicale, anatomie & physiologie
│   └── communication.md             # Communication et rédaction technique
│
├── core/                            # 🏛️ Couche 2 — Tronc commun (13 cours)
│   ├── 01-introduction-informatique-sante.md
│   ├── 02-perspective-historique.md
│   ├── 03-bioethique.md
│   ├── 04-analyse-visualisation-sante.md
│   ├── 05-bases-de-donnees.md
│   ├── 06-entrepots-de-donnees.md
│   ├── 07-securite-gestion-risques.md
│   ├── 08-fouille-de-donnees-sante.md
│   ├── 09-analyse-conception-systemes.md
│   ├── 10-science-donnees-sante.md
│   ├── 11-hi-five.md
│   ├── 12-machine-learning-sante.md
│   └── 13-projet-final.md
│
├── specializations/                 # 🎯 Couche 3 — Spécialisations (7 concentrations)
│   ├── pharmacoinformatique/        # 💊 3 cours (découverte → commercialisation)
│   ├── clinique/                    # 🏥 5 cours (données, NLP, qualité)
│   ├── medical-infirmier/           # 🩺 Parcours A (cancer) et B (infirmier)
│   ├── psychoinformatique/          # 🧠 4 cours
│   ├── grand-public/                # 📱 IHM, télésanté, UX
│   ├── sante-publique/              # 🌍 Biostatistique, épidémiologie, SIG
│   └── bioinformatique/             # 🧬 Parcours A (ADN/génome) et B (végétal)
│
├── projects/                        # 🧪 Couche 4 — Projets du portfolio
│   ├── 01-meteo-reseaux-neurones.md
│   ├── 02-forets-aleatoires-azure.md
│   ├── 03-esperance-de-vie.md
│   ├── 04-prediction-avc-r.md
│   ├── 05-tidymodels-readmissions.md
│   ├── 06-cout-assurance-sante.md
│   ├── 07-retards-vols-azure.md
│   └── 08-r-github-actions-mlops.md
│
├── experience/                      # 💼 Couche 5 — Expérience terrain
│   ├── stages.md                    # Retours d'expérience de stages
│   ├── benevolat.md                 # Opportunités et témoignages
│   └── ateliers.md                  # Ateliers et événements communautaires
│
├── templates/                       # Modèles réutilisables
│   ├── cours-template.md            # Gabarit pour ajouter un cours
│   ├── projet-template.md           # Gabarit pour documenter un projet
│   └── specialisation-template.md   # Gabarit pour une nouvelle spécialisation
│
└── .github/                         # Automatisation GitHub
    ├── ISSUE_TEMPLATE/              # Modèles d'issues (cours, lien cassé, idée)
    ├── workflows/                   # CI : vérification des liens, lint Markdown
    └── PULL_REQUEST_TEMPLATE.md     # Gabarit de pull request
```

### Conventions de nommage

| Élément | Convention | Exemple |
| :-- | :-- | :-- |
| Dossiers de spécialisation | kebab-case, nom du domaine | `sante-publique/` |
| Fichiers de cours | numéro d'ordre + kebab-case | `05-bases-de-donnees.md` |
| Fichiers de projets | numéro + thème du projet | `04-prediction-avc-r.md` |
| Templates | suffixe `-template` | `cours-template.md` |
```

***

<!--
Cette arborescence reflète les **5 couches pédagogiques** du cursus (une dossier par couche), ajoute des dossiers `docs/`, `templates/` et `.github/` standards pour un projet open-source professionnel, et inclut un tableau de conventions de nommage pour garantir la cohérence des futures contributions. Adaptez librement les noms de fichiers à ce qui existe déjà dans votre dépôt.
-->
