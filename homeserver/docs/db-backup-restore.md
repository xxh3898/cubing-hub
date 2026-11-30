---
doc_type: operation
status: active
created: 2026-06-19
updated: 2026-08-15
owner: xxh3898
project: cubing-hub
tags: []
related:
  - docs/07-operations/backup-restore.md
---

# DB와 이미지 백업·복구

> 중앙 문서 체계의 책임 경계는 [Backup and Restore Gateway](../../docs/07-operations/backup-restore.md)에서 확인한다. 이 문서가 command-level backup·restore 절차의 Source of Truth다.

## 기준 데이터

- MySQL과 게시글 이미지 directory를 같은 backup 단위로 관리한다.
- Redis는 refresh token, blacklist, 인증 임시 상태, ranking 읽기
  모델이므로 backup 대상에서 제외한다.
- 신규 Mac mini 운영은 빈 데이터로 시작하며 기존 RDS나 MacBook
  volume을 복구 원본으로 사용하지 않는다.

## 운영 경로

```text
/Users/homeserver/Server/apps/cubing-hub/.env
/Users/homeserver/Server/apps/cubing-hub/.runtime-config-v2-initialized
/Users/homeserver/Server/apps/cubing-hub/runtime-config/state
/Users/homeserver/Server/apps/cubing-hub/runtime-config/current
/Users/homeserver/Server/apps/cubing-hub/runtime-config/releases/<digest>/compose.yaml
/Users/homeserver/Server/apps/cubing-hub/runtime-config/releases/<digest>/scripts/deploy-cubing-hub.sh
/Users/homeserver/Server/apps/cubing-hub/runtime-config/releases/<digest>/scripts/backup-cubing-hub.sh
/Users/homeserver/Server/data/cubing-hub/post-images/
/Users/homeserver/Server/backups/cubing-hub/data/
```

runtime config v2 initialization marker가 있으면 별도 고정 backup bootstrap은
state의 content hash와 `current` pointer가 함께 가리키는 immutable release의
backup script를 실행한다. 해당 script는 같은 release Compose만 사용한다.
marker가 있는데 state 또는 current가 없으면 손상 상태로 판단해 실패한다.
marker, state, current가 모두 없는 기존 설치에서만 고정 bootstrap과 app
directory의 legacy `compose.yaml`로 fallback한다.

프로젝트 backup root의 `predeploy/`와 `bootstrap/`은 각각 배포 전 snapshot과
host bootstrap 설치본을 위한 별도 범주다. 이 문서의 retention과 restore
절차는 `data/` 아래의 검증된 DB·이미지 backup만 대상으로 한다.

Backup bootstrap은 deploy bootstrap과 같은
`/Users/homeserver/Server/apps/cubing-hub/.cubing-hub-operation.lock`을
non-blocking으로 획득한다. 다른 deploy/backup이 실행 중이면 exit `75`로
중단하고, runtime config `pending`이 있으면 recovery가 완료될 때까지
backup을 시작하지 않는다. Persistent mode `600` lock file은 삭제하지 않는다.

## 백업 실행

Backup worker는 HomeOps에 실제 경로가 아닌 `cubing-hub/data/...` logical identifier와 결과 metadata만 전달한다. HomeOps는 backup을 실행하거나 archive를 읽지 않으며, event 전송 실패는 검증된 backup 생성과 retention을 차단하지 않는다.

```bash
/Users/homeserver/Server/scripts/backup/backup-cubing-hub-bootstrap.sh
```

스크립트는 다음 순서로 실행한다.

1. 운영 `db` service 실행 상태 확인
2. 게시글 이미지 1차 snapshot 생성
3. 임시 directory에서
   `mysqldump --single-transaction --complete-insert --skip-extended-insert`
   실행과 구조 검증
4. 게시글 이미지 2차 snapshot 생성
5. dump의 제한된 single-row INSERT를 streaming 해석해 같은 transaction
   snapshot의 table row count와 `post_attachments.object_key` 목록 생성
6. dump reference와 snapshot 파일 대조
7. 실제 DB exact image·image ID·volume·engine/version,
   row-count/reference source·SHA-256, 파일 count·bytes·SHA-256 기록
8. `manifest.json` 생성 뒤 `SUCCESS` marker를 마지막으로 생성
9. 검증한 임시 directory를 최종 backup 이름으로 원자 이동
10. 삭제하지 않는 retention dry-run plan 생성
11. age ciphertext의 local staging과 iCloud Drive handoff

최종 결과는 아래 형식이다.

```text
cubing-hub-production-<UTC yyyyMMddTHHmmssZ>/
  SUCCESS
  manifest.json
  database/
    dump
    version.txt
    record-counts.tsv
  files/
    database-references.txt
    sha256.txt
    stats.json
    post-images/
```

backup이 실패하면 기존 정상 backup은 삭제하지 않는다. 실패 원인을
확인할 수 있도록 `.cubing-hub-backup.*` 임시 directory를 남긴다.

게시글 image object는 immutable이고 삭제는 DB commit 뒤 수행된다. 두 번의
copy는 dump 시점 전후의 extra file을 포함할 수 있지만, dump가 참조하는 모든
object key는 반드시 `files/database-references.txt`와 copied image tree에
존재해야 한다. Dump grammar, object key 또는 reference file이 불완전하면 worker는
최신 live DB 값으로 대체하지 않고 실패한다.

## 보관 정책

- 최근 정상 snapshot 4개와 지난 7 calendar day마다 KST 06:00 이후 첫
  정상 snapshot 1개를 보존 대상으로 계산한다.
- `SUCCESS`, manifest, dump·파일·database reference checksum과 reference
  target을 다시 검증한 snapshot만
  정상본으로 인정한다.
- 결과는 `data/retention-plan.json`에 `keep`과 `pruneCandidates`로 기록한다.
- 현재 worker는 dry-run plan만 만들고 실제 backup은 삭제하지 않는다.
- symlink, 예상 밖 이름, 불완전 snapshot과 다른 프로젝트 backup은
  정리 후보에도 넣지 않는다.
- 이름이 일치하는 개별 snapshot의 metadata·dump·file·database reference를
  권한 문제나 동시 disappearance로 읽지 못하면 `invalidIgnored`에만 기록하고
  `keep`과 `pruneCandidates`에서 제외한다. Worker는 해당 snapshot을 수정하거나
  삭제하지 않는다.
- Backup root 열거와 retention plan 임시 파일 생성·flush·원자 교체 실패는
  fail-closed로 전체 backup을 실패시킨다.
- 최초 7일 관찰, remote decrypt·restore drill과 별도 삭제 승인 전에는
  `pruneCandidates`를 실행하지 않는다.

### Tier 3 정리 dry-run 파일럿

Tier 3 백업 정리 dry-run은 정상 백업에서 생성한 검증 목록과 복구점 매니페스트를 읽어 KST 기준 일간 14, 주간 8, 월간 6 및 최근 4개를 보존하는 후보를 산출한다. 백업·배포 공통 잠금을 사용한다. 유효한 최신 복구점 또는 보존 세대가 부족하면 후보를 비우고 HOLD를 보고한다. CI·개발에서 실제 백업 파일이 없는 합성 입력으로 검증할 수 있다.

LaunchAgent 예시의 `@SOURCE_REVISION@`에는 검토·커밋한 전체 Git SHA를, `@SCRIPT_SHA256@`에는 그 커밋에서 추출한 dry-run 스크립트의 SHA-256을 사용한다. 배포 담당자는 스크립트를 SHA별 운영 디렉터리에 설치하고 해시를 대조한다. LaunchAgent는 실행할 바이트를 다시 검증하고 요약을 전용 호스트 로그로 보낸다. 이 dry-run은 백업 세트를 변경하거나 HomeOps로 전송하지 않는다.

저장소 파일은 [planner](../scripts/retention_dry_run.py)와 [LaunchAgent 예시](../launchd/com.homeserver.cubing-hub.retention-dry-run.plist.example)다.

## LaunchAgent

`homeserver/launchd/com.homeserver.cubing-hub-backup.plist.example`은 Mac의
local timezone이 Asia/Seoul인 전제에서 매일 00:05, 06:05, 12:05, 18:05에
repository 밖의 고정 backup bootstrap을 실행한다. `KeepAlive`는 사용하지
않는다.

이 저장소는 과거 `com.cubinghub.backup` label과
`com.cubinghub.backup.plist`의 04:10 schedule을 사용했다. 기존 설치를 새 label로
전환할 때는 두 schedule이 동시에 남지 않도록 아래 exact old/new target을 먼저
확인한다. 이 명령은 실제 LaunchAgent 운영 변경이므로 별도 승인 뒤에만 실행한다.

```bash
(
set -e

launch_domain="gui/$(id -u)"
legacy_service="${launch_domain}/com.cubinghub.backup"
current_service="${launch_domain}/com.homeserver.cubing-hub.backup"
legacy_plist='/Users/homeserver/Library/LaunchAgents/com.cubinghub.backup.plist'
legacy_archive='/Users/homeserver/Library/LaunchAgents/com.cubinghub.backup.plist.disabled'
current_plist='/Users/homeserver/Library/LaunchAgents/com.homeserver.cubing-hub.backup.plist'

printf 'legacy_service=%s\ncurrent_service=%s\n' \
  "${legacy_service}" "${current_service}"
printf 'legacy_plist=%s\nlegacy_archive=%s\ncurrent_plist=%s\n' \
  "${legacy_plist}" "${legacy_archive}" "${current_plist}"

if launchctl print "${current_service}" >/dev/null 2>&1 \
  || [[ -e "${current_plist}" || -L "${current_plist}" ]]; then
  printf '%s\n' 'STOP: current LaunchAgent already exists; inspect before changing it' >&2
  exit 1
fi

if launchctl print "${legacy_service}" >/dev/null 2>&1; then
  launchctl bootout "${legacy_service}"
fi

if [[ -e "${legacy_plist}" || -L "${legacy_plist}" ]]; then
  if [[ ! -f "${legacy_plist}" || -L "${legacy_plist}" ]]; then
    printf '%s\n' 'STOP: legacy plist is not a regular non-symlink file' >&2
    exit 1
  fi
  if [[ -e "${legacy_archive}" || -L "${legacy_archive}" ]]; then
    printf '%s\n' 'STOP: legacy archive already exists; no overwrite allowed' >&2
    exit 1
  fi
  /bin/mv -n "${legacy_plist}" "${legacy_archive}"
fi

if launchctl print "${legacy_service}" >/dev/null 2>&1 \
  || [[ -e "${legacy_plist}" || -L "${legacy_plist}" ]]; then
  printf '%s\n' 'STOP: legacy LaunchAgent transition is incomplete' >&2
  exit 1
fi

mkdir -p /Users/homeserver/Library/LaunchAgents \
  /Users/homeserver/Library/Logs

cp homeserver/launchd/com.homeserver.cubing-hub-backup.plist.example \
  "${current_plist}"

plutil -lint "${current_plist}"

launchctl bootstrap "${launch_domain}" "${current_plist}"

launchctl print "${current_service}" >/dev/null
if launchctl print "${legacy_service}" >/dev/null 2>&1 \
  || [[ -e "${legacy_plist}" || -L "${legacy_plist}" ]]; then
  printf '%s\n' 'STOP: legacy LaunchAgent became active again' >&2
  exit 1
fi
)
```

새 schedule에 문제가 생기면 새 service만 exact target으로 bootout한 뒤
`com.homeserver.cubing-hub.backup.plist`를 별도 no-clobber `.disabled` 경로로
격리한다. Legacy archive는 복구 근거로 보존하되, 이전 worker와 04:10 schedule의
안전성을 다시 검증하기 전에는 `com.cubinghub.backup`을 자동 bootstrap하지 않는다.

## age·iCloud와 heartbeat

검증된 snapshot만 age public recipient로 암호화해 local offsite staging에
기록한 뒤 iCloud Drive의 프로젝트 전용 directory로 전달한다. raw dump와
이미지는 iCloud에 직접 복사하지 않는다. `.partial` 복사본과 local
ciphertext의 SHA-256 일치, final rename 성공, symlink가 아닌 final regular
file의 SHA-256 재일치까지 확인한 뒤에만 handoff 성공으로 기록한다. Final 검증
전 실패하면 local ciphertext를 보존하고 iCloud-stage heartbeat를 생략한다.
검증된 final 뒤 local ciphertext 정리만 실패하면 generic 경고를 남기고 handoff
성공은 유지한다. 이 handoff는 Apple server의 remote upload 완료 판정과는
다르다.

선택적 `backup-heartbeats.conf`는 mode `0600` regular file이어야 하며
`LOCAL_HEARTBEAT_URL`, `ICLOUD_STAGE_HEARTBEAT_URL` 두 key만 허용한다. 실제
URL은 Git, 문서, 로그에 기록하지 않는다. 상세 계약과 복구 순서는
아래 `복구 rehearsal`과 중앙 [Backup and Restore Gateway](../../docs/07-operations/backup-restore.md)의 승인 경계를 함께 따른다.

## 복구 rehearsal

복구는 운영 volume에 바로 덮어쓰지 않는다.

1. 별도 MySQL volume과 별도 이미지 directory를 준비한다.
2. `database/dump`를 격리 MySQL에 복구한다.
3. Flyway history, FK, charset/collation, 핵심 row count를 확인한다.
4. 이미지 snapshot과 `post_attachments.object_key`를 다시 대조한다.
5. 검증용 API를 `ddl-auto=validate`로 시작한다.
6. 검증 결과를 기록한 뒤에만 운영 복구 여부를 별도로 승인한다.

## MySQL 8.4.11 engine upgrade

Repository runtime target은 MySQL 8.0.46에서 MySQL 8.4.11 LTS로 전환한다. 일반 application deploy는 active Compose와 candidate Compose의 DB image·volume이 다르거나, active Compose와 실행 중인 DB container의 image ID·volume mount가 다르면 중단한다. DB binding은 아래 maintenance worker로만 변경한다.

MySQL 8.4.11 Compose가 포함된 main release는 API·Web image와 immutable runtime-config artifact를 발행한다. Release workflow는 effective DB image·volume 변경을 maintenance-required manifest로 기록하고 종료한다. 별도 Production deploy workflow의 preflight는 해당 manifest를 일반 deploy로 실행하지 못하게 차단한다. Artifact summary의 runtime revision과 exact digest를 확인한 뒤 별도 maintenance approval로 candidate를 만든다. Artifact를 얻기 위해 normal deploy worker의 DB drift 실패를 유도하지 않는다.

Maintenance worker는 repository Compose를 production에서 직접 실행하지 않는다. GHCR exact digest로 staging한 runtime release, current API·Web image, exact DB image digest, explicit DB volume, verified backup을 immutable candidate로 묶는다.

### Worker 설치 gate

Repository의 원본은 아래 고정 경로로 설치한다. 설치는 repository merge와 별도인 production host 변경이므로 실제 maintenance 승인 뒤에만 수행한다.

```bash
source_script=/Users/homeserver/Workspace/cubing-hub/homeserver/scripts/mysql-maintenance-home-server.sh
target_dir=/Users/homeserver/Server/scripts/maintenance
target_script="${target_dir}/mysql-maintenance-cubing-hub.sh"

test -f "${source_script}"
test ! -L "${source_script}"
/bin/bash -n "${source_script}"
if [[ -e "${target_dir}" || -L "${target_dir}" ]]; then
  test -d "${target_dir}"
  test ! -L "${target_dir}"
else
  /bin/mkdir -p "${target_dir}"
fi
test ! -e "${target_script}"
test ! -L "${target_script}"
/usr/bin/install -m 700 "${source_script}" "${target_script}"
test "$(/usr/bin/shasum -a 256 "${source_script}" | /usr/bin/awk '{print $1}')" = \
  "$(/usr/bin/shasum -a 256 "${target_script}" | /usr/bin/awk '{print $1}')"
```

설치 전에 repository checkout의 exact approved commit과 clean working tree를 확인한다. 기존 target이 있으면 덮어쓰지 말고 timestamp backup과 별도 설치 승인을 먼저 준비한다.

### Preconditions

- MySQL 8.0.46 instance에 대한 Upgrade Checker와 table check 성공
- 최신 정상 backup 생성과 manifest·checksum 검증
- 같은 backup의 fresh MySQL 8.4.11 restore rehearsal 성공
- 같은 backup의 fresh MySQL 8.0.46 rollback restore rehearsal 성공
- MySQL 8.4.11 fresh Flyway migration, backend regression, Growth query plan, CI 성공
- maintenance window와 application write stop 승인
- current application SHA, runtime config digest, DB volume, rollback target 확인
- `/Users/homeserver/Server/apps/cubing-hub/runtime-config/pending` 부재
- `.cubing-hub-operation.lock`을 사용하는 deploy·backup·maintenance 미실행
- maintenance worker source/install SHA-256 일치
- post-maintenance inspection을 지원하는 approved stable deploy wrapper 설치와 SHA-256 검증

### Application quiesce

Maintenance final backup 전에 canonical worker로 application write path를 중단한다. `quiesce`는 current verified runtime, 실제 API·Web container image, DB image·volume·`SELECT VERSION()`을 확인하고 공통 operation lock 아래 API·Web을 중지한다. DB와 Redis는 running·healthy 상태로 유지한다.

```bash
maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
"${maintenance}" status
"${maintenance}" quiesce
"${maintenance}" status
```

성공하면 `runtime-config/mysql-maintenance/quiesce.state`에 application/runtime identity, runtime content hash, exact DB image와 image ID, volume, MySQL patch, UTC quiesce 시각과 content-derived evidence ID를 mode `400`으로 기록한다. 이 파일은 operation lock을 대신하지 않는다. Lock은 command 실행을 직렬화하고, quiesce evidence는 final backup·restore rehearsal·candidate 준비 사이에 유지되는 maintenance-window state다.

Quiesce evidence가 있으면 stable deploy wrapper와 active deploy worker는 normal deploy와 normal deploy recovery를 fail closed한다. 일반 scheduled backup의 무인자 bootstrap은 계속 active runtime worker를 사용하므로 maintenance final backup command로 사용하지 않는다. Final snapshot은 approved target runtime artifact의 worker를 immutable evidence로 staging한 뒤 explicit `maintenance-final` mode에서만 만든다. Read-only inspection은 별도 command contract를 유지한다.

```bash
maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
backup_bootstrap=/Users/homeserver/Server/scripts/backup/backup-cubing-hub-bootstrap.sh
target_runtime_digest='sha256:<64 lowercase hex>'
target_runtime_revision='<40 lowercase commit SHA>'
registry_user='<GHCR user>'

read -r -s GHCR_READ_TOKEN
final_backup_worker_evidence_id="$(
  printf '%s' "${GHCR_READ_TOKEN}" | "${maintenance}" stage-final-backup-worker \
    "${target_runtime_digest}" \
    "${target_runtime_revision}" \
    "${registry_user}"
)"
unset GHCR_READ_TOKEN

"${backup_bootstrap}" maintenance-final "${final_backup_worker_evidence_id}"
```

`stage-final-backup-worker`와 bootstrap은 각각 공통 operation lock을 획득하는 별도 command다. Staging은 arbitrary host path를 받지 않고 exact runtime digest·revision, OCI project label, runtime content hash와 backup worker SHA를 검증한다. Target release는 immutable materialization일 뿐 `state`, `current`, `pending`, `.env`와 container를 변경하지 않는다.

Final manifest의 `source.applicationSha`와 `source.runtimeConfigDigest`는 target runtime이 아니라 current production source를 가리킨다. `database.image`, `database.imageId`, `database.volume`도 current source binding이다. 별도 `maintenanceFinal`은 approved worker evidence ID, quiesce evidence ID, target worker runtime revision·digest·content hash와 worker SHA를 기록한다.

DB transition을 시작하지 않았고 `pending`이 없으며 source runtime과 MySQL 8.0.46 binding이 그대로라면 아래 command만 source API·Web을 다시 시작하고 전체 health를 확인한 뒤 evidence를 제거한다.

```bash
"${maintenance}" resume-source
```

`pending`이 생겼거나 DB/runtime binding이 target으로 이동한 뒤에는 `resume-source`를 사용하지 않는다. Dedicated `recover` 또는 verified rollback candidate를 사용한다.

### Immutable upgrade candidate

Candidate 생성은 quiesced source의 `state`, `current`, `.env`, DB/Redis container를 변경하지 않는다. Exact runtime release가 없으면 `runtime-config/releases/<digest>`에 검증본을 staging하고, `runtime-config/mysql-maintenance/candidates/<candidate-id>/candidate.env`를 생성한다. Backup manifest의 `source.applicationSha`와 `source.runtimeConfigDigest`는 candidate source application revision·runtime digest와 정확히 일치해야 한다. Manifest의 DB exact image·image ID·volume도 quiesce evidence와 정확히 일치해야 하며, backup `startedAt`은 active quiesce 시각보다 뒤여야 한다. `trigger=maintenance-final`과 immutable worker evidence가 candidate target runtime과 일치해야 한다. Source metadata, DB binding 또는 worker provenance가 없거나 다른 runtime/DB에서 생성했거나 quiesce 이전 또는 같은 초에 시작한 backup이면 candidate를 만들지 않는다.

```bash
maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
target_runtime_digest='sha256:<64 lowercase hex>'
target_runtime_revision='<40 lowercase commit SHA>'
target_db_image='mysql:8.4.11@sha256:<64 lowercase hex>'
backup_id='cubing-hub-production-<UTC yyyyMMddTHHmmssZ>'
registry_user='<GHCR user>'

read -r -s GHCR_READ_TOKEN
printf '%s' "${GHCR_READ_TOKEN}" | "${maintenance}" prepare-upgrade \
  "${target_runtime_digest}" \
  "${target_runtime_revision}" \
  "${target_db_image}" \
  "${backup_id}" \
  "${registry_user}"
unset GHCR_READ_TOKEN
```

출력된 64자리 candidate ID를 운영 기록에 남긴다. Candidate는 다음을 고정한다.

```text
operation
application revision
API/Web image
source/target runtime digest
target runtime revision/content hash
source/target DB image tag, repository digest, local image ID
source/target DB volume
backup identifier/manifest SHA-256
quiesce evidence ID/timestamp
created timestamp
```

API·Web image drift, Redis·network·DB command drift, target image digest 불일치, backup evidence 부재·source runtime 불일치, current state/pointer/actual DB 불일치, missing/stale quiesce evidence는 candidate 생성을 차단한다. 새 candidate schema를 적용하기 전에 만든 candidate는 historical preparation evidence이며 final `apply`에 사용할 수 없다.

### Upgrade

1. `status`로 pending·quiesce 상태를 확인하고 `quiesce`로 API·Web을 중단한다. Evidence와 실제 stopped state를 다시 확인한다.
2. Approved target worker를 `stage-final-backup-worker`로 staging하고, canonical bootstrap의 `maintenance-final <worker-evidence-id>` mode로 quiesce 이후 시작한 final logical backup과 게시글 image snapshot을 만든다.
3. `SUCCESS`, manifest, dump·image checksum, engine/version, row count, current source provenance, exact DB image·image ID·volume, target worker provenance와 `startedAt > QUIESCED_AT`을 검증한다.
4. 별도 fresh MySQL 8.4.11 환경에 같은 backup을 restore하고 schema, FK, index, Flyway history, 핵심 row count를 확인한다.
5. 같은 final backup으로 `prepare-upgrade`를 실행하고 fresh MySQL 8.0.46 rollback volume을 restore한 뒤 `verify-rollback-volume` evidence까지 준비한다.
6. 기록한 candidate ID, active quiesce evidence와 write stop을 다시 확인한 뒤 아래 command를 실행한다.

   ```bash
   maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
   candidate_id='<prepare-upgrade output>'
   "${maintenance}" apply "${candidate_id}" WRITE_STOP_CONFIRMED
   ```

7. `WRITE_STOP_CONFIRMED` literal은 operator approval이며 단독 write-stop 증거가 아니다. Worker는 공통 operation lock을 획득한 뒤 quiesce evidence와 candidate identity, API·Web stopped state, source DB health·identity, final backup binding을 모두 재검증한다. 첫 DB mutation 전에 canonical `runtime-config/pending`을 생성하고 이미 stopped인 API·Web stop을 idempotent하게 확인한 뒤 DB를 정상 종료해 exact 8.4.11 image에 original volume을 연결한다.
8. Target DB와 application 전체 health gate를 통과하기 전에는 `.env`, runtime config `state`·`current`가 마지막 committed source binding을 유지한다. Target DB image·volume은 maintenance worker가 Compose process override로만 전달한다.
9. Exact `mysql:8.4.11@sha256:<digest>` 형식과 Docker image ID만으로 server version을 확정하지 않는다. Target DB health와 image·volume identity 확인 직후 running container에서 `SELECT VERSION()`을 실행하고, `8.4.11` 또는 배포 suffix가 붙은 동일 patch인지 확인한 뒤에만 Redis/API/Web을 시작한다.
10. MySQL version gate와 application 전체 service health가 성공한 뒤에만 runtime config `state`·`current`, `.env`의 `DB_IMAGE`·`DB_VOLUME_NAME`, `mysql-maintenance/state`를 확정하고 `pending`을 제거한다. 마지막으로 quiesce evidence를 제거한다. 중간 실패에서는 pending과 evidence를 보존한다.
11. charset/collation, application DB user의 `caching_sha2_password` 연결, Flyway validation을 확인한다.
12. users, records, user_pbs, posts/comments 수와 PB·Penalty 분포, Record ID·timestamp 범위를 pre-upgrade evidence와 대조한다.
13. API health, auth, Record create/PATCH/delete, Ranking, Growth summary/trend/progression, Community와 image read smoke를 수행한다.
14. 모든 gate가 끝난 뒤에만 write를 재개한다.
15. MySQL 8.4.11 상태에서 post-upgrade backup을 생성하고 manifest·checksum을 검증한다.
16. 아래 post-maintenance runtime baseline reconciliation을 성공시킨 뒤 normal production deploy를 재개한다.

`apply`가 target DB startup 뒤 state/current 확정 전에 중단됐다면 normal deploy `recover`가 아니라 dedicated maintenance recovery를 사용한다. Recovery는 pending candidate와 active quiesce evidence binding, target DB identity와 health를 먼저 확인하고 `SELECT VERSION()`으로 candidate operation의 exact target patch를 다시 검증한 뒤 API·Web을 candidate binding으로 기동한다. 전체 service가 healthy인 경우에만 partial state를 확정하고 evidence를 제거한다. Success state와 pending 제거까지 완료되고 마지막 evidence unlink만 중단된 경우에도 dedicated `recover`가 completed maintenance state, current target identity와 전체 health를 재검증한 뒤 evidence cleanup만 마친다.

```bash
/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh recover
```

### Post-maintenance runtime baseline reconciliation

MySQL maintenance 후 production state는 서로 다른 revision을 정상적으로 가질 수 있다.

```text
APPLICATION_REVISION=<기존 production application SHA>
RUNTIME_CONFIG_REVISION=<MySQL 8.4.11 runtime release SHA>
```

Upgrade smoke와 post-upgrade backup까지 성공한 뒤 GitHub Actions의
`Reconcile Production Runtime Baseline` workflow를 `main`에서 실행한다.
`expected_application_revision`, `expected_runtime_config_revision`,
`expected_runtime_config_digest`, exact `expected_db_image`,
`expected_db_volume`, `expected_mysql_version=8.4.11`을 maintenance evidence와
일치하게 입력한다.

Workflow는 environment가 없는 intent validation 뒤
`production-runtime-config`의 `deployment: false` authorization job에서 required
reviewer approval을 받는다. 이 job은 secret을 사용하거나 production에 접속하지
않는다. Approval success 뒤에만 `production` environment를 `deployment: false`로
참조하는 inspection job이 기존 Tailscale·SSH secret을 사용한다.

Restricted SSH inspector는 production을 변경하지 않는다. Verified runtime
state·current pointer·release content, pending 부재, 실제 DB image·volume,
`SELECT VERSION()`, API/Web/DB/Redis health를 확인하고 operator 입력과 다시
대조한다. 두 environment reference는 automatic Deployment object를 만들지
않는다. 성공한 경우 recorder가 별도 `production-runtime-config` deployment
history에 runtime revision·digest를 명시적으로 기록한다. 기존 `production`
application deployment baseline은 유지한다.

Runtime baseline success를 확인하기 전에는 normal production deploy를 재개하지
않는다. Artifact publication이나 maintenance worker 성공만으로 GitHub baseline을
갱신하지 않는다. Reconciliation 실패는 host runtime을 rollback하지 않으며,
expected identity나 inspector 설치 상태를 고친 뒤 workflow를 다시 실행한다.

### Rollback

다음은 rollback trigger다.

- MySQL 8.4.11 first startup 또는 data dictionary upgrade 실패
- schema·constraint·row count·PB parity 불일치
- application DB login, Flyway validation, 핵심 smoke 실패
- Growth query plan의 구조적 regression

Rollback은 pre-upgrade logical backup을 fresh MySQL 8.0.46 volume에 restore한 뒤 runtime binding을 그 volume로 전환한다. 8.4가 연결된 original volume은 삭제·rename·재사용하지 않고 forensic/recovery 근거로 보존한다.

#### Fresh rollback volume 준비

`rollback_volume`은 새 이름을 사용한다. 기존 volume이 있으면 재사용하지 않고 중단한다. `source_db_image`는 upgrade candidate에 기록된 exact 8.0.46 repository digest다.

```bash
(
set -euo pipefail

app_dir=/Users/homeserver/Server/apps/cubing-hub
backup_root=/Users/homeserver/Server/backups/cubing-hub/data
maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
upgrade_candidate_id='<prepare-upgrade output>'
[[ "${upgrade_candidate_id}" =~ ^[0-9a-f]{64}$ ]]
upgrade_candidate="${app_dir}/runtime-config/mysql-maintenance/candidates/${upgrade_candidate_id}/candidate.env"
backup_id="$(/usr/bin/sed -n 's/^BACKUP_ID=//p' "${upgrade_candidate}")"
source_db_image="$(/usr/bin/sed -n 's/^SOURCE_DB_IMAGE_EXACT=//p' "${upgrade_candidate}")"
rollback_volume='cubing-hub_mysql-rollback-<UTC yyyyMMddTHHmmssZ>'
validation_container='cubing-hub-mysql-rollback-verify-<UTC yyyyMMddTHHmmssZ>'
restore_env="$(/usr/bin/mktemp "${app_dir}/.mysql-rollback-env.XXXXXX")"
cleanup_restore_env() {
  /bin/rm -f -- "${restore_env}"
}
trap cleanup_restore_env EXIT

[[ "${backup_id}" =~ ^cubing-hub-production-[0-9]{8}T[0-9]{6}Z$ ]]
[[ "${source_db_image}" =~ ^mysql:8\.0\.46@sha256:[0-9a-f]{64}$ ]]
[[ "${rollback_volume}" =~ ^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$ ]]
[[ "${validation_container}" =~ ^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$ ]]
! /usr/local/bin/docker volume inspect "${rollback_volume}" >/dev/null 2>&1

/usr/bin/python3 - "${app_dir}/.env" "${restore_env}" <<'PY'
import os
import pathlib
import sys

source = pathlib.Path(sys.argv[1])
target = pathlib.Path(sys.argv[2])
if not source.is_file() or source.is_symlink():
    raise SystemExit("production environment file is missing or unsafe")
mapping = {
    "DB_NAME": "MYSQL_DATABASE",
    "DB_USERNAME": "MYSQL_USER",
    "DB_PASSWORD": "MYSQL_PASSWORD",
    "MYSQL_ROOT_PASSWORD": "MYSQL_ROOT_PASSWORD",
}
values = {}
for line in source.read_text(encoding="utf-8").splitlines():
    key, separator, value = line.partition("=")
    if separator and key in mapping:
        if key in values or not value:
            raise SystemExit(f"{key} must appear exactly once and be non-empty")
        values[key] = value
if set(values) != set(mapping):
    raise SystemExit("rollback MySQL environment is incomplete")
target.write_text(
    "".join(f"{mapping[key]}={values[key]}\n" for key in mapping),
    encoding="utf-8",
)
os.chmod(target, 0o600)
PY

/usr/local/bin/docker pull "${source_db_image}"
/usr/local/bin/docker volume create \
  --label "io.chochiho.cubing-hub.mysql-restore-backup=${backup_id}" \
  "${rollback_volume}"
/usr/local/bin/docker run --detach \
  --name "${validation_container}" \
  --label "io.chochiho.cubing-hub.mysql-restore-backup=${backup_id}" \
  --env-file "${restore_env}" \
  --mount "type=volume,source=${rollback_volume},target=/var/lib/mysql" \
  --health-cmd='mysqladmin ping -h 127.0.0.1 -u root --password="${MYSQL_ROOT_PASSWORD}" --silent' \
  --health-interval=10s \
  --health-timeout=5s \
  --health-retries=12 \
  --health-start-period=30s \
  "${source_db_image}"

deadline=$(( $(/bin/date +%s) + 240 ))
while [[ "$(/bin/date +%s)" -lt "${deadline}" ]]; do
  health="$(
    /usr/local/bin/docker container inspect \
      --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "${validation_container}"
  )"
  [[ "${health}" == healthy ]] && break
  [[ "${health}" != unhealthy ]] || exit 1
  /bin/sleep 2
done
[[ "${health:-}" == healthy ]]

/usr/local/bin/docker exec -i "${validation_container}" /bin/sh -ceu '
  export MYSQL_PWD="${MYSQL_ROOT_PASSWORD}"
  exec mysql --user=root --default-character-set=utf8mb4 "${MYSQL_DATABASE}"
' <"${backup_root}/${backup_id}/database/dump"

"${maintenance}" verify-rollback-volume \
  "${upgrade_candidate_id}" \
  "${rollback_volume}" \
  "${validation_container}"
)
```

임시 env file에는 restore container가 필요한 네 개의 MySQL 변수만 기록하고 subshell 종료 시 삭제한다. `verify-rollback-volume`은 volume과 validation container의 backup label, image ID, health, mount, `SELECT VERSION()`, table inventory, manifest의 모든 table row count를 검증한다. 성공하면 validation container를 stop/remove하고 `runtime-config/mysql-maintenance/restores/<volume>.state`에 immutable rehearsal evidence를 남긴다. Volume과 backup은 삭제하지 않는다. 실패 시에도 rollback volume과 backup은 보존한다.

#### Rollback candidate와 transition

```bash
maintenance=/Users/homeserver/Server/scripts/maintenance/mysql-maintenance-cubing-hub.sh
upgrade_candidate_id='<prepare-upgrade output>'
rollback_volume='cubing-hub_mysql-rollback-<UTC yyyyMMddTHHmmssZ>'

rollback_candidate_id="$(
  "${maintenance}" prepare-rollback \
    "${upgrade_candidate_id}" \
    "${rollback_volume}"
)"

"${maintenance}" apply "${rollback_candidate_id}" WRITE_STOP_CONFIRMED
```

Completed upgrade에서 rollback candidate를 준비하려면 현재 MySQL 8.4.11 source를 먼저 `quiesce`한다. Upgrade `pending`에서 즉시 rollback하는 경우에는 그 pending candidate가 보존한 original quiesce evidence를 이어받는다. State나 evidence를 직접 바꾸어 이 경계를 우회하지 않는다.

Rollback candidate는 target runtime release와 current API·Web image를 유지하고 DB binding만 exact MySQL 8.0.46 image·verified fresh volume로 바꾼다. `SOURCE_DB_VOLUME`과 `TARGET_DB_VOLUME`이 같거나 restore evidence·active quiesce evidence가 없으면 candidate/apply를 차단한다. `apply`는 과거 restore evidence만 신뢰하지 않는다. Cutover 직전에 exact MySQL 8.0.46 임시 container로 rollback volume의 version, table inventory, manifest row count를 다시 검증하고 container를 제거한 뒤에만 pending 기록과 service 전환을 시작한다. Production binding으로 시작한 rollback target도 health·identity 뒤 `SELECT VERSION()`이 exact 8.0.46인지 다시 확인하며, 성공 후에도 original upgraded volume은 그대로 보존한다.

Rollback `apply`가 target MySQL을 healthy 상태로 만들기 전에 중단되면 canonical `pending`의 `OPERATION=ROLLBACK`과 `CANDIDATE_ID`를 확인한 뒤 같은 command를 다시 실행한다. Worker는 동일 rollback candidate와 source upgrade candidate, restore evidence, application image, target image·volume을 모두 다시 검증한다. Candidate와 일치하는 unhealthy target container가 남아 있으면 volume을 보존한 채 container만 stop/remove하고 content parity를 다시 확인한다. 첫 `apply`의 검증 결과를 재사용하지 않으며, 다른 rollback candidate는 pending transaction을 이어받을 수 없다.

```bash
"${maintenance}" apply "${rollback_candidate_id}" WRITE_STOP_CONFIRMED
```

Target rollback DB가 이미 healthy하고 application/runtime state 확정만 남았다면 `apply` 대신 `recover`를 사용한다.

```bash
"${maintenance}" recover
```

### State와 중단 처리

- `quiesce.state`는 API·Web write-stop의 persistent evidence다. Candidate는 evidence ID·timestamp를 고정하며 literal confirmation token만으로 `apply`할 수 없다.
- Operation lock은 deploy·backup·quiesce·resume·prepare·apply·recover command 실행을 직렬화한다. Quiesce evidence는 lock 해제 뒤에도 maintenance window state를 유지한다.
- Quiesced 상태의 normal deploy와 normal deploy recovery는 fail closed한다. Final backup은 pending이 생기기 전까지 canonical backup bootstrap으로 허용한다.
- Candidate 생성은 `state`, `current`, `.env`, container를 변경하지 않는다.
- `apply`는 첫 container stop 전에 canonical `runtime-config/pending`을 원자 생성한다. 이 동안 normal deploy와 backup은 fail closed한다.
- Target DB와 application 전체 health를 확인하기 전에는 `.env`, `state`, `current`가 source binding을 유지한다. Worker는 candidate DB binding을 Compose process override로만 사용한다.
- Target startup, health, state write, `current` pointer 갱신 중 어느 단계든 실패하면 pending을 유지한다.
- `ROLLBACK` pending에서 target DB가 아직 healthy하지 않으면 동일 candidate의 `apply`만 재시도할 수 있다. Pending candidate ID·context나 restore evidence가 다르면 중단한다.
- Rollback `apply`는 최초 실행과 재시도 모두 cutover 직전에 fresh volume의 current table inventory·row count를 backup manifest와 대조한다. 사전 restore evidence만으로 전환하지 않는다.
- Target DB가 healthy하지만 application startup이나 success finalization이 끝나지 않았으면 `recover`를 사용한다. `recover`는 pending candidate의 target image ID·volume·health와 actual MySQL patch가 일치할 때만 application을 기동하고, 전체 service health 뒤 source/target 중간 state를 target으로 확정해 `.env` binding을 기록한다.
- 성공 finalization은 pending을 제거한 뒤 quiesce evidence를 제거한다. 실패하면 evidence를 보존하며, DB transition 전 취소만 `resume-source`로 처리한다.
- 성공 state의 current/previous runtime은 모두 explicit DB binding을 지원하는 target release를 가리킨다. Maintenance source release는 immutable candidate에 보존한다.
- Target이 healthy하지 않으면 `recover`로 source를 자동 재연결하지 않는다. Fresh rollback volume을 검증한 뒤 rollback candidate를 적용한다.
- Candidate, restore evidence, pending, maintenance state에는 secret을 남기지 않는다.

Repository merge나 이 runbook만으로 production data 변경을 승인하지 않는다. Candidate 생성·restore volume 준비·upgrade apply·rollback apply는 각각 exact 승인 범위에서 실행한다.

## 금지 사항

- `docker compose down -v`를 backup이나 rollback 명령으로 사용하지 않는다.
- 검증하지 않은 dump를 운영 volume에 바로 복구하지 않는다.
- MySQL 8.4가 upgrade한 data directory를 MySQL 8.0 image로 시작하지 않는다.
- secret, DB password, 실제 token을 manifest나 로그에 기록하지 않는다.
