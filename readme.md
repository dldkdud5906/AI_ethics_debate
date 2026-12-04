# AI 윤리 토론 수행평가 시스템

고등학생 대상 AI 윤리 수업을 위한 **사전 조사 자료 기반 실전 논증 및 성찰 웹 애플리케이션**입니다. 학생이 1~2차시에 직접 조사한 근거와 논리 구조를 입력·확정한 뒤, 해당 자료 범위 내에서 AI 토론 패널과 4턴의 실전 토론을 진행하고 성찰 보고서를 제출할 수 있습니다.

---

## ✨ 주요 기능

1. **4단계 구조화된 수행평가 프로세스**
   * **STEP 1 (주제·입장 선택):** 4가지 AI 윤리 딜레마 주제 중 선택 및 찬반 입장 자동 매칭
   * **STEP 2 (사전 자료 입력):** 핵심 근거 3가지, 핵심 주장·세부 논리, 예상 반론·재반박(1~3개) 작성 및 확정 잠금
   * **STEP 3 (실전 토론):** 확정된 내 자료를 참고하며 AI와 4회 발언 주고받기 (활용 자료 태그 매칭 및 반론 분석 메모장 지원)
   * **STEP 4 (성찰 및 제출):** 사전 자료와 실제 대화 로그를 비교하며 3가지 성찰 문항 작성 후 최종 제출

2. **평가 공정성(무결성) 모니터링 시스템**
   * **외부 붙여넣기 감지:** 우측 '내 준비 자료' 패널에서 복사한 내용은 허용하되, 외부 텍스트 붙여넣기 시 경고 알림 및 횟수 기록
   * **화면 이탈 감지 및 강제 종료:** 토론 중 다른 탭 전환이나 외부 창 클릭 시 이탈 시간(초)을 기록하며, **총 3회 누적 시 토론이 강제 종료**되고 성찰 단계로 즉시 이동

3. **단일 HTML 파일 기반 간편 배포**
   * 별도의 서버 구축이나 빌드 과정 없이 `index.html` 파일 하나로 브라우저에서 즉시 실행 가능

---

## 🛠️ 기술 스택

* **Frontend:** HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN), Google Fonts (Noto Sans KR)
* **AI Engine:** Google Gemini API (`gemini-3.5-flash-lite` 등 다중 모델 자동 폴백 지원)
* **Backend / Data Storage:** Google Apps Script Web App (AI 요청 중계 및 Google Sheets 결과 저장)

---

## 🚀 설치 및 교사용 설정 방법

### 1. 파일 준비
저장소의 `index.html` 파일을 다운로드합니다.

### 2. Google Apps Script 연동 (권장)
학생들의 제출 데이터(토론 로그, 성찰 보고서, 이탈 기록 등)를 Google 스프레드시트에 자동 저장하고 Gemini API 키를 안전하게 보호하려면 Google Apps Script 웹앱 URL을 연결해야 합니다.

1. Google 스프레드시트를 새로 생성한 뒤 **[확장 프로그램] > [Apps Script]**로 이동합니다.
2. `doPost(e)` 함수를 구현하여 두 가지 `action`을 처리하도록 작성합니다:
   * `action === "debate_chat"`: 전달받은 `systemInstruction`과 `contents`를 이용해 서버 측에서 Gemini API를 호출하고 `{ status: "success", reply: "..." }` 반환
   * `action === "submit_debate"`: 전달받은 학생 정보, 준비 자료, 토론 로그, 성찰 문항, 이탈 횟수 및 로그를 시트 행(Row)에 추가
3. **[배포] > [새 배포] > [웹 앱]**으로 배포(액세스 권한: `모든 사용자`)한 뒤 생성된 웹 앱 URL을 복사합니다.
4. `index.html`의 `<script>` 영역 내 `GOOGLE_SCRIPT_URL` 상수에 복사한 URL을 입력합니다.

```javascript
const GOOGLE_SCRIPT_URL = "여기에_배포된_APPS_SCRIPT_웹앱_URL_입력";
```

*(참고: `GOOGLE_SCRIPT_URL`을 비워둘 경우 미리보기 테스트 모드로 동작하며, 로컬 테스트 시에는 `API_KEY` 변수에 임시 키를 넣어 테스트할 수 있습니다.)*

### 3. 배포 및 수업 활용
* GitHub Pages, Netlify, Vercel 등 정적 웹 호스팅 서비스에 `index.html`을 업로드하여 학생들에게 링크를 공유합니다.
* 학생들에게 **전체 화면 모드**로 응시하도록 안내하면 화면 이탈 오작동을 최소화할 수 있습니다.

---

## 📊 제출 데이터 명세 (Payload Schema)

최종 제출(`submit_debate`) 시 Google Apps Script로 전송되는 JSON 데이터 구조는 다음과 같습니다.

| 필드명 | 설명 | 예시 |
| :--- | :--- | :--- |
| `timestamp` | 제출 시각 (한국 표준시) | `"2026. 12. 4. 오후 4:28:00"` |
| `studentId` | 학생 학번 | `"1101"` |
| `studentName` | 학생 이름 | `"김민수"` |
| `topic` | 선택한 토론 주제 | `"1. 자율주행자동차 트롤리 딜레마"` |
| `myStance` | 학생의 입장 | `"보행자 우선 보호"` |
| `prepMaterials` | Step 2에서 입력한 핵심 주장, 세부 논리, 근거 1~3, 반론·재반박 요약 | 텍스트 문자열 |
| `chatLog` | Step 3에서 진행된 학생과 AI의 전체 대화 기록 | 텍스트 문자열 |
| `reflectionQ1` ~ `Q3` | Step 4 성찰 보고서 1~3번 문항 답변 | 텍스트 문자열 |
| `externalPasteCount` | 외부 텍스트 붙여넣기 감지 횟수 | `0` |
| `tabSwitchCount` | 화면 이탈 누적 횟수 | `1` |
| `leaveDetailLogs` | 이탈 시각, 사유 및 체류 시간 상세 기록 | `"[14:12:05] 탭 전환/창 숨김 (4초)"` |
| `debateStatus` | 토론 완료 상태 (`정상완료` 또는 `토론강제종료(이탈3회)`) | `"정상완료"` |