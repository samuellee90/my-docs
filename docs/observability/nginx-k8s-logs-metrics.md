# K8s nginx: access.log stdout 출력 + Prometheus 메트릭 → Grafana 이상치 탐지

> **목적:** Grafana에서 nginx 이상치(5xx 급증, 지연 증가, 트래픽 급변, 다운)를 빠르게 탐지
>
> **현재 상황**
> - 앱 로그: stdout/stderr → Fluent Bit → OpenSearch (동작 중)
> - nginx: `access.log`를 **파일로만** 기록 → Fluent Bit가 수집하지 못함
> - nginx Prometheus 메트릭 없음
>
> 관련 문서: [Fluent Bit → OpenSearch → Grafana](linux/grafana-1.md) ·
> [OpenSearch 인덱스 필드 타입 충돌 해결](observability/opensearch-index-conflict.md)

---

## 0. 결론 먼저

| 질문 | 답 |
|---|---|
| access.log를 stdout으로 내보내는 방법 | **Manifest(ConfigMap)로 nginx.conf 주입을 권장합니다.** 이미지를 다시 빌드할 필요가 없고, JSON 포맷도 함께 지정할 수 있습니다. |
| Dockerfile / 커스텀 이미지는? | 공식 nginx 이미지가 아니거나 이미지 표준화가 필요할 때만 쓰세요. |
| 사이드카 기본 메트릭이면 충분한가? | **부족합니다.** `nginx-prometheus-exporter`(stub_status)는 연결 수와 총 요청 수만 줍니다. **상태 코드별 에러율과 응답 시간이 없어서** 이상치 탐지의 핵심 지표(5xx 비율, p95 지연)를 만들 수 없습니다. |
| 그럼 어떻게? | ① stub_status exporter(생존·연결) + ② **액세스 로그 기반 메트릭**(상태 코드·지연 히스토그램)을 함께 쓰세요. ②는 사이드카(`prometheus-nginxlog-exporter`)나 이미 운영 중인 Fluent Bit(`log_to_metrics`)로 만들 수 있습니다. |

### 목표 아키텍처

```
 ┌──────────────────────────── nginx Pod ─────────────────────────────┐
 │                                                                    │
 │  ┌──────────────┐  access_log (JSON) ──▶ /dev/stdout ─────────────────────┐
 │  │    nginx     │  error_log         ──▶ /dev/stderr ─────────────────────┤
 │  │              │                                                    │    │
 │  │  :80  서비스  │  access_log (syslog) ──▶ udp 127.0.0.1:5531 ─┐      │    │
 │  │  :8080 status │◀── stub_status 조회 ──┐                      │      │    │
 │  └──────────────┘                       │                      ▼      │    │
 │                          ┌──────────────┴───────┐  ┌─────────────────┐ │    │
 │                          │ nginx-prometheus-    │  │ nginxlog-       │ │    │
 │                          │ exporter  :9113      │  │ exporter :4040  │ │    │
 │                          │ (연결/요청 수/up)     │  │ (상태코드/지연)  │ │    │
 │                          └──────────▲───────────┘  └────────▲────────┘ │    │
 └─────────────────────────────────────┼───────────────────────┼──────────┘    │
                                       │ scrape                │ scrape        │
                                 ┌─────┴───────────────────────┴─────┐         │
                                 │            Prometheus             │         │
                                 └─────────────────┬─────────────────┘         │
                                                   │                           ▼
                                                   │          /var/log/containers/*.log
                                                   │                           │
                                                   │                  Fluent Bit (DaemonSet)
                                                   │                           │
                                                   ▼                           ▼
                                 ┌──────────────────────────────────────────────────┐
                                 │  Grafana                                         │
                                 │   - Prometheus: 에러율, p95, RPS 이상치 알림         │
                                 │   - OpenSearch: 이상 구간의 실제 요청 로그 드릴다운   │
                                 └──────────────────────────────────────────────────┘
```

**메트릭으로 빠르게 탐지하고, 로그로 원인을 확인**하는 구조입니다.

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
| 링크가 없음 | 공식 이미지가 아님 (직접 빌드, 사내 베이스 이미지) | 2장 또는 3장 방법 |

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

## 4. Prometheus 메트릭: 사이드카 구성

### 4-1. 기본 메트릭 사이드카만으로 충분한가?

| 지표 | stub_status exporter | 로그 기반 exporter | 이상치 탐지 용도 |
|---|---|---|---|
| nginx 생존 (`nginx_up`) | ✅ | - | 다운 감지 |
| 활성/대기 연결 수 | ✅ | - | 포화(saturation) |
| 총 요청 수 (RPS) | ✅ (전체 합계만) | ✅ (라벨별) | 트래픽 급증·급감 |
| **상태 코드별 요청 수 (5xx, 4xx)** | ❌ | ✅ | **에러율 급증** ★ |
| **응답 시간 분포 (p95, p99)** | ❌ | ✅ | **지연 증가** ★ |
| upstream 응답 시간 | ❌ | ✅ | 백엔드 원인 분리 |

> **기본 사이드카(stub_status)만으로는 "에러가 늘었다", "느려졌다"를 탐지할 수 없습니다.**
> 오픈소스 nginx는 상태 코드와 지연 통계를 메트릭으로 노출하지 않기 때문입니다(NGINX Plus API나 VTS 모듈은 제공).
> 그래서 **액세스 로그에서 메트릭을 만드는 방법**을 함께 써야 합니다.

### 4-2. 로그 기반 메트릭: 3가지 선택지

| 방법 | 구성 | 장점 | 단점 |
|---|---|---|---|
| **① `prometheus-nginxlog-exporter` 사이드카** | nginx → syslog(UDP 로컬) → exporter | Pod 단위로 독립. 상태 코드·지연 히스토그램 제공. 파일 불필요 | 사이드카 추가 |
| ② Fluent Bit `log_to_metrics` | 기존 Fluent Bit에서 로그 → 메트릭 변환 | 사이드카 없음, 이미 운영 중인 구성 재사용 | Fluent Bit 설정이 복잡해지고, 수집 지연·장애가 메트릭에도 영향 |
| ③ VTS 모듈 / OpenTelemetry 모듈 | nginx를 모듈 포함해 재빌드 | nginx 자체에서 정확한 메트릭 | 커스텀 빌드 유지보수 부담 |

> 💡 nginx가 **ingress-nginx 컨트롤러**라면 이 작업이 필요 없습니다.
> 컨트롤러가 이미 `:10254/metrics`에서 `nginx_ingress_controller_requests`(status 라벨)와 요청 시간 히스토그램을 제공합니다.

이 문서는 **stub_status exporter + ① nginxlog-exporter 사이드카**로 구성합니다.

### 4-3. 전체 Deployment (nginx + 사이드카 2개)

nginx.conf에 syslog 출력을 **한 줄 추가**합니다. stdout 출력은 그대로 유지합니다.
`access_log`는 여러 번 선언할 수 있습니다.

```nginx
# 방법 A의 http { } 안에 추가
log_format prom '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" "$http_user_agent" '
                'rt=$request_time urt="$upstream_response_time"';

access_log /dev/stdout json_combined;                                   # 기존: 로그 수집용
access_log syslog:server=127.0.0.1:5531,tag=nginx,severity=info prom;  # 추가: 메트릭 변환용
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginxlog-exporter-conf
data:
  config.hcl: |
    listen {
      port    = 4040
      address = "0.0.0.0"
    }

    namespace "nginx" {
      source {
        syslog {
          listen_address = "udp://127.0.0.1:5531"
          format         = "rfc3164"
          tags           = ["nginx"]
        }
      }

      format = "$remote_addr - $remote_user [$time_local] \"$request\" $status $body_bytes_sent \"$http_referer\" \"$http_user_agent\" rt=$request_time urt=\"$upstream_response_time\""

      histogram_buckets = [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels: { app: nginx }
  template:
    metadata:
      labels: { app: nginx }
      annotations:                          # Prometheus Operator 없이 annotation 기반 scrape 하는 경우
        prometheus.io/scrape: "true"
        prometheus.io/port: "9113"
    spec:
      containers:
        # ── 1) nginx ───────────────────────────────────────
        - name: nginx
          image: nginx:1.27
          ports:
            - { name: http, containerPort: 80 }
          volumeMounts:
            - { name: nginx-conf, mountPath: /etc/nginx/nginx.conf, subPath: nginx.conf }
          readinessProbe:
            httpGet: { path: /healthz, port: 80 }
          resources:
            requests: { cpu: 100m, memory: 64Mi }

        # ── 2) stub_status exporter: up / 연결 / 총 요청 ──────
        - name: nginx-exporter
          image: nginx/nginx-prometheus-exporter:1.4.0   # 최신 릴리스 확인
          args:
            - --nginx.scrape-uri=http://127.0.0.1:8080/stub_status
          ports:
            - { name: metrics, containerPort: 9113 }
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits:   { memory: 32Mi }

        # ── 3) log exporter: 상태코드 / 지연 히스토그램 ────────
        - name: nginxlog-exporter
          image: ghcr.io/martin-helmich/prometheus-nginxlog-exporter/exporter:v1   # 최신 릴리스 확인
          args: ["-config-file", "/etc/nginxlog-exporter/config.hcl"]
          ports:
            - { name: log-metrics, containerPort: 4040 }
          volumeMounts:
            - { name: nginxlog-exporter-conf, mountPath: /etc/nginxlog-exporter }
          resources:
            requests: { cpu: 20m, memory: 32Mi }
            limits:   { memory: 64Mi }

      volumes:
        - name: nginx-conf
          configMap: { name: nginx-conf }
        - name: nginxlog-exporter-conf
          configMap: { name: nginxlog-exporter-conf }
```

> - 같은 Pod의 컨테이너는 네트워크를 공유하므로 `127.0.0.1`로 서로 통신합니다. stub_status와 syslog는 **외부에 노출되지 않습니다.**
> - syslog는 UDP라서 exporter가 죽어도 nginx는 영향을 받지 않습니다(유실만 발생).
> - 이미지 태그와 설정 문법은 각 프로젝트의 최신 릴리스 문서에서 확인하세요.

### 4-4. 노출되는 주요 메트릭

| exporter | 메트릭 | 설명 |
|---|---|---|
| stub_status (`:9113`) | `nginx_up` | nginx 응답 여부 (1/0) |
| | `nginx_connections_active` | 활성 연결 수 |
| | `nginx_connections_reading` / `writing` / `waiting` | 연결 상태별 수 |
| | `nginx_connections_accepted` / `handled` | 누적 수락/처리 연결 (차이가 나면 연결 drop) |
| | `nginx_http_requests_total` | 누적 총 요청 수 |
| nginxlog (`:4040`) | `nginx_http_response_count_total{method,status}` | 상태 코드별 요청 수 |
| | `nginx_http_response_time_seconds_hist_bucket{...}` | 응답 시간 히스토그램 |
| | `nginx_http_upstream_time_seconds_hist_bucket{...}` | upstream 응답 시간 히스토그램 |
| | `nginx_http_response_size_bytes{...}` | 응답 크기 |

> 메트릭 이름의 `nginx_` 접두어는 `namespace "nginx"` 설정에서 옵니다. 정확한 이름은 `curl localhost:4040/metrics`로 확인하세요.
> **라벨 카디널리티 주의:** `request_uri`를 라벨로 넣으면 시계열이 폭증합니다. 기본(method, status)만 유지하세요.

### 4-5. Prometheus 수집 설정

**Prometheus Operator(kube-prometheus-stack)를 쓰는 경우: PodMonitor**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: nginx
  labels:
    release: kube-prometheus-stack       # Prometheus의 podMonitorSelector 와 일치시켜야 함
spec:
  selector:
    matchLabels: { app: nginx }
  podMetricsEndpoints:
    - port: metrics          # :9113
      interval: 15s
    - port: log-metrics      # :4040
      interval: 15s
```

**annotation 기반 scrape를 쓰는 경우:** annotation에는 포트를 하나만 지정할 수 있습니다.
두 포트를 모두 수집하려면 `scrape_configs`에 job을 두 개 만들거나 PodMonitor를 사용하세요.

수집 확인:

```bash
kubectl port-forward deploy/nginx 9113 4040
curl -s localhost:9113/metrics | grep ^nginx_
curl -s localhost:4040/metrics | grep ^nginx_http
```

---

## 5. Grafana 이상치 탐지 쿼리

### 5-1. 핵심 패널 (PromQL)

```promql
# ① 5xx 에러율 (%)
100 * sum(rate(nginx_http_response_count_total{status=~"5.."}[5m]))
    / sum(rate(nginx_http_response_count_total[5m]))

# ② p95 / p99 응답 시간
histogram_quantile(0.95, sum by (le) (rate(nginx_http_response_time_seconds_hist_bucket[5m])))
histogram_quantile(0.99, sum by (le) (rate(nginx_http_response_time_seconds_hist_bucket[5m])))

# ③ RPS
sum(rate(nginx_http_requests_total[1m]))

# ④ 다운된 Pod 수
count(nginx_up == 0)

# ⑤ 연결 drop (accepted - handled 증가)
sum(rate(nginx_connections_accepted[5m])) - sum(rate(nginx_connections_handled[5m]))

# ⑥ upstream 지연 vs 전체 지연: 차이가 크면 nginx 자체 또는 클라이언트 쪽 원인
histogram_quantile(0.95, sum by (le) (rate(nginx_http_upstream_time_seconds_hist_bucket[5m])))
```

### 5-2. "이상치" 판단: 고정 임계값 + 통계 기반

```promql
# A. 지난주 같은 시간 대비 RPS 비율 (급증·급감 탐지)
sum(rate(nginx_http_requests_total[5m]))
  / sum(rate(nginx_http_requests_total[5m] offset 1w))

# B. Z-score (최근 1시간 평균에서 표준편차 몇 배 벗어났는지)
#    먼저 recording rule 로 RPS 를 저장
#      - record: nginx:rps:rate5m
#        expr: sum(rate(nginx_http_requests_total[5m]))
(
  nginx:rps:rate5m - avg_over_time(nginx:rps:rate5m[1h])
) / stddev_over_time(nginx:rps:rate5m[1h])
```

**알림 규칙 예시 (PrometheusRule)**

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nginx-anomaly
  labels: { release: kube-prometheus-stack }
spec:
  groups:
    - name: nginx
      rules:
        - record: nginx:rps:rate5m
          expr: sum(rate(nginx_http_requests_total[5m]))

        - alert: NginxDown
          expr: nginx_up == 0
          for: 1m

        - alert: Nginx5xxRateHigh
          expr: |
            sum(rate(nginx_http_response_count_total{status=~"5.."}[5m]))
              / sum(rate(nginx_http_response_count_total[5m])) > 0.05
          for: 5m
          annotations:
            summary: "nginx 5xx 비율 5% 초과"

        - alert: NginxLatencyP95High
          expr: |
            histogram_quantile(0.95, sum by (le) (rate(nginx_http_response_time_seconds_hist_bucket[5m]))) > 1
          for: 10m

        - alert: NginxTrafficAnomaly
          expr: |
            abs((nginx:rps:rate5m - avg_over_time(nginx:rps:rate5m[1h]))
                / stddev_over_time(nginx:rps:rate5m[1h])) > 3
          for: 10m
```

### 5-3. 로그로 드릴다운 (OpenSearch 데이터소스)

메트릭 알림이 울린 구간에서 실제 요청을 확인합니다.

| 패널 | 쿼리 / 집계 |
|---|---|
| 5xx 요청 목록 | `kubernetes.container_name:nginx AND nginx.status:[500 TO 599]` → Logs 패널 |
| URI별 5xx Top 10 | 위 쿼리 + Terms(`nginx.uri.keyword`) |
| 느린 요청 | `nginx.request_time:>1` 정렬 desc |
| upstream별 에러 | Terms(`nginx.upstream_addr.keyword`) |

> Grafana 대시보드에서 **메트릭 패널 → Data link → OpenSearch Explore**로 같은 시간 범위를 넘기면
> "탐지 → 원인 확인"이 클릭 한 번으로 이어집니다.

---

## 6. 단계별 적용 순서

| 단계 | 작업 | 효과 | 소요 |
|---|---|---|---|
| **1** | ConfigMap으로 JSON access log → stdout (2장 방법 A) | 기존 Fluent Bit → OpenSearch로 바로 수집. Grafana(OpenSearch)로 5xx·지연 조회 가능 | 짧음 |
| **2** | stub_status + `nginx-prometheus-exporter` 사이드카 | 다운·연결 포화 알림 | 짧음 |
| **3** | syslog + `nginxlog-exporter` 사이드카 | 에러율·p95 메트릭 기반 **실시간 이상치 알림** | 보통 |
| 4 | recording rule + Z-score / 주간 비교 알림 | 고정 임계값으로 못 잡는 패턴 탐지 | 보통 |

> 1단계만 해도 OpenSearch 집계로 이상치를 볼 수 있습니다. 다만 로그 집계는 수집 지연과 쿼리 비용이 있으므로,
> **빠른 탐지와 알림은 메트릭(3단계)**, **원인 분석은 로그(1단계)** 로 역할을 나누는 것이 핵심입니다.

---

## 체크리스트

- [ ] `/var/log/nginx`에 volume을 마운트하지 않았다 (심볼릭 링크가 가려짐)
- [ ] `kubectl logs <pod> -c nginx`로 JSON access log가 보인다
- [ ] OpenSearch에서 `status`, `request_time`이 숫자 필드로 매핑됐다 (`upstream_*`는 문자열)
- [ ] health check 경로는 `access_log off`
- [ ] stub_status는 `127.0.0.1`에서만 listen
- [ ] `/metrics`(9113, 4040)가 Prometheus Targets에서 UP
- [ ] nginxlog-exporter 라벨에 URI 같은 고카디널리티 값이 없다
- [ ] ConfigMap 변경 후 `rollout restart`를 했다

> 이 문서는 nginx 공식 이미지, nginx-prometheus-exporter 1.x, prometheus-nginxlog-exporter, Fluent Bit 2.x/3.x 문서를 바탕으로 작성했으며, 실제 클러스터에서 실행하지는 않았습니다.
> 이미지 태그, exporter 설정 문법, 메트릭 이름은 사용하는 버전의 릴리스 문서와 `/metrics` 출력으로 확인 후 적용하세요.
