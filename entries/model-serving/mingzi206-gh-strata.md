---
name: "Strata gfx1100 / RDNA3 最適化Fork"
genre: "model-serving"
url: "https://github.com/mingzi206-gh/Strata"
repo: "mingzi206-gh/Strata"
license: "MIT"
stars: 1
language: "C++"
created: "2026-12-06"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 175389
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mingzi206/status/2129989229791129868"]
fetched_at: "2027-01-02T09:31:37.009883+00:00"
---

# Strata gfx1100 / RDNA3 最適化Fork

## 出来ること

- READMEでは、AMD Radeon gfx1100（RDNA3 / ROCm 7.2）とQwen4-35B-A3B向けのHIPカーネルおよび投機デコード最適化を説明している。INT8 DFlash2草稿器、Prompt内の5/6-gram突発草稿、GPU Top-64サンプリング検証、複数リクエスト向けBatched MTPなどを挙げる。README掲載の速度・一致性の数値はFork作者の報告で、独立した実測結果ではない。

## 目的・背景

- READMEによると、このForkは上流Niko1221/Strata v0.2.28を基に、gfx1100とQwen4-35B-A3B向けに底層HIPカーネルと投機デコードを改修したもの。

## 依存関係

- READMEに記載された構成では、AMD gfx1100、ROCm 7.2、Qwen4-35B-A3Bを対象とする。DFlash2のmodel.safetensorsを読み込む手順が示されている。READMEはこの最適化経路についてPython依存なしと説明している。

## 実行条件

- READMEの対象ハードウェア・構成はAMD Radeon gfx1100（RDNA3 / ROCm 7.2）とQwen4-35B-A3B。クラウドgfx1100での作者報告値はあるが、独立した実機確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の起動例：
```bash
STRATA_Q4_GRAPH=1 STRATA_Q4_PF_I8=1 STRATA_Q4_PF_GDN_TC=1 \
./strata-q4-lite --model /path/to/model.strata \
  --mtp /path/to/mtp.strata --dflash2 /path/to/dflash2/model.safetensors \
  --serve --parallel 8 --ple-io ram
```
モデル、MTP、DFlash2の各ファイルパスは環境に合わせて指定する。

## 変更履歴

- 2027-01-02: 初回登録
