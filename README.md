# Artemis Agrotera · 阿格罗特拉 — Antigravity UI Theme

![Artemis Agrotera Theme Preview](assets/preview.webp)

**Artemis Agrotera (`ΑΓΡΟΤΕΡΑ`)** is a handcrafted dark UI theme plugin for **Google Antigravity**, adapted from an original classical composition featuring the silver tetradrachm of Ephesus, the marble Ionic column of Sardis, and a stereographic celestial bow astrolabe of Ursa Major (*Callisto*) and Orion.

基于原创古典构成作品《阿格罗特拉（ΑΓΡΟΤΕΡΑ）》定制的反重力（Antigravity）深色皮肤插件：以萨第斯神庙夜海石青为底、月光冷银白作阅读正文、以弗所弓弦暖金点睛，配齐新建页横幅主图壁纸与对话页同源天球星轨暗纹。

---

## Included Presets / 内含两套深色预设

Switch anytime under **Settings > Appearance > Preset** (or click **Apply** on the plugin card under **Plugins > Installed**):

1. **`Artemis · 阿格罗特拉` *(Recommended / 默认推荐)***
   - **Home Wallpaper (`wallpapers.home`)**: Full `3840×2280` adaptive composition of *Artemis Agrotera*, framed so the graduated bow arch, waxing moon phases, Ephesus silver stag coin, and Sardis column remain intact across standard `16:10`, `4:3`, and `2:1` windows while melting seamlessly into `#13181f` via Antigravity's vertical fade mask.
   - **Chat Wallpaper (`wallpapers.chat`)**: Whisper-quiet homologous vector SVG (`assets/agrotera-astrolabe-chat.svg`) projecting true right-ascension/declination star charts of **Ursa Major** and **Orion**, the graduated `1° / 5° / 15°` Bow of Artemis astrolabe arc, waxing lunar orbit rings, Ephesus gold bowstring horizon, and elliptical sea ripples—automatically softened down the central reading column with `prefers-reduced-motion` support.
2. **`Artemis · 阿格罗特拉 (月海原画暗底)`**
   - **Home Wallpaper**: Same full *Artemis Agrotera* composition.
   - **Chat Wallpaper**: Ultra-low-opacity (`13%`) nocturnal seascape painting backdrop for users who prefer subtle painterly cloud grain behind conversations.

---

## Color Palette & Contrast / 色板与可读性

All token pairings exceed **WCAG AA / AAA** thresholds for long-form coding and reading sessions:

| Token | Hex | Role | Contrast |
| :--- | :--- | :--- | :--- |
| `background` | `#13181f` | Sardis night-sea slate main canvas / 夜海石青主背景 | — |
| `sidebar` | `#0d1117` | Ionic column shadow left rail / 萨第斯柱影侧栏 | — |
| `card` | `#19212a` | Storm-cloud elevated prompt & composer surface / 暗云卡片 | — |
| `foreground` | `#e4e8eb` | Moonlit silver-ivory body copy / 月光冷银白正文 | **14.46 : 1** (AAA) |
| `codeForeground` | `#c5d7e3` | Frosted moon-ice inline code / 破云冰银代码色 | **10.99 : 1** (AAA) |
| `link` | `#9ac0d6` | Callisto starlight blue links / 星光冷蓝链接 | **8.42 : 1** (AAA) |
| `primary` | `#de9a3e` | Ephesus bowstring gold CTA & active accents / 以弗所弓弦金 | **7.74 : 1** (`#10141a` text) |

---

## Installation / 安装与启用

### Install via Antigravity CLI (GitHub)
```bash
agy plugin install https://github.com/Kico-Tachagemofet/artemis-agrotera
```

### Manual Local Install
Place the `artemis-agrotera` folder into your global Antigravity plugins directory:
- **Windows**: `%USERPROFILE%\.gemini\config\plugins\artemis-agrotera`
- **macOS / Linux**: `~/.gemini/config/plugins/artemis-agrotera`

Then open **Plugins > Installed > Artemis Agrotera · 阿格罗特拉** and click **Apply** under **Themes** (or select it anytime in **Settings > Appearance > Preset**).

---

## Historical Source Credits & License / 馆藏致谢与许可

Original composition, vector astrolabe geometry, and UI color system © **Kico**, licensed under **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**.

Historical museum objects incorporated into the *Artemis Agrotera* artwork are in the **Public Domain**:
- **Ephesus Silver Tetradrachm (Stag & Bee, c. 340–325 BC)**: Courtesy of *Münzkabinett, Staatliche Museen zu Berlin* (`18276865` & `18276848`, photographed by Bernhard Weisser, Public Domain Mark 1.0).
- **Marble Capital & Column from the Temple of Artemis at Sardis**: Courtesy of *The Metropolitan Museum of Art* (`26.59.1`, Open Access CC0 1.0).
- **Architectural Moulding & Palmette Engravings**: Adapted from Richard Chandler, Nicholas Revett & William Pars, *Ionian Antiquities* ( Society of Dilettanti, London, 1769, Public Domain).
