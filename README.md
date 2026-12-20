<div align="center">

<img src="assets/logo.svg" width="96" alt="Declaude Matrix logo" />

# Declaude Matrix

**Anthropic Claude terracotta-colored animated Matrix dark UI theme for Antigravity**

Every falling rain stream spells **`declaude`** in English, paired with a bold glowing **`DECLAUDE`** hero wordmark, warm espresso surfaces (`#141210`), signature terracotta accents (`#d97757`), and warm editorial syntax highlighting.

[⬇️ Download Latest ZIP (초보자용)](https://github.com/2JAE22/declaude-matrix/releases/latest/download/declaude-matrix.zip)

</div>

---

## Preview

### Home Screen
![Declaude Matrix Home Preview](docs/preview-home.png)

### Chat & Code Syntax
![Declaude Matrix Chat Preview](docs/preview-chat.png)

---

## 설치 방법 (한국어)

### 방법 1. Antigravity에 한 줄로 시키기 (가장 쉬움!)
GitHub나 터미널을 전혀 모르셔도 됩니다. Antigravity 채팅창에 아래 문장을 그대로 붙여넣어 보내세요:

```text
https://github.com/2JAE22/declaude-matrix 테마 플러그인을 ~/.gemini/config/plugins/declaude-matrix 경로에 설치하고 적용 방법을 알려줘.
```

### 방법 2. ZIP 파일 다운로드해서 설치하기
1. [**여기에서 `declaude-matrix.zip` 다운로드**](https://github.com/2JAE22/declaude-matrix/releases/latest/download/declaude-matrix.zip)
2. 압축을 풀면 나오는 `declaude-matrix` 폴더를 아래 경로에 넣기:
   - **macOS / Linux:** `~/.gemini/config/plugins/declaude-matrix/`
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\declaude-matrix\`
3. Antigravity에서 **Customizations → Plugins → Declaude Matrix → Themes → Apply** 클릭!

### 방법 3. 개발자용 (`git` + `agy` CLI)
```bash
git clone https://github.com/2JAE22/declaude-matrix.git
agy plugin install ./declaude-matrix
```

> 테마를 되돌리거나 바꾸려면 **Settings → Appearance → Preset**에서 `Default` 또는 다른 프리셋을 선택하세요.

---

## Install (English)

### Option 1: Paste into Antigravity (Easiest)
```text
Install the Antigravity UI theme plugin from https://github.com/2JAE22/declaude-matrix into ~/.gemini/config/plugins/declaude-matrix and tell me how to apply it.
```

### Option 2: Download ZIP
1. Download [**`declaude-matrix.zip`**](https://github.com/2JAE22/declaude-matrix/releases/latest/download/declaude-matrix.zip) from the latest release.
2. Extract it so `plugin.json` lives at:
   - **macOS / Linux:** `~/.gemini/config/plugins/declaude-matrix/plugin.json`
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\declaude-matrix\plugin.json`
3. Open **Customizations → Plugins → Declaude Matrix → Themes** and click **Apply**.

### Option 3: CLI
```bash
git clone https://github.com/2JAE22/declaude-matrix.git
agy plugin install ./declaude-matrix
```

Switch back anytime under **Settings → Appearance → Preset**.

---

## Palette & Contrast

| Token | Color | Contrast Ratio |
| :--- | :--- | :--- |
| Background | `#141210` | — |
| Card | `#1c1916` | — |
| Foreground (body) | `#f2ece3` | **15.91:1** vs background |
| Primary / Text | `#d97757` / `#170c08` | **6.16:1** |
| Inline Code | `#f0a382` | **9.14:1** vs background |
| Link | `#f29b7b` | **8.68:1** vs background |
| Syntax Comment | `#9e9184` | **6.08:1** vs background |

---

## Features
- **100% pure inline-CSS animated SVG wallpapers** (zero scripts, zero external requests, `prefers-reduced-motion` friendly)
- **Home wallpaper** (`assets/matrix-home.svg`) tuned for Antigravity's vertical Home fade mask
- **Chat wallpaper** (`assets/matrix-chat.svg`) keeping falling `declaude` streams on the flanks and a quiet reading channel in the center
- Validated with `agy plugin validate` (`themes 1`, passed)

## License
MIT © 2026 Jaegun Lee
