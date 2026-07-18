# OkchunYee 포트폴리오

게임 개발자 포트폴리오 사이트 → **https://okchun-yee.github.io**

레트로 CRT / 픽셀 OS 컨셉. 의존성 없는 단일 HTML 파일입니다.

## 구조

```
index.html    사이트 전체 (HTML + CSS + JS)
assets/       스크린샷 등 이미지 (필요할 때 만들면 됩니다)
```

빌드 과정이 없습니다. `index.html`을 고치고 push하면 1~2분 뒤 사이트에 반영됩니다.
로컬에서 확인하려면 `index.html`을 브라우저로 그냥 열면 됩니다.

## 자주 할 작업

### 게임 추가하기

`index.html`에서 `<!-- 게임 카드 ─ 복사해서 늘리면 됩니다 -->` 주석 아래
`<article class="card">` 블록을 통째로 복사한 뒤 내용만 바꾸면 됩니다.
카드 개수에 맞춰 그리드가 자동으로 배치됩니다.

### 스크린샷 넣기

1. `assets/` 폴더에 이미지를 넣습니다 (예: `assets/project-t.png`)
2. 해당 카드의 이 줄을

   ```html
   <div class="card__shot-empty">[ SCREENSHOT ]<br>assets/project-t.png</div>
   ```

   이렇게 바꿉니다

   ```html
   <img src="assets/project-t.png" alt="Project-T 게임 화면">
   ```

16:10 비율로 잘려 들어가며, 픽셀아트가 뭉개지지 않도록 `image-rendering: pixelated`가 적용돼 있습니다.

### 영상 / PLAY 링크 연결하기

카드 안의 `COMING SOON` 줄을 지우고, 바로 아래 주석 처리된 두 줄의 주석을 풀어
`영상_URL`, `저장소_URL` 자리를 실제 주소로 채우면 됩니다.

> ⚠️ 영상 파일은 저장소에 직접 올리지 마세요. GitHub은 파일당 100MB 제한이 있고,
> git 히스토리에 영구히 남아 저장소가 계속 무거워집니다. YouTube에 올리고 링크하세요.

## 색상

| 이름 | 값 | 쓰임 |
|---|---|---|
| cyan | `#01ffff` | 강조, 제목, 주요 버튼 |
| magenta | `#fd01fe` | 보조 강조, 호버 |
| purple | `#aa52ed` | 테두리, 그림자, 창 헤더 |
| bg | `#000000` | 배경 |

`index.html` 상단 `:root`에서 한 번에 바꿀 수 있습니다.

## 폰트

- **Press Start 2P** (Google Fonts) — 영문 전용. 한글 글리프가 없습니다.
- **Galmuri11** (jsDelivr, SIL OFL) — 한글 픽셀 폰트.

한글이 들어가는 요소에는 반드시 `--kr`을, 영문 전용 장식 텍스트에는 `--pixel`을 쓰세요.
`--pixel`에 한글을 넣으면 폰트가 폴백되어 픽셀 느낌이 깨집니다.
