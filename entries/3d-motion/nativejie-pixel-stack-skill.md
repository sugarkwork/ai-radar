---
name: "pixel-stack-skill"
genre: "3d-motion"
url: "https://github.com/nativejie/pixel-stack-skill"
flags: ["unverified"]
risk_notes: "作者が一通りの動作を確認した環境はClaude Codeのみ。Codexなど他のエージェントでの動作はREADME上で未確認。作者は人物の顔がブロック状になりやすいと説明している。"
repo: "nativejie/pixel-stack-skill"
stars: 23
forks: 2
open_issues: 0
size_kb: 10761
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133374116854136906"]
fetched_at: "2026-12-25T08:13:51.896081+00:00"
---

# pixel-stack-skill

## 出来ること

- レシピから16方向のスプライトシート、6視点の確認画像、積層画像、メタデータを生成する。地面の影シートや発光レイヤーも扱う。既存のOBJと非圧縮GLBも入力できる。

## 目的・背景

- ゲーム用の車両や建物などを、方向別スプライトまたはレイヤー単位で描画するための素材制作ツール。Web向けランタイムとGodot 4向けテンプレートが付属する。

## 依存関係

- Node.js 18以降が必要。READMEによれば追加パッケージのインストールや3Dエンジンは不要。エージェントを使わず直接実行する方法もある。

## 実行条件

- エージェント利用時はSKILL.mdを読み込めるツールのskillsフォルダーに配置する。作者の動作確認はClaude Codeで実施。既存モデルの入力はOBJまたは非圧縮GLB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeではリポジトリをskillsフォルダーにcloneし、エージェントに作りたい物体を指示する。直接実行する場合はリポジトリ直下で次を実行する。
```bash
node scripts/bake_stack.mjs examples/ice_cream_truck.stack.json --out out/ice_cream_truck --dirs 16
```

## 変更履歴

- 2026-12-25: 初回登録
