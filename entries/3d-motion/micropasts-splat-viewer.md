---
name: "@micropasts/splat-viewer"
genre: "3d-motion"
url: "https://github.com/MicroPasts/splat-viewer"
repo: "MicroPasts/splat-viewer"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-11-26"
updated: "2026-11-26"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 11890
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2130943102571753592"]
fetched_at: "2026-12-28T03:34:53.714954+00:00"
---

# @micropasts/splat-viewer

## 出来ること

- `.ply`、`.spz`、`.splat`、`.ksplat`、`.sog`形式のGaussian splatを表示し、`.rad` URLではページ単位のストリーミングに対応するとREADMEに記載。寸法・密度・SH bands・opacity等のテレメトリ、オブジェクト情報・撮影/再構成情報・データ来歴の表示、保存済みカメラ視点、表示設定を含む共有リンク、PNGスナップショットの書き出し、ローカルファイル読み込みを備える。mmPerUnitを渡すと実寸スケールバーと指定単位での寸法表示が有効になる。

## 目的・背景

- 文化遺産、考古学、科学的な検査向けとしてREADMEが説明するReact製ビューアー。Gaussian splatの閲覧と、メタデータ・paradata・物理スケール情報を同じ画面で確認する用途を想定している。

## 依存関係

- READMEではReactとreact-dom（peer dependencies、>=18）、Three.jsとSparkJS（通常依存）を記載。開発時はnpm installを案内している。

## 実行条件

- README記載の条件は、WebGL 2対応のモダンブラウザー（Safari 16.4以降、Chrome 111以降、Firefox 128以降）。Next.js App RouterではwindowとWebGLが必要なためクライアント側のみで読み込むよう案内。Reactアプリへの導入はnpm install @micropasts/splat-viewer。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @micropasts/splat-viewer` を実行する。2. `SplatViewer` と `@micropasts/splat-viewer/styles.css` を読み込む。3. ビューアーを高さを明示した親要素に置き、`splatUrl` に配信するsplatsファイルのURLを渡す。READMEの例では親要素の高さを650pxに設定。4. 実寸を表示する場合は既知の実物寸法とシーン内寸法から `mmPerUnit` を設定する。ローカルファイルはOpenボタンまたはドラッグ＆ドロップで開けるとREADMEに記載。

## 変更履歴

- 2026-12-28: 初回登録
