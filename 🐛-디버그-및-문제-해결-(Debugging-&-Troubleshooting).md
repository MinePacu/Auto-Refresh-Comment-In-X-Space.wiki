X 스페이스 자동 댓글 새로고침 확장 프로그램은 사용자와 개발자를 위한 디버그 기능을 내장하고 있어 발생 가능한 문제를 쉽게 추적하고 해결할 수 있습니다.

---

## 1. 디버그 로그 시스템
### 1.1 디버그 모드 활성화
팝업 UI의 개발자 옵션 섹션에서 콘솔 로그 버튼을 ON으로 설정하면 디버그 로그가 활성화됩니다.
```JS
// contentScript.js - 디버그 로그 설정 업데이트 처리
handleSetDebugLog(payload, sendResponse) {
  this.debugLogEnabled = payload.enabled;
  this.logInfo('Debug log setting updated:', this.debugLogEnabled);
  sendResponse({ status: 'success' });
}
```

### 1.2 로그 레벨 구분
확장 프로그램은 세 가지 로그 레벨을 사용하여 메시지의 중요도를 구분합니다:

1. 정보(Info): 일반적인 동작 상태 (`logInfo`)
2. 경고(Warning): 잠재적 문제 상황 (`logWarning`)
3. 오류(Error): 실패한 작업이나 심각한 문제 (`logError`)
```JS
// contentScript.js - 로그 메서드
logInfo(message, ...args) {
  if (this.debugLogEnabled) {
    console.log(`[Tab ${this.tabId}] ${message}`, ...args);
  }
}

logWarning(message, ...args) {
  if (this.debugLogEnabled) {
    console.warn(`[Tab ${this.tabId}] ${message}`, ...args);
  }
}

logError(message, ...args) {
  // 에러는 디버그 로그 설정과 관계없이 항상 출력
  console.error(`[Tab ${this.tabId}] ${message}`, ...args);
}
```

### 1.3 탭 식별자 포함
모든 로그 메시지에는 고유한 탭 ID가 포함되어 여러 탭에서 실행 중인 확장 프로그램의 로그를 구분할 수 있습니다:
```
[Tab 42] Performing detection cycle
[Tab 53] Reply settings button not found
```

## 2. 상태 진단 도구
### 2.1 실시간 상태 모니터링
팝업 UI에서는 1초마다 갱신되는 실시간 상태 정보를 확인할 수 있습니다:
```JS
// popup.js - 상태 업데이트 함수
function updateStatus() {
  sendMessageToContentScript('GET_STATUS', {}, response => {
    if (response?.status === 'success') {
      const data = response.data;
      let statusMessage = '';
      
      if (!data.isActive) {
        statusMessage = '비활성';
      } else if (!data.isOnXSite) {
        statusMessage = 'X(트위터) 접속 대기 중';
      } else if (!data.isOnSpaceTweet) {
        statusMessage = '스페이스 트윗 대기 중';
      } else if (!data.isListeningToSpace) {
        statusMessage = '스페이스 청취 대기 중';
      } else {
        statusMessage = `활성 중 (답글: ${data.replyCount}개)`;
      }
      
      statusText.textContent = `상태: ${statusMessage}`;
    }
  });
}
```

### 2.2 상태 스냅샷 제공
Content Script의 `getCurrentStatus()` 메서드는 현재 확장 프로그램 상태의 스냅샷을 제공합니다:
```JS
// contentScript.js - 현재 상태 정보 조회
getCurrentStatus() {
  return {
    isActive: this.isActive,
    isOnXSite: this.isOnXSite(),
    isOnSpaceTweet: this.isOnSpaceTweet(),
    isListeningToSpace: this.isListeningToSpace(),
    replyCount: this.getReplyCount(),
    url: window.location.href,
    tabId: this.tabId
  };
}
```

## 3. 자동 문제 감지 및 대응
### 3.1 DOM 요소 감지 실패
페이지 구조 변경으로 인한 XPath 선택자 실패 시 오류를 기록하고 null을 안전하게 반환:
```JS
// contentScript.js - XPath 선택자 안전 처리
getElementByXPath(xpath) {
  try {
    const result = document.evaluate(
      xpath, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
    );
    return result.singleNodeValue;
  } catch (error) {
    this.logError('Error evaluating XPath:', xpath, error);
    return null;
  }
}
```

### 3.2 클릭 이벤트 실패 감지
클릭 후 메뉴가 로드되지 않았을 때 재시도 메커니즘 구현:
```JS
// contentScript.js - 메뉴 로딩 대기 로직
async performReplySettingsClick() {
  // ... 버튼 클릭 코드 ...
  
  // 메뉴 로드 대기 및 재시도
  let attempts = 0;
  const maxAttempts = 5;
  let menuLoaded = false;
  
  while (!menuLoaded && attempts < maxAttempts) {
    const menu = document.querySelector('[role="menu"]');
    if (menu) {
      menuLoaded = true;
      this.logInfo('Sort menu loaded successfully');
      await this.sleep(100);
    } else {
      attempts++;
      this.logInfo(`Waiting for sort menu to load (attempt ${attempts}/${maxAttempts})...`);
      await this.sleep(200);
    }
  }
  
  return menuLoaded;
}
```

### 3.3 Race Condition 방지
동시에 여러 새로고침 작업이 실행되지 않도록 플래그 기반 제어:
```js
// contentScript.js - race condition 방지 로직
async performRefreshActions() {
  if (this.isPerformingActions) {
    this.logInfo('Actions already in progress, skipping this cycle');
    return;
  }
  
  try {
    this.isPerformingActions = true;
    // 작업 수행...
  } finally {
    this.isPerformingActions = false;
  }
}
```

## 4. 효율적인 문제 해결 가이드
### 4.1 일반적인 문제 해결 순서
1. 팝업 상태 확인: 팝업 UI의 상태 메시지를 확인해 현재 단계 파악
2. 디버그 로그 활성화: 개발자 옵션에서 콘솔 로그 ON
3. 개발자 도구 로그 확인: F12 → Console 탭에서 로그 확인
4. DOM 요소 탐색: 작동하지 않는 버튼이 있다면 XPath 확인
5. 클릭 간 대기시간 조정: 페이지 로딩이 느리다면 대기시간 늘리기

### 4.2 주요 오류 메시지 해석
오류 메시지 | 가능한 원인 | 해결 방법
-- | -- | --
Reply settings button not found | XPath가 변경됨 | X 웹 인터페이스 변경으로 인한 업데이트 필요
Tab ID not set | 확장 프로그램 초기화 문제 | 페이지 새로고침 또는 확장 프로그램 재시작
Failed to send message to tab | 탭 닫힘 또는 새로고침 | 정상적인 동작이므로 무시해도 됨
Sort menu loaded attempt failed | 클릭 간 대기시간 부족 | 클릭 간 대기시간 늘리기 (700ms→1000ms)

## 5. 커스텀 디버그 메커니즘
### 5.1 Subject 기반 로그 필터링
브라우저의 개발자 도구 콘솔에서 특정 주제의 로그만 필터링하여 볼 수 있습니다:

* [Tab 42] - 특정 탭 ID로 필터링
* `performRefreshActions` - 특정 동작 관련 로그만 필터링
* ERROR - 오류 메시지만 필터링

### 5.2 마스터 토글을 이용한 빠른 디버깅
문제가 발생하면 마스터 토글을 껐다 켜서 상태를 초기화하는 것이 유용합니다:
```
// 문제가 발생하면 아래 순서대로 조치:
// 1. 마스터 버튼 OFF
// 2. 개발자 옵션에서 콘솔 로그 ON
// 3. 마스터 버튼 ON
// 4. 개발자 도구 콘솔에서 로그 확인
```

## 6. 페이지 구조 변경 감지
X의 웹 인터페이스가 변경될 경우, 확장 프로그램에서 사용하는 XPath 선택자가 작동하지 않을 수 있습니다. 디버그 로그는 이러한 변경을 감지하는 데 도움이 됩니다:
```
// 페이지 구조 변경 감지 방법:
// 1. 디버그 로그 활성화
// 2. 요소를 찾을 수 없다는 경고 메시지 확인
// 3. 개발자 도구의 Elements 탭에서 새 XPath 찾기
```
모든 XPath 선택자는 `XSpaceAutoRefresh.CONSTANTS.XPATHS` 객체에 중앙 집중식으로 관리되어 있어 쉽게 업데이트할 수 있습니다.


