# Roadmap de realisation

## 1. Ce que demande vraiment le sujet

Le PDF demande de produire trois blocs coherents :

1. Traiter l'heterogeneite des factures JSON avec deux approches :
   - alignement a priori vers un schema pivot unique ;
   - virtualisation a posteriori avec transformation dynamique.
2. Comparer plusieurs paradigmes NoSQL pour OLTP et OLAP :
   - document ;
   - colonnes ;
   - graphe.
3. Proposer une architecture multi-moteurs :
   - Data Lake brut ;
   - moteur transactionnel ;
   - moteur analytique ;
   - supervision et benchmark.

## 2. Ce que montrent deja les donnees

L'analyse des `20000` factures du dossier `factures-json/factures-json` fait ressortir :

- 5 variantes de schema : `standard` (7100), `rich` (4953), `flat` (3964), `minimal` (2370), `legacy` (1613).
- Un noyau commun tres stable :
  - `glob`
  - `tiers`
  - `pa`
- Des blocs optionnels selon la source :
  - `workflow`
  - `metadata`
  - `audit`
  - `routing`
  - `business`
  - `compliance`
  - `flat_attrs`
  - `header`
- Des lignes de facture relativement homogenes :
  - `ligne_id`
  - `designation`
  - `quantite`
  - `prix_unitaire_ht`
  - `montant_ligne_ht`
  - `taux_tva`

Observations utiles pour l'analyse metier :

- `pa.etat_actuel` prend surtout les valeurs `ACCEPTEE`, `EN_ATTENTE`, `REJETEE`.
- `workflow.etat_actuel.statut` prend surtout `PAYEE`, `REJETEE`, `LITIGE`.
- `glob.fac_type` se repartit presque a l'equilibre entre `P2P` et `O2C`.

## 3. Objectif 1 : integration des schemas heterogenes

### 3.1 Approche A : alignement a priori

Principe :

- on transforme tous les JSON entrants vers un modele pivot ;
- on stocke ensuite un format homogene dans le DW ou dans la serving layer analytique.

Modele pivot conseille :

```json
{
  "invoice_id": "FAC-2025-00001",
  "invoice_key": "FAC-2025-00001--64f678a58f29",
  "invoice_type": "O2C",
  "source_platform": "GED",
  "title": "Facture abonnement cloud",
  "insured": true,
  "issue_date": "2025-11-24T04:03:12Z",
  "amount_ht": 644.77,
  "amount_ttc": 709.25,
  "currency": "MAD",
  "issuer_name": "Luna Industrie",
  "issuer_siren": "960013389",
  "recipient_name": "Alpha Groupe",
  "recipient_siren": "863794026",
  "pa_status": "ACCEPTEE",
  "workflow_status": "PAYEE",
  "region": "PACA",
  "country": "MA",
  "payment_mode": "PRELEVEMENT",
  "document_nature": "FACTURE",
  "source_channel": "API",
  "schema_variant": "standard",
  "lines": []
}
```

Mapping minimal recommande :

- `invoice_id` <- `glob.fac_id` ou `fac_id` ou `header.invoiceNumber`
- `invoice_key` <- `glob.fac_key` ou `fac_key`
- `invoice_type` <- `glob.fac_type` ou `fac_type`
- `source_platform` <- `glob.fac_emet` ou `fac_emet` ou `flat_attrs.plateforme_code`
- `issue_date` <- `glob.fac_sdate` ou `fac_sdate` ou `header.invoiceDate`
- `amount_ht` <- `glob.Montant_HT` ou `montant_ht`
- `amount_ttc` <- `glob.Montant_TTC` ou `montant_ttc`
- `currency` <- `fac_devise` ou `flat_attrs.devise`
- `issuer_name` <- `tiers.emetteur.nom` ou `emetteur_nom` ou `header.issuerName`
- `issuer_siren` <- `tiers.emetteur.siren` ou `emetteur_siren`
- `recipient_name` <- `tiers.recepteur.nom` ou `recepteur_nom`
- `recipient_siren` <- `tiers.recepteur.siren` ou `recepteur_siren`
- `pa_status` <- `pa.etat_actuel`
- `workflow_status` <- `workflow.etat_actuel.statut`

Livrables a montrer dans le rapport :

- dictionnaire de correspondance entre variantes et schema pivot ;
- pipeline ETL de normalisation ;
- exemple avant/apres transformation ;
- gestion des champs absents ou nuls ;
- politique de versionnement du referentiel de mapping.

### 3.2 Approche B : virtualisation a posteriori

Principe :

- on conserve les JSON bruts dans le Data Lake ;
- on ne normalise qu'au moment de la requete ;
- on s'appuie sur un referentiel de transformation dynamique.

Ce qu'il faut expliquer :

- une couche de metadonnees connait les synonymes d'attributs ;
- une requete metier du type "montant total HT par emetteur" est reecrite selon les variantes ;
- les resultats sont ensuite fusionnes.

Exemple de referentiel logique :

| concept metier | standard/rich | flat | legacy |
|---|---|---|---|
| invoice_id | `glob.fac_id` | `fac_id` ou `glob.fac_id` | `header.invoiceNumber` ou `glob.fac_id` |
| amount_ht | `glob.Montant_HT` | `montant_ht` ou `glob.Montant_HT` | `glob.Montant_HT` |
| issuer_name | `tiers.emetteur.nom` | `emetteur_nom` ou `tiers.emetteur.nom` | `header.issuerName` ou `tiers.emetteur.nom` |

Limites a discuter :

- temps de reponse plus variable ;
- logique de requetage plus complexe ;
- forte dependance a la qualite du catalogue de metadonnees.

## 4. Objectif 2 : comparaison NoSQL

### 4.1 Moteur documentaire

Usage recommande :

- OLTP ;
- consultation unitaire d'une facture ;
- suivi de cycle de vie ;
- archivage d'un document complet.

Modele :

- une facture = un document ;
- denormalisation acceptee ;
- index sur `invoice_id`, `invoice_key`, `issuer_siren`, `recipient_siren`, `pa_status`, `workflow_status`.

Technologies possibles :

- MongoDB ;
- Couchbase.

### 4.2 Moteur orienté colonnes

Usage recommande :

- OLAP ;
- scans massifs ;
- agregations temporelles ;
- KPI de masse.

Modele :

- table de faits `fact_invoice` ;
- dimensions `dim_date`, `dim_issuer`, `dim_recipient`, `dim_source`, `dim_status`.

Mesures :

- `amount_ht`
- `amount_ttc`
- `invoice_count`
- `processing_delay_sec`
- `rejection_count`

Technologies possibles :

- Cassandra ;
- ClickHouse ;
- Hive.

### 4.3 Moteur graphe

Usage recommande :

- analyses de relations ;
- recherche d'impacts entre plateformes, emetteurs, recepteurs, statuts et anomalies ;
- navigation sur les historiques complexes.

Modele :

- noeuds `Invoice`, `Emitter`, `Recipient`, `Platform`, `Status`, `Anomaly`
- relations `EMITTED_BY`, `RECEIVED_BY`, `TRANSITED_BY`, `HAS_STATUS`, `HAS_ANOMALY`

Technologies possibles :

- Neo4j ;
- JanusGraph.

### 4.4 Conclusion comparative simple

Pour ce sujet, la combinaison la plus defendable est :

- documentaire pour l'OLTP ;
- colonnes pour l'OLAP ;
- graphe comme moteur d'analyse complementaire.

## 5. Objectif 3 : architecture cible

Architecture recommandee :

1. `Bronze / Data Lake`
   - stockage brut immutable des JSON ;
   - source of truth ;
   - S3, MinIO ou HDFS.
2. `Silver / Integration`
   - normalisation vers le schema pivot ;
   - controles qualite ;
   - enrichissement des dimensions.
3. `Gold / Serving OLTP`
   - moteur documentaire ;
   - lecture rapide par facture ou client.
4. `Gold / Serving OLAP`
   - schema en etoile ;
   - agregats materialises ;
   - KPI et tableaux de bord.

Flux conseille :

- ingestion JSON brut -> Data Lake Bronze ;
- ETL de mapping -> zone Silver normalisee ;
- distribution vers MongoDB pour OLTP ;
- distribution vers ClickHouse ou Cassandra pour OLAP ;
- calcul des agregats et KPI.

## 6. Schema en etoile propose

Fait principal :

- `fact_invoice`

Mesures :

- `amount_ht`
- `amount_ttc`
- `line_count`
- `processing_delay_sec`
- `payment_delay_sec`
- `is_rejected`
- `is_paid`

Dimensions :

- `dim_date`
- `dim_issuer`
- `dim_recipient`
- `dim_platform`
- `dim_region`
- `dim_currency`
- `dim_invoice_type`
- `dim_pa_status`
- `dim_workflow_status`

## 7. Treillis d'agregats a proposer

Agregats prioritaires :

- total HT par `annee`, `mois`, `invoice_type`
- total HT par `emetteur`
- total HT par `plateforme`
- taux de rejet par `plateforme`
- DSO moyen par `mois`
- repartition `P2P` vs `O2C`

Tu peux presenter un treillis simple en partant de :

- `All`
- `Date`
- `Platform`
- `Issuer`
- `Date x Platform`
- `Date x Issuer`
- `Platform x InvoiceType`
- `Date x Platform x InvoiceType`

## 8. KPIs et benchmark

### Requetes OLTP a tester

- recherche par `invoice_id`
- mise a jour du statut
- verification de doublon `issuer_siren + invoice_id`
- affichage de l'historique d'une facture

### Requetes OLAP a tester

- somme `amount_ht` par annee 2025
- top 10 emetteurs par volume
- DSO moyen entre emission et paiement
- taux de rejet par plateforme
- comparaison Q1 2025 vs Q1 2026

### Metriques techniques

- latence d'ingestion
- temps de reponse P50/P95
- debit de lecture
- consommation CPU
- RAM
- I/O disque
- taille disque

## 9. Proposition de plan de rendu

Plan de rapport possible :

1. Contexte et problematique
2. Analyse de l'heterogeneite des JSON
3. Approche 1 : alignement a priori
4. Approche 2 : virtualisation a posteriori
5. Modelisation multidimensionnelle
6. Comparaison NoSQL document / colonne / graphe
7. Architecture multi-moteurs cible
8. Treillis d'agregats et optimisation
9. Strategie de benchmark
10. Conclusion et recommandations

## 10. Recommandation pratique

Si tu dois avancer vite, commence par cet ordre :

1. faire le dictionnaire de mapping vers le schema pivot ;
2. ecrire un petit ETL de normalisation ;
3. construire le schema en etoile ;
4. definir 5 a 8 requetes de benchmark ;
5. seulement ensuite comparer les moteurs.
