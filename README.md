# **Questions théoriques (Q1–Q4) : réponses et preuves**

Les réponses ci-dessous sont simplifiées pour être faciles à comprendre et à présenter dans ton rapport. Pour chaque question, tu dois fournir **2 captures d’écran**, soit **8 captures au total**.

## **Q1 — L’idempotence avec Ansible**

**Question :** Comment Ansible garantit-il l’idempotence ? Donnez un exemple de tâche non idempotente et expliquez pourquoi elle pose problème.

**Réponse :**

L’idempotence signifie qu'on peut exécuter plusieurs fois le même playbook sans refaire inutilement les mêmes modifications.

Ansible utilise des modules qui vérifient d'abord l'état du système avant d'effectuer une action.

**Preuve 1 — Première exécution**

![Preuve 1](2.jpeg "Première exécution")

**Preuve 2 — Deuxième exécution**

![Preuve 2](3.jpeg "Deuxième exécution")

## **Q2 — Les alertes Prometheus et le paramètre&#x20;**`for`

**Question :** Quel est le rôle du paramètre `for` dans une règle d'alerte Prometheus ? Quelle est la différence entre Pending et Firing ?

**Réponse :**

Le paramètre `for` indique combien de temps une condition doit rester vraie avant que l'alerte soit déclenchée.

**Preuve — Afficher la règle d'alerte et Montrer l'alerte dans Prometheus**

![Preuve 1](4.jpeg "Code")

![Preuve 2](5.jpeg "Afficher la règle d'alerte")

## **Q3 — Le MTTD (Mean Time To Detect)**

**Question :** Définissez le MTTD et expliquez comment le réduire avec Prometheus.

**Réponse :**

Le MTTD signifie *Mean Time To Detect*, c'est-à-dire le temps moyen nécessaire pour détecter un problème.

Il représente le temps entre le début d'un incident et le moment où le système de surveillance le détecte.

Pour réduire le MTTD, on peut :

- Réduire le `scrape_interval` de Prometheus.
- Réduire le `evaluation_interval`.
- Adapter le paramètre `for` pour les alertes importantes.
- Vérifier que les exporters fonctionnent correctement.

Attention : des intervalles trop courts peuvent augmenter la charge du système et provoquer trop d'alertes.

**Preuve 1 — Enregistrer l'heure de l'incident**

![Preuve 1](6.jpeg "Enregistrer l'heure de l'incident")

**Preuve 2 — Enregistrer l'heure de détection**

![Preuve 2](7.jpeg "Enregistrer l'heure de détection")

## **Q4 — SLO, budget d'erreur et résilience**

**Question :** Si le SLO est de 99,9 % de disponibilité, calculez le budget d'erreur pour un mois de 30 jours. Si web1 et web2 tombent en panne en même temps pendant cinq minutes, expliquez l'impact.

**Réponse :**

Un SLO de 99,9 % signifie que le service doit être disponible 99,9 % du temps.

La partie du temps pendant laquelle le service peut être indisponible est donc: 43,2 minutes

Si `web1` et `web2` tombent en panne pendant cinq minutes :

- Si `web3` et `web4` fonctionnent encore, le load balancer peut continuer à envoyer les requêtes vers ces deux serveurs.
- Si tous les serveurs web sont en panne, les utilisateurs ne peuvent plus accéder au service pendant cinq minutes.

**Preuve — Arrêter web1 et web2 et Tester le load balancer**

![Preuve](8.jpeg "Arrêter web1 et web2 et Tester le load balancer")