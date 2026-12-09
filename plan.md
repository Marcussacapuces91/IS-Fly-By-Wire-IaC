Pour une publication de niveau Master 2 / Mastère spécialisé / article de recherche appliquée, je pense qu'il faut dépasser la simple analogie entre asservissement, Fly-By-Wire et IaC pour construire une théorie opératoire du pilotage des systèmes d'information.

L'objectif n'est plus seulement de dire que « l'IaC ressemble à une boucle d'asservissement », mais de démontrer que :

le système d'information moderne peut être considéré comme un système cybernétique piloté par un modèle déclaratif dont l'Infrastructure as Code constitue la représentation numérique de référence.

Cette formulation ouvre la voie à une réflexion scientifique sur la gouvernance, la sécurité, la résilience et l'automatisation des infrastructures numériques.

Proposition d'introduction
Introduction

La transformation numérique des organisations s'accompagne d'une augmentation continue de la complexité des systèmes d'information. L'adoption des infrastructures cloud, des architectures distribuées, de la conteneurisation et des chaînes de déploiement automatisées conduit à l'exploitation de systèmes composés de milliers de ressources techniques dont les états évoluent de manière permanente.

Dans ce contexte, les approches traditionnelles d'administration reposant sur des interventions humaines directes montrent progressivement leurs limites. Les opérations manuelles introduisent des risques de dérive, des incohérences de configuration et une dépendance croissante à l'expertise individuelle des opérateurs. À mesure que les infrastructures gagnent en taille et en dynamique, la capacité à garantir la cohérence entre l'état attendu et l'état réel du système devient un enjeu majeur de gouvernance.

L'émergence des pratiques Infrastructure as Code (IaC) constitue une rupture importante dans l'ingénierie des systèmes d'information. Désormais, l'infrastructure n'est plus uniquement un ensemble de ressources matérielles et logicielles déployées ; elle devient également une représentation déclarative versionnée décrivant explicitement l'état cible du système. Le code ne constitue plus seulement un moyen d'automatisation : il devient un modèle numérique du système d'information.

Cette évolution présente de fortes similitudes avec deux domaines scientifiques établis. La théorie de l'asservissement étudie la manière dont un système peut converger automatiquement vers un état souhaité grâce à une boucle de rétroaction continue. Les systèmes aéronautiques Fly-By-Wire reposent quant à eux sur une représentation numérique permanente de l'aéronef permettant aux pilotes d'agir sur un modèle plutôt que directement sur les actionneurs physiques, tout en garantissant le respect des limites de sécurité définies par le domaine de vol.

À partir de ces constats, ce travail introduit le concept de IS-Fly-By-Wire (Information System Fly-By-Wire). Celui-ci désigne un modèle de gouvernance dans lequel le système d'information est piloté à travers une représentation numérique déclarative constituée par les artefacts Infrastructure as Code. Les opérateurs n'agissent plus directement sur les composants techniques mais sur le modèle décrivant leur état attendu. Une boucle de contrôle compare en permanence l'état observé du système avec ce modèle de référence et applique, lorsque nécessaire, les corrections permettant de réduire les écarts constatés.

L'originalité de cette approche réside dans l'introduction d'un concept analogue au domaine de vol aéronautique : le domaine de vol numérique du système d'information. Celui-ci définit l'ensemble des états admissibles du système, établis à partir de contraintes de sécurité, de disponibilité, de conformité réglementaire et d'exigences opérationnelles. Les mécanismes de contrôle ne cherchent alors plus uniquement à maintenir la conformité technique, mais également à empêcher toute évolution conduisant le système en dehors de son espace de fonctionnement autorisé.

L'objectif de cette étude est de proposer un cadre conceptuel unifié permettant d'analyser les pratiques Infrastructure as Code, GitOps, Policy as Code et Compliance as Code au travers des modèles issus de la théorie du contrôle. Cette formalisation vise à fournir des fondements théoriques à l'automatisation des opérations informatiques tout en ouvrant la voie à des systèmes d'information auto-régulés, résilients et gouvernés par le code.

Proposition de problématique

Une problématique universitaire pourrait être formulée ainsi :

Dans quelle mesure les concepts issus de la théorie de l'asservissement et des systèmes Fly-By-Wire permettent-ils de modéliser, gouverner et automatiser les systèmes d'information modernes pilotés par Infrastructure as Code ?

Ou, plus ambitieusement :

Comment construire un modèle de contrôle fermé permettant de garantir la convergence permanente d'un système d'information vers un état cible défini par le code tout en respectant des contraintes de sécurité et de conformité ?

Proposition de plan détaillé
Chapitre 1 – Introduction générale
1.1 Contexte
1.2 Évolution des modes d'exploitation des SI
1.3 Problématique
1.4 Hypothèses de recherche
1.5 Méthodologie
1.6 Contributions
Chapitre 2 – Fondements théoriques
2.1 Théorie générale des systèmes
Ludwig von Bertalanffy
systèmes ouverts
systèmes complexes
2.2 Cybernétique et théorie du contrôle
Wiener
rétroaction
régulation
stabilité
2.3 Théorie de l'asservissement
consigne
erreur
perturbation
correcteur
convergence
2.4 Fly-By-Wire aéronautique
contrôle indirect
modèle numérique
lois de pilotage
domaine de vol
Chapitre 3 – État de l'art des infrastructures pilotées par le code
3.1 Infrastructure as Code
Terraform
CloudFormation
Pulumi
3.2 Configuration as Code
Ansible
Puppet
Chef
3.3 GitOps
FluxCD
ArgoCD
Réconciliation permanente
3.4 Policy as Code
Open Policy Agent
Kyverno
3.5 Compliance as Code
SCAP
OpenSCAP
Chapitre 4 – Modèle conceptuel IS-Fly-By-Wire

Le cœur du mémoire.

4.1 Principes généraux

Définition du modèle.

4.2 Modèle théorique du SI

Le code comme représentation numérique.

4.3 Le SI réel

L'infrastructure en production.

4.4 Le mécanisme d'observation

CMDB, inventaires, agents, discovery.

4.5 Le comparateur

Calcul des écarts.

4.6 Le contrôleur

Décision corrective.

4.7 Les actionneurs

Outils IaC et orchestrateurs.

Chapitre 5 – Domaine de vol du système d'information

Probablement votre contribution la plus originale.

5.1 Définition du domaine de vol numérique
5.2 États autorisés et interdits
5.3 Traduction en politiques techniques
5.4 Intégration des exigences de sécurité
ISO 27001
NIS2
DORA
5.5 Mécanismes de protection

Comme les protections Airbus :

protection de ressource ;
protection réseau ;
protection de disponibilité ;
protection de conformité.
Chapitre 6 – Modélisation de la boucle d'asservissement du SI
6.1 Variables d'état
6.2 Fonction d'erreur

Par exemple :

ε(t)=Etatcible−Etatobserveˊ\varepsilon(t)=Etat_{cible}-Etat_{observé}
6.3 Stratégies de correction
6.4 Analyse de stabilité

Question très intéressante :

Un SI peut-il osciller ?

Exemple :

scaling automatique ;
remédiation répétitive ;
boucle de correction infinie.
Chapitre 7 – Cas d'usage et validation

Partie essentielle pour crédibiliser le modèle.

7.1 Déploiement automatisé d'une plateforme applicative
Situation initiale
Modèle cible
Convergence
7.2 Gestion des dérives de configuration

Un administrateur modifie un serveur.

Le système corrige automatiquement.

7.3 Réponse à un incident de sécurité

Suppression d'une règle de sécurité.

Détection.

Reconstruction.

Retour à l'état nominal.

7.4 Reconstruction après sinistre

Perte d'une région cloud.

Reconstruction à partir du modèle.

7.5 Conformité continue

Audit permanent du SI.

Chapitre 8 – Limites et perspectives
8.1 Limites théoriques
8.2 Risques de sur-automatisation
8.3 Gouvernance humaine
8.4 IA et contrôle adaptatif

Contrôleurs intelligents.

8.5 Vers le système d'information autonome
Chapitre 9 – Conclusion
Synthèse
Apports scientifiques
Apports opérationnels
Perspectives de recherche

À mon sens, le mémoire gagne énormément en valeur académique si vous faites du « domaine de vol numérique » l'axe central. L'analogie Fly-By-Wire devient alors bien plus qu'une métaphore : elle fournit un cadre permettant de formaliser les limites de fonctionnement du SI, les mécanismes de protection et les lois de contrôle qui garantissent la stabilité et la sécurité du système. C'est probablement là que se situe la contribution originale susceptible d'intéresser un jury de Master ou même une conférence professionnelle en architecture d'entreprise ou en ingénierie des systèmes.
