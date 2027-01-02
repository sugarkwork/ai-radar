---
name: "llama-hkv"
genre: "model-serving"
url: "https://github.com/Skimmer-B-5/llama-hkv"
repo: "Skimmer-B-5/llama-hkv"
license: "MIT"
stars: 5
language: "C++"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1052
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークと動作結果はREADME記載の作者側の報告で、独立確認は未実施。README添付内容はベンチマーク表の途中で終わっている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139233475735777384"]
fetched_at: "2027-01-02T10:13:30.534467+00:00"
---

# llama-hkv

## 出来ること

- llama.cppにHorizonKV方式のKVキャッシュページングを統合し、古いKVブロックをNVMeまたはホストRAM側に置き、取得したブロックをVRAMへ戻す構成を説明している。READMEは4GB VRAM／8GB RAMで128K〜256Kコンテキストを実行できると主張している。

## 目的・背景

- 長いコンテキストでKVキャッシュがVRAMを圧迫する課題に対し、KVキャッシュの一部をNVMeまたはRAMへ退避する設計。READMEではstock llama.cppのFlash AttentionとQ8_0 KV量子化を使い、カスタムGPUシェーダーを使わない構成としている。

## 依存関係

- README記載のWindows x64 Vulkan配布物にはllama-server.exe、llama-cli.exe、llama_hkv_rs.dllと必要なランタイムDLLが含まれる。Rustエンジン利用時はLLAMA_HKV_ENGINE=rustを設定する。

## 実行条件

- READMEのベンチマーク環境はWindows 11 x64、GTX 1650 Ti（4GB VRAM、Vulkan）、ホストRAM 8GB。掲載された起動例はWindows PowerShell向けで、GGUFモデルを指定し、-fa on、Q8_0 KV量子化、--hkvなどのオプションを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、GitHub ReleasesからWindows x64 Vulkan用ZIPを取得・展開し、GGUFモデルを対応するlauncherへドラッグ＆ドロップする方法。PowerShellではLLAMA_HKV_ENGINE=rustを設定し、llama-server.exeにモデル、コンテキスト長、-ctk q8_0、-ctv q8_0、-fa on、--hkvと各ページング設定を指定して起動する。

## 変更履歴

- 2027-01-02: 初回登録
