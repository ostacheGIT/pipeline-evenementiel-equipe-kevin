# Fiche individuelle — @ostacheGIT

> Copiez ce fichier en `equipe/<votre-login>.md` (séquence 0) et complétez-le au fil de l'atelier.
> Cette fiche compte dans votre note individuelle : soyez précis et honnête.

## Rôle(s)

CI & Ops (Ostap TYMCHYSHYN)

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #2 | chore(team): ajoute ostacheGIT au rôle CI & Ops | Refs #1 |
| #10 | docs(docs): contrat d'interface v1 (rédaction + validation CI & Ops) | #9 |
| #12 | feat(ops): scrape api et worker dans Prometheus (compose et Swarm) | #11 |
| #22 | ci(ci): ajoute les jobs build et scan Trivy | #21 |

Mise en place du dépôt d'équipe (séquence 0.1) : création depuis le modèle, invitation des 3 membres, protection de `main` (1 review, check `hygiene`), issue #1.

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #17 | compose.yml : worker sur `back` uniquement, api et prometheus sur `front`+`back`, ancre de durcissement complète, volumes nommés et persistance Floci ; cohérent avec mes jobs Prometheus. Signalé : saut de ligne final manquant (yamllint). |
| #20 | stack.yml : secrets pour init/api/worker, durcissement sans `security_opt` (non supporté par Swarm), api en `start-first` + rollback automatique. Question : pas de `rollback_config` sur le worker. |

## Une difficulté rencontrée et comment je l'ai résolue

Après l'ajout du job `scan`, la CI est devenue rouge sur `scan (api)` et `scan (worker)`. Plutôt que d'assouplir le scan, j'ai lu le log (`gh run view --log-failed`) : Trivy trouvait `linux-libc-dev` (CVE-2026-139281, CRITICAL, corrigée) dans l'image complète `python:3.12.16-trixie`. Ce n'est donc pas un bug du job, mais exactement ce qu'il doit bloquer : la correction passe par le Dockerfile multi-stage avec une base `slim` (rôles API et Worker), que j'ai signalé à l'équipe sur la PR.

## Ce que j'ai appris d'un autre rôle

En relisant `stack.yml` (Plateforme) : Swarm ignore `security_opt`, le durcissement passe donc par `cap_drop`, `read_only` et un `tmpfs` déclaré en volume ; et `order: start-first` + `failure_action: rollback` permettent une mise à jour sans coupure avec retour automatique si le healthcheck échoue.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
(collez la sortie ici)
```
