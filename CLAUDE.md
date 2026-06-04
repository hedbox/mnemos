# Mnemos — Vault IA

## Description

Ce dossier est un vault de memoire structuree au format Infinite Brain.
Il est concu pour etre lu et alimente par une IA (Claude, Hermes, etc.).

## Schema

Lis `SCHEMA.md` pour le schema complet : 16 types de notes, 10 types de liens, conventions.

## Comment utiliser le vault

### Lire

- Cherche par type : `ls facts/`, `ls decisions/`, etc.
- Cherche par mot-cle : `grep -r "summary:.*mot" --include="*.md"`
- Cherche par date : `find . -name "2026-06-*"`
- Lis le frontmatter `summary:` pour un apercu rapide sans ouvrir le fichier

### Ecrire

Quand tu apprends quelque chose de nouveau sur le projet, cree une note :

1. Choisis le type adapte (fact, decision, event, etc.)
2. Cree le fichier dans le bon dossier avec le bon nommage
3. Ajoute le frontmatter YAML obligatoire (type, tags, summary, created au format ISO avec heure : `YYYY-MM-DDTHH:MM`)
4. Ecris le contenu : 10-30 lignes max, 1 sujet = 1 note
5. Ajoute des liens `related:` si pertinent

### Exemples

**Un fait technique :**
```markdown
---
type: fact
tags: [api, port, serveur]
summary: "Le serveur ecoute sur le port 8080 en HTTPS"
created: 2026-06-04T00:00
---
# Port serveur

Le serveur HTTP ecoute sur le port 8080 avec SSL self-signed.
Les certificats sont dans `certs/`.
```

**Une decision :**
```markdown
---
type: decision
tags: [auth, jwt]
summary: "JWT choisi pour l'auth API au lieu de sessions"
created: 2026-06-04T00:00
---
# JWT pour l'authentification

**Statut** : Appliquee

## Contexte
L'API est stateless, accessible depuis mobile et desktop.

## Decision
Utiliser JWT avec refresh tokens.

## Raisons
- Stateless, pas besoin de session store
- Compatible mobile natif
```

## Conventions

- Francais partout
- Pas d'emojis
- Notes atomiques et concises
- Le vault est versionne avec git
