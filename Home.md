# Ingénierie logicielle — dix défis, vingt expériences

Bienvenue dans le parcours **ing-nieure_logiciel** : apprendre à construire des applications qui restent correctes face aux accès concurrents, aux pannes, à la charge et aux réponses incertaines d'une IA.

**Commencer : [itinéraire conseillé](https://github.com/khkk24/ing-nieure_logiciel/wiki/Parcours) → [les fondations](https://github.com/khkk24/ing-nieure_logiciel/wiki/00-Fondations) → [le dernier billet](https://github.com/khkk24/ing-nieure_logiciel/wiki/01-Concurrence).**

## Trois projets fil rouge

| Projet | Ce que tu apprendras |
|---|---|
| Billetterie et boutique | Concurrence, idempotence, transactions, sagas, montée en charge |
| Application de terrain | Autorisations, synchronisation hors ligne, conflits, déploiements |
| Assistant documentaire | Sources vérifiées, preuves par affirmation, abstention, évaluation |

## Explorer le wiki

- [Parcours progressif et exercices](https://github.com/khkk24/ing-nieure_logiciel/wiki/Parcours)
- [Catalogue des 20 POC et commandes](https://github.com/khkk24/ing-nieure_logiciel/wiki/Index-POC)
- [Architecture : serveurs, bases et outils](https://github.com/khkk24/ing-nieure_logiciel/wiki/Architecture)
- [Ateliers PostgreSQL et Kubernetes](https://github.com/khkk24/ing-nieure_logiciel/wiki/Ateliers)
- [Projet final et critères de réussite](https://github.com/khkk24/ing-nieure_logiciel/wiki/Projet-final)
- [Glossaire](https://github.com/khkk24/ing-nieure_logiciel/wiki/Glossaire), [sources officielles](https://github.com/khkk24/ing-nieure_logiciel/wiki/Sources) et [validation](https://github.com/khkk24/ing-nieure_logiciel/wiki/Validation)

## Première expérience

Installer Python 3.11 ou ultérieur, récupérer le dépôt puis lancer :

```bash
git clone https://github.com/khkk24/ing-nieure_logiciel.git
cd ing-nieure_logiciel
python3 -m pocs.run 01a
python3 -m unittest discover -s tests -v
```

Aucune dépendance externe pour les POC. Le premier résultat doit montrer une seule vente pour 24 acheteurs concurrents. Chaque cours explique le résultat, les limites et l'extension vers une infrastructure réelle.

## Bien lire les résultats

Un POC local valide un mécanisme dans un périmètre précis. Certaines expériences sont des modèles déterministes ; l'assistant juridique emploie des données fictives. Consulter les limites du cours et les résultats de CI avant de conclure qu'une architecture est prête pour la production.

Les fichiers des cours sont la référence. Les pages sont générées à partir de ceux-ci : [entretenir le wiki](https://github.com/khkk24/ing-nieure_logiciel/wiki/Maintenance).

---

[Accueil](https://github.com/khkk24/ing-nieure_logiciel/wiki/Home) · [Parcours](https://github.com/khkk24/ing-nieure_logiciel/wiki/Parcours) · [Source à modifier](https://github.com/khkk24/ing-nieure_logiciel/blob/main/docs/wiki/Home.md)
