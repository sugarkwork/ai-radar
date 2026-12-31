---
name: "Hummingbird"
genre: "3d-motion"
url: "https://github.com/ZakKrevitt/hummingbird"
repo: "ZakKrevitt/hummingbird"
license: "unknown"
stars: 13
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 1258
archived: false
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスはREADMEに記載がなく、取得済みメタデータでも不明。READMEがMITとするのは参照元のSquirrel ViewとGLSL Studiesであり、本リポジトリのライセンスを示すものではない。制作例や機能説明はREADMEの記述で、独立した動作確認は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138530596989415432"]
fetched_at: "2026-12-31T13:17:32.634047+00:00"
---

# Hummingbird

## 出来ること

- Claude向けスキル。文章の依頼、参照画像、既存のBlenderプロジェクトから、ストーリーボード、素材・照明・動きの設計、Cyclesレンダリングまでの制作を案内する。READMEには、ブリーフ・参照・タイミング・納品設定をまとめるfilm.jsonテンプレート、1,000件のシェーダー研究を効果別に検索する索引とスクリプトが記載されている。

## 目的・背景

- 手続き型の3D映像をアイデアから完成レンダーまで制作し、再構築・テスト・修正できる形で進めるためのスキル。READMEによると、形状・動き・音はPythonコードで記述してCyclesでレンダリングし、生成画像・動画モデルは依頼がない限り使用しない。

## 依存関係

- 計画、ストーリーボード、コード作業は追加ソフトなしで行えるとREADMEに記載。レンダリングにはBlenderとFFmpegが必要。Claude Codeでスキルを使う。

## 実行条件

- READMEの手順では、リポジトリを ~/.claude/skills/hummingbird にcloneしてClaude Codeから /hummingbird と依頼する。計画、ストーリーボード、プレビュー、完成映像のどこまで進めるか指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/ZakKrevitt/hummingbird ~/.claude/skills/hummingbird` を実行する。2. Claude Codeで `/hummingbird a 20-second film through the eyes of a hummingbird, in a cloud forest just after rain` のように依頼する。3. 計画、ストーリーボード、プレビュー、完成映像の希望段階を伝える。シェーダー索引は `python3 ~/.claude/skills/hummingbird/references/shader_lookup.py "wet leaf"` で検索できる。

## 変更履歴

- 2026-12-31: 初回登録
