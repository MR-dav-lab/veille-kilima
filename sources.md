# Carte des sources - Veille IA KILIMA Finance (IABD)

Chaque source est liée à un ou plusieurs écarts de l'audit (F1 à F9).
Fiabilité et pertinence sont notées de 1 (faible) à 3 (forte).

> Avant de brancher une source dans n8n : ouvrir l'adresse dans le navigateur
> et vérifier qu'elle renvoie bien un flux RSS, Atom ou JSON.

## Tableau des sources

| # | Source | Type | Format | Adresse | Fiabilité | Pertinence | Écarts | Justification |
|---|--------|------|--------|---------|-----------|------------|--------|---------------|
| 1 | arXiv cs.CR | Primaire (recherche) | RSS | https://rss.arxiv.org/rss/cs.CR | 3 | 2 | F2, F1 | Nouvelles attaques sur les LLM (injection, extraction de données). Filtrer : prompt injection, RAG, LLM. |
| 2 | arXiv cs.CL | Primaire (recherche) | RSS | https://rss.arxiv.org/rss/cs.CL | 3 | 2 | F4 | Évaluation des assistants RAG et des hallucinations. Filtrer : RAG, evaluation, hallucination. |
| 3 | CISA KEV | Primaire (gouvernement US) | JSON | https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json | 3 | 2 | F3 | Failles réellement exploitées. Filtrer sur les produits d'IA et de RAG. |
| 4 | NVD (API CVE) | Primaire (gouvernement US) | API JSON | https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=langchain | 3 | 3 | F2, F3 | Failles des frameworks RAG (LangChain, LlamaIndex, Chroma). Une requête par mot-clé. |
| 5 | CERT-FR | Primaire (agence publique) | RSS | https://www.cert.ssi.gouv.fr/feed/ | 3 | 2 | F3, F6 | Alertes en français, faciles à reprendre pour le destinataire. |
| 6 | MITRE ATLAS | Primaire (référentiel) | Atom (GitHub) | https://github.com/mitre-atlas/atlas-data/releases.atom | 3 | 3 | F2, F5 | Techniques d'attaque contre l'IA, utiles pour tester Nyo. |
| 7 | OWASP GenAI Security Project | Primaire (référentiel) | Page web | https://genai.owasp.org | 3 | 3 | F1, F2, F6 | Auteur du Top 10 LLM 2025 utilisé dans l'audit. |
| 8 | NIST - IA | Primaire (gouvernement US) | Page web | https://www.nist.gov/artificial-intelligence | 3 | 2 | F5 | AI RMF utilisé dans l'audit, publications de gouvernance. |
| 9 | LangChain (versions) | Primaire (éditeur) | Atom (GitHub) | https://github.com/langchain-ai/langchain/releases.atom | 3 | 2 | F3, F4 | Correctifs de sécurité du framework RAG le plus courant. |
| 10 | Hugging Face Blog | Primaire (éditeur) | RSS | https://huggingface.co/blog/feed.xml | 2 | 2 | F3, F4 | Modèles ouverts hébergeables en local : piste pour ne plus envoyer les données à l'étranger. |
| 11 | ANTIC Cameroun | Primaire (agence nationale) | Page web | https://www.antic.cm | 3 | 3 | F1, F6 | Cybersécurité et application des lois camerounaises de 2010 et 2024. |
| 12 | COBAC / BEAC | Primaire (régulateur) | Page web | https://www.beac.int | 3 | 3 | F5, F8 | Règles applicables aux EMF, y compris sur les risques et l'IA. |
| 13 | Simon Willison | Secondaire (expert) | Atom | https://simonwillison.net/atom/everything/ | 2 | 3 | F2, F6 | Suit de près l'injection de prompt et les fuites de données par les LLM. |
| 14 | The Hacker News | Secondaire (presse) | RSS | https://feeds.feedburner.com/TheHackersNews | 2 | 1 | F6, F7 | Signale vite les incidents. À recouper avec une source primaire. |

## Carte fiabilité x pertinence

| | Pertinence faible | Pertinence moyenne | Pertinence forte |
|---|---|---|---|
| Fiabilité forte | - | 1, 2, 3, 5, 8, 9 | 4, 6, 7, 11, 12 |
| Fiabilité moyenne | 14 | 10 | 13 |

## Règles d'usage

- 12 sources sur 14 sont primaires.
- Une information d'une source secondaire (13, 14) est recoupée avec une source primaire avant d'être retenue.
- Les pages sans flux (7, 8, 11, 12) sont vérifiées chaque semaine.
- Au bilan : noter les sources qui n'ont rien apporté et les retirer.
