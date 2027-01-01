# EJU 일본어 플래시카드 웹앱

## 배포 방법 (GitHub Pages, 무료)
1. GitHub 계정으로 로그인합니다.
2. 새 저장소(repository)를 만듭니다. 예: `eju-flashcards`
3. 이 압축 파일의 **내용물**을 저장소 최상위(root)에 업로드합니다.
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
4. 저장소의 Settings → Pages로 이동합니다.
5. Build and deployment에서 `Deploy from a branch`를 선택합니다.
6. Branch는 `main`, 폴더는 `/(root)`로 설정하고 Save를 누릅니다.
7. 잠시 기다리면 `https://계정이름.github.io/eju-flashcards/` 형태의 주소가 생성됩니다.
8. 아이폰 Safari에서 그 주소를 열고 공유 버튼 → 홈 화면에 추가를 선택하면 앱처럼 실행할 수 있습니다.

## 현재 범위와 제한
- 현재 포함된 학습 데이터는 기존 시제품의 121개 카드입니다. 요청했던 300개 완성본은 아직 아닙니다.
- 이 패키지는 웹 배포와 오프라인 앱 셸을 위한 파일입니다.
- 카드별 이미지 자동 수집/삽입 및 라이선스 검증은 아직 구현되지 않았습니다.
- 학습 기록은 현재 앱의 브라우저 저장 방식에 따르며, 기기 간 자동 동기화는 제공하지 않습니다.
