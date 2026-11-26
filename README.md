# TASKON 과제 관리 앱 - OpenAI + Vercel

## 프로젝트 구성
- `index.html`: 사용자가 수정한 최신 TASKON UI(로그인/회원가입 데모 포함)와 AI API 호출
- `api/ai.js`: Vercel 서버리스 함수. API 키를 브라우저에 노출하지 않고 OpenAI Responses API 호출
- `package.json`: 프로젝트 정보

## 배포 전 준비
1. OpenAI API 키를 발급합니다: https://platform.openai.com/api-keys
2. GitHub에 새 저장소를 만들고 이 폴더 안의 파일을 업로드합니다. ZIP 파일 자체를 올리는 것이 아니라 압축을 푼 폴더 안의 파일을 올려야 합니다.
3. https://vercel.com/new 에서 GitHub 저장소를 Import하고 Deploy합니다.
4. Vercel 프로젝트의 Settings → Environment Variables에 다음 값을 추가합니다.
   - `OPENAI_API_KEY`: 발급한 API 키 (필수)
   - `OPENAI_MODEL`: `gpt-6.2-astra` (선택, 기본값)
5. Save 후 Deployments에서 최신 배포를 Redeploy합니다.

## 테스트
- 공개 URL에서 회원가입(데모)을 진행합니다.
- 과제 등록 → 공지 이미지 선택 후 AI가 과제명/마감일/제출 방식/설명을 추출하는지 확인합니다.
- 저장한 과제의 세부 할 일 생성과 홈 화면의 오늘 AI 추천을 확인합니다.
- AI가 작동하지 않으면 Vercel의 Deployments → 해당 배포 → Functions/Logs에서 `/api/ai` 오류를 확인합니다.

## 꼭 알아둘 점
- API 키는 HTML이나 GitHub에 넣지 말고 Vercel 환경 변수에만 저장하세요. API 사용료는 ChatGPT 구독과 별도로 발생할 수 있습니다.
- 과제 데이터, 계정 정보, 로그인 상태는 현재 브라우저의 localStorage에 저장됩니다. 실제 회원 인증, 사용자별 데이터 분리, 여러 기기 동기화는 구현되어 있지 않습니다. 같은 브라우저를 쓰는 계정끼리 과제 데이터가 공유될 수 있으므로 실제 서비스의 로그인으로 사용하면 안 됩니다.
- AI 기능을 사용할 때 과제명/설명/마감 정보 또는 선택한 공지 이미지가 OpenAI API로 전송됩니다.
- 공개 배포 전에는 서버 기반 인증, 사용자별 DB, API 요청 제한(rate limiting), 악용 방지 기능을 추가하는 것을 권장합니다.
