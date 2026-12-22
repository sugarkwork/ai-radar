---
name: "AmaFloat"
genre: "model-serving"
url: "https://github.com/AmaLS367/AmaFloat"
repo: "AmaLS367/AmaFloat"
license: "Apache-2.0"
language: "Rust"
stars: 58
created: "2026-12-06"
updated: "2026-12-21"
forks: 3
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12989
archived: false
flags: ["unverified"]
risk_notes: "README上のVRAM削減・速度・出力一致などの数値はプロジェクト側の報告で、ここでは独立に検証していない。対象モデルやバックエンドによって対応範囲と実行条件が異なる。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134972285421256931"]
fetched_at: "2026-12-22T02:04:44.954443+00:00"
---

# AmaFloat

## 出来ること

- READMEによると、BF16の重みを可逆圧縮し、推論時にGPUカーネル内で逐次復号するランタイム。LLMおよび拡散モデル向けで、CUDA、Vulkan、Metal、CPUのバックエンドを掲げる。

## 目的・背景

- BF16重みの指数に必要なビット数を使って格納サイズを減らし、量子化誤差なしでVRAM使用量を抑えることを目的としている、とREADMEは説明する。圧縮率、出力一致、速度の数値はプロジェクトの記載である。

## 依存関係

- PyPIのWindows x64およびLinux x86-64（glibc 2.39以降）向けVulkan wheelではRustコンパイラやCUDA Toolkitは不要とREADMEに記載。Vulkan GPUドライバとcurlが必要。その他のバックエンドやビルド方法の依存関係はREADME抜粋からは確認できない。

## 実行条件

- README記載のPyPI wheelはWindows x64、Linux x86-64（glibc 2.39以降）でVulkan 1.2を使用。NVIDIA CUDAバックエンドはsm_75以降。Metal 3はApple Silicon向けとして記載されているが、READMEは実機未実行と明記している。モデル対応はバックエンドごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Start: `pip install amafloat` を実行し、続けて `amafloat run HuggingFaceTB/SmolLM2-135M-Instruct` を実行する。初回のHub実行では、用意済み`.amaf`重みがあれば取得し、なければBF16 safetensorsをダウンロードしてローカルキャッシュへ圧縮すると説明されている。

## 変更履歴

- 2026-12-22: 初回登録
