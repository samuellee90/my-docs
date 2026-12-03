# K8s nginx 모니터링: 개요 & 적용 순서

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

## 시리즈 구성

| 단계 | 문서 | 내용 | 수준 |
|---|---|---|---|
| 1 | [access.log → stdout 출력](observability/nginx/logs-stdout.md) | 원인 확인, ConfigMap/Dockerfile/사이드카 비교, JSON 로그 포맷, Fluent Bit | 입문 |
| 2 | [Prometheus 메트릭 (사이드카)](observability/nginx/prometheus-metrics.md) | stub_status exporter 한계, 로그 기반 메트릭, Deployment 전체, PodMonitor | 중급 |
| 3 | [Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md) | PromQL 패널, Z-score·주간 비교, 알림 규칙, OpenSearch 드릴다운 | 중급~심화 |

---

## 6. 단계별 적용 순서

| 단계 | 작업 | 효과 | 소요 |
|---|---|---|---|
| **1** | ConfigMap으로 JSON access log → stdout ([1. 로그 stdout](observability/nginx/logs-stdout.md)) | 기존 Fluent Bit → OpenSearch로 바로 수집. Grafana(OpenSearch)로 5xx·지연 조회 가능 | 짧음 |
| **2** | stub_status + `nginx-prometheus-exporter` 사이드카 ([2. 메트릭](observability/nginx/prometheus-metrics.md)) | 다운·연결 포화 알림 | 짧음 |
| **3** | syslog + `nginxlog-exporter` 사이드카 ([2. 메트릭](observability/nginx/prometheus-metrics.md)) | 에러율·p95 메트릭 기반 **실시간 이상치 알림** | 보통 |
| 4 | recording rule + Z-score / 주간 비교 알림 ([3. Grafana](observability/nginx/grafana-anomaly.md)) | 고정 임계값으로 못 잡는 패턴 탐지 | 보통 |

> 1단계만 해도 OpenSearch 집계로 이상치를 볼 수 있습니다. 다만 로그 집계는 수집 지연과 쿼리 비용이 있으므로,
> **빠른 탐지와 알림은 메트릭(3단계)**, **원인 분석은 로그(1단계)** 로 역할을 나누는 것이 핵심입니다.

---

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
---

[1. access.log → stdout 출력](observability/nginx/logs-stdout.md) ➡
