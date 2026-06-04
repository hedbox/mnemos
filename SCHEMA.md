---
type: reference
tags: [vault, schema, infinite-brain, mnemos]
summary: "Schema Mnemos — 16 types de notes, 10 types de liens, conventions de nommage"
created: 2026-06-04T00:00
---
# Mnemos — Schema du vault

Structure basee sur le systeme Infinite Brain (Andrew Warner).
Optimisee pour la consommation par une IA : notes atomiques, frontmatter YAML, liens types.

## 16 types de notes

| Type | Dossier | Description | Nommage |
|------|---------|-------------|---------|
| **pillar** | pillars/ | Piliers strategiques | `sujet.md` |
| **decision** | decisions/ | Decisions prises (datees) | `YYYY-MM-DD-sujet.md` |
| **concept** | concepts/ | Idees et concepts | `sujet.md` |
| **question** | questions/ | Questions ouvertes | `sujet.md` |
| **playbook** | playbooks/ | Procedures, how-to | `sujet.md` |
| **task** | tasks/ | Taches a faire | `sujet.md` |
| **event** | events/ | Evenements dates | `YYYY-MM-DD-sujet.md` |
| **pattern** | patterns/ | Patterns observes | `YYYY-MM-DD-sujet.md` |
| **hypothesis** | hypothesis/ | Hypotheses a valider | `YYYY-MM-DD-sujet.md` |
| **fact** | facts/ | Faits verifies, donnees | `sujet.md` |
| **source** | sources/ | Sources externes | `sujet.md` |
| **bookmark** | bookmarks/ | Liens sauvegardes | `sujet.md` |
| **note** | notes/ | Notes brutes, journal | `YYYY-MM-DD-sujet.md` |
| **contact** | contacts/ | Personnes, comptes | `nom.md` |
| **reference** | references/ | Docs techniques | `sujet.md` |
| **custom** | custom/ | Autre | `sujet.md` |

## 10 types de liens

| Type | Direction | Usage |
|------|-----------|-------|
| `supports` | A soutient B | Argument, preuve |
| `contradicts` | A contredit B | Desaccord, invalidation |
| `depends-on` | A necessite B | Prerequis |
| `derived-from` | A cree a partir de B | Source, origine |
| `related-to` | A lie a B | Lien sans direction |
| `part-of` | A fait partie de B | Composition |
| `preceded-by` | B vient avant A | Sequence temporelle |
| `followed-by` | B vient apres A | Sequence temporelle |
| `authored` | A cree par B | Attribution |
| `tagged` | Tag libre | Categorisation |

## Frontmatter YAML obligatoire

```yaml
---
type: decision          # un des 16 types
tags: [hermes, tts]     # mots-cles libres
summary: "Une phrase"   # resume pour grep rapide
status: a-faire         # (tasks uniquement) a-faire | fait | bug
related:                # liens types (optionnel)
  - depends-on: kokoro-tts-setup
  - supports: hermes-100-pourcent-local
created: 2026-05-13T00:00  # date ISO avec heure
---
```

## Conventions

- **Notes temporelles** (decisions, events, patterns, hypothesis, notes, sessions) : date dans le nom `YYYY-MM-DD-`
- **Notes intemporelles** (facts, playbooks, concepts, references, questions, sources, pillars, tasks, bookmarks, ideas) : pas de date dans le nom
- **Taille** : 10-30 lignes max par note (atomique, 1 sujet = 1 note)
- **Langue** : francais
- **Liens internes** : `[[nom-note]]` ou chemin relatif `decisions/fichier.md`
- **Recherche** : `grep -r "summary:" --include="*.md"` pour trouver un fichier
- **Timeline** : `find . -name "2026-06-04-*"` pour tout le 4 juin
