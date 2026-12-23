---
name: "Skyfall"
genre: "coding-agent"
url: "https://github.com/PycKamil/skyfall"
repo: "PycKamil/skyfall"
license: "MIT"
stars: 1566
language: "Swift"
created: "2026-12-19"
updated: "2026-12-23"
forks: 96
open_issues: 32
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22943
archived: false
flags: ["unverified"]
risk_notes: "READMEではalphaソフトウェアとされ、LiteRT-LMのnightly buildとApple Core AI supportを使用すると説明されています。誤操作や破壊的変更の可能性も記載されています。ここでは実機での動作や再現性を確認していません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Ryrenz/status/2135762393573548142"]
fetched_at: "2026-12-23T19:34:00.649696+00:00"
---

# Skyfall

## 出来ること

- macOSのメニューバーからテキストまたは音声で依頼し、画面を読み取って操作を計画するコンピューター操作エージェントです。操作前に確認を求め、画面を再確認しながら次の手順を計画するとREADMEは説明しています。推論は端末内で実行し、ホスト型モデルAPIを使わない設計とされています。

## 目的・背景

- 画面、プロンプト、文字起こし、操作ログをMac内にとどめ、利用者の確認を経てアプリを操作することを設計目標にしています。READMEは、Skyfallが許可されたアプリで実際にクリックや入力を行うため、失って困る操作には「Just Show Me」を選ぶよう案内しています。

## 依存関係

- 計画と画面理解にはGemma 4 E2B SkyfallとLiteRT-LM、音声入力にはParakeet TDTとSilero VAD、またはApple SpeechAnalyzerを使うとREADMEにあります。音声モデルは任意です。LiteRT-LMとApple Core AIのnightly buildに依存します。

## 実行条件

- README記載の配布対象はApple silicon搭載Mac、macOS 27以降です。初回セットアップで約3.2 GBのGemmaモデルをダウンロードし、任意の音声モデルは約500 MBです。AccessibilityとScreen Recordingの許可が必要で、マイク許可は音声入力を使う場合に任意です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、GitHub ReleasesからmacOS版を入手して起動します。オンボーディングでGemma 4 E2Bモデルをダウンロードし、必要ならParakeet音声モデルを選択します。初回デバイスコンパイルを待ち、求められたAccessibilityとScreen Recordingの許可を設定した後、画面上で依頼を試します。READMEは、モデルのダウンロード、チェックサム検証、権限設定、試用までの流れを記載しています。

## 変更履歴

- 2026-12-23: 初回登録
