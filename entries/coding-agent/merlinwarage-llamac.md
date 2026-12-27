---
name: "LlamaC"
genre: "coding-agent"
url: "https://github.com/merlinwarage/LlamaC"
repo: "merlinwarage/LlamaC"
license: "MIT"
stars: 21
language: "C"
created: "2026-10-29"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 86
commit_cadence: "daily"
commits_90d: 100
size_kb: 7219
archived: false
flags: ["unverified"]
risk_notes: "確認に使えるREADME本文はQuick startの途中までです。Ollama以降の説明や、利用制限を含むライセンス本文は今回確認できていません。README記載の機能・手順は独立検証済みではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131737173225299977"]
fetched_at: "2026-12-27T09:37:42.150588+00:00"
---

# LlamaC

## 出来ること

- READMEでは、ローカルモデルやOpenAI互換API等と接続するWindows向けチャットアプリとして紹介されています。モデルによるファイルの読み書き・作成やコマンド実行、MCPサーバーとAgent Skillsの利用などが記載されています。これらはREADMEの説明であり、独立した動作確認はしていません。

## 目的・背景

- 小型のローカルモデルでの日常利用を想定した、C製のポータブルなチャットアプリとして説明されています。

## 依存関係

- READMEは依存関係なしと記載しています。llama.cppの`llama-server`、Ollama、Strata、またはOpenAI互換APIに接続できます。接続先や機能による条件の全容は、確認できたREADME抜粋だけでは分かりません。

## 実行条件

- README記載の対応環境はWindows 10/11です。配布物はインストーラー不要の単一`.exe`と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1. Releasesページから最新版をダウンロードして展開する。2. `llama-server -m model.gguf --port 8080 --jinja`でサーバーを起動する。3. `llamac.exe`を起動し、Settingsでサーバーアドレスを設定する。4. ウィンドウ上部でモデルを選んでチャットを始める。

## 変更履歴

- 2026-12-27: 初回登録
