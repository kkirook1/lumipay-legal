# 정산해 법적 고지 페이지

Google Play Console에 등록할 **개인정보처리방침 URL**을 호스팅하기 위한 정적 HTML입니다.

## GitHub Pages 호스팅 방법

### 옵션 A: 별도 저장소 (권장)

1. GitHub에 새 저장소 생성 (예: `lumipay-legal`, **public**)
2. 이 폴더의 파일을 모두 그 저장소 루트로 복사
3. 저장소 Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` 저장
4. 약 1분 뒤 아래 URL 활성화:
   - `https://<github-id>.github.io/lumipay-legal/privacy-policy.html`
   - `https://<github-id>.github.io/lumipay-legal/terms.html`
5. Play Console → 앱 콘텐츠 → **개인정보처리방침** 에 위 URL 등록

### 옵션 B: 현재 저장소 docs/ 사용

현재 프로젝트가 public 저장소라면:
1. `legal/` 폴더를 `docs/`로 이름 변경 (또는 복사)
2. Settings → Pages → Source: `main` / `/docs` 저장
3. URL: `https://<github-id>.github.io/<repo-name>/privacy-policy.html`

## 갱신 시 주의
- `strings.xml`의 `privacy_policy` / `terms_of_service` 텍스트를 수정하면 이 HTML도 동기화 필요
- "최종 수정일" 날짜 변경 잊지 말 것
