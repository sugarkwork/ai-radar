---
name: "openset-llm"
genre: "model-serving"
url: "https://github.com/opensetlabs/openset-llm"
repo: "opensetlabs/openset-llm"
license: "MIT"
stars: 1981
language: "Python"
created: "2026-11-13"
updated: "2026-12-09"
forks: 310
open_issues: 38
commits_30d: 99
commit_cadence: "daily"
commits_90d: 100
size_kb: 7805
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・品質ベンチマークは作者側の測定結果で、独立検証は確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/twryunosuke/status/2136395526035681620"]
fetched_at: "2026-12-25T12:24:56.400549+00:00"
---

# openset-llm

## 出来ること

- CPUのみの環境でPrismMLのternary Bonsaiモデルを実行し、OpenAI互換APIとして提供する。READMEでは27B、9B、4B、2B、27B-2.5のモデルを案内しています。

## 目的・背景

- READMEは、GPUなし・8 GB以下のRAMでもLLM推論を行うことを目的として掲げています。速度や品質の数値はREADMEに記載された作者側の測定値です。

## 依存関係

- 事前ビルド済みエンジンを使う導入方法では、README記載の条件はx86-64 LinuxまたはWSL2、glibc 2.35以降、AVX-512またはAVX2対応CPUです。ソースからビルドする場合はgit、cmake、C++コンパイラが必要です。

## 実行条件

- READMEでは、既定の27Bモデルは約7.3 GBのダウンロードと8 GB RAM、9Bモデルは約4.7 GBのダウンロードと4 GB RAMが必要とされています。サーバーは認証機能を持たないため、READMEは127.0.0.1での利用を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`curl -fsSL https://raw.githubusercontent.com/opensetlabs/openset-llm/main/get.sh | bash` で既定の27Bモデルを導入し、`openset-llm` を実行します。9Bモデルを選ぶ場合は `OPENSET_LLM_MODEL=9b` を指定します。

## 変更履歴

- 2026-12-25: 初回登録
