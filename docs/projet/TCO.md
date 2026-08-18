# Étude d’opportunité et de faisabilité technique

## Comparatif TCO et préconisation de solution

**Projet :** Streaming Lab  
**Formation :** Ynov Campus B3 INFRA  
**Version :** 1.0  
**Date :** Juillet 2026  
**Périmètre :** Infrastructure de streaming multimédia sur 3 ans

## 1. Contexte et besoin

Le projet Streaming Lab nécessite la mise en place d’une infrastructure permettant d’héberger et d’exploiter une plateforme de streaming multimédia.

L’objectif est de sélectionner une solution adaptée aux besoins techniques et fonctionnels du projet tout en maîtrisant les coûts et les contraintes d’exploitation.

Le serveur Dell T140 étant fourni par l’établissement, aucun investissement matériel supplémentaire n’est nécessaire pour le scénario On-Premise.

Les principaux besoins identifiés sont :

- héberger les différents services de la plateforme ;
- assurer la maîtrise et la protection des données ;
- permettre l’administration de l’infrastructure par l’équipe ;
- disposer de fonctions de virtualisation, de supervision, de gestion des identités et de stockage ;
- limiter les coûts récurrents ;
- conserver une architecture exploitable avec les ressources disponibles ;
- prendre en compte la sécurité, la disponibilité et l’évolutivité de la solution.

Trois scénarios ont été étudiés afin d’évaluer leur opportunité et leur faisabilité : une infrastructure On-Premise, une infrastructure hébergée sur AWS et une architecture reposant principalement sur des services SaaS.

## 2. Comparaison économique des scénarios

| Critère | On-Premise | AWS | SaaS |
| --- | --- | --- | --- |
| Infrastructure | Dell T140 + Proxmox | EC2 + RDS + S3 | Services SaaS |
| Logiciels principaux | Solutions open source | Services managés AWS | Abonnements tiers |
| CAPEX | 0 €, matériel fourni | 0 € | 0 € |
| OPEX estimé par an | Environ 96 € | Environ 2 400 € | Environ 1 100 € |
| TCO estimé sur 3 ans | Environ 290 € | Environ 7 200 € | Environ 3 300 € |
| Modèle économique | Coûts d’exploitation limités | Paiement à l’usage | Abonnements récurrents |

### Hypothèses de calcul

Pour le scénario On-Premise, le coût estimé comprend principalement l’électricité, environ 84 € par an, ainsi que le nom de domaine, environ 12 € par an.

Le scénario AWS prend en compte les principaux services nécessaires à l’architecture, notamment EC2, RDS, S3 et l’équilibrage de charge.

Le scénario SaaS repose sur plusieurs services tiers nécessaires pour couvrir les fonctions d’hébergement, d’authentification, de monitoring et de sauvegarde.

Les montants constituent des estimations adaptées au dimensionnement du projet et permettent de comparer les ordres de grandeur des différents scénarios.

## 3. Analyse qualité, coût et faisabilité

| Critère | On-Premise | AWS | SaaS |
| --- | --- | --- | --- |
| Coût sur 3 ans | Environ 290 € | Environ 7 200 € | Environ 3 300 € |
| Adéquation au budget | Très favorable | Peu favorable | Moyenne |
| Maîtrise des données | Forte, hébergement local | Dépendance au fournisseur Cloud | Données hébergées par plusieurs tiers |
| Administration | Maîtrisée directement par l’équipe | Administration Cloud nécessaire | Administration technique limitée |
| Conformité et maîtrise des données | Forte maîtrise de la localisation et des accès | Paramétrage et gouvernance à prendre en compte | Dépend des fournisseurs utilisés |
| Scalabilité | Limitée par les ressources physiques | Forte | Forte |
| Disponibilité | Dépend de l’infrastructure locale | Services avec mécanismes de haute disponibilité | Dépend des SLA fournisseurs |
| Mise en œuvre | Nécessite installation et configuration | Nécessite conception et configuration Cloud | Mise en service généralement rapide |
| Exploitation | Assurée par l’équipe | Partiellement déléguée au fournisseur | Majoritairement déléguée |
| Dépendance fournisseur | Faible | Forte dépendance AWS | Forte dépendance aux services tiers |
| Adéquation pédagogique et technique | Forte | Moyenne | Faible |

## 4. Étude de faisabilité

### Scénario On-Premise

Le scénario On-Premise est techniquement réalisable avec les ressources déjà disponibles. Le serveur Dell T140 permet d’héberger l’environnement Proxmox ainsi que les machines virtuelles et les services nécessaires au projet.

Cette solution permet également d’utiliser les technologies prévues dans l’architecture, notamment Docker, FortiGate, Keycloak, Prometheus, Grafana et Loki.

La principale limite identifiée concerne l’architecture mono-serveur, qui constitue un point de défaillance unique et limite la capacité d’évolution matérielle.

### Scénario AWS

Le scénario AWS est techniquement réalisable et présente une meilleure capacité de montée en charge. Il permet également de bénéficier de plusieurs services managés.

Cependant, son coût récurrent est nettement supérieur au scénario On-Premise pour le dimensionnement actuel du projet. Il introduit également une dépendance plus importante vis-à-vis d’un fournisseur Cloud.

### Scénario SaaS

Le scénario SaaS permet une mise en œuvre rapide et réduit certaines tâches d’administration.

En revanche, il multiplie les services tiers et les abonnements nécessaires. Il offre également moins de maîtrise directe sur l’infrastructure et les données et répond moins bien aux objectifs techniques du projet.

## 5. Synthèse de l’étude

| Critère de décision | Solution la plus adaptée |
| --- | --- |
| Maîtrise des coûts | On-Premise |
| Maîtrise des données | On-Premise |
| Administration et contrôle technique | On-Premise |
| Scalabilité | AWS |
| Rapidité de mise en œuvre | SaaS |
| Faible dépendance fournisseur | On-Premise |
| Adéquation aux ressources disponibles | On-Premise |
| Adéquation globale au besoin du projet | On-Premise |

## 6. Préconisation

Au regard de l’étude d’opportunité, de faisabilité et du rapport qualité/prix, la solution **On-Premise basée sur le serveur Dell T140 et Proxmox** est retenue pour le Streaming Lab.

Ce choix ne repose pas uniquement sur le coût. Il présente le meilleur compromis pour le contexte du projet entre :

- les fonctionnalités nécessaires ;
- les ressources techniques disponibles ;
- la maîtrise des données ;
- les coûts d’exploitation ;
- la maîtrise de l’infrastructure par l’équipe ;
- la limitation de la dépendance à des fournisseurs externes.

Le TCO estimé sur trois ans est d’environ **290 €**, contre environ **7 200 € pour AWS** et **3 300 € pour le scénario SaaS**.

La principale limite de la solution retenue est l’utilisation d’un serveur physique unique, qui constitue un point de défaillance et limite la scalabilité.

Dans un contexte de production avec des exigences plus fortes de disponibilité ou de montée en charge, une architecture hybride ou Cloud pourrait être étudiée. Pour le périmètre, le budget et les objectifs actuels du Streaming Lab, la solution On-Premise présente cependant le **meilleur rapport entre qualité de service, coût et faisabilité technique**.
