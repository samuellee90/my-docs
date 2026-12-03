# K8s nginx 로그 stdout + Prometheus 메트릭 (이상치 탐지)

> 📦 이 문서는 내용이 길어서 **단계별 4개 문서로 나눠 옮겼습니다.**

| 문서 | 내용 |
|---|---|
| [개요 & 적용 순서](observability/nginx/overview.md) | 결론, 목표 아키텍처, 단계별 적용 순서, 체크리스트 |
| [① access.log → stdout 출력](observability/nginx/logs-stdout.md) | ConfigMap/Dockerfile/사이드카 비교, JSON 로그, Fluent Bit |
| [② Prometheus 메트릭 (사이드카)](observability/nginx/prometheus-metrics.md) | stub_status exporter, 로그 기반 메트릭, PodMonitor |
| [③ Grafana 이상치 탐지](observability/nginx/grafana-anomaly.md) | PromQL, Z-score, 알림 규칙, OpenSearch 드릴다운 |
