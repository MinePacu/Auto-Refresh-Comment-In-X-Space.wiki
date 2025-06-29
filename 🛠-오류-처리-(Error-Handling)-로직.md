확장 프로그램의 안정성을 높이기 위해, 각 구성 요소에서 발생 가능한 오류를 포착·처리하고 로그를 남기는 메커니즘을 구현했습니다.

---

## 1. 공통 원칙
* 중요한 비동기 작업에는 try…catch를 사용해 예외를 포착
* 메시지 송수신 오류는 `chrome.runtime.lastError` 또는 `.catch` 블록에서 처리
* 디버그 모드(`debugLogEnabled`) 켜진 경우에만 세부 로그 출력

## 2. Background Script 오류 처리
### 2.1 메시지 전송 실패
```JS
// background.js
chrome.tabs.sendMessage(tabId, { type: 'TAB_ID_UPDATE', payload }, /*…*/)
  .catch(error => {
    console.debug(
      `Failed to send TAB_ID_UPDATE to tab ${tabId}:`,
      error?.message || 'unknown error'
    );
  });
```
* Content Script 로딩 전·후를 구분해 예외 발생 시 `console.debug`로 무시
### 2.2 Storage 브로드캐스트 중단
```JS
chrome.storage.onChanged.addListener((changes, area) => {
  try {
    // 전역 설정 변경 감지 로직…
    broadcastSettingsToAllTabs(changedSettings);
  } catch (error) {
    console.error('Error broadcasting settings:', error);
  }
});
```
* 예외 발생 시 전체 확장 동작이 멈추지 않도록 try…catch 적용
## 3. Content Script 오류 처리
### 3.1 메시지 핸들러 안전 장치
```JS
// contentScript.js
handleMessage(message, sender, sendResponse) {
  try {
    // 타입별 처리 로직…
  } catch (error) {
    this.logError('Error handling message:', error);
    sendResponse({ status: 'error', error: error.message });
  }
}
```
* 메시지 처리 중 예외 발생 시 호출자에게 에러 상태 응답
### 3.2 액션 수행 중 예외 포착
```JS
async performRefreshActions() {
  if (this.isPerformingActions) return;
  this.isPerformingActions = true;

  try {
    // 스크롤, 클릭 등 주요 액션…
  } catch (error) {
    this.logError('Error performing refresh actions:', error);
  } finally {
    this.isPerformingActions = false;
  }
}
```
* finally에서 플래그를 해제해 다음 사이클 정상 진행 보장
### 3.3 DOM 탐색 안전성
```JS
getElementByXPath(xpath) {
  try {
    const result = document.evaluate(xpath, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null);
    return result.singleNodeValue;
  } catch (error) {
    this.logError('Error evaluating XPath:', xpath, error);
    return null;
  }
}
```
* 잘못된 XPath나 DOM 변화로 인한 예외를 포착해 `null` 반환
### 3.4 Sleep 인자 검증
```JS
sleep(ms) {
  if (!Number.isFinite(ms) || ms < 0) {
    this.logWarning('Invalid sleep duration:', ms, 'using 0ms');
    ms = 0;
  }
  return new Promise(res => setTimeout(res, ms));
}
```
* 음수 또는 비수치 인자를 0 으로 보정
## 4. Popup Script 오류 처리
### 4.1 메시지 전송 오류 감지
```JS
chrome.tabs.sendMessage(currentTabId, { type, payload }, response => {
  if (chrome.runtime.lastError) {
    console.warn('Error sending message to content script:', chrome.runtime.lastError.message);
    return callback({ status: 'error', message: chrome.runtime.lastError.message });
  }
  callback(response);
});
```
* `lastError` 체크로 메시지 채널 문제 감지 및 콜백 전달
## 4.2 Tab ID 조회 실패
```JS
function getCurrentTabId(cb) {
  chrome.tabs.query({ active: true, currentWindow: true }, tabs => {
    if (!tabs[0]?.id) {
      console.warn('No active tab found');
      return cb(null);
    }
    cb(tabs[0].id);
  });
}
```
* 탭 정보가 없을 때 경고 후 `null` 반환
## 4.3 입력값 유효성 보정
```JS
function validateRefreshInterval(value) {
  const n = parseInt(value, 10);
  if (isNaN(n)) {
    return { value: MIN, adjusted: true, reason: 'Invalid number' };
  }
  // 범위 검증…
}
```
* NaN 입력 시 최소값으로 자동 보정하고 UI 경고
## 5. 자원 정리
```JS
// contentScript.js
cleanup() {
  this.stopDetection();
  this.stopRefreshCycle();
  window.removeEventListener('beforeunload', this.boundCleanup);
  this.isPerformingActions = false;
  this.isFirstRefresh = true;
}
```
* 콘텐츠 스크립트와 팝업 모두에서 페이지 언로드 또는 토글OFF 시점에 인터벌과 이벤트 리스너를 해제해 메모리 누수 방지합니다.

이를 통해 예상치 못한 예외가 발생해도 확장 프로그램의 전체 로직이 중단되지 않고, 디버그 로그 또는 콘솔 경고를 통해 문제를 추적할 수 있습니다.