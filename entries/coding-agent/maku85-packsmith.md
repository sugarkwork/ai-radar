---
name: "packsmith"
genre: "coding-agent"
url: "https://github.com/maku85/packsmith"
repo: "maku85/packsmith"
license: "MIT"
stars: 8
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 5918
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成所要時間、トークン量、自動検査、Godotでのインポート確認は作者の報告であり、独立実測ではない。他エンジンでの動作は未テストとREADMEに記載されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136839199810560242"]
fetched_at: "2026-12-26T22:33:23.962294+00:00"
---

# packsmith

## 出来ること

- テーマと見た目の指示、または参照画像をもとに、コーディングエージェントがテーマ別の3Dアセットをコードで作成し、packsmithがプレビュー、チェック、GLB形式で書き出す。テーマの形状定義とスタイルJSONを分け、スタイルを差し替えて一式を再生成する。READMEには、Sunken ReliquaryのGodot 4.8用例として、4部屋、2パレット、100種類のモデル、各パレット107個のGLBが記載されている。

## 目的・背景

- READMEでは、既存の無料アセットパックでは必要なテーマや見た目が見つからない場合に、テーマに合わせた一貫性のあるアセット一式を作る用途として説明されている。

## 依存関係

- Node.js 22以降とChromeまたはChromiumが必要。three.js、three-mesh-bvh、simplex-noise、Manifoldは既定でCDNから読み込む。Godot 4はパックの確認や探索に任意で使える。

## 実行条件

- ファイルの読み書きとシェルコマンド実行ができるコーディングエージェントが必要。READMEではClaude CodeとCodexでテストしたとし、ターミナルを使えないチャット画面では実行できないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをエージェントのskillsフォルダへcloneするか、配置先をエージェントに伝えてSKILL.mdを読ませる。作りたいパックのテーマとスタイルを指示し、必要なら利用可能なスケッチ、写真、コンセプトアートを渡す。エージェントがthemes/<theme>.jsとstyles/<style>.jsonを作成し、レンダーを確認・修正してout/pack/<theme>-<style>/へ出力する。

## 変更履歴

- 2026-12-26: 初回登録
