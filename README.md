# Exercice 5 — Audit éclair d'un workflow

**Durée :** 5 min (variante A) · 15 min (variante B avec IA)

`mauvais-workflow.yml` est un workflow « qui marche » pour un dépôt du type fil rouge (`api/` + `front/`). Il contient **au moins 7 problèmes** de sécurité ou de fiabilité.

1. Lisez le fichier **ligne par ligne**, avec la checklist de `prompt.md`.
2. Pour chaque problème : la ligne, le risque en une phrase, la correction.
3. Variante B : générez votre propre workflow avec le prompt de `prompt.md` et auditez-le de la même façon.

> Réflexe identique à l'audit du Dockerfile en conteneurisation : **l'IA propose, vous vérifiez**. Un workflow tourne avec vos secrets et peut déployer en production : il mérite au moins autant d'attention que le code.

Ne poussez **pas** ce fichier dans un dépôt : il déclencherait un deploy à chaque push.
