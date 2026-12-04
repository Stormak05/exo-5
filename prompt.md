# Prompt — Exercice 5

Deux usages possibles :

- **Variante A (5 min, en séance)** : auditez directement `mauvais-workflow.yml`, sans IA.
- **Variante B (si le temps le permet)** : copiez le prompt ci-dessous dans une IA, **conservez le prompt envoyé** et la réponse, puis auditez la réponse avec la même checklist.

Le prompt est volontairement **naïf** : il ne mentionne aucune contrainte de sécurité. C'est à vous de repérer ce que l'IA a oublié — ne le « réparez » pas avant d'avoir audité la réponse.

---

J'ai un dépôt GitHub avec deux dossiers :
- `api/` : une API Node.js (fonctions serverless Vercel), tests avec `npm test` ;
- `front/` : un site statique servi par Nginx, avec un `Dockerfile`.

Écris-moi un workflow GitHub Actions qui lance les tests de l'API, vérifie qu'il n'y a pas de secrets dans le dépôt, scanne l'image Docker du front, puis déploie l'API sur Vercel.

---

## Checklist d'audit

| Critère | OK / KO | Ligne(s) concernée(s) |
| ------- | ------- | --------------------- |
| Aucun secret en clair (ni en dur, ni `echo`) | | |
| Actions épinglées (`@v4` ou SHA, jamais `@main` / `@master`) | | |
| Permissions minimales (`contents: read`) | | |
| Triggers maîtrisés (pas de deploy sur PR, pas de `pull_request_target`) | | |
| Deploy conditionné (`needs` + `if` sur `main`) | | |
| Scans qui bloquent (`fetch-depth: 0`, pas de `continue-on-error` oublié) | | |

## Variante B — prompt « durci » (après l'audit)

Une fois l'audit fait, réécrivez le prompt en y ajoutant **vous-mêmes** les contraintes de la checklist, renvoyez-le, et comparez les deux réponses. Qu'est-ce que l'IA fait bien d'elle-même ? Qu'est-ce qu'elle n'ajoute **que** si on le demande ?
