# Mnemos

Template de vault IA base sur le systeme [Infinite Brain](https://www.youtube.com/watch?v=sRyEFkqFlII) (Andrew Warner).

Structure de memoire optimisee pour la consommation par une IA : notes atomiques, frontmatter YAML, liens types.

## Utilisation

```bash
# Cloner le template
git clone https://github.com/hedbox/mnemos.git vault/

# Ou dans un projet existant
git clone https://github.com/hedbox/mnemos.git mon-projet/vault/
```

Puis ajouter dans le `CLAUDE.md` de ton projet :

```markdown
## Vault
Le vault du projet est dans `vault/`. Lis `vault/SCHEMA.md` pour le schema.
Quand tu apprends quelque chose, ecris une note dans le vault.
```

## Structure

```
mnemos/
  facts/          Faits verifies, specs techniques
  events/         Evenements dates
  notes/          Notes brutes, journal
  concepts/       Idees et concepts
  decisions/      Decisions prises avec contexte
  tasks/          Taches a faire
    done/         Taches terminees
  playbooks/      Procedures, how-to
  references/     Docs techniques, comparatifs
  pillars/        Piliers strategiques
  ideas/          Pistes exploratoires
  patterns/       Patterns observes
  questions/      Questions ouvertes
  hypothesis/     Hypotheses a valider
  sources/        Sources externes
  bookmarks/      Liens sauvegardes
  sessions/       Logs de sessions
  contacts/       Personnes
  custom/         Autre
  SCHEMA.md       Schema complet (16 types, 10 liens)
  CLAUDE.md       Instructions pour l'IA
```

## Schema

16 types de notes, 10 types de liens, frontmatter YAML obligatoire.
Voir [SCHEMA.md](SCHEMA.md) pour le detail.

## Licence

MIT
