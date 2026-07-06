# La Bibliothèque Oubliée
## TP de découverte du Data Catalog avec OpenMetadata

**Objectif pédagogique** : comprendre concrètement ce qu'est un Data Catalog en jouant le rôle d'un Data Steward chargé de remettre de l'ordre dans les données d'une entreprise fictive.

**Analogie fil rouge** : un Data Catalog est une bibliothèque. Chaque phase du TP ajoute une couche pour transformer un entrepôt de cartons en vrac (les données brutes) en une bibliothèque navigable où chacun trouve ce qu'il cherche.

---

## Le scénario

**NordFret** est une PME de logistique marseillaise. En 15 ans, ses données se sont éparpillées dans 3 systèmes :

- un **ERP** (fichiers `erp_clients.csv` et `erp_commandes.csv`), avec des noms de colonnes cryptiques (REF_CLI_02, STAT, DT_CREA)
- un **CRM** (fichier `crm_contacts.csv`), avec d'autres conventions de nommage pour les memes clients
- des exports Excel divers

Personne ne sait plus :
- ce que signifie `REF_CLI_02` ni pourquoi le CRM parle de `customer_id`
- si `MONTANT_TTC` est fiable (il y a des valeurs vides, négatives, des formats mélangés)
- qui est responsable de quelle donnée
- quelles colonnes contiennent des données personnelles soumises au RGPD

Ton rôle : construire le catalogue qui répond à toutes ces questions.

---

## Les défauts volontaires du jeu de données

Le jeu de données a été sali exprès, pour que tu voies le catalogue les détecter. Repère-les au fur et à mesure :

- **Doublons** : Girard apparaît deux fois (C0001 et C0004) avec des orthographes différentes
- **Formats de date incohérents** : `2011-03-15` vs `15/03/2011` vs une date impossible `2023-13-01`
- **Emails invalides** : `j.dupont@logisud` (sans domaine complet), `cargo@`, `test@test`
- **Valeurs manquantes** : emails vides, montants vides, NULL textuel
- **Montant négatif** : une commande à `-300,00`
- **Clé orpheline** : la commande CMD100005 pointe vers un client C0099 qui n'existe pas
- **Devise incohérente** : une commande en USD au milieu des EUR
- **Séparateurs décimaux mélangés** : `1200,50` (virgule) vs `850.00` (point)

Garde cette liste sous les yeux. Le but du catalogue est de rendre ces problèmes visibles et documentés.

---

## Phase 0 : Le chaos initial (ingestion et profiling)

**Concept** : *metadata* et *data profiling*. Le catalogue scanne les données et génère automatiquement une fiche descriptive pour chaque table et chaque colonne (type, volumétrie, valeurs distinctes, taux de remplissage).

**Analogie bibliothèque** : on reçoit les cartons de livres et on établit une première fiche par livre sans encore les avoir lus en détail.

**Manipulations dans OpenMetadata**
1. Depuis l'UI (http://localhost:8585), va dans **Settings → Services → Databases → Add New Service**
2. Choisis un connecteur simple. Pour des CSV, le plus rapide est de charger les fichiers dans une base PostgreSQL locale (voir annexe) puis d'ajouter le service PostgreSQL, ou d'utiliser le connecteur de fichiers si disponible dans ta version.
3. Lance l'ingestion des métadonnées (Metadata Ingestion), puis active le **Profiler** pour obtenir les statistiques par colonne.
4. Explore : ouvre la table `erp_clients`, regarde colonne par colonne le taux de valeurs nulles, le nombre de valeurs distinctes.

**Ce que tu dois observer** : le catalogue te dit déjà, sans que tu aies rien documenté, que la colonne `MAIL_CTC` a des trous et que `STAT` ne contient que quelques valeurs distinctes. C'est ça, la métadonnée technique générée automatiquement.

**Question de réflexion** : qu'est-ce que le catalogue ne peut PAS deviner tout seul ? (Réponse : le SENS métier. Il voit que REF_CLI_02 est une chaîne unique, mais pas que c'est l'identifiant client. C'est l'objet de la phase suivante.)

---

## Phase 1 : Nommer le monde (Business Glossary)

**Concept** : *glossaire métier*. On crée un vocabulaire officiel de l'entreprise et on relie chaque terme métier aux colonnes techniques qui le portent.

**Analogie bibliothèque** : le thésaurus. On décide que le mot officiel est "Client", et on relie à ce terme toutes les fiches qui en parlent, meme si elles utilisent des codes différents (REF_CLI_02, customer_id).

**Manipulations dans OpenMetadata**
1. Va dans **Govern → Glossary → Add Glossary**, nomme-le "Glossaire NordFret".
2. Crée les termes métier suivants :
   - **Client** : entité à qui NordFret rend un service de transport
   - **Identifiant Client** : code unique désignant un client
   - **Montant TTC** : montant total facturé, taxes comprises, en euros
   - **Statut de livraison** : état d'avancement d'une commande (en cours, livré, annulé)
   - **Consentement RGPD** : accord du client pour le traitement de ses données
3. Relie chaque terme aux colonnes concernées via "Add Tag / Glossary Term" sur la colonne. Exemple : relie **Identifiant Client** à `erp_clients.REF_CLI_02` ET à `crm_contacts.customer_id`.

**Ce que tu dois observer** : deux colonnes aux noms totalement différents portent maintenant le meme concept métier. Un nouvel arrivant qui cherche "client" trouve les deux. C'est la valeur numéro un d'un catalogue : réconcilier le technique et le métier.

---

## Phase 2 : Retracer l'origine (Lineage)

**Concept** : *data lineage*. Le catalogue montre le chemin d'une donnée depuis sa source jusqu'à son usage final, en passant par les transformations.

**Analogie bibliothèque** : la provenance d'un livre. Quelle est l'édition originale, qui l'a traduit, de quel manuscrit il descend.

**Manipulations dans OpenMetadata**
1. Simule une transformation simple : crée une vue ou une table `reporting_ca_client` qui agrège le montant TTC par client (voir annexe SQL).
2. Ingest cette nouvelle table.
3. OpenMetadata peut détecter automatiquement le lineage à partir des requetes SQL (Query Usage / Lineage ingestion). Sinon, ajoute le lineage manuellement dans l'onglet **Lineage** de la table.
4. Visualise : ouvre `reporting_ca_client`, onglet Lineage, tu vois les fleches remontant vers `erp_commandes` et `erp_clients`.

**Ce que tu dois observer** : si demain le montant du reporting semble faux, le lineage te dit immédiatement quelles tables sources vérifier. C'est l'outil d'analyse d'impact et de confiance.

---

## Phase 3 : Qui a le droit ? (Classification et gouvernance)

**Concept** : *classification / tags de sensibilité* et *ownership*. On étiquette les données sensibles (données personnelles, confidentielles) et on assigne un responsable (Data Steward) à chaque domaine.

**Analogie bibliothèque** : les sections à accès restreint et le bibliothécaire responsable de chaque rayon.

**Manipulations dans OpenMetadata**
1. OpenMetadata fournit une classification par défaut **PII** (Personally Identifiable Information). Applique le tag `PII.Sensitive` sur les colonnes `MAIL_CTC`, `TEL`, `ADR_L1`, `contact_email`, `phone_number`.
2. Le catalogue a aussi une détection PII automatique via le profiler, compare ce qu'il a détecté seul avec ce que tu tagues manuellement.
3. Assigne des **Owners** : va dans chaque table, champ Owner, désigne un responsable (tu peux créer des utilisateurs fictifs "Steward Client", "Steward Commande" dans Settings → Users).
4. Relie le terme de glossaire **Consentement RGPD** à `crm_contacts.gdpr_consent`.

**Ce que tu dois observer** : tu peux maintenant filtrer le catalogue pour lister TOUTES les colonnes contenant des données personnelles dans toute l'entreprise. C'est exactement ce qu'un DPO demande avant un audit RGPD.

**Lien avec ton profil** : c'est ici que ta connaissance RGPD et ton framework qualité prennent tout leur sens. Le catalogue est l'outil qui opérationnalise la gouvernance que tu as étudiée en théorie.

---

## Phase 4 : La qualité (Data Quality)

**Concept** : *data quality tests*. On définit des règles de qualité et le catalogue les exécute et affiche un score.

**Analogie bibliothèque** : le contrôle d'inventaire. On vérifie qu'aucun livre n'a de pages manquantes, que chaque fiche est complète.

**Manipulations dans OpenMetadata**
1. Va sur la table `erp_clients`, onglet **Data Quality → Add Test**.
2. Crée quelques tests simples et parlants :
   - `MAIL_CTC` : test "column values to match regex" avec un motif email basique (contient un @ et un point). Il va échouer sur les emails invalides que tu connais.
   - `MONTANT_TTC` sur `erp_commandes` : test "column values to be between" min 0. Il va détecter le montant négatif.
   - `REF_CLI_02` : test "column values to be unique". Il va révéler le doublon Girard.
3. Lance les tests et regarde le tableau de bord qualité.

**Ce que tu dois observer** : les défauts que tu avais listés au début apparaissent maintenant comme des tests en échec, chiffrés et suivis dans le temps. La qualité n'est plus une impression, c'est une métrique.

**Pont vers ton doctorat** : tes 30 critères de qualité de données sont exactement le genre de règles que l'on opérationnalise ici. Essaie d'en traduire 3 ou 4 en tests OpenMetadata.

---

## Phase 5 : Le résultat (avant / après)

Compare l'état de départ et l'état final :

| Question | Avant | Après le catalogue |
|---|---|---|
| C'est quoi REF_CLI_02 ? | Personne ne sait | Terme glossaire "Identifiant Client" |
| MONTANT_TTC est-il fiable ? | Aucune idée | Score qualité + test min 0 |
| Où sont les données perso ? | Il faut chercher partout | Filtre PII en un clic |
| D'où vient le reporting CA ? | Boite noire | Lineage visuel |
| Qui est responsable ? | Flou | Owner assigné par domaine |

**Livrable final** : fais une capture d'écran de chaque phase et rédige une demi-page "avant/après" avec tes propres mots. C'est ce document qui prouvera, à toi comme en entretien, que tu as compris ce qu'est un Data Catalog.

---

## Transposition vers Informatica

Tout ce que tu as fait ici existe dans Informatica Data Catalog / CDGC, sous d'autres noms :

| OpenMetadata | Informatica |
|---|---|
| Business Glossary | Business Glossary (identique) |
| Classification / Tags PII | Data Classification |
| Lineage | Enterprise Data Lineage |
| Data Quality Tests | Data Quality / CLAIRE |
| Owner / Steward | Stewardship |
| Profiler | Column Profiling |

Quand tu réobtiendras un accès Informatica, tu retrouveras les memes concepts, tu ne feras que changer d'interface. C'est tout l'intéret de comprendre le concept avant l'outil.

---

## Annexe : charger les CSV dans PostgreSQL

Le plus simple pour qu'OpenMetadata scanne les données est de les mettre dans une base. Ajoute ce service à ton docker-compose ou lance un conteneur à part :

```bash
docker run --name nordfret-pg -e POSTGRES_PASSWORD=nordfret -e POSTGRES_DB=nordfret -p 5432:5432 -d postgres:15
```

Puis crée les tables et importe (adapte les chemins) :

```sql
CREATE TABLE erp_clients (
  ref_cli_02 TEXT, nom_rs TEXT, adr_l1 TEXT, cp TEXT, vil TEXT,
  mail_ctc TEXT, tel TEXT, dt_crea TEXT, stat TEXT
);
\copy erp_clients FROM 'erp_clients.csv' WITH (FORMAT csv, HEADER true, DELIMITER ';');

CREATE TABLE erp_commandes (
  num_cmd TEXT, ref_cli_02 TEXT, dt_cmd TEXT, montant_ttc TEXT,
  montant_ht TEXT, devise TEXT, statut_liv TEXT, poids_kg TEXT
);
\copy erp_commandes FROM 'erp_commandes.csv' WITH (FORMAT csv, HEADER true, DELIMITER ';');

CREATE TABLE crm_contacts (
  customer_id TEXT, company_name TEXT, contact_email TEXT,
  phone_number TEXT, segment TEXT, gdpr_consent TEXT
);
\copy crm_contacts FROM 'crm_contacts.csv' WITH (FORMAT csv, HEADER true, DELIMITER ',');
```

Note : les montants sont volontairement en TEXT, avec des virgules et des trous. C'est normal, le nettoyage fait partie de l'exercice qualité.

Table pour la phase Lineage :

```sql
CREATE TABLE reporting_ca_client AS
SELECT c.nom_rs AS client,
       SUM(REPLACE(cmd.montant_ttc, ',', '.')::NUMERIC) AS ca_total
FROM erp_commandes cmd
JOIN erp_clients c ON cmd.ref_cli_02 = c.ref_cli_02
WHERE cmd.montant_ttc <> '' AND cmd.montant_ttc IS NOT NULL
GROUP BY c.nom_rs;
```

Ensuite, dans OpenMetadata, ajoute le service PostgreSQL (host `host.docker.internal` ou l'IP de ton conteneur, port 5432, base `nordfret`) et lance l'ingestion.
