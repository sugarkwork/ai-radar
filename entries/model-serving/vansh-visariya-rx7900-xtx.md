---
name: "llama.cpp for AMD RDNA3 (RX 7900 XTX)"
genre: "model-serving"
url: "https://github.com/vansh-visariya/rx7900-xtx"
repo: "vansh-visariya/rx7900-xtx"
license: "MIT"
stars: 17
language: "C++"
created: "2026-10-08"
updated: "2026-11-02"
forks: 2
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 65
size_kb: 40642
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークと機能説明はリポジトリ作者による報告で、独立実測ではない。READMEではRX 7900 XTX以外のRDNA3カードは未テストとされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123960850134311237"]
fetched_at: "2026-12-26T07:55:36.969630+00:00"
---

# llama.cpp for AMD RDNA3 (RX 7900 XTX)

## 出来ること

- READMEによると、RX 7000（RDNA3）GPUのVulkanバックエンド向けに調整したllama.cppフォーク。長文脈推論や投機的デコードを対象に、Vulkanカーネル、計算グラフ、デコード処理を変更している。作者はRX 7900 XTXとQwen3.8-27Bで最大220Kトークンのコンテキストや、上流版との速度比較を報告している。これらは作者の測定結果であり、独立実測ではない。

## 目的・背景

- READMEでは、長文脈でのエージェント型コーディングなどを想定用途として挙げている。作者は、同じモデルとドラフトを使った上流版では約60Kトークンを超えるとDFlash2がGPUハングする一方、このフォークでは発生しなかったと報告している。

## 依存関係

- Vulkan SDK、またはVulkanヘッダー・glslc・spirv-headersを含むディストリビューション環境と、VK_KHR_cooperative_matrixを公開するMesa RADVドライバーが必要とREADMEに記載。開発環境はMesa 26.0。

## 実行条件

- README記載の主な測定・実行対象はRX 7900 XTX（24 GB、gfx1100）とRADV。Qwen3.8-27Bの長文脈例では、モデルとDFlash2ドラフトのGGUFファイルを指定してllama-serverを起動する。RX 7900 XT/GRE、7800 XT、7700 XT、7600はカーネルが動作する見込みと作者は述べるが、未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、リポジトリをcloneし、`spec-90`ブランチをcheckoutして、`cmake -B build -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release`、`cmake --build build --config Release -j --target llama-server`の順にビルドする。続いて`build/bin/llama-server --list-devices`でVulkanデバイス名を確認し、README掲載の起動例でモデル、GPU、コンテキスト長、KVキャッシュ、投機的デコード等を設定する。

## 変更履歴

- 2026-12-26: 初回登録
