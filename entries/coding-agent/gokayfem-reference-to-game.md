---
name: "Reference to Game"
genre: "coding-agent"
url: "https://github.com/gokayfem/reference-to-game"
repo: "gokayfem/reference-to-game"
license: "MIT"
stars: 475
language: "Python"
created: "2026-11-08"
updated: "2026-11-22"
forks: 59
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 115617
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/songsong/status/2124337874317582556"]
fetched_at: "2026-12-26T19:11:58.941519+00:00"
---

# Reference to Game

## 出来ること

- 画像、動画、シート、スケッチ、モデル、音声、URL、文章のアイデアを入力し、コーディングエージェントが参照の見た目の方向性を保ちながらゲームを実装するためのワークフローを提供する。READMEでは Three.js + TypeScript + Vite を標準実装プロファイルとして挙げ、2D、2.5D、3Dを扱う。画像等の判断とゲーム実装はエージェントが担い、CLIがすべての形式を自動解読するものではない。

## 目的・背景

- 参照画像の色、形、素材、カメラ、動き、UIなどの特徴を実装へ引き継ぎ、見た目の再現とゲームとしてのプレイ可能性を別々に確認することを目指す。README掲載の4作例は配布スキル以前に作られたもので、スキル有無を比較する統制ベンチマークではないと説明されている。

## 依存関係

- CLIは Python 3.10 以上。画像ツールには Pillow、音声・動画の確認には ffmpeg と ffprobe が必要。ランタイム補助ツールのテストには Node 20 以上、作例ゲームには Node 22 以上を推奨。

## 実行条件

- README記載の標準プロファイルは Three.js + TypeScript + Vite。CLIで参照を取り込み、確認用ケースとプロンプトを作成した後、コーディングエージェントに実装を依頼する。特殊形式やアクセスできないリンクには適切な別ツールが必要。ほかのゲームエンジンでもワークフローは利用できるが、このリリースには検証済みのプロジェクト生成器は含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 作例をローカルで起動するREADME記載例:

```bash
git clone https://github.com/gokayfem/reference-to-game.git
cd reference-to-game/examples/petal-pals/app
npm ci
npm run dev
```

独自ケースでは `python3 skills/reference-to-game/scripts/r2g.py init cases/my-game --input /path/to/concept.png --brief "Make this playable while preserving its style and colors"` で初期化し、`inspect`、`prompt --out` の順に実行して、生成されたケースとプロンプトをコーディングエージェントへ渡す。

## 変更履歴

- 2026-12-26: 初回登録
