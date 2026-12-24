---
name: "echo-dot-assist"
genre: "other"
url: "https://github.com/Gamer92000/echo-dot-assist"
repo: "Gamer92000/echo-dot-assist"
license: "MIT"
stars: 3271
language: "C"
created: "2026-09-21"
updated: "2026-12-24"
forks: 297
open_issues: 131
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17995
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEが「Vibecoded, unaudited, your risk」と明記し、コード未監査、無保証・無サポート、誤操作による機器の起動不能やネットワーク露出の可能性を警告している。 READMEはコード・手順がAIとの対話で作成され、未監査で保証・サポートなしと明記。ブートローダー解除とシステムパーティション書き込みによりEchoを起動不能にする可能性があり、ファイアウォールや更新の誤りでAmazon接続を遮断できない、またはネットワーク上に公開される可能性も説明されている。READMEの試用記述は各対応機種1台での作者側の確認であり、独立検証ではない。投稿の「プライバシー満点」等の効果は独立に確認されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135895757517443303"]
fetched_at: "2026-12-24T13:28:22.605893+00:00"
---

# echo-dot-assist

## 出来ること

- READMEの説明では、対応するAmazon EchoをHome Assistantの音声衛星として利用し、Alexaクライアントを置き換える。音声処理とウェイクワード機能はEcho側に残し、Home AssistantとはESPHomeデバイスとして通信する構成。READMEはAmazonクラウドへの通信をファイアウォールで遮断すると説明している。

## 目的・背景

- 古いEchoのマイク処理やウェイクワード機能を生かしながら、Home Assistant Assistを使う音声衛星にするプロジェクト。READMEでは、導入にブートローダー解除とシステムパーティションへの書き込みが伴うと説明している。

## 依存関係

- READMEでは、Home AssistantとESPHomeデバイスとしての検出を前提に説明している。機種ごとに指定ファームウェアが必要で、Echoへの解除・root化にはR0rt1z2の機種別手順と関連ツールを使うとしている。

## 実行条件

- README記載の対応機種にはEcho Dot第2・第3世代、Echo第2世代、Echo Show 5・8の一部世代、Echo Inputなどがある。機種ごとに分解・テストパッドへの配線・はんだ付け・micro-USB接続など導入経路が異なる。各機種の指定ファームウェアが必要。第4・第5世代など一部は手動導入または未実機確認として区別されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要に沿うと、まず対象Echoの正確な型番と機種別ページを確認し、指定ファームウェアと解除方法を確認する。ブートローダー解除とboot-rootは作者が案内する機種別手順に従って手動で行い、その後プロジェクトのセットアップを進める。READMEは解除をインストーラーやスクリプトから実行しないよう明記している。

## 変更履歴

- 2026-12-24: 初回登録
