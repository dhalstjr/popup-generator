# GitHub Pages 업로드 가이드 (popup-generator)

## 결과 미리보기
완료하면 이런 URL이 발급됩니다:
**https://[당신의-깃허브-아이디].github.io/popup-generator/**

소요 시간: 약 3분

---

## 1단계: 새 레포지토리 생성 (1분)

1. 브라우저에서 https://github.com/new 접속
2. 입력:
   - **Repository name**: `popup-generator`
   - **Description** (선택): `바로그 이벤트 팝업 자동 생성기`
   - **Public** 선택 (Private 선택 시 GitHub Pages 사용 불가)
   - **Add a README file** ☑ 체크
3. 우측 하단 **"Create repository"** 클릭

---

## 2단계: index.html 업로드 (1분)

1. 방금 만든 레포 페이지에서 화면 중앙 **"Add file"** → **"Upload files"** 클릭
2. 작업폴더(`C:\Users\user\Desktop\팝업이벤트 자동화`)에서 **`index.html`** 파일을 드래그&드롭
   - ⚠️ `event-generator.html`이 아닌 `index.html` 파일을 올려야 함 (GitHub Pages는 index.html 자동 인식)
3. 페이지 하단 **"Commit changes"** 클릭

---

## 3단계: GitHub Pages 활성화 (30초)

1. 레포 상단 메뉴에서 **"Settings"** (⚙️ 아이콘) 클릭
2. 좌측 메뉴에서 **"Pages"** 클릭
3. **"Build and deployment"** 섹션:
   - **Source**: `Deploy from a branch` 선택
   - **Branch**: `main` 선택 → `/ (root)` 선택 → **"Save"**
4. 화면 상단에 박스가 뜨면서 "Your site is live at https://..." URL 표시
   - 처음엔 "Your site is being built..."가 뜸 → 1~2분 기다리기
   - 새로고침하면 URL이 나타남

---

## 4단계: 접속 테스트

발급된 URL을 새 탭에서 열어보세요:
- 정상이면: 웹앱이 그대로 로드되고 샘플 템플릿이 미리보기됨
- 404 에러면: 1~2분 더 기다린 후 새로고침 (배포 지연)

---

## 향후 업데이트 방법

매번 새 버전 만들 때:

1. 레포 페이지에서 `index.html` 클릭
2. 우측 상단 연필(✏️) 아이콘 → "Edit this file"
3. 내용 전체 선택(Ctrl+A) → 삭제 → 새 내용 붙여넣기
4. 하단 **"Commit changes"** → 1~2분 후 자동 반영

또는 더 쉽게:
1. 레포 메인 화면 → **"Add file"** → **"Upload files"**
2. 새 `index.html` 드래그&드롭 → "Replace existing file"
3. **"Commit changes"**

---

## (선택) Claude in Chrome 확장 설치

다음에 깃허브 작업을 자동으로 시키려면 Claude 확장 설치:

1. https://chromewebstore.google.com 에서 "Claude" 검색
2. **Claude for Chrome** 설치
3. Chrome 우측 상단 확장 아이콘 클릭 → Claude 로그인
4. 그 다음부터는 "깃허브 popup-generator 레포 새로 만들고 이 파일 올려줘" 하면 자동 진행됨

---

## 트러블슈팅

- **404 에러가 계속 뜸**: Settings → Pages에서 branch가 `main`인지, source가 "Deploy from a branch"인지 확인
- **한글 깨짐**: `index.html` 첫 줄에 `<meta charset="UTF-8" />` 있는지 확인 (현재 파일엔 이미 있음)
- **폰트가 다르게 보임**: 인터넷 연결 필요 (Pretendard CDN 폰트)
- **이미지 다운로드가 안 됨**: Chrome/Edge 등 최신 브라우저 사용 권장
