---
name: tailwind-design-system
description: "Tailwind CSS design-system standardization template — semantic color tokens (CSS vars, light/dark), 3-tier JP/EN font stack, soft/elevated shadows, core animations, breakpoints, class-based dark mode, plus floors for text size, contrast, tap targets, focus ring and reduced motion. Use when setting up or standardizing a Tailwind project's theme / design tokens, or deciding what to formalize vs leave free. Tailwindのデザインシステム標準化テンプレート（何を揃え何を揃えないか）。"
---

# tailwind-design-system (Tailwind JP Blueprint)

A Tailwind CSS **design-system standardization template**. It formalizes the minimum that must stay consistent project-wide (tokens) and deliberately leaves design "personality" free. Core idea: be intentional about **what to standardize vs what not to**.

Tailwind の**デザインシステム標準化テンプレート**。プロジェクト全体で一貫させる要素（トークン）だけを最小限に形式化し、デザインの個性は自由に残す。「何を揃え／何を揃えないか」が中心思想。

## When to use / 使いどころ
- **EN:** starting a new Tailwind project, or standardizing an existing one's color/typography/shadow/animation/breakpoint/dark-mode tokens; deciding which design choices belong in `config` vs inline.
- **JP:** Tailwind プロジェクトの新規立ち上げ、または色・タイポ・シャドウ・アニメ・BP・ダークモードのトークン標準化。config に入れるべきもの／その場で書くべきものの判断。

## Bundled assets / 同梱アセット
- `example/tailwind.config.js` — theme blueprint (semantic colors / fonts / shadows / animations / breakpoints; colors reference CSS vars)
- `example/global.css` — CSS variable values (`:root` light / `.dark` dark: colors and shadows) + `@layer base` (禁則処理・折り返し・選んだ所の枠・動きを減らす設定)
- `index.html` — interactive reference page. It loads `example/global.css` itself, so what you see is what you copy / 見本帳。配っている `example/global.css` をそのまま読み込むので、画面の値と配る値がずれない。明暗の切り替えボタン（太陽と月のコインが裏返る）もここから写せる
- `bin/init.mjs`, `install.sh` — the installer

## What it standardizes / 標準化する領域
- **Color:** role-based semantic names → CSS vars; retheme by editing `global.css` only.
  - `brand.primary/secondary/accent` — fills, lines, shapes / 塗り・線・図形
  - `surface.base/sunken/elevated` — backgrounds / 背景・面
  - `content.main/muted/brand/accent` — text, 4.5:1 or more on every `surface` in both modes / 文字（どの面に載せても 4.5:1 以上）. `content.inverse` is for text on dark or saturated fills / 濃い塗りの上の文字
- **Typography:** `font-sans` (Inter / Hiragino / Noto Sans JP), `font-mono` (JetBrains Mono), `font-display` (slot for the theme font).
- **Shadow:** `shadow-soft` (cards/inputs), `shadow-elevated` (modals/CTA). Strength is set per mode in `global.css` / 強さはライトとダークで別の値.
- **Animation:** `animate-fade-in`, `animate-slide-up`, `animate-blob`.
- **Breakpoints:** Tailwind defaults (sm 640 … 2xl 1536), mobile-first.
- **Dark mode:** `darkMode: 'class'` — toggle `.dark` on `<html>`.

## What it deliberately does NOT formalize / 形式化しない領域
One-off layout tweaks (arbitrary values), complex gradients (utilities/inline), page-specific decoration, and the design's "personality" (hand-drawn / comic / editorial). Tailwind is the toolbox, not the style.

## Floors / 下限の決まり
Personality is free; these floors are not. / 個性は自由に残すが、次の下限は形式化して必ず守る。

| Item / 項目 | Rule / 決まり | In Tailwind / 書き方 |
| :--- | :--- | :--- |
| Text size / 文字の大きさ | 12px 以上。スマホの本文は 15〜16px | 本文は `text-base`。`text-[10px]` のような `text-xs` より小さい値を使わない |
| Contrast / 文字の濃さ | 地との差 4.5:1 以上（24px 以上の文字は 3:1 以上） | 文字は `text-content-*`。`opacity-*` で薄くしない |
| Fill vs text / 塗りと文字 | 塗り・線・図形は `brand`、文字は `content` | `text-brand-accent`（ライトで 2.1:1）ではなく `text-content-accent`（5.0:1） |
| Tap target / 押す場所 | 44px 以上、ボタンは 46px 以上。ボタンの大きさは標準（16px）と小（14px）の 2 つ | `min-h-11`、ボタンは `min-h-[46px]`。見た目を小さく保つ所は余白で押せる広さだけ広げる |
| Focus ring / 選んだ所の枠 | 2px 以上、地との差 3:1 以上 | `global.css` の `:focus-visible` が付ける。`outline-none` で消さない |
| Motion / 動き | 押した反応は 100ms 以内、動きは 150〜350ms | `duration-150`〜`duration-300`。動かすのは色・`opacity`・`translate`・`scale` を基本にする |
| Reduced motion / 動きを減らす設定 | 繰り返す動きを止め、中身は最初から見せる | CSS は `global.css` が止める。JS の動きは `matchMedia('(prefers-reduced-motion: reduce)')` を見て始めない |

## How to apply / 適用方法
1. **Scaffold:** `npx github:torifo/tailwind-jp-blueprint` — interactive overwrite/append/skip (not published on npm / npm には未公開). Without a terminal prompt, copy `example/tailwind.config.js` + `example/global.css` instead / 対話できない環境では 2 つのファイルをコピーする.
2. **Load Tailwind:** a new `global.css` does nothing until you enable the loading lines written in its first comment / 新しく作った `global.css` は、先頭のコメントにある読み込みの行を外に出すまで効かない. v3: `@tailwind base; @tailwind components; @tailwind utilities;` — v4: `@import "tailwindcss"; @config "<path to tailwind.config.js>";`
3. **Retheme:** edit CSS variables in `global.css` (one line changes everything). Add fonts via `fontFamily`, reusable animations via `animation`/`keyframes`; keep one-off animations inline (`animate-[...]`).

> Full token tables, maintenance guide and the rationale for "don't formalize": see **`README.md`** / 詳細は README.md。

## Rules when reusing / 流用するときの決まり
- **`overflow-wrap: anywhere` を `html` や `body` に付けない。** 横に並べたボタン・見出し・表の列まで 1 文字ずつ折れる（「li／gh／t」）。全体は `break-word`、長い値を折りたい所だけ `[overflow-wrap:anywhere]`。 / Never set `anywhere` globally; it lets flex and table items shrink to one character.
- **色の変数は `:root` と `.dark` の両方に、`@layer base` の外で書く。** `surface.elevated` の上書きを忘れると、ダークで白いカードに白い文字になる。v3 では `@layer base` の中の `.dark` が、画面のコードに `dark` の字が無いと消える。 / Define every color in both modes, outside `@layer base`.
- **白い文字を載せる塗りに `bg-brand-primary` を使わない**（3.7:1）。主ボタンは `bg-blue-600`（5.2:1）以上に濃くする。 / White text needs a darker fill than `brand.primary`.
- **大きな見出しは画面の幅に合わせる**（例 `text-[min(13vw,5.8rem)]`）。日本語の見出しは、語のまとまりを `inline-block` で包み、1〜2 文字だけの行を作らない。 / Size big headings by viewport width and break Japanese headings by phrase.
- **表は狭い画面で行ごとに縦へ積む。コードの見本は `whitespace-pre-wrap`** で、改行を残したまま折り返す。 / Stack tables per row and keep line breaks in code samples.
- **左だけ太い線のカードと絵文字のアイコンを使わない。** 囲みは四辺とも 1px の線、印は線画の SVG にする。 / No left-bar cards, no emoji icons.

## Related skills / 関連スキル

Web-output pipeline: **design → responsive → tokens(ここ) → JP polish → export**.
- **`frontend-design`** / **`ui-ux-pro-max`**(plugin) — 見た目・アートディレクション（UI作業は ui-ux-pro-max 優先）。
- **`responsive-design`** — container queries / fluid type / breakpoints。
- **`ja-html-lint`** — 出力HTMLの日本語崩れ（改行・スペース・表現）を整える。本スキルの `global.css` 禁則処理と相補。
- **`html-single-page-pdf`** — 完成ページを1ページPDFに書き出す。
