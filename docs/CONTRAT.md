# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy posée sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé dans `secure_filename`, `fichier` si vide) |

Les ressources sont créées par `infra/init/init-aws.sh` (Plateforme), de façon idempotente.

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b6c1e-8a4d-4c2e-9b1a-7d5e0f6a9c21",
  "bucket": "uploads",
  "key": "3f2b6c1e-8a4d-4c2e-9b1a-7d5e0f6a9c21/rapport.txt",
  "filename": "rapport.txt",
  "submitted_at": "2026-12-18T14:03:12.481Z"
}
```

| Champ | Type | Remarque |
|---|---|---|
| `job_id` | string (UUID v4) | généré par l'API |
| `bucket` | string | toujours `uploads` (`BUCKET_NAME`) |
| `key` | string | clé S3 de l'objet, voir ci-dessus |
| `filename` | string | nom de fichier nettoyé |
| `submitted_at` | string (ISO 8601 UTC) | heure de réception par l'API |

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API, recopié par le worker | nom de fichier nettoyé |
| `submitted_at` | S | API | ISO 8601 UTC |
| `processed_at` | S | worker | ISO 8601 UTC, présent si `DONE` ou `FAILED` |
| `lines` | N | worker | nombre de lignes (`str.splitlines`), si `DONE` |
| `words` | N | worker | nombre de mots (`str.split`), si `DONE` |
| `bytes` | N | worker | taille en octets, si `DONE` |
| `sha256` | S | worker | empreinte hexadécimale (64 caractères), si `DONE` |
| `error` | S | worker | message d'erreur lisible, si `FAILED` (ex. « fichier introuvable ») |

Le worker écrit l'item **complet** (`put_item`) : il recopie `job_id`, `filename` et `submitted_at`.

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (10 Mo max) | `202 {"job_id": "…"}` · `400 {"error": "…"}` si `file` absent ou vide · `413` si trop gros |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB en JSON (nombres en entiers) · `404 {"error": "…"}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "<APP_VERSION>"}` si Floci répond (`head_bucket`) · `503 {"status": "error"}` sinon |
| `GET /metrics` | — | `200`, format texte Prometheus |

Ordre de `POST /upload` : **S3 → DynamoDB `PENDING` → SQS**, puis `202`.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` avec les stats, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent (`NoSuchKey`) | erreur définitive : item `FAILED` avec `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible (JSON invalide, champ manquant) | `change_message_visibility(VisibilityTimeout=0)` pour un retry immédiat, `jobs_failed_total` +1 ; après 3 réceptions, SQS le déplace dans `jobs-dlq` |

Le worker ne plante **jamais** à cause d'un message. Sur `SIGTERM`, il termine le message en cours puis s'arrête (< 15 s).

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000`, chemin `/metrics` | `uploads_total` (Counter) · `http_requests_total{route, code}` (Counter) · `upload_bytes` (Histogram, fichiers de 100 o à 10 Mo) |
| Worker | `9100`, chemin `/metrics` | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

Jobs Prometheus : `api` (`api:8000`) et `worker` (`worker:9100`) en compose ; `tasks.api` / `tasks.worker` en Swarm (un target par replica).

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test` (compose uniquement) |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` (la DLQ est `${QUEUE_NAME}-dlq`) |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API, `ARG` du Dockerfile) | `dev` en local, la version de l'image en CI (`1.0.0`…) |
| `SECRETS_DIR` | `/run/secrets` |

**Secrets** : en Swarm, Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` par l'API, le worker et l'init. S'ils sont absents (compose), on lit les variables d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. Aucun identifiant n'est écrit dans `stack.yml` ni dans une image.
