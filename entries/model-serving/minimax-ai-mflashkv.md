---
name: "MFlashKV"
genre: "model-serving"
url: "https://github.com/MiniMax-AI/MFlashKV"
repo: "MiniMax-AI/MFlashKV"
license: "MIT"
stars: 2173
language: "C++"
created: "2026-12-05"
updated: "2026-12-06"
forks: 178
open_issues: 4
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 2097
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ItsmeAjayKV/status/2129789864501776800"]
fetched_at: "2026-12-08T13:40:18.277537+00:00"
---

# MFlashKV

## 出来ること

- アクセラレータカーネルからNVMe SSD上の4 KiBブロックを読み書きするライブラリです。CUDAではGPU warpがDOCA GPUNetIO経由でRoCEv2 RCキューペアを駆動し、Ascend 950 AIVではUDMAキューを使います。アプリケーションがペイロードメモリを管理し、リクエストごとにリンクを選択します。

## 目的・背景

- READMEによると、I/OリンクごとにNVMe I/Oキューペアを所有し、ネイティブストリーム上で要求を2段階に分けて投入します。アクセラレータがsubmit時に最初の波を発行し、finish時にバッチを完了させます。投稿にあるM4のKVキャッシュ方式や性能比較は、このREADMEでは確認できません。

## 依存関係

- CUDAはLinux x86-64、Hopper以降のGPU、DOCA GPUNetIO verbs対応RoCEv2 NIC、C++17、CUDA Toolkit、DOCA 3.4、libibverbsおよびlibmlx5開発ファイル、GPUバッファ登録用GPUDirect RDMA peer-memory対応が必要です。AscendはLinux AArch64、Ascend 950 AIV、UDMA、CANNとBisheng、対応するACLSHMEMのソースとライブラリ、HCCPヘッダー、libRA、liburmaが必要です。SSDターゲットには実行中カーネルに対応したビルドツリーと、verbs用OFEDまたはURMA用UBCOREが必要です。

## 実行条件

- README記載のCUDAビルド例は `make -j cuda DEPTH=256` です。SSDホスト側では対象コントローラーのファイルシステムをアンマウントし、swapを無効にしてI/Oを停止してから、ネイティブNVMeドライバーを解除してターゲットモジュールに渡す必要があります。モジュールはコントローラーを排他的に制御し、解除中は対象namespaceへのブロックデバイスアクセスができません。書き込み例はファイルシステムを介さずnamespace 1の指定ブロックを上書きするため、READMEは内容を上書きできる専用のオフラインSSDでの実行を指示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDAの例では、まず `make -j cuda DEPTH=256` でビルドします。SSDホストで `make target TRANSPORT=verbs` を実行し、README記載の条件を満たした対象コントローラーにターゲットをロードして `target/target_ctl prepare 0 1 "$RUN_DIRECTORY/target.bin"` で接続情報を用意します。イニシエーターから読み取りを行う場合は `build/cuda/sm_90/d256/read "$RUN_DIRECTORY" "$GPU" "$HCA" "$GID_INDEX" "$BLOCK"` を実行し、生成されたpeerファイルをSSDホストへ渡して `target/target_ctl connect 0 1 "$RUN_DIRECTORY/peer.bin"` を実行します。書き込み例もありますが、指定ブロックを上書きするためREADMEの注意事項に従ってください。

## 変更履歴

- 2026-12-08: 初回登録
