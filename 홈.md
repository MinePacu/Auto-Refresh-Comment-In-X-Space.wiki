# Auto-Refresh Comment In X Space

> X(전 트위터) 스페이스의 자동 답글 최신 순 새로고침 확장 프로그램

## 1. 프로젝트 개요

**Auto-Refresh Comment In X Space**는 X 스페이스에서 답글(댓글)을 실시간으로 최신순으로 자동 갱신해 주는 브라우저 확장입니다.  
사용자가 스페이스 페이지에 머무르는 동안 새로운 답글을 놓치지 않고 바로바로 확인할 수 있습니다.

- 지원 브라우저: Chrome, Firefox
- 주요 언어: JavaScript, CSS, HTML

## 2. 주요 기능

- **자동 새로고침**  
  일정 간격으로 답글 목록을 최신 상태로 갱신  
- **수동/자동 모드 전환**  
  자동 새로고침 On/Off 토글  
- **새 답글 알림 표시**  
  새로운 답글이 감지되면 브라우저 알림 표시  
- **설정 옵션**  
  새로고침 주기(초), 알림 토글 등 사용자 지정 가능

## 3. 설치 및 사용법

1. **크롬 웹스토어** 또는 **파이어폭스 부가기능**에서 “Auto-Refresh Comment In X Space” 검색 후 설치  
2. 확장 아이콘 클릭 → 옵션(⚙) 페이지 진입  
3. 새로고침 간격 및 알림 설정  
4. X 스페이스 페이지 방문 시 자동 실행  

> 로컬 로딩 테스트  
> 1. `chrome://extensions` → “개발자 모드” On  
> 2. `dist/` 폴더 선택 → 확장 추가  
> 3. 옵션 조정 후 스페이스 페이지에서 동작 확인

## 4. 전체 아키텍처 개관

```text
Auto-Refresh-Comment-In-X-Space/
├── src/
│   ├── content-script.js      # 댓글 추출 & 렌더링
│   ├── background.js          # 타이머 관리 & 알림 권한 처리
│   ├── popup.html / popup.js  # 툴바 팝업 UI
│   └── options.html / options.js  # 설정 페이지
├── dist/                      # 빌드 산출물
├── manifest.json              # 확장 메타데이터
└── README.md                  # 프로젝트 개요
```

## 5. 동작 흐름

1. 확장 로드  
2. 사용자가 X 스페이스 페이지 진입 감지  
3. 설정된 간격으로 백그라운드 타이머 실행  
4. `content-script`가 댓글 DOM 스캔 → 새 답글 감지  
5. UI 갱신 및 브라우저 알림 전송  
6. 사용자가 수동 갱신 또는 옵션 변경 가능

## 6. 상세 로직 설명

- [자동 새로고침 로직](Automatic-Refresh-Logic)  
- [댓글 파싱 & 렌더링](Comment-Parsing-and-Rendering)  
- [옵션 저장 및 동기화](Options-Storage-and-Sync)  
- [에러 핸들링 & 성능 최적화](Error-Handling-and-Performance)

## 8. 라이선스 & 크레딧

- 라이선스: MIT  
- 사용 라이브러리:  
  - [webextension-polyfill](https://github.com/mozilla/webextension-polyfill)  
  - [dayjs](https://github.com/iamkun/dayjs)
