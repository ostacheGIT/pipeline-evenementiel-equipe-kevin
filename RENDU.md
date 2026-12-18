# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : … · **Dépôt** : … · **Release** : `v1.0.0`

---

## 1. Rôle API — @…

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> …

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> …

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> …

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> …

## 2. Rôle Worker — @…

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> …

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> …

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> …

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> …

## 3. Rôle Plateforme — @armaan-ro

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> Le worker n'a besoin de parler qu'à Floci (S3, SQS, DynamoDB), qui est sur `back`, et n'expose aucun port aux utilisateurs. Le mettre sur `front` augmenterait la surface d'attaque : un conteneur compromis côté front (Grafana par exemple) pourrait joindre directement le worker et son port de métriques 9100. Seuls `api` et `prometheus` font le pont entre les deux réseaux (`docker inspect pipeline-worker-1` ne montre que `pipeline_back`).

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> Named volumes (`floci-data`, `prometheus-data`, `grafana-data`) pour les **données** : gérés par Docker, ils survivent à `docker compose down` et ne dépendent pas de l'arborescence de l'hôte. Bind mounts en lecture seule (`:ro`) pour la **configuration versionnée** dans Git (`./infra/init`, `./observability/...`) : une modification est visible sans rebuild. En Swarm, ces bind mounts deviennent des `configs:` car le fichier n'existe pas forcément sur le nœud qui exécute la tâche.

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> `docker compose` construit les images localement (`build:`) et les lance sur la même machine. `docker stack deploy` ignore `build:` : les tâches peuvent être planifiées sur n'importe quel nœud du Swarm, qui doit pouvoir **tirer** l'image. Il faut donc une registry accessible par tous les nœuds (`localhost:5000` dans le Codespace, GHCR sinon). `swarm-up.sh` fait `docker compose build` puis `docker compose push` avant le deploy.

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> Le secret est monté comme un fichier dans `/run/secrets/<nom>` (ex. `/run/secrets/aws_access_key_id`), sur un tmpfs en mémoire, jamais écrit sur le disque, et uniquement dans les services qui le déclarent (`secrets:` dans `stack.yml`). Une variable d'environnement apparaît en clair dans `docker inspect`, dans `/proc/<pid>/environ` et souvent dans les logs. Le secret est en plus chiffré dans le Raft du Swarm. Vérification : `docker exec <conteneur api> ls -l /run/secrets`.

## 4. Rôle CI & Ops — @ostacheGIT

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> Une image publiée sur GHCR est immédiatement consommable : `docker stack deploy`, un `pull` de `latest`, un coéquipie. Si on la scanne après coup, une image vulnérable est déjà distribuée et on ne peut plus garantir que personne ne l'a déployée. Dans `ci.yml`, le job `build` exporte l'image en **tarball** (artefact, sans registry), `scan` l'analyse avec Trivy (`severity: CRITICAL`, `ignore-unfixed: true`, `exit-code: 1`), et `push` ne tourne qu'après. Exemple réel (PR #22) : le scan a bloqué `api` et `worker` sur `linux-libc-dev` (CVE-2026-139281, CRITICAL), présent dans l'image complète `python:3.12.16-trixie` : rien n'est parti sur GHCR.

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> Pour GitHub, un check requis **sauté** (`skipped`) compte comme **réussi**. Si `e2e` était exigé et que `lint` échouait, `e2e` serait sauté… et la PR deviendrait mergeable. `ci-ok` tourne toujours (`if: always()`), lit le résultat de tous ses `needs` et échoue dès que l'un n'est pas `success`. Il autorise explicitement un seul cas : une PR qui ne touche que l'équipe ou la doc (`changes.outputs.code == 'false'`). C'est aussi un nom unique et stable, alors que les jobs en matrice s'appellent `build (api)`, `scan (worker)`…

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> En Swarm, le nom `api` résout vers l'**IP virtuelle** (VIP) du service, qui répartit les connexions entre les replicas : Prometheus verrait une seule cible et scraperait une replica au hasard à chaque fois, en mélangeant leurs compteurs. `tasks.api` renvoie **une IP par replica** (un enregistrement A par tâche) : avec `dns_sd_configs` (type A, port 8000), chaque replica devient une cible distincte, avec son propre label `instance`. En compose il n'y a pas de VIP : `api` renvoie déjà l'IP de chaque conteneur, d'où `names: ["api"]` dans `prometheus.yml`.

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> …

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> …

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> …

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> …

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> …

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …
