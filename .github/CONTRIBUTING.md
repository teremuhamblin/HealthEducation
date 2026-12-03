Redige le guide de contribution CONTRIBUTING.md

Voici un **CONTRIBUTING.md** professionnel, cohérent avec votre README et la STRUCTURE.md définie précédemment :

***

```markdown
<div align="center">

# 🤝 Guide de contribution — HealthEducation

**Merci de contribuer à la formation gratuite en informatique de santé !**

![PRs bienvenues](https://img.shields.io/badge/PRs-bienvenues-CA66C2?style=for-the-badge)

</div>

---

## 📋 Table des matières

- [Code de conduite](#-code-de-conduite)
- [Types de contributions](#-types-de-contributions)
- [Avant de commencer](#-avant-de-commencer)
- [Processus de contribution](#-processus-de-contribution)
- [Conventions de nommage](#-conventions-de-nommage)
- [Messages de commit](#-messages-de-commit)
- [Critères de relecture](#-critères-de-relecture)

---

## 💜 Code de conduite

En participant à ce projet, vous acceptez de respecter notre
[Code de conduite](CODE_OF_CONDUCT.md). Soyez bienveillant, respectueux
et constructif dans vos échanges.

---

## 🧩 Types de contributions

| Type | Description | Difficulté |
| :-- | :-- | :-- |
| 🔗 Correction de lien | Un cours a changé d'URL ou n'est plus disponible | 🟢 Facile |
| ✏️ Amélioration du contenu | Clarifier une description, corriger une faute | 🟢 Facile |
| ➕ Ajout d'un cours | Proposer un cours gratuit pertinent pour une couche du cursus | 🟡 Moyen |
| 🧪 Nouveau projet | Ajouter un projet guidé au portfolio | 🟡 Moyen |
| 🎯 Nouvelle spécialisation | Proposer une concentration inédite (avec 3 à 5 cours) | 🔴 Avancé |
| 🌍 Traduction | Traduire le cursus dans une autre langue | 🔴 Avancé |

---

## 🔍 Avant de commencer

1. **Vérifiez les issues existantes** : votre contribution est peut-être
   déjà en cours de traitement.
2. **Ouvrez une issue** pour les changements majeurs (nouvelle
   spécialisation, restructuration) afin d'en discuter avant de travailler.
3. Les cours proposés doivent être :
   - **Gratuits** (ou avec accès gratuit auditable) ;
   - Issus de **plateformes reconnues** (Coursera, edX, Udemy, YouTube…) ;
   - **Alignés sur le référentiel CAHIIM 2023** ;
   - En français ou en anglais avec sous-titres.

---

## 🛠️ Processus de contribution

### 1. Forkez et clonez le dépôt

```bash
git clone [https://github.com/](https://github.com/)<votre-pseudo>/HealthEducation.git
cd HealthEducation
```

### 2. Créez une branche

```bash
git checkout -b feature/ma-contribution
```

Préfixes recommandés :

| Préfixe | Usage |
| :-- | :-- |
| `feature/` | Nouveau cours, projet ou spécialisation |
| `fix/` | Correction de lien, de faute, d'erreur |
| `docs/` | Documentation (README, STRUCTURE, CONTRIBUTING) |
| `translation/` | Traduction |

### 3. Effectuez vos modifications

- Respectez l'arborescence décrite dans [STRUCTURE.md](STRUCTURE.md).
- Utilisez les gabarits du dossier `templates/` :
  - `cours-template.md` pour un nouveau cours ;
  - `projet-template.md` pour un nouveau projet ;
  - `specialisation-template.md` pour une nouvelle spécialisation.
- Placez chaque fichier au bon endroit (`core/`, `specializations/`,
  `projects/`, `prerequisites/`).

### 4. Committez

```bash
git commit -m "feat: ajoute un cours d'épidémiologie avancée"
```

### 5. Poussez et ouvrez une pull request

```bash
git push origin feature/ma-contribution
```

Ouvrez ensuite une PR depuis l'interface GitHub en remplissant le gabarit
fourni (`.github/PULL_REQUEST_TEMPLATE.md`).

---

## 📏 Conventions de nommage

| Élément | Convention | Exemple |
| :-- | :-- | :-- |
| Branches | `prefix/description-en-kebab-case` | `feature/cours-epidemiologie` |
| Dossiers | kebab-case | `sante-publique/` |
| Fichiers de cours | numéro + kebab-case | `05-bases-de-donnees.md` |
| Fichiers de projets | numéro + thème | `04-prediction-avc-r.md` |

---

## 💬 Messages de commit

Nous suivons les [Conventional Commits](https://www.conventionalcommits.org/fr/) :

| Type | Usage | Exemple |
| :-- | :-- | :-- |
| `feat:` | Ajout de contenu (cours, projet, spécialisation) | `feat: ajoute le cours NLP clinique` |
| `fix:` | Correction (lien cassé, faute) | `fix: corrige le lien du cours de bioéthique` |
| `docs:` | Documentation | `docs: met à jour STRUCTURE.md` |
| `refactor:` | Réorganisation sans changement de contenu | `refactor: regroupe les cours du tronc commun` |
| `chore:` | Maintenance (CI, dépendances) | `chore: ajoute un workflow de vérification des liens` |

---

## ✅ Critères de relecture

Votre pull request sera relue rapidement. Pour accélérer la validation,
vérifiez que :

- [ ] Le fichier est placé dans le bon dossier selon STRUCTURE.md ;
- [ ] Le gabarit correspondant (`templates/`) a été utilisé ;
- [ ] Tous les liens sont fonctionnels et pointent vers du contenu gratuit ;
- [ ] Le cours est pertinent pour le référentiel CAHIIM ;
- [ ] Les conventions de nommage et de commit sont respectées ;
- [ ] La CI (vérification des liens, lint Markdown) passe sans erreur.

Un mainteneur peut demander des ajustements — c'est normal et cela
permet de garder un cursus de qualité. Une fois validée, votre
contribution sera fusionnée. **Merci ! 🎉**

---

## 📄 Licence

En contribuant, vous acceptez que vos contributions soient publiées sous
la licence [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

<div align="center">

⭐ **Toute contribution, même minuscule, fait grandir le projet.**

</div>
```

***

```text
Ce guide reprend et étend le processus de contribution de votre README (branches `feature/`, commits conventionnels, pull requests relues rapidement), le relie à l'arborescence et aux gabarits de la STRUCTURE.md, et ajoute des critères de relecture concrets avec une checklist. Les types de contributions sont classés par difficulté pour encourager les premières contributions faciles.
```
