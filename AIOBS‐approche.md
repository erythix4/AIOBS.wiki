# De l'observabilité classique à l'AI Observability : ce que les équipes ops doivent apprendre

*Vos équipes ops maîtrisent Prometheus, VictoriaMetrics, Grafana, Alertmanager. Elles savent instrumenter un microservice, tracer une requête HTTP à travers 15 pods, et diagnostiquer un OOM kill en 3 minutes. Mais face à un modèle ML qui dérive en production, elles sont démunies. Ce n'est pas un problème d'outils. C'est un problème de paradigme.*

Depuis deux ans, je vois le même schéma se répéter chez tous mes clients : les équipes ops héritent de la responsabilité de maintenir des systèmes ML en production sans qu'on leur ait donné les clés pour comprendre ce qu'ils surveillent.

Cet article est une feuille de route pour les équipes qui font cette transition. Pas de la théorie, du terrain.

---

## Le malentendu fondamental : un modèle ML n'est pas un service comme les autres

Quand une équipe ops prend en charge un service classique (une API REST, un worker de queue, un batch de traitement), elle sait ce qu'elle surveille. Le service a des inputs prévisibles, des outputs déterministes, et des modes de défaillance connus : il plante, il ralentit, il sature une ressource. Les métriques RED (Rate, Errors, Duration) couvrent l'essentiel.

Un modèle ML en production casse ce modèle mental sur trois points fondamentaux.

**Premier point : la défaillance est silencieuse.** Un service classique qui dysfonctionne produit des erreurs. Un modèle ML qui dysfonctionne produit des réponses. Des réponses fausses, mais avec un score de confiance élevé. Aucune erreur 500, aucun crash, aucune alerte infra. Le modèle répond, vite, avec assurance. Et il se trompe.

**Deuxième point : la qualité dépend des données, pas du code.** Un service classique se dégrade quand le code ou l'infrastructure change. Un modèle ML se dégrade quand les *données* changent et les données changent en permanence, sans déploiement, sans release, sans commit. Un capteur qui dérive, un format de date qui change, une nouvelle catégorie de client qui apparaît. Le modèle n'a pas changé, mais le monde autour de lui, si.

**Troisième point : il n'y a pas de rollback simple.** Quand un déploiement classique pose problème, on fait un rollback. Quand un modèle ML dérive à cause d'un changement de distribution des données, revenir à la version précédente du modèle ne résout rien. Le modèle précédent a été entraîné sur les mêmes données qui ne sont plus représentatives. Le fix, c'est le réentraînement et ça prend des heures ou des jours, pas des secondes.

Ces trois différences changent tout. Elles signifient que l'observabilité classique, aussi sophistiquée soit-elle, est structurellement insuffisante pour les systèmes ML.

---

## Les 4 piliers de l'AI Observability

L'AI Observability ne remplace pas l'observabilité classique. Elle la complète. Vos métriques d'infrastructure restent indispensables. Ce qui change, c'est qu'elles ne suffisent plus. Il faut ajouter quatre dimensions que les stacks traditionnels n'adressent pas.

### Pilier 1 : le monitoring de la qualité des données

En observabilité classique, on monitore la santé du service. En AI Observability, on monitore d'abord la santé des données, parce que c'est de là que vient la majorité des défaillances.

**Ce que les équipes ops doivent apprendre :**

- **Data profiling en continu** : calculer et exposer des statistiques descriptives (distribution, cardinalité, taux de valeurs manquantes, corrélations) sur les données d'entrée du modèle, pas une fois, mais en continu, comme une métrique Prometheus ingérée par VictoriaMetrics.
- **Détection de drift** : comprendre et implémenter les tests statistiques (PSI, KS test, KL divergence) qui comparent la distribution actuelle des features à la distribution d'entraînement. Ce n'est pas de la data science, c'est du monitoring, avec des seuils et des alertes.
- **Schéma enforcement** : valider que les données d'entrée respectent le contrat attendu par le modèle. Types, plages de valeurs, cardinalités. Un champ numérique qui reçoit soudainement des strings ne déclenche pas d'erreur dans le modèle, il produit un résultat aberrant.

Le changement de mentalité est important : en ops classique, les données sont un input passif. En AI Obs, les données sont la première chose à monitorer, avant l'infrastructure.

### Pilier 2 : le monitoring des performances du modèle

Les métriques RED vous disent si le modèle *répond*. Elles ne vous disent pas s'il *répond bien*. L'AI Observability introduit une couche de métriques qui évalue la qualité des prédictions en temps réel.

**Ce que les équipes ops doivent apprendre :**

- **Métriques de performance en production** : accuracy, precision, recall, F1. Pas calculés une fois sur un test set, mais estimés en continu sur le trafic réel. Cela nécessite soit des labels différés (feedback loops), soit des proxy metrics (scores de confiance, taux de rejet, cohérence des prédictions).
- **Distribution des scores de confiance** : un modèle sain a une distribution de confiance caractéristique. Quand cette distribution change (se concentre, s'aplatit, se déplace), c'est un signal fort que quelque chose a bougé, même si les métriques infra sont stables. VictoriaMetrics permet de stocker ces distributions à haute fréquence avec une rétention longue, ce qui est essentiel pour comparer les tendances sur plusieurs semaines.
- **Segmentation des performances** : un modèle peut avoir une performance globale correcte mais se dégrader sur un segment spécifique (un type de client, une plage horaire, une catégorie de produit). Le monitoring global masque les problèmes locaux.

Le parallèle pour les ops : c'est comme passer du monitoring de la latence globale d'un service au monitoring de la latence par endpoint, par client, par type de requête. Le même réflexe de granularité, appliqué aux prédictions.

### Pilier 3 : le monitoring du pipeline ML

Les équipes ops connaissent le CI/CD. Le pipeline ML (MLOps) est son équivalent pour les modèles mais avec des contraintes et des risques spécifiques que l'observabilité doit couvrir.

**Ce que les équipes ops doivent apprendre :**

- **Traçabilité de bout en bout** : chaque modèle en production doit être traçable jusqu'à son dataset d'entraînement, ses hyperparamètres, son code de training, et ses métriques de validation. C'est l'équivalent du SBOM (Software Bill of Materials) pour le ML.
- **Monitoring des réentraînements** : quand un modèle est réentraîné automatiquement (continuous training), chaque run doit produire des métriques comparables. Une dégradation des métriques de validation entre deux versions du modèle doit bloquer le déploiement, exactement comme un test unitaire qui échoue bloque un release.
- **Détection d'anomalies dans le pipeline** : volume de données ingérées, durée de training, consommation de ressources, taille du modèle produit. Toute déviation significative est un signal d'alerte : données corrompues, feature engineering défaillant, ou pire, empoisonnement intentionnel.

Le réflexe ops à développer : traiter le pipeline ML avec le même niveau d'exigence qu'un pipeline de déploiement critique. Chaque étape produit des métriques, chaque anomalie est une alerte.

### Pilier 4 : le monitoring de sécurité spécifique ML

La sécurité des systèmes ML est un domaine émergent que les équipes ops doivent intégrer à leur périmètre. Les menaces sont différentes de celles du monde applicatif classique, et les outils de security monitoring traditionnels ne les détectent pas.

**Ce que les équipes ops doivent apprendre :**

- **Détection d'attaques adversariales** : des patterns de requêtes conçues pour tromper le modèle. Cela se détecte par l'analyse statistique des inputs (distribution, entropie, proximité aux frontières de décision), pas par des règles WAF classiques.
- **Détection de model extraction** : des consommateurs d'API qui cartographient systématiquement le comportement du modèle pour le reproduire. Le signal est comportemental : diversité inhabituelle des inputs, couverture systématique de l'espace des features.
- **Supply chain security ML** : intégrité des modèles pré-entraînés, des dépendances Python, des images de conteneurs. Les outils existent (Falco, Trivy, cosign), mais doivent être configurés spécifiquement pour les artefacts ML.

Ce pilier est celui qui connecte le plus naturellement avec les compétences existantes des équipes sécu/ops. Les concepts (détection d'anomalies, analyse comportementale, intégrité de la supply chain) sont familiers. C'est leur application au contexte ML qui est nouvelle.

---

## La stack technique : ce qui change et ce qui reste

Bonne nouvelle pour les équipes ops : l'AI Observability ne nécessite pas de repartir de zéro. Elle s'appuie sur les mêmes fondations, et c'est un avantage compétitif majeur pour les équipes qui maîtrisent déjà l'observabilité classique.

**Ce qui reste identique :**

- **Collecte** : Prometheus, OpenTelemetry. Le format des métriques ne change pas. Un PSI est un gauge Prometheus comme un autre.
- **Stockage** : c'est ici que le choix du backend devient stratégique. VictoriaMetrics est particulièrement adapté aux workloads d'AI Observability pour trois raisons. D'abord, les volumes : les métriques ML (distributions de features, scores de confiance par segment, métriques de drift par feature) génèrent un nombre de séries temporelles bien supérieur au monitoring classique. La compression native de VictoriaMetrics et ses performances d'ingestion permettent d'absorber ces volumes sans exploser les coûts de stockage. Ensuite, la rétention longue : l'analyse de drift nécessite des comparaisons sur des semaines ou des mois, pas des heures. VictoriaMetrics gère nativement la rétention longue durée avec un downsampling configurable. Enfin, le requêtage : MetricsQL, le langage de requête de VictoriaMetrics, étend PromQL avec des fonctions statistiques (rolling averages, percentiles, fonctions de prédiction) particulièrement utiles pour les métriques ML.
- **Visualisation** : Grafana. Les dashboards changent, pas l'outil.
- **Alerting** : vMAlert (intégré à VictoriaMetrics) ou Alertmanager. Les règles changent, pas le mécanisme. vMAlert offre l'avantage de requêter directement VictoriaMetrics sans passer par un composant intermédiaire, ce qui simplifie l'architecture et réduit la latence d'alerting.

**Ce qui s'ajoute :**

- **Métriques applicatives ML** : instrumentation de la boucle d'inférence (scores de confiance, latence par étape, feature values) via le client Prometheus ou OpenTelemetry, le tout ingéré dans VictoriaMetrics. C'est du code applicatif, mais les équipes ops doivent comprendre ce qu'il expose pour définir les bonnes alertes.
- **Pipelines de data quality** : des jobs légers (Python, souvent schedulés par Airflow ou un cron) qui calculent les métriques de drift et les exposent via un push vers VictoriaMetrics (endpoint /api/v1/import/prometheus). Pas du data engineering lourd, du monitoring avec un exporter.
- **Outils de ML metadata** : MLflow, Weights & Biases, ou simplement des labels Prometheus bien structurés pour tracer la version du modèle, le dataset, les hyperparamètres associés à chaque métrique.

L'architecture reste la même. Ce qui change, c'est **ce qu'on mesure** et **comment on interprète les alertes**.

---

## Le plan de montée en compétences : par où commencer

La transition ne se fait pas en un jour. Voici un chemin pragmatique en 4 étapes, testé sur le terrain avec des équipes ops de différentes maturités.

### Étape 1 : comprendre le modèle qu'on surveille (semaine 1-2)

Avant d'ajouter la moindre métrique, l'équipe ops doit comprendre le modèle en production. Pas en profondeur mathématique, en termes opérationnels. Quelles données il consomme, quelles prédictions il produit, quels sont ses modes de défaillance connus, comment on sait qu'il fonctionne bien. Un atelier d'une demi-journée avec l'équipe data science suffit généralement.

Le livrable : un « runbook ML » qui documente, pour chaque modèle en production, ses inputs, ses outputs, ses seuils de performance acceptables, et ses scénarios de dégradation.

### Étape 2 : ajouter les métriques de confiance (semaine 3-4)

Le quick win le plus impactant : exporter la distribution des scores de confiance du modèle comme métrique Prometheus, ingérée dans VictoriaMetrics. C'est souvent une dizaine de lignes de code dans le service d'inférence, et ça donne immédiatement une visibilité sur le comportement du modèle.

Ajoutez un dashboard Grafana pointant sur VictoriaMetrics comme datasource, avec une alerte vMAlert sur l'entropie de la distribution. Premier signal d'alerte ML fonctionnel, déployé en deux semaines.

### Étape 3 : implémenter le monitoring de drift (mois 2)

Un pipeline de calcul de PSI/KS sur les features d'entrée principales, exécuté toutes les heures, avec push des résultats vers VictoriaMetrics. C'est le moment où l'équipe ops apprend à manipuler les tests statistiques, pas dans l'abstrait, mais dans un contexte de monitoring qu'elle connaît (seuils, alertes, dashboards). La rétention longue de VictoriaMetrics prend ici tout son sens : comparer la distribution d'aujourd'hui avec celle d'il y a 3 mois nécessite un backend capable de stocker et requêter efficacement des séries sur des périodes longues.

### Étape 4 : intégrer le pipeline ML dans l'observabilité (mois 3+)

Instrumenter le pipeline de réentraînement, ajouter la traçabilité des versions de modèle, connecter les métriques de performance de validation aux dashboards de production. C'est l'étape où l'AI Observability devient un réflexe intégré, pas une couche ajoutée. À ce stade, VictoriaMetrics devient le point central de corrélation entre métriques infra, métriques applicatives et métriques ML, le tout dans un backend unique et performant.

---

## Le vrai enjeu : une question de culture, pas d'outils

La plus grande difficulté de cette transition n'est pas technique. Les outils existent, les métriques sont documentées, les patterns d'implémentation sont connus. La vraie difficulté, c'est culturelle.

Elle est dans le réflexe de l'ingénieur ops qui, face à une dégradation de service, cherche d'abord un problème d'infrastructure alors que le problème est dans les données. Elle est dans le cloisonnement entre les équipes data science (qui comprennent le modèle) et les équipes ops (qui comprennent la production), et dans le fait que ni l'une ni l'autre ne maîtrise le territoire intermédiaire. Elle est dans l'absence de formation dédiée : on forme des data scientists à créer des modèles, on forme des ops à gérer de l'infrastructure, mais on ne forme personne à surveiller des modèles en production.

C'est ce fossé que je m'efforce de combler. Mon approche est de transférer les compétences, pas de créer des dépendances. Des formations qui partent de ce que les équipes ops savent déjà (le monitoring, l'alerting, l'incident response) et qui ajoutent, brique par brique, les compétences spécifiques à l'AI Observability, avec VictoriaMetrics comme socle technique.

Parce que le modèle ML le plus performant du monde ne vaut rien s'il dérive en silence dans un coin de votre production et que les seules personnes qui peuvent empêcher ça dans l'absolu, ce sont les équipes ops, à condition qu'on leur donne les bons outils et les bonnes clés de lecture.

---

*Samuel Desseaux,CTO &Trainer, fondateur Erythix & Aureonis. Formations AI Observability/Security, Monitoring360 et VictoriaMetrics Training. Partenaire officiel de formation VictoriaMetrics pour l'Europe.*