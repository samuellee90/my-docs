# K8s nginx ② Prometheus 메트릭 (사이드카)

> 📚 **K8s nginx 모니터링 시리즈** · [개요](observability/nginx/overview.md) › [로그 stdout](observability/nginx/logs-stdout.md) › [Prometheus 메트릭](observability/nginx/prometheus-metrics.md) › [Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md)

---


## 1. 기본 메트릭 사이드카만으로 충분한가?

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

## 2. 로그 기반 메트릭: 3가지 선택지

| 방법 | 구성 | 장점 | 단점 |
|---|---|---|---|
| **① `prometheus-nginxlog-exporter` 사이드카** | nginx → syslog(UDP 로컬) → exporter | Pod 단위로 독립. 상태 코드·지연 히스토그램 제공. 파일 불필요 | 사이드카 추가 |
| ② Fluent Bit `log_to_metrics` | 기존 Fluent Bit에서 로그 → 메트릭 변환 | 사이드카 없음, 이미 운영 중인 구성 재사용 | Fluent Bit 설정이 복잡해지고, 수집 지연·장애가 메트릭에도 영향 |
| ③ VTS 모듈 / OpenTelemetry 모듈 | nginx를 모듈 포함해 재빌드 | nginx 자체에서 정확한 메트릭 | 커스텀 빌드 유지보수 부담 |

> 💡 nginx가 **ingress-nginx 컨트롤러**라면 이 작업이 필요 없습니다.
> 컨트롤러가 이미 `:10254/metrics`에서 `nginx_ingress_controller_requests`(status 라벨)와 요청 시간 히스토그램을 제공합니다.

이 문서는 **stub_status exporter + ① nginxlog-exporter 사이드카**로 구성합니다.

## 3. 전체 Deployment (nginx + 사이드카 2개)

nginx.conf에 syslog 출력을 **한 줄 추가**합니다. stdout 출력은 그대로 유지합니다.
`access_log`는 여러 번 선언할 수 있습니다.

```nginx
# ① 로그 문서(방법 A)의 nginx.conf http { } 안에 추가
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

## 4. 노출되는 주요 메트릭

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

## 5. Prometheus 수집 설정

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

> 이 문서는 nginx 공식 이미지, nginx-prometheus-exporter 1.x, prometheus-nginxlog-exporter, Fluent Bit 2.x/3.x 문서를 바탕으로 작성했으며, 실제 클러스터에서 실행하지는 않았습니다.
> 이미지 태그, exporter 설정 문법, 메트릭 이름은 사용하는 버전의 릴리스 문서와 `/metrics` 출력으로 확인 후 적용하세요.

---

⬅ [1. access.log → stdout 출력](observability/nginx/logs-stdout.md) · [3. Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md) ➡
