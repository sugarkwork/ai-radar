---
name: "ComfyUI Nemotron Image：WindowsでのCUDA illegal memory accessと修正案"
genre: "article"
url: "https://github.com/PedroMarinhoDev/ComfyUI-Nemotron-Image/issues/1"
published: "2026-11-26"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/KazariKokonoe/status/2125966789700116691"]
fetched_at: "2026-12-31T08:53:56.645948+00:00"
---

# ComfyUI Nemotron Image：WindowsでのCUDA illegal memory accessと修正案

## テーマ

- ComfyUI-Nemotron-Image の `engine=auto` がWindowsで `CUDA error: an illegal memory access was encountered` により失敗する事例と、カーネル起動時のCPUテンソル引数の扱いを変更するパッチ。

## 著者の主張

- Issue投稿者は、対象GPUで `cudaDevAttrCanUseHostPointerForRegisteredMem` が0となり、登録済みホストメモリについてホスト側ポインタをカーネルに渡すのが原因だと説明しています。`kernels.py` の `_launch` でCPUテンソルを `cuMemHostGetDevicePointer_v2` によりGPU側アドレスへ変換する変更を提示し、自身の環境（Windows 11、RTX PRO 6000 Blackwell、torch 2.11.0+cu130、Python 3.13、記載されたノードコミット）では1024×1024の生成が約17秒、同一seedで同じピクセルになったと報告しています。

## 裏取り・注意点

- Issue本文に環境、原因の説明、差分、投稿者による結果報告がまとまっています。別のコメント投稿者もRTX 5090・Windows 11の環境で同様の障害と修正後の動作を報告していますが、いずれも投稿者の報告で、独立した再現試験ではありません。Issue本文ではLinuxとマルチGPU環境は未テストと明記されています。リポジトリREADMEの速度表は別の測定環境・条件を記載しており、このIssueの17秒を独立に裏付けるものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料： [GitHub Issue #1](https://github.com/PedroMarinhoDev/ComfyUI-Nemotron-Image/issues/1)。対象リポジトリのREADME： [ComfyUI-Nemotron-Image README](https://github.com/PedroMarinhoDev/ComfyUI-Nemotron-Image)。

## 変更履歴

- 2026-12-31: 初回登録
