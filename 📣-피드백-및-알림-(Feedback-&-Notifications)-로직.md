사용자 경험을 향상시키기 위해, 팝업 UI와 콘텐츠 스크립트 양쪽에서 상태 변화와 설정 조정에 대한 실시간 피드백과 경고 메시지를 제공합니다.

---

## 1. 팝업 UI 상태 메시지
* 상태 지시기(`statusText`)를 사용해 현재 동작 상태를 표시
* 마스터 토글 ON 시 1초마다 GET_STATUS 메시지 전송 → 콘텐츠 스크립트의 응답으로 상태 업데이트
* OFF 시 “상태: 비활성” 메시지와 스피너 숨김
```JS
// popup.js: 상태 업데이트 로직 발췌
function updateMasterButton(isOn) {
    if (isOn) {
      statusUpdateInterval = setInterval(updateStatus, 1000);
    } else {
      statusText.textContent = '상태: 비활성';
      loadingSpinner.style.display = 'none';
    }
}

function updateStatus() {
  sendMessageToContentScript('GET_STATUS', {}, response => {
    if (response.status === 'success') {
      // response.data 에 기반해 상태 메시지 구성
      statusText.textContent = `상태: ${computeMessage(response.data)}`;
    }
  });
}
```

## 2. 설정 조정 경고
### 2.1 Rate Limit 조정 경고
  * 사용자가 입력한 새로고침 주기가 최소값(8초) 미만일 경우 자동 보정
  * `showRateLimitWarning` 함수로 경고 배경과 텍스트 색상을 변경해 3초간 노출
```JS
// popup.js
function showRateLimitWarning(orig, adj, reason) {
  const statusText = document.getElementById('statusText');
  statusText.textContent = `조정됨: ${adj}s (${reason})`;
  statusText.style.color = '#ff9800';
  setTimeout(() => { /* 원래 텍스트·색상 복원 */ }, 3000);
}
```
### 2.2 클릭 대기시간 조정 경고
  * 클릭 대기시간(clickDelayMs) 입력값이 범위(1ms~10000ms) 밖일 때 자동 보정
  * `showClickDelayAdjustment`로 동일한 UI 피드백 제공
```JS
// popup.js
function showClickDelayAdjustment(orig, adj, reason) {
  statusText.textContent = `조정됨: ${adj}ms (${reason})`;
  statusText.style.color = '#ff9800';
  setTimeout(() => { /* 원복 */ }, 3000);
}
```
## 3. 콘텐츠 스크립트 로그
  * 디버그 모드(debugLogEnabled)에서만 출력되는 정보·경고 로그
  * `logInfo`, `logWarning`, `logError` 메서드로 탭별 식별(Tab ${tabId}) 포함
```JS
// contentScript.js
logInfo(message, ...args) {
  if (this.debugLogEnabled) {
    console.log(`[Tab ${this.tabId}] ${message}`, ...args);
  }
}
logWarning(message, ...args) { /* 유사 */ }
```
## 4. Background/Popup 콘솔 알림
  * 설정 변경(`refreshInterval`, `clickDelayMs`, `theme`, `debugLogEnabled`) 시 console.log로 브로드캐스트 정보 출력
  * Background Script의 `broadcastSettingsToAllTabs` 호출 시 대상 탭 수 및 설정 키·값 로깅
```JS
// background.js
console.log('Broadcasting global settings changes:', changedGlobalSettings);
```
## 5. 요약
  * 팝업 UI: 상태 텍스트·스피너로 현재 동작 상태 실시간 표시
  * 자동 보정 경고: 설정 범위를 벗어날 때 시각적 피드백
  * 디버그 로그: 탭별·단계별 정보·경고·오류 콘솔 출력
  * Background 알림: 설정 변경 사항 브로드캐스트 시 로그로 확인

이를 통해 사용자는 설정 적용 여부와 동작 상태를 직관적으로 파악할 수 있습니다.