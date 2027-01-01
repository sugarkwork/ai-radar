---
name: "LCM-X"
genre: "agent-framework"
url: "https://github.com/electricsheephq/lcm-x"
repo: "electricsheephq/lcm-x"
license: "MIT"
stars: 935
language: "Python"
created: "2026-08-13"
updated: "2027-01-01"
forks: 49
open_issues: 794
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 81845
archived: false
flags: ["unverified"]
risk_notes: "「毎ターンを無損失で保存」「何も失われない」はREADME上のプロジェクトの説明・目標であり、作者自身が未達と明記している。READMEはメッセージ無視設定、機微パターンの削除、任意のクリーンアップ、バグによる欠落可能性を挙げている。独立した動作検証は未実施。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137760617335328936"]
fetched_at: "2027-01-01T09:28:18.740737+00:00"
---

# LCM-X

## 出来ること

- Hermes Agent向けのコンテキストエンジン。会話メッセージをプラグイン専用のSQLiteストアに保存し、古いコンテキストを階層的な要約ノードへまとめ、検索・確認・展開用ツールから元の内容を参照できるとREADMEは説明している。プロジェクトはこの方式を「lossless memory」と説明する一方、目標はまだ達成できていないと明記している。

## 目的・背景

- Hermes Agentの標準圧縮では、古い会話の一部が要約され、モデルのアクティブコンテキストから逐語的に参照できなくなる。LCM-Xはアクティブなプロンプト量を抑えながら、保存したメッセージを後から検索・展開できる構成を目指す。

## 依存関係

- READMEに記載された導入対象はHermes Agent。既定のローカル構成にはAPIキー不要。クラウド埋め込みとVoyage rerankingを使う場合は、設定済みプロバイダーのキーが必要。

## 実行条件

- READMEのバッジはHermes 1.0.3以上を示す一方、記載の2コマンドはクリーンなHermes 0.23.0環境で確認したとある。プラグイン導入後、コンテキストエンジンを選択し、Hermesを再起動する。記載された環境条件にはこの版の差がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `hermes plugins install hermes-lcm-x --enable` を実行し、続けて `hermes config set context.engine lcm-x` を実行してHermesを再起動する。動作確認の案内は、メッセージ送信後にエージェントへ `lcm_status` を呼び出させる手順。

## 変更履歴

- 2027-01-01: 初回登録
