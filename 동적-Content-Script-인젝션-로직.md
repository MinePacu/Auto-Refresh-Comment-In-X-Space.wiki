X 스페이스 자동 댓글 새로고침 확장 프로그램은 사용자가 마스터 버튼을 ON으로 전환할 때, 필요에 따라 Content Script를 동적으로 인젝션하는 정교한 시스템을 구현했습니다. 이 과정을 단계별로 살펴보겠습니다.

## 1. 마스터 버튼 ON 활성화 흐름
```mermaid
sequenceDiagram
    participant User as 사용자
    participant Popup as 팝업 UI
    participant Background as 백그라운드 스크립트
    participant Content as 콘텐츠 스크립트
    participant Storage as Chrome Storage
    
    User->>Popup: 마스터 버튼 클릭
    Popup->>Popup: 버튼 비활성화(중복 클릭 방지)
    Popup->>Storage: 탭 설정 저장 (masterOn: true)
    Popup->>Popup: sendMessageToContentScript() 호출
    Popup->>Popup: checkIsOnXDomain() 확인
    
    alt X 도메인이 아닌 경우
        Popup->>Storage: 설정만 저장
        Popup->>User: "설정이 저장되었습니다" 표시
    else X 도메인인 경우
        Popup->>Popup: checkContentScriptReadyWithInjection() 호출
        
        alt 콘텐츠 스크립트가 이미 있는 경우
            Popup->>Content: TOGGLE_MASTER 메시지 전송
            Content->>Content: startDetection() 시작
            Content->>Popup: 성공 응답
        else 콘텐츠 스크립트가 없는 경우
            Popup->>Popup: injectContentScriptIfNeeded() 호출
            Popup->>Background: 권한 확인 및 스크립트 주입 요청
            Background->>Content: contentScript.js 주입
            Note over Content: 콘텐츠 스크립트 초기화
            Content->>Background: 탭 ID 요청
            Background->>Content: 탭 ID 전달
            Popup->>Content: TOGGLE_MASTER 메시지 전송
            Content->>Content: startDetection() 시작
            Content->>Popup: 성공 응답
        end
    end
    
    Popup->>Popup: 버튼 재활성화
    Popup->>User: 상태 메시지 업데이트
```

## 2. 주요 단계 설명
### 2.1 초기 확인 단계
팝업 UI의 마스터 버튼 클릭 시, 먼저 현재 탭이 X 도메인인지 확인합니다:
```js
// popup.js
function sendMessageToContentScript(type, payload, callback) {
  // 현재 탭이 X 도메인인지 확인
  checkIsOnXDomain((isOnXDomain, url) => {
    if (!isOnXDomain) {
      // X 도메인이 아니면 메시지 전송을 건너뛰고 설정만 저장
      console.info('Not on X domain, skipping message to content script:', type);
      
      if (callback) callback({ 
        status: 'success', 
        message: 'Settings saved (not on X domain)' 
      });
      return;
    }
    
    // X 도메인인 경우 계속 진행...
    checkContentScriptReadyWithInjection(currentTabId, (isReady, error) => {
      // ...
    });
  });
}
```

### 2.2 Content Script 상태 확인 및 인젝션
X 도메인으로 확인되면, Content Script가 이미 로드되었는지 확인하고 필요 시 주입합니다:
```js
// popup.js
async function checkContentScriptReadyWithInjection(tabId, callback) {
  // 첫 번째 확인에서 로딩 표시
  showStatusMessage('확장 프로그램 상태를 확인하는 중...', 'info');
  
  // PING 메시지로 Content Script 확인
  chrome.tabs.sendMessage(tabId, { type: 'PING' }, async (response) => {
    if (chrome.runtime.lastError) {
      // Content Script가 없으면 주입 시도
      console.log('Content Script not found, attempting injection...');
      
      try {
        const injectionSuccess = await injectContentScriptIfNeeded(tabId);
        // 성공 또는 실패에 따른 처리
      } catch (error) {
        // 오류 처리
      }
    } else {
      // Content Script 준비됨
      showStatusMessage('확장 프로그램이 준비되었습니다', 'success');
      callback(true);
    }
  });
}
```

### 2.3 동적 주입 실행
실제 주입 과정에서는 Chrome API를 사용해 필요한 권한을 확인하고 스크립트를 주입합니다:
```js
// popup.js
async function injectContentScriptIfNeeded(tabId) {
  // 권한 확인
  const hasPermissions = await checkAndRequestPermissions();
  if (!hasPermissions) {
    console.error('Insufficient permissions for content script injection');
    return false;
  }

  try {
    // 탭 상태 확인
    const tab = await new Promise((resolve) => {
      chrome.tabs.get(tabId, (tab) => {
        // 탭 유효성 검사
      });
    });

    // Content Script 주입
    showStatusMessage('확장 프로그램을 활성화하는 중입니다...', 'info');
    
    try {
      await chrome.scripting.executeScript({
        target: { tabId: tabId },
        files: ['contentScript.js']
      });
    } catch (scriptError) {
      console.error('Script injection failed:', scriptError);
      return false;
    }

    // 주입 후 확인
    await new Promise(resolve => setTimeout(resolve, 1500));
    
    const injectionResponse = await new Promise((resolve) => {
      chrome.tabs.sendMessage(tabId, { type: 'PING' }, (response) => {
        resolve(response);
      });
    });

    return !!injectionResponse; // 응답이 있으면 성공
  } catch (error) {
    console.error('Error injecting Content Script:', error);
    return false;
  }
}
```

## 3. 권한 확인 및 요청
필요한 권한이 없는 경우 사용자에게 권한을 요청합니다:
```js
// popup.js
async function checkAndRequestPermissions() {
  try {
    const hasPermissions = await chrome.permissions.contains({
      permissions: ['scripting', 'tabs'],
      origins: ['*://x.com/*', '*://twitter.com/*']
    });

    if (!hasPermissions) {
      showStatusMessage('확장 프로그램 권한이 필요합니다', 'warning');
      
      const granted = await chrome.permissions.request({
        permissions: ['scripting', 'tabs'],
        origins: ['*://x.com/*', '*://twitter.com/*']
      });
      
      if (!granted) {
        // 권한 거부 처리
        return false;
      }
    }
    return true;
  } catch (error) {
    console.error('Error checking permissions:', error);
    return false;
  }
}
```

## 4. 인젝션 후 상태 관리
Content Script가 성공적으로 주입된 후, 탭 ID를 할당하고 저장된 설정을 로드합니다:
```js
// contentScript.js
initialize() {
  this.setupMessageListeners();
  this.requestTabIdFromBackground();
  this.loadDebugLogSetting();
}

requestTabIdFromBackground() {
  this.safeSendMessage({ type: 'GET_TAB_ID' }, (response) => {
    if (response?.status === 'success') {
      this.tabId = response.tabId;
      this.loadSettingsFromStorage(); // 설정 로드
    }
  });
}
```

## 5. 재시도 및 오류 처리 메커니즘
인젝션 과정에서 발생할 수 있는 다양한 상황에 대응하기 위해 재시도 로직이 구현되어 있습니다:
```js
// popup.js
const attempts = injectionAttempts.get(tabId) || 0;
if (attempts >= 3) {
  showStatusMessage('활성화 시도가 너무 많습니다. 페이지를 새로고침해주세요.', 'error');
  return false;
}

injectionAttempts.set(tabId, attempts + 1);
```

## 6. 사용자 피드백
각 단계마다 사용자에게 적절한 피드백을 제공합니다:

- 권한 요청 시: "확장 프로그램 권한이 필요합니다"
- 인젝션 중: "확장 프로그램을 활성화하는 중입니다..."
- 성공 시: "확장 프로그램이 활성화되었습니다!"
- 실패 시: "활성화에 실패했습니다. 페이지를 새로고침해주세요."

이 동적 인젝션 시스템을 통해 사용자는 확장 프로그램을 설치한 후 별도의 페이지 새로고침 없이도 마스터 버튼을 켜는 즉시 기능을 사용할 수 있습니다. 필요한 권한은 실제로 기능이 필요할 때만 요청되므로 사용자 경험이 향상됩니다.