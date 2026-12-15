# Migration de Tuganire vers le VPS `vps-course`

Plan établi le 15 décembre 2026 avec le skill `vps-migrate`, sur le patron de TPSG.
**Portée : un seul environnement** (nommé `dev` côté VPS), avec reprise des données Railway.
Tuganire est un outil personnel, sans domaine propre ni trafic public.

## 1. État constaté (15/12/2026)

**Projet**
- Spring Boot 4.1.2, Java 21, Spring AI 2.0.2 (OpenAI + Anthropic), Thymeleaf.
- PostgreSQL sans extension (`plpgsql` seul), Flyway V1 → V8. Redis pour le cache de traduction.
- Dockerfile multi-étapes sain (vrai jar, utilisateur `app`, profil `prod`) : gardé tel quel.
- `server.forward-headers-strategy: native` déjà en place. `/actuator/health/**` ouvert.
- Aucune tâche planifiée, aucun stockage de fichiers, aucun webhook.
- Dépôt `fhabumugisha/tuganire` (public), branche par défaut `develop`. `ci.yml` vise encore
  Cloud Run sur `main` : non touché.

**Railway (source)**
- Environnement `production` : `tuganire-backend` (déploiement du 24/07, à l'ancienne version
  du code), Postgres **18.7**, Redis 8.2, `tuganire-tts` en veille.
- URL publique : `tuganire-backend-production.up.railway.app`. Aucun domaine personnalisé.
- Base : 8 Mo. `llm_usage_events` 290, `golden_dictionary` 52, `feedback` 14,
  `rw_model_votes` 12, `tts_voice_votes` 4. Flyway à V8.
- Environnement `dev` : Postgres et Redis vides, aucun backend.
- Le backend Railway appelle déjà le serveur TTS **du VPS**.

**VPS** (après purge du cache Docker et arrêt de `wp-test`)
- RAM : 2,6 Gi disponibles, swap 2,5 Gi utilisés sur 4. Disque : 77 % (17 G libres).
- Ports Spring pris : 8080 à 8085 ; 8086 réservé à `wp-test` (arrêté). **8087 est libre.**
- `tuganire-tts` tourne déjà sur le VPS (secret partagé, limite 6 Gi).
- `tuganire.fabricehabumugisha.dev` : aucun A ni AAAA.

## 2. Décisions

| Élément | Valeur |
|---|---|
| Nom d'appli | `tuganire` |
| Nom public | `tuganire.fabricehabumugisha.dev` (TLD `.dev` : HTTPS obligatoire) |
| Répertoires | `~/tuganire-dev-db`, `~/tuganire-dev-app` |
| Conteneurs | `tuganire-dev-postgres`, `tuganire-dev-redis`, `tuganire-dev-app` |
| Image base | `postgres:18` (majeure égale à la source ; volume monté sur `/var/lib/postgresql`) |
| Redis | `redis:8-alpine` dans la pile de l'app, sans port publié, sans mot de passe |
| Image app | `ghcr.io/fhabumugisha/tuganire:dev` |
| Port | `127.0.0.1:8087 → 8080` |
| Livraison | GitHub Actions → GHCR → clé SSH forcée `~/deploy-tuganire.sh dev` |
| Déclencheur | push sur `develop` → `vps-dev` |
| Vhost nginx | `/etc/nginx/sites-available/tuganire` |
| Données | dump Railway `production` restauré **avant** le premier démarrage de l'app |

## 3. Budget mémoire

| Conteneur | `mem_limit` |
|---|---|
| tuganire-dev-app | 1g |
| tuganire-dev-postgres | 384m (`shared_buffers=64MB`, base de 8 Mo) |
| tuganire-dev-redis | 96m (`maxmemory 64mb`, `allkeys-lru`) |
| **Total** | **≈ 1,5 Gi** |

Il restera environ 1,1 Gi disponibles. Point d'attention qui existait avant la migration :
`tuganire-tts` peut monter à 5 Gi en inférence sur une machine de 7,6 Gi ; quand il charge ses
modèles, le VPS passe en swap. À surveiller (`docker stats`, `free -h`).

## 4. Variables d'environnement (`~/tuganire-dev-app/.env`, mode 600)

Calculées sur le VPS :
- `DATABASE_URL=jdbc:postgresql://tuganire-dev-postgres:5432/tuganire`, `DATABASE_USER=tuganire`
- `DATABASE_PASSWORD` : tiré au sort sur le VPS, recopié de `~/tuganire-dev-db/.env`
- `REDIS_URL=redis://tuganire-dev-redis:6379`
- `BASE_URL` et `ALLOWED_ORIGINS` = `https://tuganire.fabricehabumugisha.dev`
- `SPRING_PROFILES_ACTIVE=prod`

Reprises de Railway sans affichage (fichier temporaire 600, `scp`, puis suppression) :
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`
- `KINY_TTS_PROVIDER`, `PROTO_TTS_TOKEN`, `PROTO_TTS_SUBCOMPANY_ID`, `PROTO_TTS_GENDER`
- `MMS_TTS_URL`, `MMS_SHARED_SECRET` (le serveur TTS reste celui du VPS, inchangé)

## 5. Écarts de code (branche `chore/vps-migration`, worktree `~/Projects/tuganire-vps`)

1. `application.yml` : groupe de santé `readiness` = `readinessState,db`.
2. `.github/workflows/deploy-vps.yml` : `./mvnw test` (JDK 21) → GHCR → ssh par clé forcée.
3. Rien de retiré : `railway.json`, `ci.yml` et Jib restent en place.

## 6. Ordre des opérations

1. Commit et push de `chore/vps-migration`, PR vers `develop`. *Confirmation demandée.*
2. VPS : base `tuganire-dev-db` (mot de passe tiré sur place), `up`, attendre `healthy`.
3. Dump de la base Railway `production`, restauration dans la base neuve, comparaison des
   effectifs et d'une empreinte.
4. VPS : `tuganire-dev-app` (compose + `.env`), `~/deploy-tuganire.sh`, clé forcée dans
   `authorized_keys` (sauvegardé avant).
5. GitHub : environnement `vps-dev` (variables + secret `VPS_SSH_KEY`).
6. Fusion dans `develop` → premier déploiement.
7. DNS : A `tuganire` → IP du VPS (MCP ovhcloud), vérifier l'absence de AAAA.
8. nginx et certbot, **lancés par toi** depuis un Terminal :
   `ssh -t vps-course 'sudo bash ~/installer-tuganire-dev.sh'`

**Vérifications**
- `127.0.0.1:8087/actuator/health/readiness` → 200 ; `https://…/` → 200 ; `http://` → 301 ;
  `/actuator/health` depuis l'extérieur → 403.
- Parcours : traduction FR → RW (OpenAI, repli Anthropic), synthèse vocale (Proto puis MMS),
  transcription (`/stt`, envoi audio à travers nginx), page d'administration de l'usage LLM
  avec les 290 événements repris.

## 7. Après la bascule

- Railway reste intact au moins une semaine. Démontage à décider ensuite : `tuganire-backend`,
  Postgres, Redis, `tuganire-tts` (en veille), environnement `dev` vide.

## 8. Journal

**15/12/2026 — inventaire et phase 1 (locale, non commitée)**
- VPS : cache de build Docker purgé (9,8 Go) et images orphelines (1,9 Go), `wp-test` arrêté.
- Branche `chore/vps-migration` depuis `develop` (`4acedbeb`). `./mvnw test` : 50/50.
- Image construite en `linux/amd64` et lancée contre `postgres:18` et `redis:8-alpine` jetables : readiness 200 en
  66 s (émulation), `/` et liveness à 200, Flyway à V8, aucune ligne ERROR. Base coupée → readiness en échec,
  liveness à 200.
- Fichiers du VPS préparés hors dépôt (compose base et app, `deploy-tuganire.sh`, vhost, installateur) : rien
  n'est encore écrit sur le VPS, dans GitHub ni dans le DNS.
