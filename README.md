# 오늘의 사건부 — 웹 페이지 (개인정보 처리방침 · 지원)

App Store 제출에 필요한 공개 페이지입니다. GitHub Pages로 배포합니다.

| 파일 | 용도 | App Store Connect 입력 칸 |
|---|---|---|
| `privacy.html` | 개인정보 처리방침 (한/영) | 개인정보 처리방침 URL |
| `support.html` | 지원·문의 | 지원 URL |
| `index.html` | 소개 | 마케팅 URL(선택) |
| `app-ads.txt` | AdMob 판매자 인증 | 스토어 등록의 개발자 웹사이트가 이 도메인이어야 함 |

## 배포 전
1. 연락처 이메일은 mincoln419@naver.com으로 채워 두었습니다(`CONTACT_EMAIL`이 다시 생기면 워크플로가 실패).
2. GitHub에 저장소를 만들고 푸시합니다.
3. 저장소 Settings > Pages > Source를 **GitHub Actions**로 바꿉니다.
4. `main`에 푸시하면 `.github/workflows/pages.yml`이 배포합니다.

배포 주소:
- 개인정보 처리방침: `https://mincoln419.github.io/daily_case_personal/privacy.html`
- 지원: `https://mincoln419.github.io/daily_case_personal/support.html`

## app-ads.txt 주의
AdMob은 **도메인 최상위**(`https://도메인/app-ads.txt`)에서만 찾습니다. `github.io/<저장소>/` 아래에 있으면 인식되지 않습니다.
- 방법 A: 저장소 이름을 `<계정>.github.io`로 만들면 최상위가 됩니다.
- 방법 B: 커스텀 도메인을 연결합니다.
