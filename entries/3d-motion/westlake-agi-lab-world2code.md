---
name: "World2Code"
genre: "3d-motion"
url: "https://github.com/Westlake-AGI-Lab/World2Code"
repo: "Westlake-AGI-Lab/World2Code"
license: "unknown"
stars: 37
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-25"
forks: 1
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 78418
archived: false
flags: ["unverified"]
risk_notes: "投稿は「動画モデルがリアルな映像を生成」と説明しているが、READMEではデモの比較動画はプロジェクトページからストリーミングされ、録画映像は固定と説明されている。フルソースコードは未公開。READMEにライセンスの記載はなく、リポジトリAPIでもライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Machinedelusion/status/2137273057593225711"]
fetched_at: "2026-12-28T18:18:43.364126+00:00"
---

# World2Code

## 出来ること

- READMEによると、動画を実行可能な3Dワールドへ変換する研究プロジェクト。固定スケルトンで人の動きを導き、動画モデルで細かな動作と外観を生成すると説明している。公開デモは6件で、リプレイとライブシミュレーションへの切り替え、Garden caféとRabbit holeでの操作が案内されている。完全なエージェントのソースコードは公開予定。

## 目的・背景

- 動画拡散モデルをコードワールドモデルにどう用いるかを再考する研究。README記載の論文は「World2Code: Rethinking the Role of Video Diffusion in Code World Models」。

## 依存関係

- デモの描画と物理演算にはThree.jsとRapierを使用するとREADMEに記載。

## 実行条件

- README記載の手順ではPython 3の簡易HTTPサーバーを起動し、デスクトップブラウザーでWebGL 2を使う。デモはモデルやAPIキーなしでオフライン実行できるとREADMEに記載。比較動画はプロジェクトページからストリーミングされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのコマンドでリポジトリを浅くcloneし、`python3 -m http.server 8000 --bind 127.0.0.1`を実行する。デスクトップブラウザーでローカルプレイヤーを開く。リプレイは記録済みポーズを再生し、Take overはライブシミュレーションに切り替える。Garden caféとRabbit holeでは画面上のキー表示に従って操作する。

## 変更履歴

- 2026-12-28: 初回登録
