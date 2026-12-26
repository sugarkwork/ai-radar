---
name: "voicecom-jev"
genre: "other"
url: "https://github.com/MatthewRuizDiaz/voicecom-jev"
repo: "MatthewRuizDiaz/voicecom-jev"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-16"
updated: "2026-11-19"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 34
size_kb: 1189
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された速度・料金・判定精度などは作者の説明で、独立検証は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124133334456373652"]
fetched_at: "2026-12-26T14:10:50.847838+00:00"
---

# voicecom-jev

## 出来ること

- キーを押しながら話した音声をfaster-whisperでMac上で文字起こしし、Jevにコマンド選択・文の分割・危険度・フィラー判定などを問い合わせて、結果に応じてMacの操作を行う。複数コマンドの連続実行、ボタン名でのクリック、曖昧または危険な操作の確認画面、フィラー音声の無視に対応するとREADMEは説明している。

## 目的・背景

- 音声操作に必要なコマンド選択や文の分割、破壊的操作の判定をJevの型付き質問で行い、実際の操作は決定的なコードに任せる構成。リポジトリは作者による非公式の個人プロジェクトで、TypeSafe AIとの提携・承認・サポートはないとREADMEに記載されている。

## 依存関係

- README記載の導入手順ではPython、portaudio、requirements.txtの依存パッケージを使用する。音声認識はfaster-whisper、判定にはTypeSafeのJevモデルとAPIキーが必要。

## 実行条件

- READMEによるとmacOS（Apple SiliconまたはIntel）、Python 3.10以降、TypeSafe APIキーが必要。マイク、Input Monitoring、AccessibilityのmacOS権限を実行元アプリに付与する。Homebrewを使う導入例はPython 3.12とportaudioをインストールする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`brew install python@3.12 portaudio` の後にリポジトリをcloneし、Python 3.12の仮想環境を作成して `requirements.txt` をインストールする。`.env.example` を `.env` にコピーしてAPIキーを設定し、実行元アプリから `.venv/bin/python -m voicecom --check` を実行して必要なmacOS権限を確認する。

## 変更履歴

- 2026-12-26: 初回登録
