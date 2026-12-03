# K8s nginx ① access.log → stdout 출력

> 📚 **K8s nginx 모니터링 시리즈** · [개요](observability/nginx/overview.md) › [로그 stdout](observability/nginx/logs-stdout.md) › [Prometheus 메트릭](observability/nginx/prometheus-metrics.md) › [Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md)

---

## 1. 먼저 확인: 이미 stdout일 수도 있습니다

공식 `nginx` 이미지(Docker Hub)는 빌드할 때 이미 다음 심볼릭 링크를 만들어 둡니다.

```
/var/log/nginx/access.log -> /dev/stdout
/var/log/nginx/error.log  -> /dev/stderr
```

그런데도 파일로 쌓인다면 원인은 대부분 다음 셋 중 하나입니다.

```bash
kubectl exec -it <nginx-pod> -c nginx -- ls -l /var/log/nginx/
kubectl exec -it <nginx-pod> -c nginx -- nginx -T 2>/dev/null | grep -E "access_log|error_log"
```

| 확인 결과 | 원인 | 해결 |
|---|---|---|
| `access.log`가 일반 파일 | `/var/log/nginx`에 **volume(emptyDir/PVC)을 마운트해서 심볼릭 링크가 가려짐** | 해당 volumeMount 제거, 또는 2장 방법 적용 |
| `access_log /data/logs/...` 같은 다른 경로 | 커스텀 nginx.conf가 다른 경로를 지정함 | 2장 방법 (`/dev/stdout`으로 변경) |
| 링크가 없음 | 공식 이미지가 아님 (직접 빌드, 사내 베이스 이미지) | 2장의 방법 B 또는 C |

---

## 2. access.log → stdout: 방법 비교

| 방법 | 변경 위치 | 이미지 재빌드 | 난이도 | 추천 상황 |
|---|---|---|---|---|
| **A. ConfigMap으로 nginx.conf 주입** | Manifest | ❌ | 쉬움 | **대부분 (권장)** |
| B. Dockerfile 심볼릭 링크 | 이미지 | ✅ | 쉬움 | 공식 이미지가 아니고, 설정은 건드리지 않을 때 |
| C. 커스텀 이미지 (설정 포함) | 이미지 | ✅ | 보통 | 여러 팀에 표준 nginx 이미지를 배포할 때 |
| D. tail 사이드카 | Manifest | ❌ | 쉬움 | nginx 설정을 바꿀 수 없을 때만 (최후 수단) |

### 방법 A (권장): ConfigMap + JSON 로그 포맷

Fluent Bit가 바로 파싱할 수 있도록 **JSON 형식**으로 내보냅니다. 그러면 OpenSearch에서 `status`, `request_time` 필드로 바로 필터와 집계를 할 수 있습니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-conf
data:
  nginx.conf: |
    worker_processes auto;
    error_log /dev/stderr warn;                 # ★ error log → stderr
    pid /tmp/nginx.pid;

    events { worker_connections 1024; }

    http {
      include       /etc/nginx/mime.types;
      default_type  application/octet-stream;

      # ★ JSON access log (escape=json 으로 따옴표/제어문자 이스케이프)
      log_format json_combined escape=json
        '{'
          '"time":"$time_iso8601",'
          '"remote_addr":"$remote_addr",'
          '"x_forwarded_for":"$http_x_forwarded_for",'
          '"request_id":"$request_id",'
          '"host":"$host",'
          '"method":"$request_method",'
          '"uri":"$uri",'
          '"args":"$args",'
          '"protocol":"$server_protocol",'
          '"status":$status,'
          '"body_bytes_sent":$body_bytes_sent,'
          '"request_time":$request_time,'
          '"upstream_addr":"$upstream_addr",'
          '"upstream_status":"$upstream_status",'
          '"upstream_response_time":"$upstream_response_time",'
          '"referer":"$http_referer",'
          '"user_agent":"$http_user_agent"'
        '}';

      access_log /dev/stdout json_combined;     # ★ access log → stdout

      sendfile on;
      keepalive_timeout 65;

      # ── 서비스 ──────────────────────────────────────────
      server {
        listen 80;

        location = /healthz {                   # probe 요청은 로그에서 제외 (노이즈 제거)
          access_log off;
          return 200 "ok";
        }

        location / {
          proxy_pass http://backend:8080;       # 실제 설정으로 교체
          proxy_set_header X-Request-ID $request_id;
        }
      }

      # ── 메트릭 전용 (Pod 내부에서만 접근) ────────────────
      server {
        listen 127.0.0.1:8080;
        location = /stub_status {
          stub_status;
          access_log off;
        }
      }
    }
```

```yaml
# Deployment 일부
spec:
  template:
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          volumeMounts:
            - name: nginx-conf
              mountPath: /etc/nginx/nginx.conf
              subPath: nginx.conf
          # ⚠️ /var/log/nginx 에 volume 마운트 하지 않기
      volumes:
        - name: nginx-conf
          configMap:
            name: nginx-conf
```

**JSON 필드 타입 설계 (OpenSearch 매핑 충돌 방지)**

| 필드 | 타입 | 이유 |
|---|---|---|
| `status`, `body_bytes_sent`, `request_time` | 숫자 (따옴표 없음) | 항상 숫자가 보장됨. 범위 검색·백분위 집계 가능 |
| `upstream_response_time`, `upstream_status` | **문자열** | upstream이 없으면 `-`, 재시도하면 `0.010, 0.003`처럼 쉼표 목록이 됨 → 숫자로 두면 매핑 충돌·파싱 실패 |
| `x_forwarded_for` | 문자열 | 쉼표 목록 가능 |

> `subPath`로 마운트한 ConfigMap은 **수정해도 Pod에 자동 반영되지 않습니다.**
> `kubectl rollout restart deploy/<name>`으로 재시작하거나, Deployment에 설정 해시 annotation을 넣어 롤링되게 하세요.

### 방법 B: Dockerfile에서 심볼릭 링크

공식 이미지와 같은 방식입니다. 설정 파일은 그대로 두고, 그 경로가 stdout을 가리키게 합니다.

```dockerfile
FROM your-registry/base-nginx:1.27

RUN mkdir -p /var/log/nginx \
 && ln -sf /dev/stdout /var/log/nginx/access.log \
 && ln -sf /dev/stderr /var/log/nginx/error.log
```

- nginx.conf가 `/var/log/nginx/access.log`를 쓰고 있다면 설정을 바꾸지 않아도 됩니다.
- 로그 포맷은 그대로(combined 텍스트)이므로, 필드를 뽑으려면 Fluent Bit에 `nginx` 파서가 추가로 필요합니다.
- 이 경우에도 **해당 경로에 volume을 마운트하면 링크가 가려집니다.**

### 방법 C: 커스텀 이미지 (설정까지 포함)

```dockerfile
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/nginx.conf      # 방법 A의 JSON 설정
RUN nginx -t                               # 빌드 시점에 문법 검증
```

설정이 이미지에 고정되므로 바꿀 때마다 다시 빌드해야 합니다. 여러 서비스에 표준 nginx를 배포하는 경우에 적합합니다.
운영에서는 보통 **C(기본 설정 포함 이미지) + A(서비스별 server 블록만 ConfigMap)** 조합을 많이 씁니다.

### 방법 D: tail 사이드카 (최후 수단)

```yaml
containers:
  - name: nginx
    volumeMounts: [{ name: nginx-logs, mountPath: /var/log/nginx }]
  - name: access-log-tailer
    image: busybox:1.36
    args: [/bin/sh, -c, "tail -n0 -F /var/log/nginx/access.log"]
    volumeMounts: [{ name: nginx-logs, mountPath: /var/log/nginx, readOnly: true }]
volumes:
  - name: nginx-logs
    emptyDir: { sizeLimit: 500Mi }
```

- 로그가 파일과 stdout에 **두 번 저장**되고, 파일 로테이션이 없어 `sizeLimit`을 넘으면 **Pod가 Evict됩니다.**
- nginx 설정을 절대 바꿀 수 없을 때만 사용하세요.

---

## 3. Fluent Bit 측 확인

이미 앱 로그를 수집하고 있다면 nginx 컨테이너 로그도 같은 경로(`/var/log/containers/*.log`)로 수집됩니다.
JSON이 `log` 문자열 안에 그대로 들어가지 않고 **필드로 펼쳐지도록** 다음 설정을 확인하세요.

```ini
[INPUT]
    Name              tail
    Path              /var/log/containers/*.log
    multiline.parser  cri, docker          # containerd → cri
    Tag               kube.*

[FILTER]
    Name                kubernetes
    Match               kube.*
    Merge_Log           On                 # ★ log 필드가 JSON이면 파싱해서 최상위 필드로
    Merge_Log_Key       nginx              # (선택) nginx.status 처럼 하위 키로 모으기 → 다른 앱과 충돌 방지
    Keep_Log            Off
    K8S-Logging.Parser  On                 # Pod annotation 으로 파서 지정 허용
```

- `Merge_Log_Key`를 쓰지 않으면 `status` 같은 필드가 최상위에 생겨, **다른 앱의 같은 이름 필드와 타입이 충돌**할 수 있습니다.
  nginx 로그만 별도 인덱스로 보내거나, `Merge_Log_Key`로 네임스페이스를 나누세요.
- access log는 `stream: stdout`, error log는 `stream: stderr`로 구분됩니다.

OpenSearch에서 확인하기:

```
kubernetes.container_name:nginx AND nginx.status >= 500
```

---

> 이 문서는 nginx 공식 이미지, nginx-prometheus-exporter 1.x, prometheus-nginxlog-exporter, Fluent Bit 2.x/3.x 문서를 바탕으로 작성했으며, 실제 클러스터에서 실행하지는 않았습니다.
> 이미지 태그, exporter 설정 문법, 메트릭 이름은 사용하는 버전의 릴리스 문서와 `/metrics` 출력으로 확인 후 적용하세요.

---

⬅ [개요 & 적용 순서](observability/nginx/overview.md) · [2. Prometheus 메트릭 (사이드카)](observability/nginx/prometheus-metrics.md) ➡
