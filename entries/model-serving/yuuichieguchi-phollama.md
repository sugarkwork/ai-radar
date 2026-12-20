---
name: "Phollama"
genre: "model-serving"
url: "https://github.com/yuuichieguchi/Phollama"
flags: ["unverified"]
risk_notes: "32 GB M1 Proでの速度・スワップ量は作者の報告。外部ストレージ構成やモデル形式による性能差は未確認。"
repo: "yuuichieguchi/Phollama"
stars: 40
forks: 2
open_issues: 0
size_kb: 28982
language: "C++"
created: "2026-12-06"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134770496214536339"]
fetched_at: "2026-12-20T23:34:12.955497+00:00"
---

# Phollama

## 出来ること

- C++20の単一実行ファイルでローカルLLMを実行する。ブラウザ・端末でのチャット、OpenAI・Anthropic互換API、モデル管理、永続KVキャッシュを提供する。対応形式はGGUF、対応SafeTensors、Ollama manifest、PHOTON形式。

## 目的・背景

- メモリ制約のある環境でMoEモデルや長いプロンプトを扱うための推論サーバー。作者は32 GB M1 Pro、外部USB HDD、ローカルNVMeキャッシュで475.3 GiBのDeepSeekモデルを平均2.90 tok/s、ゼロスワップで実行したと報告している。

## 依存関係

- Apple Silicon標準ビルドはMetalとAccelerateを使用する。Linux x86-64のCUDA 12配布版はCUDA Toolkit不要とされる。モデルのダウンロードにはネットワーク接続とlibcurl対応ビルドが必要。

## 実行条件

- macOS Apple Silicon、Linux x86-64、Windows x86-64の導入方法をREADMEに掲載。DeepSeekのSafeTensors例は約475.3 GiB、分割GGUF例は約280 GiBのストレージを使用する。外部ストレージのマウント先をPHOLLAMA_MODELSで指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS・LinuxではREADME記載のinstall.sh、Windowsではinstall.ps1を使用する。既存モデルなら `Phollama serve /path/to/model.gguf --port 11435`。モデルがなければ `Phollama pull qwen2.5-coder:0.5b` の後に `Phollama serve --port 11435`。DeepSeekの実験例では `Phollama pull deepseek-v4.1-flash` の後に `Phollama serve "$PHOLLAMA_MODELS"/DeepSeek-V4.1-Flash-1214 --tui`。

## 変更履歴

- 2026-12-20: 初回登録
