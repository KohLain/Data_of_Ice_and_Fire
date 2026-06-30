# A Song of Ice and Fire — Analyse textuelle

Projet d'analyse textuelle de la saga *A Song of Ice and Fire* de George R.R. Martin, basé **uniquement sur les livres** (romans, novellas et *Fire & Blood*) — pas sur les séries TV.

## Données

Le texte est découpé chapitre par chapitre, un paragraphe par ligne, dans `data/books/<Livre>/<Livre> - Chapter N (POV).txt`.

| Livre | Chapitres | Statut |
|---|---|---|
| A Game of Thrones | 73 (Prologue + 1–72) | ✅ complet |
| A Clash of Kings | 70 (Prologue + 1–69) | ✅ complet |
| A Storm of Swords | 82 (Prologue + 1–81) | ✅ complet |
| A Feast for Crows | 46 (Prologue + 1–45) | ✅ complet |
| A Dance with Dragons | 73 (Prologue + 1–71 + Épilogue) | ✅ complet |
| A Knight of the Seven Kingdoms | 3 novellas (Hedge Knight, Sworn Sword, Mystery Knight) | ✅ complet |
| Fire & Blood | 23 chapitres | ✅ complet (volume 1, seul volume publié à ce jour) |

*Winds of Winter* et *A Dream of Spring* ne sont pas encore publiés.

### Préparation des données

Le texte est extrait des PDF via un script Python, puis nettoyé pour obtenir un paragraphe par ligne, encodage UTF-8.

**Limite connue** : certaines coquilles viennent directement de l'édition PDF source elle-même (ex. `summerwine` écrit `surnmerwine`), pas de l'extraction ni du script. Une passe de correction reste recommandée avant toute analyse sensible à l'orthographe exacte (fréquence de mots, recherche de motifs, etc.).

### Droits

Les PDF et le texte intégral des livres ne sont **pas** inclus dans ce dépôt public pour des raisons de copyright. Seuls les fichiers `*Sample*` sont versionnés (les premières pages de chaque livre, extraites manuellement pour le dépôt — pas un extrait officiel de l'éditeur). Pour reproduire le corpus complet, il faut posséder une copie légale des livres et régénérer `data/books/` localement (les fichiers correspondants sont ignorés via `.gitignore`).

## Projet

- Python ≥ 3.13, géré avec [Poetry](https://python-poetry.org/)
- Code source dans `src/a_song_of_ice_and_fire/`
- Tests dans `tests/`

```bash
poetry install
```
