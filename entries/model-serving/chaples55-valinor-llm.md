---
name: "Valinor"
genre: "model-serving"
url: "https://github.com/chaples55/valinor-llm"
repo: "chaples55/valinor-llm"
flags: ["unverified"]
risk_notes: "READMEに記載された性能値や動作確認結果は作者側の報告であり、独立した再現確認はしていません。"
stars: 10
forks: 1
open_issues: 1
size_kb: 312326
language: "C++"
created: "2026-11-23"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134801973928919237"]
fetched_at: "2026-12-21T01:44:11.917238+00:00"
---

# Valinor

## 出来ること

- READMEでは、AMD GPU向けのllama.cpp派生サーバーとして、単一GPUおよび2 GPU Tensor Parallel推論、Autopilotによるハードウェア・モデル設定、DFlash2／DSpine／DSpine2の投機的デコード、RAM会話キャッシュなどを追加すると説明しています。機能や効果の説明はREADMEの記載に基づきます。

## 目的・背景

- READMEによると、Valinorはfreriadoc/Avalonおよびllama.cppのforkで、主にRX 7900 XT／7900 XTXなどのAMD GPUでの推論を対象にしています。

## 依存関係

- Linuxの手順ではROCm、CMake、amdclang／amdclang++、HIPコンパイラーを使用します。Windowsの手順ではVisual Studio Native Tools、ROCm／HIP SDKまたはTheRock ROCm Python wheels、Ninjaを挙げています。

## 実行条件

- README記載の主なLinux対象はAMD RDNA3（gfx1100、RX 7900 XT／XTX）で、ROCm 10.2または7.2を挙げています。Windowsの手順はWindows 11、RX 9070 XT（gfx1201）、ROCm 10.2を例示しています。別のGPUや環境での動作はREADMEの条件を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではROCmを展開してROCM_PATHを設定し、`git clone https://github.com/chaples55/valinor-llm` の後、README記載のCMakeコマンドで `GGML_HIP=ON`、GPUターゲット、ROCmのコンパイラーを指定して `llama-server` をビルドします。起動例は `./build/bin/llama-server -m /path/to/model.gguf` です。READMEには `--valinor-auto-dry-run` による設定確認例もあります。

## 変更履歴

- 2026-12-21: 初回登録
