# K8s nginx ③ Grafana 이상치 탐지

> 📚 **K8s nginx 모니터링 시리즈** · [개요](observability/nginx/overview.md) › [로그 stdout](observability/nginx/logs-stdout.md) › [Prometheus 메트릭](observability/nginx/prometheus-metrics.md) › [Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md)

---


## 1. 핵심 패널 (PromQL)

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

## 2. "이상치" 판단: 고정 임계값 + 통계 기반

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

## 3. 로그로 드릴다운 (OpenSearch 데이터소스)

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

> 이 문서는 nginx 공식 이미지, nginx-prometheus-exporter 1.x, prometheus-nginxlog-exporter, Fluent Bit 2.x/3.x 문서를 바탕으로 작성했으며, 실제 클러스터에서 실행하지는 않았습니다.
> 이미지 태그, exporter 설정 문법, 메트릭 이름은 사용하는 버전의 릴리스 문서와 `/metrics` 출력으로 확인 후 적용하세요.

---

⬅ [2. Prometheus 메트릭 (사이드카)](observability/nginx/prometheus-metrics.md)
