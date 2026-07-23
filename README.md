# 🍪 용감한 쿠키 뒤집기

포켓몬 하트골드 *찌리리공 뒤집기(Voltorb Flip)* 를 쿠키런 테마로 리메이크한 웹 게임.
5×5 판에서 숫자를 뒤집어 코인을 곱하고, "용감한 쿠키"(폭탄)를 피하세요.

- **재화 2종** — 🪙 코인(게임 획득, 상점 기본 재화) / 🫐 젤리(레벨 클리어 보상, 프리미엄)
- **상점** — 쿠키 스킨 · 부스터 · 보드 테마 · 하트(목숨)
- **팀 랭킹** — 최고 레벨 → 누적 코인 순으로 정렬되는 공용 리더보드

단일 HTML 파일이라 별도 빌드/서버가 필요 없습니다. `index.html` 하나면 끝.

---

## 팀 랭킹 켜기 (jsonbin + GitHub Pages)

랭킹 없이 혼자 즐기려면 `index.html`을 그냥 열면 됩니다(자동으로 "로컬 모드").
**팀 공용 랭킹**을 쓰려면 아래 2단계를 한 번만 설정하세요.

### 1. 점수 저장소 만들기 (jsonbin.io — 무료)
1. https://jsonbin.io 가입 후 로그인
2. **Create Bin** → 내용에 아래를 넣고 저장
   ```json
   { "scores": [] }
   ```
3. 저장 후 주소창의 **Bin ID** 복사 (예: `66a1f0e2ad19ca34f8xxxxxx`)
4. **API Keys → Access Keys** 에서 **Read + Update** 권한 Access Key 하나 생성 후 복사

### 2. 소스에 값 채우기
`index.html` 상단의 설정 블록을 채웁니다:
```js
const LEADERBOARD = {
  binId:     "여기에 Bin ID",
  accessKey: "여기에 Access Key",
};
```
> ⚠️ 정적 페이지라 이 키는 브라우저 소스에 노출됩니다. **사내 재미용 랭킹** 용도로만 사용하세요.
> 점수 위·변조를 막아야 한다면 별도 백엔드(사내 서버/Supabase RLS 등)로 전환이 필요합니다.

### 3. GitHub Pages로 배포
```bash
cd cookie-flip
git init && git add . && git commit -m "🍪 cookie flip"
gh repo create cookie-flip --public --source=. --push
# 저장소 Settings → Pages → Branch: main / root 선택
```
몇 분 뒤 `https://<계정>.github.io/cookie-flip/` 주소가 생기고, 팀원에게 링크만 공유하면 됩니다.

로컬에서 먼저 확인하려면:
```bash
python3 -m http.server -d cookie-flip 8000   # http://localhost:8000
```

---

## 게임 규칙
- 각 줄 끝 진저브레드 판 = 그 줄 **숫자 합계**(큰 숫자) + **쿠키 수**(🍪N)
- 숫자칸을 뒤집으면 이번 판 코인이 **곱해짐** (1은 ×1이라 안전칸)
- 그 판의 **×2·×3을 전부** 뒤집으면 레벨 클리어 → 코인·젤리 획득, 다음 레벨로
- **쿠키(폭탄)** 를 뒤집으면 하트 1개 소모, 이번 판 코인은 사라짐
- 하트를 모두 잃으면 레벨 1로 리셋 (모은 코인·젤리·랭킹 기록은 유지)
- ✏️ 메모: 우클릭(PC) / 길게 누르기(모바일)로 칸에 🍪·1·2·3 표시

진행 상황과 이름은 브라우저 `localStorage`에 저장됩니다(같은 기기 재방문 시 유지).
