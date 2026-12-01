# Agents de trading autonomes — d'un hackathon à un système en production

Une plateforme de trading algorithmique complète, conçue, construite et exploitée par un seul
ingénieur : des agents qui tradent 24 h/24, un analyste automatique qui réapprend chaque
semaine, une chaîne de recherche qui rejoue des années de données tick par tick, un bot
Telegram, un tableau de bord web et une chaîne CI/CD qui déploie sur un serveur Linux.

> **Ce dépôt est une vitrine publique.** Le code de production reste privé (il contient la
> stratégie et les réglages). Cette page décrit le système, la démarche et ce qu'elle m'a
> appris ; le notebook [`methodology_showcase.ipynb`](methodology_showcase.ipynb) montre la
> méthode d'évaluation sur des données synthétiques, avec les parties sensibles masquées.
> Je présente volontiers le vrai code en entretien.

---

## Sommaire

1. [En une minute](#en-une-minute)
2. [Le point de départ : la compétition Alpaca](#le-point-de-départ--la-compétition-alpaca)
3. [Pourquoi avoir continué, et pourquoi c'est difficile](#pourquoi-avoir-continué-et-pourquoi-cest-difficile)
4. [La démarche : mesurer avant de croire](#la-démarche--mesurer-avant-de-croire)
5. [Où en est le système aujourd'hui](#où-en-est-le-système-aujourdhui)
6. [Architecture](#architecture)
7. [Exploitation, sécurité et qualité logicielle](#exploitation-sécurité-et-qualité-logicielle)
8. [Ce que la recherche a appris (y compris ce qui a échoué)](#ce-que-la-recherche-a-appris-y-compris-ce-qui-a-échoué)
9. [Ce que montre le notebook](#ce-que-montre-le-notebook)
10. [Compétences mobilisées](#compétences-mobilisées)
11. [La suite](#la-suite)

---

## En une minute

| | |
|---|---|
| **Quoi** | Des agents qui ouvrent, gèrent et ferment des positions seuls, sur des marchés ouverts 24 h/24, avec un budget de risque par position et par jour. |
| **Échelle** | Plusieurs agents en service simultané (un par compte, profils de risque différents), des milliers de positions jouées, environ 1 650 tests automatisés, des dizaines de services planifiés. |
| **Ce qui le distingue** | Aucune règle n'est mise en production parce qu'elle « semble bonne » : chacune est rejouée au tick près, frais compris, hors échantillon, et jugée **jour par jour**. Les idées refusées sont documentées autant que celles retenues. |
| **Garde-fous** | Stops chez le courtier, stop de secours tenu par l'agent, reprise d'état après panne, limites de perte journalière, portefeuilles fictifs avant l'argent réel, validation humaine de tout changement sur un compte réel. |
| **Stack** | Python 3.13, pandas/NumPy, LightGBM/scikit-learn, MetaTrader 5, FastAPI, React, PostgreSQL, Docker, systemd, GitHub Actions, API Telegram. |

---

## Le point de départ : la compétition Alpaca

Le projet est né lors de l'**Alpaca AI Trading Agents Hackathon** (lablab.ai × Alpaca).
L'objectif : construire un agent capable de trader seul, en compte simulé (*paper trading*).

J'y ai construit un agent d'**options** appliquant la stratégie dite de la « roue » (vente de
puts couverts puis de calls couverts) sur une sélection d'actions liquides, avec :

- une **sélection déterministe** des contrats (delta cible, fenêtre d'échéance, liquidité) ;
- un **garde-fou de risque** écrit en Python pur, sans IA : taille de position, exposition par
  sous-jacent, coupe-circuits sur pertes journalières, hebdomadaires et totales ;
- un **moteur de backtest** (Black-Scholes et volatilité réalisée, faute d'historique d'options) ;
- un **tableau de bord** React de suivi en temps réel ;
- trois modes de lancement : simulation, réel avec confirmation manuelle, réel autonome.

C'était aussi un point de départ personnel : je suis ingénieur, **sans formation en finance**.
Le hackathon m'a donné le terrain ; tout le reste a été appris en construisant.

## Pourquoi avoir continué, et pourquoi c'est difficile

Après le hackathon, une évidence : sur les actions, on obtient quelques transactions par
semaine. Pour savoir si une règle marche vraiment, il faut **des centaines d'observations** —
des mois d'attente par question.

J'ai donc déplacé le projet vers des **marchés ouverts 24 h/24, 7 j/7** sur MetaTrader 5.
Beaucoup plus de positions par jour signifie un retour statistique en jours plutôt qu'en mois.

La difficulté de fond est connue de tous ceux qui ont essayé : **sur un marché, le bruit
ressemble à un signal**. Une règle peut gagner trois semaines de suite par pur hasard. Un
backtest flatteur peut cacher une fuite d'information d'une minute. Une moyenne positive peut
masquer des journées entières de pertes. Tout le projet est organisé pour **ne pas se mentir**.

## La démarche : mesurer avant de croire

C'est le cœur du projet, et ce que je voudrais qu'on retienne.

### 1. Tout mesurer dans la même unité : le R

Chaque position est mesurée en **R**, c'est-à-dire en multiples du risque initial (la distance
au stop). Une position qui gagne 2 R a rapporté deux fois ce qu'elle risquait. Cela permet de
comparer des règles de sortie **sur exactement les mêmes entrées**, quel que soit l'instrument
ou la taille.

### 2. Rejouer au tick près, frais compris

Les règles sont rejouées sur l'historique **tick par tick** (et minute par minute pour les
contrôles quotidiens), avec **l'écart réel du courtier** payé à chaque sortie. Un rejeu qui
oublie l'écart peut transformer une perte en gain : c'est arrivé, c'est corrigé, et la
correction est testée.

### 3. Juger en jours, pas en moyenne

L'objectif est un revenu **quotidien**. Une règle est donc jugée sur la distribution de ses
journées :

- part de **jours gagnants** ;
- **jour médian** ;
- **pire jour** et nombre de jours sous −5 % ;
- nombre de positions perdantes par jour.

Une moyenne flatteuse portée par deux journées exceptionnelles ne suffit jamais.

### 4. Hors échantillon, en marche avant, contre un placebo

- Les paramètres sont appris sur une période et **testés sur la suivante**, jamais sur la même.
- Les modèles sont **réentraînés en continu** (marche avant / *walk-forward*), comme ils le
  seraient en production.
- Chaque règle affronte un **placebo** (mêmes entrées, sens tirés au hasard) : si elle ne s'en
  distingue pas, c'est du bruit.
- Les règles sont jugées dans **les conditions du moment** (l'année en cours, le régime de
  marché actuel), pas sur une moyenne de plusieurs années qui ne ressemblent plus au présent.

### 5. Règle simple d'abord, modèle ensuite

Pour chaque question, je teste d'abord une **règle déterministe** (un calcul explicable), puis
un **modèle appris** sur les mêmes données. Le modèle n'est retenu que s'il bat la règle.
Beaucoup de modèles séduisants n'y parviennent pas.

### 6. Fictif d'abord, réel ensuite, humain toujours

Une nouvelle idée tourne d'abord en **portefeuille fictif** sur les prix en direct. Elle ne passe
sur un compte qu'après avoir fait ses preuves, et **jamais sur un compte réel sans validation
humaine**.

### 7. Documenter les échecs

Chaque mesure est un résultat, même quand l'idée échoue : on sait alors ce qu'il ne faut plus
chercher. Les études refusées sont conservées avec leur protocole et leurs chiffres.

## Où en est le système aujourd'hui

### Les agents de trading

Le même moteur tourne sous forme de plusieurs services indépendants, **un par compte**, chacun
avec son profil de risque (prudent, agressif) et ses réglages propres. Chaque agent :

- **entre** sur la structure du marché (zones d'ordres, déséquilibres de prix), confirmée sur
  plusieurs unités de temps, et filtrée par des « votes » de régime appris par instrument ;
- **dose sa mise** selon un score de conformité (accord entre plusieurs horizons de temps,
  l'élan et les votes), sous un budget de risque par position et par jour ;
- **gère activement** chaque position : mise au point mort, sortie partielle d'une fraction de
  la position, verrouillage progressif du gain par paliers, stops suiveurs, renforts
  (pyramide) **financés uniquement par le gain déjà verrouillé**, et un suiveur sur le gain
  total de la journée qui ferme tout en cas de recul ;
- **accepte l'intervention humaine** : l'opérateur peut couper une partie d'une position à la
  main ; l'agent le détecte via l'historique du courtier et continue de gérer le reste ;
- **résiste aux pannes** : les stops sont posés chez le courtier ; si le courtier refuse un
  niveau, un stop de secours est tenu en mémoire et exécuté par l'agent ; au redémarrage,
  l'agent réconcilie son état avec les positions réellement ouvertes ;
- relit ses réglages **à chaud** depuis un fichier par compte : changer un paramètre ne demande
  jamais de redémarrage.

### L'analyste automatique (MLOps)

Un processus qui tourne sans l'opérateur :

- **réapprend chaque semaine** le comité de sortie et les filtres d'entrée (mesuré : le rythme
  hebdomadaire bat le rythme mensuel) ;
- surveille la **dérive** des données (indice PSI, qualité réelle des décisions) et réévalue
  les modèles en marche avant ;
- **propose** ses changements dans Telegram, avec la preuve et le seuil franchi ; l'opérateur
  répond OK ou Non. Les propositions acceptées sont tracées et versionnées.

### La revue du matin

Chaque matin, un programme relit toutes les positions fermées la veille, récupère le prix
minute par minute et **rejoue chaque position avec plusieurs règles de sortie**. Il signale les
erreurs (gain rendu, perte prise contre toutes les tendances, stop refusé par le courtier, mise
anormalement faible) et publie un rapport dans Telegram : ce qui a été fait, et ce qui aurait
été mieux.

### La recherche

- plusieurs années de données tick par tick, étiquetées, avec contrôles hors échantillon ;
- des modèles plus lourds entraînés sur Colab, toujours comparés à une règle simple ;
- des études systématiques : sorties, mises, filtres d'entrée, renforts, horaires, régimes ;
- une **V2** en cours : la même méthode appliquée à des marchés réels (devises, crypto, or),
  avec des règles réapprises pour chaque marché, en fictif d'abord.

### Les outils d'exploitation

- **Bot Telegram** : signaux, bilans quotidiens, propositions de l'analyste avec boutons
  OK / Non, bilans à la demande, alertes de déploiement.
- **Tableau de bord web** (FastAPI + React) : comptes, pilotage en direct (plafonds de risque,
  arrêt d'urgence unique), portefeuilles fictifs, santé du système, activité de l'analyste.

## Architecture

```mermaid
flowchart LR
    M[(Données de marché<br/>ticks · bougies minute)] --> A
    subgraph Live["En direct — un service par compte"]
        A[Agent de trading<br/>entrées · mise · sorties] <--> B[Courtier / MT5]
    end
    A --> J[(Journal de décisions<br/>PostgreSQL)]
    J --> N[Analyste automatique<br/>réapprentissage hebdo · dérive]
    J --> R[Revue du matin<br/>rejoue la veille]
    N -->|proposition + preuve| T[Bot Telegram]
    R --> T
    T -->|validation de l'opérateur| A
    J --> D[Tableau de bord web]
    S[Recherche<br/>rejeux au tick · marche avant] -->|règles validées| N
    F[Portefeuilles fictifs] -->|preuves sur prix réels| N
```

**Le principe directeur :** les agents décident vite et seuls, dans des limites strictes ; tout
ce qui change leurs règles passe par la mesure, puis par un humain.

## Exploitation, sécurité et qualité logicielle

| Domaine | Mise en œuvre |
|---|---|
| **Infrastructure** | Serveur Linux (VPS), MetaTrader 5 sous Wine, un service systemd par compte, minuteurs systemd pour les tâches planifiées (analyste, revue du matin, chaînes de réapprentissage). |
| **Données** | PostgreSQL avec sauvegardes horaires ; journal de décisions ligne par ligne (JSONL) pour chaque compte. |
| **Conteneurisation** | Image Docker aux dépendances figées, utilisateur non privilégié. |
| **CI/CD** | GitHub Actions : environ 1 650 tests sur Windows et Linux, analyse statique (ruff), job de sécurité qui échoue si un secret ou un fichier sensible est versionné, puis promotion et déploiement : tests sur le serveur, comparaison des échecs avant/après, retour arrière automatique si un nouveau test échoue, redémarrage service par service, contrôle de reprise, rapport Telegram. |
| **Secrets** | Jamais dans le dépôt : uniquement sur le serveur, avec des droits restreints. Vérifié par la CI. |
| **Fiabilité** | Un test pour chaque incident de production (stop rabaissé par erreur, fermeture partielle mal interprétée, état perdu au redémarrage…). Liste de contrôle à chaque déploiement : la règle se déclenche-t-elle vraiment sur les positions visées ? Les événements sont recomptés le lendemain. |
| **Code** | Modules courts découpés par responsabilité ; réglages relus à chaud ; chaque règle documentée avec la mesure qui l'a justifiée. |

## Ce que la recherche a appris (y compris ce qui a échoué)

Quelques enseignements, volontairement sans chiffres de stratégie :

- **Les sorties façonnent les résultats, mais ne créent pas d'avantage.** Mieux gérer une
  position change la forme de la distribution (plus de petits gains, moins de grosses pertes),
  pas l'espérance. L'avantage se joue à l'entrée et dans la mise.
- **Un rejeu doit coller à la réalité, sinon il ment.** Oublier l'écart du courtier, une minute
  d'avance dans une variable ou une règle de garde du courtier a suffi, à plusieurs reprises, à
  **inverser le signe** d'un résultat. Chaque correction est maintenant un test.
- **Le passé lointain ne prévoit pas le présent.** Des règles brillantes sur une année
  s'effondrent sur la suivante ; les régimes de marché durent souvent quelques jours. D'où le
  réapprentissage hebdomadaire et le jugement sur la période en cours.
- **Une écriture qui a lieu ne prouve pas que son contenu est juste.** Plusieurs pannes avaient
  la même forme : un fichier, un stop ou un journal bien écrit… avec une valeur fausse. On
  vérifie ce qui est reçu, pas seulement que l'envoi a eu lieu.
- **L'humain apporte encore quelque chose.** En rejouant les coupes manuelles de l'opérateur
  face aux règles automatiques, on mesure où le jugement humain bat la règle — et on s'en sert
  pour construire la règle suivante.
- **Beaucoup d'idées ne passent pas.** Filtres d'entrée, mises modulées, sorties anticipées,
  détecteurs de régime : la majorité a été testée et refusée. C'est le fonctionnement normal
  d'une démarche honnête.

## Ce que montre le notebook

[`methodology_showcase.ipynb`](methodology_showcase.ipynb) (en anglais) tourne sur un marché
**synthétique** généré dans le notebook, et parcourt la boucle d'évaluation appliquée à chaque
règle :

1. positions mesurées **en R**, et plusieurs politiques de sortie comparées **sur les mêmes
   entrées** (stop/objectif fixes, point mort, verrouillage par paliers) ;
2. jugement d'une règle **en jours** : jours gagnants, jour médian, pire jour, pertes par jour ;
3. **test placebo** contre des sens tirés au hasard, avec la leçon qui va avec : une seule
   « significativité » ne suffit jamais ;
4. **réapprentissage en marche avant**, semaine après semaine.

Sont masqués : la logique d'entrée (remplacée par un tirage aléatoire), les réglages de
production, les modèles appris, les instruments et les comptes. La conclusion du notebook est
honnête : sur un marché sans avantage, aucune sortie ne crée d'avantage — c'est précisément
pourquoi le vrai travail se fait du côté des entrées et de la rigueur de mesure.

```bash
pip install -r requirements.txt
jupyter notebook methodology_showcase.ipynb
```

## Compétences mobilisées

- **Ingénierie logicielle** : architecture modulaire, tests systématiques, gestion d'état et
  reprise après panne, intégration d'une API de courtier, réglages à chaud.
- **Data science et apprentissage automatique** : étiquetage de données de marché, gradient
  boosting, validation hors échantillon et en marche avant, détection de dérive, tests placebo.
- **MLOps** : réapprentissage planifié, versionnage des modèles, promotion conditionnée par la
  mesure, validation humaine dans la boucle.
- **DevOps** : Linux, systemd, Docker, PostgreSQL, CI/CD GitHub Actions, déploiement avec
  retour arrière automatique, supervision et alertes.
- **Produit** : bot Telegram, tableau de bord web, rapports quotidiens lisibles par un
  non-spécialiste.
- **Méthode** : formuler une hypothèse, la mesurer, accepter le résultat — surtout quand il
  contredit l'intuition.

## La suite

- étendre la méthode aux marchés réels (V2), un marché à la fois, en fictif d'abord ;
- construire un modèle qui apprend des interventions humaines (quand couper, quand laisser
  courir) ;
- à plus long terme : passer d'un robot personnel à une communauté, puis à une plateforme.

---

## Avertissement

Projet personnel d'ingénierie et de recherche — pas un conseil en investissement. Le trading de
produits à effet de levier comporte un risque élevé de perte ; des résultats simulés ne
garantissent pas les résultats futurs.
