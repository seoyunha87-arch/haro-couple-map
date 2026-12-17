# HARO 커플 지도 — 배포 및 보안 상태

## 배포 주소
- GitHub Pages: https://seoyunha87-arch.github.io/haro-couple-map/
- 코드 저장소: https://github.com/seoyunha87-arch/haro-couple-map

## 현재 확인된 항목
- Firebase 프로젝트 `haro-couple-map`은 Spark 무료 요금제입니다.
- Firebase 웹 앱 설정을 연결했고, GitHub Pages 도메인을 Authentication 승인 도메인에 추가했습니다.
- 이메일/비밀번호 로그인 화면이 공개 사이트에서 열리는 것을 확인했습니다.
- 지도는 Leaflet과 OpenStreetMap을 사용하며 API 키가 필요하지 않습니다.
- 지도/위시리스트/다녀온 곳 메뉴 클릭 상태 전환을 공개 사이트에서 확인했습니다.
- 데모 장소와 임의 사용자 이름 없이 빈 상태로 시작합니다.
- 로그인 전 저장은 현재 브라우저에만 보관됩니다. 같은 커플 이메일로 로그인한 뒤 저장해야 Firestore에 동기화됩니다.
- Firebase Firestore 경로는 `couples/{Firebase Auth UID}/places`이며, UID 소유자만 해당 경로에 접근하도록 설정되어 있습니다.

## 실제 사용 방법
1. 공개 사이트에서 `커플 코드 로그인`을 누릅니다.
2. 두 분만 쓰는 전용 이메일로 계정을 한 번 만들고, 두 기기에서 같은 이메일과 비밀번호로 로그인합니다.
3. 장소 저장 화면에 URL과 장소명 또는 지역을 입력해 저장합니다. 장소 이름/주소는 현재 직접 입력하는 무료 흐름이며, 주소 좌표 변환은 OpenStreetMap Nominatim을 사용합니다.
4. 다른 기기에서 같은 계정으로 로그인해 저장된 장소가 나타나는지 확인합니다.

계정 생성과 실제 두 기기 동기화는 대표님 비밀번호 입력 및 두 번째 기기가 필요하므로 이 환경에서 대신 완료하지 않았습니다. 비밀번호를 채팅에 보내지 마세요.

## 기능 및 보안 범위
- OpenAI 자동 링크 분석 및 서버 함수는 현재 배포되어 있지 않습니다. Instagram/YouTube 링크의 장소 자동 판별은 아직 동작하지 않으며, 링크만으로는 지역/좌표를 추론하지 않습니다.
- Firebase 웹 설정은 웹 앱 식별용 공개 설정입니다. Firebase Admin 비밀키나 OpenAI API 키는 저장소에 넣지 않습니다.
- 커플 데이터 분리는 공유 코드가 아니라 Firebase Auth UID에 기반합니다. 로그인 정보를 두 사람이 공유하는 방식이므로 비밀번호 재사용을 피하고 전용 이메일과 길고 고유한 비밀번호를 사용하세요.
- Firebase Auth의 SMS 다중 인증은 현재 무료 Spark 설정에서 활성화하지 않았습니다. Google 계정 2단계 인증은 Firebase 로그인 자체에 적용되지 않습니다.
- 현재 UI는 사진 업로드/체크인 사진 보관 흐름이 완성되지 않았습니다. Firebase Storage 업로드 설정 및 접근 규칙 배포 전에는 사진 첨부를 사용하지 마세요.
