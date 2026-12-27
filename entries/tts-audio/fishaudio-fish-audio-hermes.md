---
name: "Fish Audio for Hermes"
genre: "tts-audio"
url: "https://github.com/fishaudio/fish-audio-hermes"
repo: "fishaudio/fish-audio-hermes"
license: "Apache-2.0"
stars: 366
language: "Python"
created: "2026-10-05"
updated: "2026-12-25"
forks: 7
open_issues: 20
commits_30d: 35
commit_cadence: "daily"
commits_90d: 100
size_kb: 7557
archived: false
flags: ["unverified"]
risk_notes: "新規アカウント向けにs3-pro-freeをfair-use limits内で利用開始できるとの記載がある。具体的な利用上限、継続条件、アカウント登録やAPIキー取得時の追加条件はREADMEに明記されていない。日本語の入出力対応範囲もREADMEからは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131962346880770110"]
fetched_at: "2026-12-27T07:11:55.361193+00:00"
---

# Fish Audio for Hermes

## 出来ること

- Hermes AgentにFish Audioを接続し、音声合成、音声入力の文字起こし、音声の設計・複製、コミュニティ音声の検索と選択を行うプラグイン。READMEには80以上の言語の音声、感情や話し方の指定、複数話者の会話、音声メモの文字起こし、ライブ音声入力が説明されている。対応言語の個別一覧や日本語対応範囲はREADMEに記載がない。

## 目的・背景

- Fish Audioが保守するHermes Agent公式プラグイン。Hermes CLI、Hermesが対応するメッセージアプリ、Desktopで利用できるとREADMEに記載されている。

## 依存関係

- Hermes 0.21.5以上が必要。READMEによると、プラグイン1.17.1以降はPythonパッケージを宣言せず、Hermes同梱ライブラリのみを使う。Fish Audio APIキーが必要。

## 実行条件

- README記載の基本導入手順は `hermes plugins install fishaudio/fish-audio-hermes --enable --yes-deps` の後に `hermes fish login` でAPIキーを登録し、チャットで `/fish setup` を実行する。音声プレビューや音声合成はFishへの課金リクエストと説明されている。新規アカウントはs3-pro-freeをfair-use limits内で利用開始できるとの記載があるが、上限や継続条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Fish AudioのAPIキーを用意する。2. `hermes plugins install fishaudio/fish-audio-hermes --enable --yes-deps` を実行する。3. `hermes fish login` でキーを登録する。4. チャットで `/fish setup` を実行し、案内に従う。5. `/fish preview` で音声を確認する。プレビューは課金対象とREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
