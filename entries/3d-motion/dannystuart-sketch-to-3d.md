---
name: "sketch-to-3d"
genre: "3d-motion"
url: "https://github.com/dannystuart/sketch-to-3d"
repo: "dannystuart/sketch-to-3d"
license: "MIT"
stars: 140
forks: 10
open_issues: 0
size_kb: 8904
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-09"
archived: false
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okome_ai_lab/status/2134234704203403356"]
fetched_at: "2026-12-21T23:11:48.352058+00:00"
---

# sketch-to-3d

## 出来ること

- 公式READMEによると、3Dモデルやthree.jsのオブジェクトを、円や構成線、トレース、塗り、色付けの段階を経て実際のレンダーへ切り替わるスケッチ風動画にできます。動画出力のほか、Webプレイヤー向けの出力もあります。READMEは約7秒の描画として説明しています。対応形式としてGLB、GLTF、OBJ、FBX、STL、PLY、USDZ、3MF、DAEが挙げられています。

## 目的・背景

- AIによる画像生成に限らず、コードから3D表現を作り、後から調整できる表現を映像制作に活用するという投稿者の関心に関連するツールです。投稿文のBlenderとPythonによる背景制作と、このリポジトリの機能が同一の手法であることは確認できません。

## 依存関係

- READMEではClaude Code、Node.js 18以上、git、ffmpegが必要とされています。pnpmは任意で、npmも使用できます。導入手順にはPlaywrightのChromiumインストールも含まれます。

## 実行条件

- READMEの例では、Claude Code用スキルとして導入する方法と、`node scripts/render.mjs` または `node scripts/web.mjs` を直接実行する方法が案内されています。three.jsコードを入力する場合は `--code` を使い、入力ファイルが `default (THREE) => Object3D` をエクスポートする形式とされています。Web版のプレビューはHTTP経由で提供する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/dannystuart/sketch-to-3d.git ~/.claude/skills/sketch-to-3d` を実行し、作成されたフォルダに移動して `pnpm install`（または `npm install`）、`npx playwright install chromium` を実行します。動作確認例は `node scripts/render.mjs --code evals/lamp-code-video/files/lamp.js --out test-lamp --only stills` です。直接モデルを動画化する例は `node scripts/render.mjs chair.glb --out chair --size 1080x1080`、Web用出力の例は `node scripts/web.mjs chair.glb --out chair-web --play scroll --end spin` です。

## 変更履歴

- 2026-12-22: 初回登録
