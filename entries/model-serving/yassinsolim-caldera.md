---
name: "Caldera"
genre: "model-serving"
url: "https://github.com/yassinsolim/caldera"
repo: "yassinsolim/caldera"
stars: 36
forks: 3
open_issues: 8
size_kb: 13432
language: "C++"
created: "2026-12-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2134107023931527663"]
fetched_at: "2026-12-22T14:50:26.424798+00:00"
---

# Caldera

## 出来ること

- READMEによると、AMD ROCm/HIPでLLMを推論し、OpenAI互換APIと内蔵WebチャットUIを提供する。画像・動画入力に対応し、HIPでの動画フレームデコードにはCPU側のFFmpegを使う。性能表は作者による測定報告。

## 目的・背景

- Basaltのfork。RDNA 2、3、3.5、4向けのHIP/WMMAカーネルと量子化モデルパックを利用する。

## 依存関係

- LinuxでのビルドにはCMake 3.30以上、Ninja、hipcub/rocprimヘッダーが必要。自動GPU検出にはrocminfoを使用。Windows手順はAMD HIP SDKを使用する。

## 実行条件

- LinuxはROCm 6.3+/7.x/Core SDK 10.x、WindowsはAMD HIP SDK向けの手順を掲載。GPUとモデルパックに応じてVRAM・RAM要件が異なる。READMEではQwen4-35B-A3BのSTQ-3.000bpw-16GBを16 GB VRAM向けとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでは以下を実行する。
```sh
git clone https://github.com/yassinsolim/caldera.git
cd caldera
./scripts/install.sh
```
対応する.basaltモデルを用意して起動する。
```sh
./build/bin/basalt serve models/Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt --port 8080
```

## 変更履歴

- 2026-12-22: 初回登録
