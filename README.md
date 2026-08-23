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

1. 이미지를 `assets/`에 넣습니다. 고해상도 원본은 아래처럼 900px 폭으로 줄여서 넣으면 가볍습니다.
2. 해당 카드의 `<div class="card__shot">` 안 내용을 `<img>` 한 줄로 바꿉니다

   ```html
   <img src="assets/project-t.jpg" alt="Project-T 게임 화면" loading="lazy" width="900" height="512">
   ```

16:10 비율로 잘려(`object-fit: cover`) 들어갑니다.

원본이 크면 PowerShell로 리사이즈할 수 있습니다 (색이 많은 게임 캡처는 PNG보다 JPG가 10배 이상 가볍습니다):

```powershell
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile("원본경로.png")
$w = 900; $h = [int]($img.Height * ($w / $img.Width))
$bmp = New-Object System.Drawing.Bitmap($w, $h)
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.InterpolationMode = 'HighQualityBicubic'
$g.DrawImage($img, 0, 0, $w, $h)
$bmp.Save("assets\out.jpg", [System.Drawing.Imaging.ImageFormat]::Jpeg)
```

### 영상 링크 바꾸기

각 카드의 `▶ 영상 보기` 버튼 `href`를 원하는 YouTube 주소로 바꾸면 됩니다.

```html
<a class="card__link card__link--play" style="margin-left: auto"
   href="https://youtu.be/영상ID" target="_blank" rel="noopener">▶ 영상 보기</a>
```

> ⚠️ 영상 파일은 저장소에 직접 올리지 마세요. GitHub은 파일당 100MB 제한이 있고,
> git 히스토리에 영구히 남아 저장소가 계속 무거워집니다. YouTube에 올리고 링크하세요.

### 저장소 / 다운로드 버튼 추가하기

영상 버튼 옆에 PLAY 버튼을 더 붙이고 싶으면, `▶ 영상 보기` 버튼에서
`style="margin-left: auto"`를 빼고 아래 줄을 추가하면 됩니다.

```html
<a class="card__link card__link--play" style="margin-left: auto"
   href="저장소_URL" target="_blank" rel="noopener">▶ PLAY</a>
```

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
