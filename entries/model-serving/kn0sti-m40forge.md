---
name: "m40forge"
genre: "model-serving"
url: "https://github.com/kn0sti/m40forge"
repo: "kn0sti/m40forge"
license: "MIT"
stars: 2
language: "C++"
created: "2026-12-21"
updated: "2026-12-28"
forks: 0
open_issues: 1
commits_30d: 53
commit_cadence: "daily"
commits_90d: 100
size_kb: 44145
archived: false
flags: ["unverified"]
risk_notes: "速度・品質の数値はREADME作者による測定報告で、独立した実測は確認していない。測定条件はREADME記載の構成・設定に限られ、デコード測定はほぼ空のコンテキストで行われている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137369233541804344"]
fetched_at: "2026-12-28T12:27:01.388352+00:00"
---

# m40forge

## 出来ること

- Tesla M40 24 GBと、任意でGTX 1080 Tiを使い、Qwen3.6-35B-A3B系またはQwen4-35B-A3BをQ4_0量子化でローカル実行するためのllama.cpp派生プロジェクト。READMEはOpenAI互換APIサーバーの起動方法と、作者による速度測定値を掲載している。

## 目的・背景

- 2015年世代のTesla M40などでMoEモデルを動かすことを目的とし、上流llamaxwell-35のMaxwell向けカーネルを利用しつつ、サンプリング、2枚目のGPU、Qwen4向けカーネルなどを追加したとREADMEに記載。

## 依存関係

- README記載: Linux x86_64、NVIDIAドライバー580、CUDA 12.x、git、CMake 3.18以上、Python 3、CUDAに対応するgccが必要。テスト済み構成はCUDA 12.4とgcc 13。

## 実行条件

- READMEではTesla M40 24 GBが対象で、12 GB版では容量不足としている。GTX 1080 Ti併用も可能。モデルGGUFにはMTP層が必要で、Q4_0モデルの入手・量子化後にサーバーを起動する手順を掲載。M40は最大250 Wで強い送風が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに沿って、`git clone https://github.com/kn0sti/m40forge && cd m40forge`、`forge/scripts/build.sh`でビルド。MTP層を含むモデルを用意してREADME記載の`forge/scripts/quantize.sh`でQ4_0に量子化し、`forge/scripts/serve.sh qwen35moe --model <モデルパス>`またはQwen4用の`qwen4exp`で起動する。既定のAPI待受先は127.0.0.1:8080。

## 変更履歴

- 2026-12-28: 初回登録
