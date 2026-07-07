Sentence Scramble Classroom - 저장 방식 선택형

포함 기능
- 학생용/교사용 화면 분리
- 저장 방식 선택: 기기 저장만 / Google Sheets / Firebase
- QR 배포
- 아이폰/안드로이드 지원
- 문제 자동 랜덤
- 학생 제한시간 설정
- 여러 문제 세트 저장
- Excel/CSV 문제 불러오기
- 점수 및 순위 표시
- 결과 CSV 다운로드
- 한글 뜻 숨기기/보이기

파일 구성
- index.html: 웹앱 본체
- google_apps_script_code.txt: Google Sheets 연동용 코드
- firestore_rules_example.txt: Firebase Firestore 규칙 예시
- sample_questions.csv: 문제 예시

권장 사용 방식
1. 간단한 수업/연습: 기기 저장만
2. 학급 전체 결과 수합: Google Sheets
3. 실시간 대시보드/장기 누적 확장: Firebase

Google Sheets 설정
1. Google Sheets 새 파일 생성
2. 확장 프로그램 → Apps Script
3. google_apps_script_code.txt 코드 붙여넣기
4. 배포 → 새 배포 → 웹 앱
5. 실행 권한: 나
6. 액세스 권한: 모든 사용자
7. 생성된 URL을 웹앱의 교사용 관리자 → 저장 방식 → Google Sheets에 붙여넣기

Firebase 설정 개요
1. Firebase Console에서 프로젝트 생성
2. Web App 추가
3. Firebase config 복사
4. Firestore Database 생성
5. 규칙은 수업용 테스트 단계에서 firestore_rules_example.txt 참고
6. 웹앱의 교사용 관리자 → 저장 방식 → Firebase에 config 붙여넣기

주의
- Firebase 규칙 예시는 학생 제출(create)만 허용하고 읽기/수정/삭제는 막는 단순 예시입니다.
- 실제 장기 운영 시에는 인증 또는 관리자 비밀번호 등 보안 보완이 필요합니다.
- Google Sheets 방식이 선생님께 가장 쉽고 관리가 편합니다.
