---
name: "CrossTL"
genre: "other"
url: "https://github.com/CrossGL/crosstl"
repo: "CrossGL/crosstl"
license: "Apache-2.0"
stars: 2606
forks: 202
open_issues: 184
size_kb: 197200
language: "Python"
created: "2024-05-02"
updated: "2027-01-02"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139223432894316716"]
fetched_at: "2027-01-02T12:26:13.229334+00:00"
---

# CrossTL

## 出来ること

- GPUシェーダーとコンピュートカーネルを、GLSL、HLSL、Metal、SPIR-V、WGSL、CUDA、HIP、OpenCL C、Slang、Rust、Mojoなどの間で変換する。CrossGLという中間言語を経由し、CrossGL自体を入力として書くこともできる。READMEは、機能ごとの測定値は個別機能を対象とし、実際のシェーダーでは複数機能の組み合わせにより成績が下がり得ると説明している。変換後のコードは出荷前に検証・テストするよう案内されている。

## 目的・背景

- 言語ごとのフロントエンドと出力コード生成器をCrossGL中間表現でつなぎ、言語ペアごとに個別の変換器を作らずに済む構成。

## 依存関係

- 変換にはPython 3.11以降が必要で、変換自体に追加ツールは不要。生成コードを検証するには対象言語のコンパイラーまたはバリデーターが別途必要。

## 実行条件

- READMEにはPython 3.11以降と記載。CUDA、HIP、Mojoの出力は対応コンパイラーで確認対象とされているが、READMEの対応表ではCI実行対象外。対象別の検証条件はREADMEのCoverage説明を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install crosstl` で導入する。例としてCrossGL形式のカーネルを `saxpy.cgl` に保存し、`crosstl saxpy.cgl -o saxpy.metal` または `crosstl saxpy.cgl -o saxpy.hlsl` で変換する。出力拡張子からターゲットを選ぶほか、`--backend` も指定できる。

## 変更履歴

- 2027-01-02: 初回登録
