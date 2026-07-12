# gstack-plan-review (plugin Cowork)

Sous-ensemble des skills **planification & review** de [gstack](https://github.com/garrytan/gstack),
réempaqueté au format plugin Claude Code pour être installable dans **Cowork / claude.ai** —
là où les skills locaux de `~/.claude/skills/` ne sont pas visibles.

## Skills inclus (14)

| Skill | Rôle |
|---|---|
| `gstack` | Router — dispatche vers le bon skill |
| `office-hours` | Challenger une idée produit, brainstorm |
| `spec` | Rédiger une spec / issue prête pour le backlog |
| `plan-ceo-review` | Revue stratégie / ambition / scope |
| `plan-eng-review` | Revue d'architecture, verrouiller le plan |
| `plan-design-review` | Revue design d'un plan |
| `plan-devex-review` | Revue DX d'un plan (API/CLI/SDK) |
| `design-consultation` | Design system, identité visuelle |
| `review` | Revue de code / diff avant merge |
| `design-review` | Audit visuel d'une UI |
| `devex-review` | Audit de l'expérience développeur |
| `cso` | Audit sécurité (OWASP + STRIDE) |
| `retro` | Rétrospective, bilan de ce qui a été livré |
| `autoplan` | Orchestre l'enchaînement des reviews |

**Volontairement exclus** : les skills d'outillage (`browse`, `qa`, `ship`,
`canary`, `benchmark`, `make-pdf`, `land-and-deploy`…) qui exigent un navigateur,
git remote ou du déploiement — indisponibles dans le sandbox Cowork.

## Installer dans Cowork

1. Pousser ce dossier dans un dépôt GitHub que vous contrôlez :
   ```bash
   cd "gstack-plan-review"
   git init && git add . && git commit -m "gstack plan & review skills for Cowork"
   git branch -M main
   git remote add origin https://github.com/<vous>/gstack-plan-review.git
   git push -u origin main
   ```
2. Dans Claude Code / Cowork, ajouter le marketplace puis installer le plugin :
   ```
   /plugin marketplace add <vous>/gstack-plan-review
   /plugin install gstack-plan-review@gstack-plan-review-marketplace
   ```
   (En session interactive. Depuis claude.ai, passer par les réglages Connecteurs/Plugins.)

## Nettoyage appliqué

Chaque `SKILL.md` a été **allégé de la machinerie gstack** commune : préambule bash,
télémétrie, artifacts sync, plan-mode harness, first-run guidance, routing config,
AskUserQuestion format, etc. (~800 lignes identiques par fichier). Seuls restent le
frontmatter, `When to invoke`, et le **workflow propre** (phases, checklists, rubriques).
Le router a été réécrit pour ne pointer que vers les 13 skills présents ici.

Réduction typique : 1500–2400 lignes → 250–1100 lignes par skill.

## Limites connues (POC)

- **Quelques références résiduelles à `bin/`.** Les skills orchestrateurs (`autoplan`,
  `spec`, `review`) appellent encore ponctuellement des binaires gstack, imbriqués dans
  leur logique. Ces appels sont inertes dans Cowork (best-effort, `|| true`) et le modèle
  les ignore sans casser le workflow.
- **Snapshot figé.** Ce plugin ne bénéficie pas de l'auto-update de gstack.
  Pour mettre à jour : re-copier depuis `~/.claude/skills/gstack/`, re-nettoyer, re-pousser.
- **Pas de cross-model / gbrain / artifacts sync** dans ce contexte.

## Licence

gstack est sous licence MIT (garrytan/gstack). Ce repackaging conserve cette licence.
