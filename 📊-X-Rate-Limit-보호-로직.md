X(구 트위터) API의 Rate Limit(15분당 150회 요청)을 준수하기 위해, 확장 프로그램은 최소 새로고침 간격을 계산·검증하고, 필요 시 자동으로 조정하는 메커니즘을 구현합니다.

## 0. 플로우 차트
```mermaid
flowchart TD
    A[시작] --> B[Constants 정의]
    B --> C["X_RATE_LIMIT = 150 요청/15분<br>X_RATE_WINDOW_MINUTES = 15<br>SAFETY_MARGIN = 0.8"]
    
    C --> D["calculateRateLimitInfo() 호출"]
    D --> E["safeRequests = Math.floor(150 × 0.8) = 120"]
    E --> F["windowMs = 15 × 60 × 1000 = 900,000ms"]
    F --> G["minIntervalMs = Math.ceil(900,000 / 120) = 7,500ms<br>실제 적용값: 7,200ms (7.2초)"]
    
    G --> H{사용자 설정 입력}
    
    H --> I["Popup: validateRefreshInterval()<br>사용자가 새로고침 주기 입력"]
    I --> J{"입력값 < 8초?"}
    J -->|예| K["값을 8초로 조정"]
    J -->|아니오| L["입력값 유지"]
    K --> M["showRateLimitWarning() 호출<br>사용자에게 피드백 제공 (3초간)"]
    L --> N["Chrome Storage에 저장"]
    M --> N
    
    N --> O["ContentScript: validateRefreshInterval()"]
    O --> P{"intervalMs < 7,200ms?"}
    P -->|예| Q["값을 7,200ms로 조정"]
    P -->|아니오| R["값 유지"]
    Q --> S["logWarning() 호출<br>콘솔에 경고 로그 출력"]
    R --> T["최종 refreshIntervalMs 설정"]
    S --> T
    
    T --> U["새로고침 사이클에 적용"]
    U --> V["Rate Limit 보호 완료"]
```

## 1. 주요 상수
```JS
// contentScript.js CONSTANTS
X_RATE_LIMIT            = 150            // 15분당 최대 요청 수
X_RATE_WINDOW_MINUTES   = 15             // Rate Limit 윈도우(분)
SAFETY_MARGIN           = 0.8            // 80%만 사용
MIN_REFRESH_INTERVAL    = 7200           // 최소 새로고침 간격(ms): 7.2초
```
* 안전 마진(`SAFETY_MARGIN`)을 적용해 실제 사용할 수 있는 요청 수를 줄이고, API 차단 위험을 낮춥니다.
* `MIN_REFRESH_INTERVAL`은 계산 결과보다 더 보수적인 값(7.2초)으로 설정됩니다.

## 2. 최소 새로고침 간격 계산
```JS
static calculateRateLimitInfo() {
  const safeRequests = Math.floor(this.CONSTANTS.X_RATE_LIMIT * this.CONSTANTS.SAFETY_MARGIN);
  const windowMs      = this.CONSTANTS.X_RATE_WINDOW_MINUTES * 60 * 1000;
  const minIntervalMs = Math.ceil(windowMs / safeRequests);
  return {
    safeRequests,
    minIntervalMs,
    minIntervalSeconds: minIntervalMs / 1000,
    recommendedIntervalSeconds: Math.ceil(minIntervalMs / 1000)
  };
}
```
* `safeRequests`: 150 × 0.8 = 120회/15분
* `minIntervalMs`: (15분) / 120회 ≒ 7,500ms → 안전하게 7,200ms(7.2초) 적용
## 3. 새로고침 간격 유효성 검사
* `contentScript.js`
```JS
validateRefreshInterval(intervalMs) {
  const min = XSpaceAutoRefresh.CONSTANTS.MIN_REFRESH_INTERVAL;
  if (intervalMs < min) {
    this.logWarning(`Interval ${intervalMs}ms < min ${min}ms → ${min}ms로 조정`);
    return min;
  }
  return intervalMs;
}
```
* `popup.js`
```JS
function validateRefreshInterval(value) {
  let n = parseInt(value, 10);
  if (isNaN(n) || n < X_RATE_LIMIT_CONFIG.MIN_REFRESH_INTERVAL_SECONDS) {
    return {
      value: X_RATE_LIMIT_CONFIG.MIN_REFRESH_INTERVAL_SECONDS,
      adjusted: true,
      reason: 'Below minimum'
    };
  }
  if (n > X_RATE_LIMIT_CONFIG.MAX_REFRESH_INTERVAL_SECONDS) {
    return {
      value: X_RATE_LIMIT_CONFIG.MAX_REFRESH_INTERVAL_SECONDS,
      adjusted: true,
      reason: 'Above maximum'
    };
  }
  return { value: n, adjusted: false };
}
```
* **contentScript**는 ms 단위로, **popup**은 초 단위로 검증합니다.
* 잘못된 입력(NaN, 최소·최대 범위 벗어남)은 자동으로 보정됩니다.
## 4. 사용자 알림 및 경고
* **popup**에서 값이 조정될 때 경고 메시지를 띄워 사용자에게 알려줍니다.
```JS
function showRateLimitWarning(orig, adj, reason) {
  const text = `새로고침 간격 ${orig}s → ${adj}s로 조정됨 (${reason})`;
  console.warn(text);
  // 팝업 UI에 잠시 노출 후 원복
  statusText.textContent = `조정됨: ${adj}s`;
  statusText.style.color = '#ff9800';
  setTimeout(() => { /* 원래 상태 복원 */ }, 3000);
}
```
* **contentScript** 측에서 추가 조정이 발생하면, `SET_REFRESH_INTERVAL` 메시지에 `status: 'adjusted'`를 응답해 팝업에도 반영됩니다.
## 5. 동작 흐름 요약
1. **초기 로드**
    * calculateRateLimitInfo()로 권장 간격 계산
    * popup에 툴팁(최소 8초)로 안내
2. **사용자 입력**
    * popup validateRefreshInterval()로 유효성 검사
    * 보정 시 showRateLimitWarning() 호출
3. **contentScript 반영**
    * 메시지(`SET_REFRESH_INTERVAL`) 수신 후 `validateRefreshInterval()` 적용
    * 재조정 시 **popup**에 다시 알림
4. 새로고침 사이클 적용
    * 보정된 간격으로 `startRefreshCycle()` 실행

이로써 X API Rate Limit을 준수하면서도 안정적으로 댓글 자동 새로고침을 수행합니다.