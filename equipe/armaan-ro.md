# Fiche individuelle — @armaan-ro

## Rôle(s)

Plateforme

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #4 | chore(team): ajout de armaan-ro au rôle Plateforme | Refs #1 |
| #16 | feat(infra): init-aws.sh idempotent (bucket, DLQ, redrive, table) | #13 |
| #17 | feat(infra): réseaux, volumes et durcissement compose | #18 |
| #20 | feat(infra): stack Swarm (secrets, replicas, rolling update) | #19 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #10 | Contrat v1 : vérifié que les ressources (uploads, jobs, jobs-dlq maxReceiveCount=3, results/job_id S) et les secrets correspondent à ce que créent init-aws.sh et stack.yml |

## Une difficulté rencontrée et comment je l'ai résolue

Mon premier test de l'init affichait « Init terminée » mais `check.sh infra` ne trouvait aucune ressource : le fichier n'avait pas été enregistré, le conteneur lançait encore la version avec les TODO. Je l'ai repéré parce que les messages « Création du bucket… » n'apparaissaient pas, vérifié avec `grep -c TODO` et `git diff --stat`, puis réécrit le fichier. Autre difficulté : un push refusé (non-fast-forward) sur la branche du contrat, car un coéquipier avait coché sa case sur la même ligne ; résolu avec `git reset --hard origin/docs/contrat-v1` puis en recochant ma case.

## Ce que j'ai appris d'un autre rôle

CI & Ops : le check `hygiene` vérifie le format des commits ET que la description de PR référence une issue existante (`Closes #N`) ; ma PR #17 a été bloquée tant que l'issue n'existait pas. Prometheus utilise `dns_sd_configs` pour découvrir toutes les replicas d'un service.

## Score `./scripts/check.sh infra` en fin d'atelier

```text
━━ Rôle Plateforme (infra/, compose.yml, stack.yml)
  ✅ Réseaux front et back déclarés
  ✅ api sur front+back, worker sur back seulement, Floci hors de front
  ✅ Named volumes floci-data, prometheus-data, grafana-data
  ✅ api durci (user 10001, cap_drop ALL, read_only, no-new-privileges)
  ✅ worker durci (user 10001, cap_drop ALL, read_only, no-new-privileges)
  ✅ stack.yml valide
  ✅ stack.yml : api et worker consomment les 2 Docker secrets
  ✅ stack.yml : api 2 replicas, update start-first + rollback
  ✅ init-aws.sh est idempotent (2 exécutions sans erreur)
  ✅ Bucket, queue, DLQ (redrive maxReceiveCount=3) et table existent
  ✅ En marche : api attachée à front, worker non

━━ Score
  infra   11 / 11
```
