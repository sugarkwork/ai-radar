---
name: "Earshot"
genre: "model-serving"
url: "https://github.com/rjwittams/earshot"
repo: "rjwittams/earshot"
license: "Apache-2.0"
stars: 28
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-17"
forks: 3
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8777
archived: false
flags: ["unverified"]
risk_notes: "READMEに対応する自然言語の明記はなく、日本語対応は不明。投稿にある速度・誤り率の数値は、添付READMEでは確認できないため掲載していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2130629280346312780"]
fetched_at: "2026-12-28T13:35:00.684404+00:00"
---

# Earshot

## 出来ること

- READMEによると、Cohere Transcribe 2 NanoをONNX Runtime Webでブラウザ実行し、音声を文字起こしする。WebGPUを使い、利用できない場合はWASMへフォールバックする構成。単語タイムスタンプ、話者ラベル、マイク・別タブ・ファイルからのライブ文字起こしも記載されている。これらはREADME上の説明で、独立した実機検証はしていない。

## 目的・背景

- READMEでは、音声データを端末上にとどめてブラウザ内で処理するプロジェクトとして説明されている。モデルファイルはHugging Faceから読み込む構成で、localhostやLANアドレスではローカルビルドを使用すると記載されている。

## 依存関係

- README記載の実行時依存はONNX Runtime Web（ページのimport map経由でCDNから読み込み）。開発時はnpmを使用する。モデル再構築手順にはuv、Pythonスクリプト、Hugging Faceからのモデル取得が含まれる。

## 実行条件

- README記載の基本手順は、npm install、npm run dev、別ターミナルで python3 scripts/serve.py 8790 app を実行してページを配信する。LANテストではHTTPS配信を案内し、WebGPU・マイク・ストレージにはsecure contextが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した後、READMEのRunに従い npm install を実行し、npm run dev でTypeScriptをコンパイルする。別ターミナルで python3 scripts/serve.py 8790 app を起動し、配信されたページを開く。モデル再構築はREADMEに別途、uv syncから始まる詳細手順が掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
