---
name: "LLMPSP"
genre: "model-serving"
url: "https://github.com/thatblend/LLMPSP"
flags: ["unverified"]
risk_notes: "生成速度やメモリ使用量は作者の報告。実機での再現性は未確認。コードはMIT、モデル重みは別のFalcon LLM Licenseが適用されるとREADMEに明記されている。"
repo: "thatblend/LLMPSP"
stars: 28
forks: 3
open_issues: 0
size_kb: 1049
language: "C"
created: "2026-08-27"
updated: "2026-11-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123387319902196093"]
fetched_at: "2026-12-25T03:08:56.334205+00:00"
---

# LLMPSP

## 出来ること

- PSPのCPU上でFalcon-H1-Tiny-90M-Instructの4bit量子化版を実行する。作者によれば推論は端末内で完結し、会話、質問応答、詩や短編の生成に対応する。作者報告ではCPUオーバークロック時に約2トークン/秒。READMEのプログラム生成例には動作しなかった旨の注記がある。

## 目的・背景

- 携帯ゲーム機の限られたRAMでLLM推論を実行する実装。作者は独自のFHQ4形式、int8のKVキャッシュ、Mambaのfloat16再帰状態を使用し、49 MBのモデルを既定の384トークンのコンテキストでRAMに保持できると説明している。

## 依存関係

- PSP用EBOOTのビルドにはpspdevツールチェーンが必要。モデル変換にはPython 3.10以降とNumPyを使用する。作者によればPyTorchは不要。推論コアはPSP非依存のC99で、デスクトップ向けCLIもビルドできる。

## 実行条件

- PSP-2000、PSP-3000、Street、GOのいずれかとCFWが必要。READMEでは32 MB RAMのPSP-1000は非対応とされる。設定ファイルllmpsp_config.cfgでキャッシュサイズ、コンテキスト長、温度、応答長上限、CPUクロック、キーボード配列を変更できる。作者によれば最大1024トークンのコンテキストではRAMに収まらない重みをメモリースティックから読み込み、速度が低下する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リリースZIPを展開する。
2. LLMPSPフォルダー全体をメモリースティックのms0:/PSP/GAME/にコピーする。
3. PSPのGame → Memory StickからLLMPSPを起動する。
自分でビルドする場合はREADMEに従い、python -m pip install -r requirements.txt、python tools/convert_falcon_h1.py --downloadを実行し、pspdev環境でmake && make packageを実行する。

## 変更履歴

- 2026-12-25: 初回登録
