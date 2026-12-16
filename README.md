# 내 약통 · 개인정보처리방침 / My Pillbox · Privacy Policy

「내 약통」(My Pillbox) 앱의 개인정보처리방침 웹페이지입니다. 이 저장소는 **공개(Public)** 이며, 아래 주소로 방문할 수 있습니다.

- 한국어·영어 겸용 (페이지 상단의 `한국어 / English` 버튼으로 즉시 전환)
- 외부 라이브러리·폰트·분석 도구 없이 **단일 `index.html`** 로만 동작 (오프라인에서도 열림)
- 모바일·태블릿·데스크톱 대응, 인쇄(PDF 저장) 지원

## 주소

GitHub Pages를 켜면 다음 주소에서 열립니다.

```
https://choisk7849-byte.github.io/my-pillbox-privacy/
```

켜는 방법: 이 저장소 → **Settings** → 왼쪽 **Pages** → *Build and deployment* 의 **Source: Deploy from a branch** → **Branch: `main`**, 폴더 **`/ (root)`** → **Save** → 1~2분 뒤 위 주소 접속.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 배포되는 개인정보처리방침 페이지 (한국어·영어) |
| `.nojekyll` | GitHub Pages가 Jekyll 없이 정적 파일을 그대로 올리도록 하는 표시 |

앱 저장소 `choisk7849-byte/my-pillbox`의 `docs/privacy.html` 에 **같은 내용**이 들어 있습니다. 한쪽을 고치면 다른 쪽도 함께 고쳐 주세요.

```bash
# 앱 저장소의 원본을 이 저장소로 복사하는 예
cp ../my-pillbox/docs/privacy.html index.html
```

## 고칠 때 자주 쓰는 곳

1. **시행일·버전** — `시행일`, `최종 개정일`, `버전 1.0` (한국어 블록) / `Effective`, `Last updated`, `Version` (영어 블록)
2. **문의 이메일** — 지금은 GitHub 저장소 이슈 링크만 있습니다. 이메일을 표시하려면 `index.html` 에서 `[CONTACT_EMAIL]` 주석 블록을 찾아 주석을 풀고 `mailto:` 주소와 표시 문구를 실제 주소로 바꿔 주세요. (한국어·영어 두 블록)
3. **내용 변경** — 방침을 개정할 때는 위 시행일·버전을 함께 올리고, 중요한 변경(수집 항목·이용 목적·제3자 제공 등)은 앱 안에서도 미리 알립니다.

## 스토어 등록 위치

- **Google Play Console** → 앱 콘텐츠 → 개인정보처리방침: 위 Pages 주소 입력
- **App Store Connect** → 앱 정보 → 개인정보처리방침 URL: 위 Pages 주소 입력

## 이 방침이 말하는 범위

- 수집·저장: 이용자가 입력한 약·영양제 목록, 복용 시간표·알림, 복용 체크, 공공데이터 조회 결과, 표시 설정 — **모두 기기 안(AsyncStorage)에만** 저장
- 외부 전송: 제품 검색 시 **검색어(제품명)·품목기준코드**만 식약처 공공데이터 API(e약은요·허가정보·DUR)와 식품안전나라 API로 전송
- 기기 권한: 알림(선택)
- 제3자 제공·처리위탁·국외 이전: 없음
- 광고·분석·추적 SDK: 없음

## 개정 이력

| 버전 | 날짜 | 내용 |
| --- | --- | --- |
| 1.0 | 2026-12-16 | 최초 작성 |
