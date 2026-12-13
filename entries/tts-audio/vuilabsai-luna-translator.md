---
name: "Luna Translator"
genre: "tts-audio"
url: "https://github.com/VUILabsAI/Luna-Translator"
repo: "VUILabsAI/Luna-Translator"
license: "Apache-2.0"
stars: 7758
language: "TypeScript"
created: "2026-10-28"
updated: "2026-12-13"
forks: 85
open_issues: 24
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11734
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/luanbuilds/status/2132043774968946799"]
fetched_at: "2026-12-13T11:15:42.952782+00:00"
---

# Luna Translator

## 出来ること

- 公式READMEは、音声の同時文字起こし、翻訳字幕、翻訳音声のリアルタイム出力を機能として説明している。Web、iOS、macOS、Android向けクライアントと、OBS向け字幕オーバーレイも記載されている。これらはREADMEに記載された機能であり、ここでは独立した実機検証結果として扱わない。

## 目的・背景

- READMEは、ライブ通訳を複数の利用場面で使えるオープンソースのソリューションとして紹介している。公式アプリとセルフホスト版を区別し、セルフホスト版はBYOKで利用する開発者・チーム向けと説明している。

## 依存関係

- README記載のセルフホスト手順ではDocker Composeを使う。利用するバックエンドとしてLuna Public API、OpenAI Realtime API、Google Gemini Live API、Alibaba Model Studioを挙げている。APIキーや各サービスの利用条件は選択するプロバイダーに依存する。

## 実行条件

- READMEはGPU不要とし、Linux amd64/arm64向けの事前ビルド済みGHCRイメージを案内している。ローカルでソースからビルドする方法も記載されている。OSや必要なDockerのバージョンなど、README抜粋に明記されていない条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1) `cp .env.example .env` を実行する。2) `.env` で `DEMO_MODE=false` とし、利用するLuna、OpenAI、またはGeminiのAPIキーを設定する。3) `docker compose -f compose.yaml -f compose.images.yaml up -d` を実行する。READMEにはソースからビルドする選択肢として `./start.sh` も記載されている。記載された手順の実用性・再現性は独立検証していない。

## 変更履歴

- 2026-12-13: 初回登録
