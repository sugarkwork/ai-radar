---
name: "Garlic LLM"
genre: "other"
url: "https://github.com/leonardo-alegria/garlic-llm"
repo: "leonardo-alegria/garlic-llm"
license: "GPL-3.0"
stars: 418
language: "C"
created: "2026-11-11"
updated: "2026-12-06"
forks: 57
open_issues: 35
commits_30d: 61
commit_cadence: "daily"
commits_90d: 68
size_kb: 24683
archived: false
flags: ["unverified"]
risk_notes: "READMEはバージョン1.22の説明だが、取得済み投稿本文が指す配布パッケージの版・サイズはこの資料では確認できない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121755822128599484"]
fetched_at: "2026-12-16T17:03:29.346418+00:00"
---

# Garlic LLM

## 出来ること

- READMEは、PS4上でQwen3.5-9BまたはTernary Bonsai 2.5 27Bをオフライン実行するホームブリューアプリと説明している。テキストチャット、音声会話、音声入力、Webチャット、Python実行などを列挙している。性能値や機能説明はREADMEの記載であり、ここでは独立に実測していない。

## 目的・背景

- READMEによると、PS4のホームブリュー環境には計算APIや機械学習ライブラリがないため、GPUへ直接アクセスする方式を採用している。

## 依存関係

- READMEが挙げる実行要件は、GoldHENが動作するPS4、PS4 SlimまたはPS4 Pro。モデルに応じて約6 GB、7 GBまたは12 GBの空き容量が必要と記載されている。

## 実行条件

- README記載の対応ファームウェアは9.00、9.04、11.00、11.52、12.02、12.50、13.50、13.52、14.00、14.02。これ以外は未テストとされる。音声入力には本体が認識するマイクが必要。

対応言語: 音声会話の音声出力: 英語、スペイン語、ポルトガル語、ロシア語、イタリア語、フランス語、ドイツ語。READMEはVersion 1.21でアラビア語と日本語を追加と記載。音声入力はParakeet TDT 0.6B v3の25欧州言語に加え、Version 1.21では本体または設定言語に依存してアラビア語、日本語、韓国語、中国語、トルコ語、ベトナム語に対応。UI言語はVersion 1.21で日本語を含む複数言語を追加と記載。（出典: https://github.com/leonardo-alegria/garlic-llm）
日本語対応: README記載では、Version 1.21以降、9Bの音声会話の音声出力と音声入力に日本語を追加。UI言語にも日本語を追加。音声入力の言語選択は本体またはSettingsの言語設定に依存すると記載。（出典: https://github.com/leonardo-alegria/garlic-llm）

## 最短手順

- READMEの手順では、配布ページからモデル同梱PKGを入手し、コンソールへコピーして「Settings → Debug Settings → Game → Package Installer」からインストールする。続いてホーム画面からアプリを起動し、初回のモデル読み込み後はPCや接続なしで使う。これはREADMEに掲載された手順で、実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-16: 初回登録
