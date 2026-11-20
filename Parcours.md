# Parcours conseillé

Le parcours est organisé par dépendances : comprendre les invariants avant d'ajouter les systèmes distribués ou l'IA.

| Étape | Cours | POC | Compétence à démontrer |
|---|---|---|---|
| 0 | [Fondations](https://github.com/khkk24/ing-nieure_logiciel/wiki/00-Fondations) | Lecture préparatoire | Expliquer invariant, transaction et résultat inconnu |
| 1 | [Concurrence](https://github.com/khkk24/ing-nieure_logiciel/wiki/01-Concurrence) | 01a, 01b | Protéger une ressource rare et détecter une version périmée |
| 2 | [Idempotence](https://github.com/khkk24/ing-nieure_logiciel/wiki/02-Idempotence) | 02a, 02b | Rejouer une demande sans répéter l'effet |
| 3 | [Résilience](https://github.com/khkk24/ing-nieure_logiciel/wiki/03-Resilience) | 03a, 03b | Récupérer après crash et contenir une dépendance défaillante |
| 4 | [Sécurité](https://github.com/khkk24/ing-nieure_logiciel/wiki/05-Securite) | 05a, 05b | Tester les droits sur chaque ressource et organisation |
| 5 | [Fiabilité métier](https://github.com/khkk24/ing-nieure_logiciel/wiki/06-Fiabilite) | 06a, 06b | Reprendre un processus et ses compensations |
| 6 | [Scalabilité](https://github.com/khkk24/ing-nieure_logiciel/wiki/04-Scalabilite) | 04a, 04b | Borner la charge et maîtriser les ressources |
| 7 | [Déploiement](https://github.com/khkk24/ing-nieure_logiciel/wiki/07-Deploiement) | 07a, 07b | Faire coexister deux versions et migrer le schéma |
| 8 | [Synchronisation](https://github.com/khkk24/ing-nieure_logiciel/wiki/08-Synchronisation) | 08a, 08b | Préserver les intentions des appareils hors ligne |
| 9 | [Systèmes distribués](https://github.com/khkk24/ing-nieure_logiciel/wiki/10-Systemes-distribues) | 10a, 10b | Choisir une autorité pendant une partition |
| 10 | [Fiabilité de l'IA](https://github.com/khkk24/ing-nieure_logiciel/wiki/09-Fiabilite-IA) | 09a, 09b | Contrôler les preuves et s'abstenir |

## Routine pour chaque étape

1. Lire la situation métier et dessiner une exécution qui échoue.
2. Écrire la propriété que la solution doit préserver.
3. Exécuter les deux POC et expliquer les observations.
4. Ajouter un cas adverse ou retirer une protection dans une copie de travail.
5. Comparer au moins deux architectures et noter leurs limites.
6. Compléter [le compte rendu](https://github.com/khkk24/ing-nieure_logiciel/wiki/Compte-rendu).

Prévoir une étape par semaine à temps partiel, en adaptant le rythme au niveau. Les extensions d'infrastructure nécessitent plus de temps que les scripts locaux. Les durées détaillées sont indiquées dans chaque cours.

## Trois niveaux de maîtrise

**Comprendre :** expliquer la panne sans nom de produit. **Démontrer :** la reproduire et vérifier la solution. **Transposer :** implémenter l'extension dans une API réelle avec métriques et reprise.

Ne passer à l'étape suivante qu'après avoir expliqué les limites du POC précédent. Terminer avec [le projet final](https://github.com/khkk24/ing-nieure_logiciel/wiki/Projet-final), qui assemble les garanties dans un produit cohérent.

---

[Accueil](https://github.com/khkk24/ing-nieure_logiciel/wiki/Home) · [Parcours](https://github.com/khkk24/ing-nieure_logiciel/wiki/Parcours) · [Source à modifier](https://github.com/khkk24/ing-nieure_logiciel/blob/main/docs/wiki/Parcours.md)
