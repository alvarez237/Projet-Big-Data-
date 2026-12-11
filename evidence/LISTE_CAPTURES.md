# Preuves d'exécution

Toutes les captures montrent l'horodatage (UTC sur Onyxia) et l'identifiant `user-f-nonotalla-ece` (namespace et bucket S3).

| Fichier | Contenu | Cité dans le rapport |
|---|---|---|
| 03_download_et_s3_raw.png | Téléchargement (4,01 Mo) et dépôt des fichiers bruts sur S3 | capture 03 |
| 04a_trace_spark_bronze.png | Étape bronze (51 351 lignes, 18 s) | |
| 04_trace_spark_silver_gold_qualite.png | Étapes silver et gold, tableau des contrôles qualité | captures 04, 05 |
| 06_gold_top10.png | Table gold : top 10 des communes, toutes tailles | |
| 06b_gold_secteurs.png | Table gold : consommation par secteur | |
| 06c_gold_synthese_departements.png | Table gold : synthèse par département | |
| 06d_gold_top_communes_2000hab.png | Table gold : communes de 2 000 habitants et plus | |
| 07_verification_duckdb.png | Vérification Spark / DuckDB : 5 975 / 5 975 | capture 07 |
| 08_verif_agence_ore_meursault.png | Meursault 2024 sur le site de l'Agence ORE (19 364 MWh) | capture 08 |
| 09_quotas_onyxia.png | Quotas du namespace (CPU 100 %, RAM 98 %) | |
| 11a_benchmark_x1_x10.png | Benchmark pandas / DuckDB / Spark à x1 et x10 | |
| 11b_benchmark_x100_restarts.png | DuckDB à x100 (5,1 M lignes) et compteur RESTARTS | |
| 12 à 16_sql_q1..q5.png | Requêtes SQL Q1 à Q5 et résultats | captures 12 à 16 |
| 17_iceberg_snapshots.png | Table Iceberg : snapshots, time travel, partition | capture 17 |
| 18_iceberg_s3.png | Fichiers Iceberg sur S3 (données et métadonnées) | capture 18 |
| 19a, 19b, 19c | Job Kubernetes lancé, en cours, terminé | |
| 19_k8s_jobs_pods_complete.png | Jobs et pods Kubernetes Complete 1/1 | capture 19 |
| 20_k8s_logs_jobs.png | Traces des Jobs : bronze, silver, gold, contrôle 5 975 / 5 975 | capture 20 |
