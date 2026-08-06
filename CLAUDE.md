# gstack-plan-review

Marketplace Claude Code / Cowork hébergeant un seul plugin : **gstack-plan-review**, le
sous-ensemble planification & review de [gstack](https://github.com/garrytan/gstack) (MIT),
nettoyé pour tourner dans le sandbox Cowork.

## Structure

- `.claude-plugin/marketplace.json` — catalogue du marketplace
- `plugins/gstack-plan-review/skills/` — les skills du plugin
- `plugins/gstack-plan-review/README.md` — liste des skills et limites connues

## Attention — dépôt méta

Ce dépôt **redistribue** des skills gstack. Toute modification d'un skill ici est un fork :
elle ne remonte pas en amont et ne bénéficie pas de `/gstack-upgrade`. Avant de patcher un
skill, vérifier si le correctif existe déjà dans l'amont `~/.claude/skills/gstack`.

## gstack

La suite gstack est installée globalement (`~/.claude/skills/gstack`) — aucun fichier
vendored dans ce dépôt, la mise à jour est automatique.

**Navigation web** : toujours passer par le skill `/browse` de gstack.
Ne jamais utiliser les outils `mcp__claude-in-chrome__*`.

**Routage des skills** — quand la demande correspond à un skill, l'invoquer via l'outil
Skill plutôt que de répondre à la main. En cas de doute, invoquer le skill.

- Idée produit, brainstorming → `/office-hours`
- Stratégie, périmètre, ambition → `/plan-ceo-review`
- Architecture, validation d'un plan technique → `/plan-eng-review`
- Design, revue design d'un plan → `/design-consultation`, `/plan-design-review`
- Chaîne complète de revues d'un plan → `/autoplan`
- Bug, erreur, comportement inattendu → `/investigate`
- Test de l'application, recherche de régressions → `/qa` (ou `/qa-only` pour ne rien corriger)
- Revue de code, relecture d'un diff avant livraison → `/review`
- Finition visuelle sur l'app en fonctionnement → `/design-review`
- Livraison : branche, PR, merge, déploiement → `/ship`, `/land-and-deploy`
- Sécurité, vulnérabilités → `/cso`
- Spec ou issue prête pour le backlog → `/spec`
- Rétrospective, apprentissages → `/retro`, `/learn`

Skills disponibles : /office-hours, /plan-ceo-review, /plan-eng-review, /plan-design-review,
/design-consultation, /design-shotgun, /design-html, /review, /ship, /land-and-deploy, /canary,
/benchmark, /browse, /connect-chrome, /qa, /qa-only, /design-review, /setup-browser-cookies,
/setup-deploy, /setup-gbrain, /retro, /investigate, /document-release, /document-generate,
/codex, /cso, /autoplan, /plan-devex-review, /devex-review, /careful, /freeze, /guard,
/unfreeze, /gstack-upgrade, /learn.

## Langue

Réponses, documentation et messages de commit en **français**, accents corrects.
