---
name: "NeuTTS for Home Assistant"
genre: "tts-audio"
url: "https://github.com/al-faheem/ha-neutts"
repo: "al-faheem/ha-neutts"
license: "MIT"
stars: 3
language: "Python"
created: "2026-12-28"
updated: "2026-12-29"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 60
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138096746190262437"]
fetched_at: "2026-12-30T17:08:35.756711+00:00"
---

# NeuTTS for Home Assistant

## 出来ること

- Home Assistant Assist向けに、NeuTTS Mini 1をWyomingサーバーとして動かすローカル音声合成アドオン。READMEはストリーミング再生、テキスト表記どおりの数字・日付等の読み上げ、録音からの音声作成機能を説明している。これらはREADMEの説明であり、独立した実測結果ではない。

## 目的・背景

- 自宅のマシン上で音声を合成し、クラウドサービスを使わずにHome Assistant Assistへ接続するための非公式プロジェクト。

## 依存関係

- Home Assistantのアドオン機能が必要。アドオンのインストール時に音声エンジンをコンパイルし、初回起動時にモデルをダウンロードする。モデル利用規約への同意と、読み取り権限を持つHugging Faceトークンが必要。

## 実行条件

- README記載の要件は、アドオン対応のHome Assistant環境と、AVX2対応の64-bit Intel/AMD（amd64）、または実験的な64-bit ARM（aarch64）。ARMはエミュレーションでのみテスト済みとされ、実機では未テスト。READMEはIntel N100での音声開始時間を約0.2秒と記載しているが、これは作者の説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをHome Assistantのアドオンストアに追加し、NeuTTSをインストールする。Hugging Faceでモデル規約に同意して読み取りトークンを作成し、アドオンのhf_token設定に入力して起動。検出されたNeuTTSをデバイス・サービスに追加し、音声アシスタントのText-to-speechにneuttsを選ぶ。

## 変更履歴

- 2026-12-30: 初回登録
