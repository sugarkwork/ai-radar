---
name: "Gove Mac Skill"
genre: "tts-audio"
url: "https://github.com/Omnitopia/gove-mac-tts"
repo: "Omnitopia/gove-mac-tts"
license: "MIT"
stars: 0
language: "Shell"
created: "2026-11-18"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 111
archived: false
flags: ["unverified"]
risk_notes: "READMEはクリーンなApple Silicon Macでの実行成功を述べているが、ここでは実機で独立検証していない。音声モデルとGPT-SoVITSには各上流のライセンスが適用される。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/FoliaMadleaf/status/2123312328045420658"]
fetched_at: "2026-12-24T20:34:32.593799+00:00"
---

# Gove Mac Skill

## 出来ること

- READMEによると、AIエージェント向けSkillがGoveの音声モデルをApple Silicon Mac上でローカル合成する環境を構築し、WAVの試音を行う。中国語・英語・日本語・広東語の台詞を指定でき、音声ファイルが空でないことと無音でないことを確認すると説明されている。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、Goveの音声をローカルで利用できるようにする目的を掲げ、macOSでGPT-SoVITSを手作業で設定する際のリンク切れや依存関係エラーを避けるため、セットアップ手順をSkillにまとめたと説明している。

## 依存関係

- READMEに記載された構成はGPT-SoVITS v2ProPlus、Goveの音声モデルと参照音声、Miniforge、Python 3.11。READMEはGradio、FastAPI、Starlette、resampyの互換性に対応するバージョン固定も説明している。モデル重みとGPT-SoVITSは各上流のライセンスに従う。

## 実行条件

- README記載の対象はApple Silicon Mac（M1以降）とネイティブarm64ターミナル。新規セットアップには約20 GBの空き容量と約7 GBのダウンロード量を見込む。READMEは独立したMiniforgeとPython 3.11環境を使い、システムPythonを変更しないと説明している。

対応言語: READMEはカスタム台詞の合成言語として普通話（Mandarin）、英語、日本語、広東語を挙げている。対応範囲の詳細条件はREADMEに記載されていない。（出典: https://github.com/Omnitopia/gove-mac-tts）
日本語対応: READMEは日本語のカスタム台詞に対応すると記載し、日本語の試聴例も掲載している。対応範囲の独立検証はしていない。（出典: https://github.com/Omnitopia/gove-mac-tts）

## 最短手順

- READMEの案内に従い、提示されたインストール用プロンプトをAIエージェントに渡してリポジトリのSkillを導入し、Goveをセットアップしてテスト音声を生成する。READMEは詳細な実行指示をSKILL.mdに案内しているが、その内容は今回の取得資料に含まれていない。

## 変更履歴

- 2026-12-24: 初回登録
