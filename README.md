# NordFret Data Catalog Lab

TP de découverte du Data Catalog avec OpenMetadata, pensé pour tourner dans GitHub Codespaces.
Scénario complet dans `GUIDE_La_Bibliotheque_Oubliee.md`.

On y va molo molo. Chaque étape est indépendante, tu peux t'arreter et reprendre.

---

## Avant de commencer

Ce repo contient :
- `data/` : les 3 fichiers CSV de NordFret (ERP + CRM), volontairement sales
- `sql/init_nordfret.sql` : crée les tables et importe les CSV automatiquement
- `docker-compose.nordfret.yml` : la base source PostgreSQL à scanner
- `.devcontainer/` : la config Codespaces (Docker prêt à l'emploi)
- `openmetadata-docker/docker-compose.yml` : téléchargé automatiquement à la création du Codespace

**Important sur ton quota gratuit** : le Codespace consomme tes heures gratuites tant qu'il tourne.
Stoppe-le dès que tu as fini une session (menu en bas à gauche > Stop Current Codespace).

---

## Étape 1 : Ouvrir le Codespace

Sur la page du repo GitHub : bouton vert **Code** > onglet **Codespaces** > **Create codespace**.
Choisis la machine **4 cœurs / 8 Go** si elle est proposée (sinon 2 cœurs, ça marchera plus lentement).

Attends que l'environnement se construise. À la fin, le terminal affiche "Environnement prêt".

---

## Étape 2 : Lancer la base source NordFret

Dans le terminal du Codespace :

```bash
docker compose -f docker-compose.nordfret.yml up -d
```

Vérifie que les données sont chargées :

```bash
docker exec -it nordfret-postgres psql -U nordfret -d nordfret -c "SELECT COUNT(*) FROM erp_clients;"
```

Tu dois voir 10 lignes. Si oui, ta base source est prete.

---

## Étape 3 : Lancer OpenMetadata

```bash
docker compose -f openmetadata-docker/docker-compose.yml up -d
```

Ça prend 2 à 3 minutes (téléchargement des images la première fois, sois patient).
Suis l'avancement avec :

```bash
docker ps
```

Quand le conteneur `openmetadata_server` est "healthy", c'est bon.

---

## Étape 4 : Accéder à l'interface

Va dans l'onglet **Ports** de VS Code (en bas). Trouve le port **8585**, clique sur l'icone globe
pour l'ouvrir dans le navigateur.

- URL : le lien forwardé du port 8585
- Login : `admin`
- Mot de passe : `admin`

Si le port n'apparait pas, ajoute-le manuellement dans l'onglet Ports.

---

## Étape 5 : Suivre le scénario

Ouvre `GUIDE_La_Bibliotheque_Oubliee.md` et commence par la **Phase 0**.

Pour connecter OpenMetadata à ta base NordFret, dans l'UI :
**Settings > Services > Databases > Add New Service > Postgres**
- Host and Port : `nordfret-postgres:5432` (si les conteneurs sont sur le meme réseau)
  ou `host.docker.internal:5432`
- Username : `nordfret`
- Password : `nordfret`
- Database : `nordfret`

Puis lance l'ingestion des métadonnées, et active le Profiler.

---

## Arreter proprement (pour économiser ton quota)

```bash
docker compose -f openmetadata-docker/docker-compose.yml down
docker compose -f docker-compose.nordfret.yml down
```

Puis stoppe le Codespace lui-meme depuis le menu en bas à gauche.

---

## En cas de souci

- **Un conteneur OpenMetadata ne démarre pas** : vérifie la RAM allouée. En 2 cœurs c'est parfois juste, relance avec `docker compose ... up -d` après quelques minutes.
- **Erreur de parsing OIDC** : dans `openmetadata-docker/docker-compose.yml`, remplace la ligne
  `OIDC_CUSTOM_PARAMETERS: ${OIDC_CUSTOM_PARAMS:-{}}` par `OIDC_CUSTOM_PARAMS: "{}"`, puis relance.
- **OpenMetadata ne voit pas la base NordFret** : assure-toi que les deux compose partagent un réseau,
  ou utilise `host.docker.internal` comme host.

On débogue ensemble au fur et à mesure, pas de panique.
