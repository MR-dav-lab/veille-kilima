# Veille IA - KILIMA Finance

Projet final Veille technologique M1 (IABD), KEYCE 2026-2027. Groupe 8.

## Sujet et destinataire

- **Sujet :** sécurité, gouvernance et réglementation de l'IA dans une microfinance (assistant RAG Nyo, IA publiques, textes COBAC et camerounais).
- **Destinataire :** le DG et le futur RSSI de KILIMA Finance (entreprise fictive auditée).
- **Décision visée :** choisir chaque semaine quoi corriger, tester ou adopter avant le lancement de KILIMA Banking (2027).
- Détails : `fiche-besoin.yaml` et `sources.md` (18 sources).

## La chaîne

```
Sources RSS (18)
  │ chaque jour à 7 h
  ▼
n8n 1-Collecte : lit, classe (urgent / à lire / hors sujet), dédoublonne ──► Telegram (urgents)
  │
  ▼
Google Sheets (registre) ◄── le veilleur : score /10 et décision (retenu / écarté)
  │ chaque lundi à 8 h
  ▼
n8n 2-Export : veille/semaine-AAAA-MM-JJ.json
  │ lundi 9 h
  ▼
Hermes (compétence brief-veille) ──► coffre/ (fiches Obsidian) + brouillons/brief-AAAA-MM-JJ.md
  │
  ▼
Le veilleur : relecture, corrections, déplacement dans valides/  (2 commits : brouillon puis validé)
  │
  ▼
n8n 3-Publication : page dans la base Notion « Briefs » ──► Telegram « brief publié »
```

| Outil | Rôle |
|---|---|
| n8n (Docker) | Collecte, registre, alertes, export, publication |
| Google Sheets | Registre : une ligne par élément, qualification humaine |
| Hermes Agent | Analyste : fiches Obsidian et brouillon du brief (lecture et écriture de fichiers uniquement) |
| Obsidian | Carnet privé : dossier `coffre/` |
| Notion | Vitrine : briefs validés, Radar, À propos |
| Telegram | Alertes urgentes et annonce des briefs publiés |
| GitHub | Traçabilité de tout le dispositif (dépôt privé) |

## Mode d'emploi

### Lancer n8n

```bash
docker run -d --name n8n --restart unless-stopped -p 5678:5678 \
  --dns 8.8.8.8 --dns 1.1.1.1 \
  -e GENERIC_TIMEZONE=Africa/Douala -e TZ=Africa/Douala \
  -e NODES_EXCLUDE="[]" \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/home/node/veille \
  -e N8N_DIAGNOSTICS_ENABLED=false \
  -v n8n_data:/home/node/.n8n \
  -v /root/veille-kilima:/home/node/veille \
  docker.n8n.io/n8nio/n8n
```

- `NODES_EXCLUDE="[]"` réactive le nœud Local File Trigger, désactivé par défaut depuis n8n 2.0.
- Le dossier du dépôt est monté dans `/home/node/veille` : n8n écrit dans `veille/` et surveille `valides/`.

### Importer les workflows

Dans n8n, **Create workflow → ⋯ → Import from File** pour chaque fichier de `n8n/` :
`collecte.json`, `export-lundi.json`, `publication-notion.json`. Puis **Publish**.

### Hermes

```bash
mkdir -p ~/.hermes/skills
ln -s /root/veille-kilima/hermes/skills/brief-veille ~/.hermes/skills/brief-veille
hermes chat --oneshot -s brief-veille -t file -q "Rédige le brief de la semaine"
```

Planification (lundi 9 h, une heure après l'export) avec `hermes cron create` et `--skill brief-veille`.

### Routine du veilleur

1. Tous les jours ou tous les deux jours : remplir `score`, `decision`, `commentaire` dans le registre.
2. Le lundi : relire `brouillons/brief-*.md`, commit, corriger, déplacer dans `valides/`, commit.

## Configuration des connexions

| Service | Ce qui a été fait |
|---|---|
| Google Sheets | Projet Google Cloud `veille-kilima`, API Sheets et Drive activées, compte de service `n8n-veille`, clé JSON collée dans le credential n8n, Sheet partagé avec le compte de service (Éditeur). |
| Telegram | Bot créé avec @BotFather, jeton dans le credential n8n et dans `~/.hermes/.env`, chat id récupéré avec `getUpdates`. |
| Notion | Intégration interne (notion.so/profile/integrations), jeton dans le credential n8n, intégration ajoutée à la base Briefs (⋯ → Connexions). |
| Modèle de langage | Clé OpenRouter dans `~/.hermes/.env`. |
| GitHub | Dépôt privé, push par clé SSH. |

## Sécurité et confidentialité

- Aucun secret dans le dépôt : jetons dans les credentials n8n ou `~/.hermes/.env`, `.env` ignoré par Git. Vérification avec `git diff --staged` avant chaque commit.
- Seuls des contenus publics (titres et liens de sources publiques) sont envoyés au modèle cloud gratuit.
- Les sections « Notes personnelles » du coffre ne sont jamais données au modèle.
- La compétence Hermes n'a que les outils de lecture et d'écriture de fichiers.
- Rien n'est publié sans geste humain : seul un fichier déplacé dans `valides/` part dans Notion.
