---
name: "Storm Run"
genre: "3d-motion"
url: "https://github.com/StarKnightt/storm-run"
flags: ["unverified"]
risk_notes: "リポジトリ全体のライセンスは不明。READMEに記載されたMITは一部の流用部品に関するもの。動作と映像品質は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "StarKnightt/storm-run"
stars: 25
forks: 5
open_issues: 0
size_kb: 40520
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133577708265480194"]
fetched_at: "2026-12-25T03:11:15.333580+00:00"
---

# Storm Run

## 出来ること

- ブラウザで木製漁船を操縦し、夜の嵐を抜けて港へ入る。作者の説明では、海面と船体の動き、白波、航跡、雨、雷光、合成音を組み合わせている。固定カメラやHUD非表示での表示、映像の再生成手順もある。

## 目的・背景

- 波と船体の物理・描画で長波の位相を共有し、船首・船尾・船幅方向の高さから上下動、縦揺れ、横揺れを追従させる設計。短い風波にはGPUのフーリエ波帯を使用すると作者は説明している。

## 依存関係

- Three.js、Vite、Playwright、FFmpeg。映像再生成にはChromeも必要。音声にはWeb Audioを使用する。

## 実行条件

- Node 22.19以降、npm、WebGL 2対応ブラウザ。浮動小数点レンダーターゲットを使用し、ハードウェアアクセラレーションを推奨。Windowsでの撮影時は既存のjeep-howto FFmpegプロセスを確認する仕様。雷光による明るい点滅がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `npm ci`、`npm run dev` を実行し、Viteが表示したURLを開く。キー入力かクリックで音声を有効化する。W/Sでスロットル、A/Dで旋回、Cで視点変更、Rで再開。配布用ビルドは `npm run build`。

## 変更履歴

- 2026-12-25: 初回登録
