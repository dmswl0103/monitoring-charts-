# monitoring-charts-

CloudWave 아키텍처의 표준 모니터링 및 보안 관측성(Observability) 파이프라인을 구축하기 위한 통합 Helm 설정 저장소입니다.

> 🔗 **상세 구축기 및 트러블슈팅 리뷰** > 본 프로젝트의 세부적인 재구성 과정과 기술적 고민은 [Velog 연재 시리즈 (Cloud-Wave-Review)](https://velog.io/@dmswl139/series/Cloud-Wave-Review)에서 상세히 확인하실 수 있습니다.

---

## 1. 전체 아키텍처 및 파이프라인 개요
본 시스템은 **수집 → 저장 → 시각화**의 표준적인 데이터 파이프라인을 따르며, 텔레메트리 데이터와 런타임 보안 이벤트를 격리 및 연계하여 처리합니다.

* **Telemetry 데이터 파이프라인**
  * 애플리케이션 → `OpenTelemetry Collector` 순으로 통합 수집
  * 수집된 데이터는 성격에 따라 분기 저장: `Metric은 Mimir`, `Trace는 Tempo`, `Log는 Loki`로 라우팅
* **보안 이벤트 파이프라인**
  * `Falco` 감지 → `FalcoSidekick`을 거쳐 통합 로그 저장소인 `Loki`로 전송
  * 실시간 대응을 위해 내부 커뮤니케이션 채널(`Slack`)로 동시 분기 알림 처리
* **시각화 (Visualization)**
  * `Grafana`가 독립된 백엔드 데이터 소스(Mimir, Tempo, Loki)를 유기적으로 격리 및 연계하여 단일 대시보드 환경에서 통합 모니터링 수행

---

## 2. 파일 구성 및 역할
* **`my-falco.yaml`**: 인프라 기동 후 Falco 런타임 보안 이벤트를 수집하고, Grafana 모니터링 스택과 유기적으로 연결하기 위한 핵심 Helm 통합 설정 파일입니다.

---

## 3. 인프라 기동 및 데이터 검증 방법 (Grafana)
인프라가 정상적으로 프로비저닝된 후, 각 백엔드(Loki, Tempo, Mimir) 데이터가 Grafana 웹 UI에 정상적으로 유입되는지 검증합니다.

### 1) Grafana 포트 포워딩
터미널에서 아래 명령어를 입력하여 로컬 호스트와 Grafana 서비스를 연결합니다.
```bash
kubectl port-forward svc/grafana 3000:80 -n logging