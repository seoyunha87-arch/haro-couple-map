# HARO 장소 지도 — 계정·저장·배포

## 서비스 동작
- 모든 커플이 가입해 사용할 수 있습니다.
- 커플마다 이메일/비밀번호 계정 하나를 만들고, 두 사람이 같은 계정으로 로그인합니다.
- 게시물 링크를 앱에 넣으면 Cloud Function이 링크를 먼저 Firestore에 저장한 뒤 공개 메타데이터에서 장소 정보를 추출합니다. 추출에 실패해도 원본 링크는 보존하고, 앱에서 위치를 직접 보정할 수 있습니다.
- 저장된 장소는 해당 커플 UID의 Firestore 경로에만 기록됩니다. 최근 7일간 저장한 장소의 지역 빈도를 집계해 가장 많이 저장된 지역을 주말 추천으로 보여줍니다.
- 위치가 없는 장소는 지도 마커를 만들지 않고, 리스트에서 지역/주소를 보정할 수 있게 합니다.

## 현재 상태
- 공개 페이지: https://seoyunha87-arch.github.io/haro-couple-map/
- 홈페이지의 탭·빈 시작 상태는 작동합니다.
- 링크/로그인/공간 설정 화면과 Cloud Functions/Firestore 코드는 준비 중이며, 배포된 Firebase 프로젝트가 아직 없습니다.
- Firebase Console 접속 시 Google 계정에서 MFA 사용 설정을 요구해 프로젝트 생성이 막혔습니다. 따라서 현재 로그인·클라우드 저장·기기간 동기화는 작동하지 않습니다. Firebase 연결 전 입력 링크는 경고와 함께 현재 브라우저에만 임시 저장됩니다.

## Firebase 설정 및 배포 후속
1. Firebase Console에서 Google 계정 MFA 설정을 완료하고 HARO 프로젝트를 생성합니다.
2. Authentication에서 이메일/비밀번호 제공자를 활성화합니다. 커플 두 사람이 같은 계정을 각 기기에서 사용합니다.
3. Firestore를 만들고 이 저장소의 `firestore.rules`를 배포합니다.
4. Firebase 웹 앱 설정값으로 `github-pages/firebase-config.js`의 null을 채웁니다. 웹 설정은 공개 식별값이며, 비밀 서비스 계정 키를 브라우저에 넣지 않습니다.
5. `OPENAI_API_KEY`를 Functions secret으로 설정합니다. 이 함수는 링크 저장에 OpenAI API를 호출할 수 있어 API 사용료가 발생할 수 있습니다. 사용 한도와 결제 계정 설정은 대표님이 확인해야 합니다.
6. Firebase CLI 및 Node.js 22 환경에서 `functions` 의존성을 설치하고 빌드한 뒤 Functions, Firestore rules를 배포합니다. Firebase Functions 배포에 결제 플랜 연결이 요구되면 비용 조건 확인 전에는 진행하지 않습니다.
7. GitHub Pages를 갱신하고, 두 휴대폰에서 같은 커플 계정으로 로그인해 장소 저장과 7일 지역 집계를 확인합니다.

## 개인정보와 데이터
Firebase가 연결되기 전 장소는 로컬 임시 데이터라 기기 간 공유되지 않습니다. 실제 로그인 및 Firestore Rules를 배포하기 전까지 실제 사적인 장소 기록은 입력하지 않는 편이 안전합니다. Instagram은 로그인/비공개/차단 설정 때문에 게시물 메타데이터를 못 가져올 수 있습니다. 그런 경우 URL은 남고 위치를 직접 보정해야 합니다.
