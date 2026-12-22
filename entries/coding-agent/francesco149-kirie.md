---
name: "kirie"
genre: "coding-agent"
url: "https://github.com/Francesco149/kirie"
repo: "Francesco149/kirie"
license: "MIT"
stars: 41
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
forks: 4
open_issues: 0
commits_30d: 65
commit_cadence: "daily"
commits_90d: 65
size_kb: 73859
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135004229425316160"]
fetched_at: "2026-12-22T07:32:13.888673+00:00"
---

# kirie

## 出来ること

- キャラクター画像を元に、VTube StudioなどCubism対応ソフト向けの`.moc3`、編集可能なプロジェクト、レイヤー付きPSD、カメラで動かせるブラウザページを作るツール。READMEでは、頭部の向きや傾き、呼吸、腕の関節、目・眉・口の動き、表情、髪や衣装の物理挙動などを機能として説明している。

## 目的・背景

- 元画像を切り抜いて部品化する代わりに、正面向きの基準画像を描き直し、透明部分と隠れた部分を含む各パーツを個別に生成する。パーツを重ねて基準画像と比較し、切れ・穴・重複・不足などを検査して修正対象を記録する設計。作者はREADMEの作例で検査通過数やCubism Core 5.1での読み込み結果を報告している。また、作者自身が新しい髪型や衣装で未知の問題が出る可能性、手のポーズが固定であることなどを制約として挙げている。

## 依存関係

- READMEの最短手順ではPython 3.11以上、uv、Node.js 20以上を使う。モデル生成には画像モデルを利用する構成で、READMEはOpenRouterなどのアカウントとAPIキーを案内している。10 GBのVRAMを持つGPUがあれば、ローカルのオープンモデルでパーツを生成する選択肢も記載されている。

## 実行条件

- コーディングエージェントに作業させる前提で、キャラクター画像と画像モデル利用手段を用意する。READMEの案内では、初回に`kirie setup`でリグ用バックエンドを構築する。クラウド画像モデル利用時の料金は作者の説明で、ローカル生成には10 GB VRAMのGPUが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデモ手順:
```sh
git clone https://github.com/Francesco149/kirie && cd kirie
uv venv && uv pip install -e .
.venv/bin/kirie setup
.venv/bin/kirie demo
.venv/bin/kirie rig demo && .venv/bin/kirie view demo
```
独自画像から作る場合は、`kirie new`で正面の基準画像を作成し、候補を選んで`kirie master`を実行する。必要に応じて`runs/<名前>/cast.toml`を編集し、`kirie paint`と`kirie fix`でパーツを生成・修正する。全身モデルでは`kirie whole`とシート別の生成・修正を行い、最後に`kirie rig`、`kirie check`、`kirie view`を実行する。VTube Studio向けの出力は`kirie vts`で作成する。

## 変更履歴

- 2026-12-22: 初回登録
