# junokd02 Firebase CMS

관리자모드 주소: `/admin`

관리자 로그인
- 아이디: `junokd02`
- 비밀번호: `junokd1917!`

## 중요한 점
이 프로젝트는 Firebase 연결 전에는 브라우저 저장소(localStorage)에만 저장됩니다.
Firebase 연결 후에는 Firestore/Storage에 저장되어 모든 방문자에게 반영됩니다.

## Firebase 연결 방법
1. Firebase 콘솔에서 프로젝트 생성
2. 웹 앱 추가
3. Firebase config 값을 확인
4. GitHub/Vercel 환경변수에 아래 값 추가
   - VITE_FIREBASE_API_KEY
   - VITE_FIREBASE_AUTH_DOMAIN
   - VITE_FIREBASE_PROJECT_ID
   - VITE_FIREBASE_STORAGE_BUCKET
   - VITE_FIREBASE_MESSAGING_SENDER_ID
   - VITE_FIREBASE_APP_ID
5. Firestore Database 생성
6. Storage 생성
7. Vercel에서 다시 Deploy

## Vercel 설정
- Framework Preset: Vite
- Build Command: npm run build
- Output Directory: dist

## 관리자에서 가능한 것
- 홈 메인 문구 수정
- 공지 수정
- 디자이너 추가/수정/삭제
- 디자이너 사진 업로드
- 시술 추가/수정/삭제
- Q&A 답변/삭제

## 보안 안내
현재 관리자 아이디/비밀번호는 프론트 코드에 포함된 간단 버전입니다.
실제 매장 공식 운영용으로 쓰려면 Firebase Authentication + Security Rules로 관리자 권한을 분리하는 것이 좋습니다.
