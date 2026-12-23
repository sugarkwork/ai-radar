---
name: "Mistral-5-Nano-95B-A7B-Unbound-NInfer"
genre: "model-serving"
url: "https://huggingface.co/schlambo/Mistral-5-Nano-95B-A7B-Unbound-NInfer"
model: "schlambo/Mistral-5-Nano-95B-A7B-Unbound-NInfer"
license: "other"
downloads: 95
likes: 2
created: "2026-12-22"
updated: "2026-12-22"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2135715554350514583"]
fetched_at: "2026-12-23T22:05:51Z"
---

# Mistral-5-Nano-95B-A7B-Unbound-NInfer

## 出来ること

- nokeepのUnboundチェックポイントをNInfer v4形式に変換した配布物。NInferでローカル推論サーバーを起動し、OpenAI互換の /v1 エンドポイントからテキスト生成に利用できると配布元は説明している。配布者はRTX 3090 24 GB・RAM 32 GBで、コンテキスト上限262,144を設定した起動とテキスト応答を確認したと報告。全長での検索性能や生成速度は未測定で、Preview版のベンチマーク値は本配布物に適用できない。

## 目的・背景

- 元のUnbound重みを再学習せず、MXFP4のエキスパート重みをNInfer向けに再配置したもの。RTX 3090と32 GBのシステムRAMを想定し、GPUと固定ホストメモリにエキスパートを配置する。関連エンジンREADMEではFXSによる配置とPAL1によるスケール圧縮を説明している。

## 収録ファイル

- Mistral-5-Nano-95B-A7B-Unbound-MXFP4-ninferall-v4.ninfer（62,048,771,328 bytes、約57.8 GiB）。モデルカード記載のSHA-256は 921f87e31f72d734dd719bda947467079b28edc9813cd43c98148ccc1908db03。照合用SHA256SUMS.txt、LICENSE.md、NOTICEも取得手順に含まれる。重みはMistral 5 Ecosystem Open-Weight License。再配布時はLICENSEとNOTICEを確認する。Model as a Service事業や関連会社を含む連続12か月の売上が10億米ドルを超える場合には、例外規定を除き別途商用ライセンスが必要。エンジンのApache-2.0は重みには適用されない。

## 実行条件

- NInfer v4対応エンジンが必要。配布元が案内するフォークのREADMEにLinux向けCMake/Ninja、CUDA 13.3、sm_86ビルド手順がある。推奨構成はRTX 3090 24 GB、RAM 32 GB、NVMe SSD。固定ホストメモリ確保にはLinuxのmemlock設定を確認する。CUDA 12/13のライブラリ混在に関する注意がREADMEにある。TransformersやGGUF用の重みファイルではない。MTPは配布元の確認構成では無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 関連エンジンのREADMEに従ってビルドする。モデルカード記載の取得・検証手順は以下。
```sh
hf download schlambo/Mistral-5-Nano-95B-A7B-Unbound-NInfer Mistral-5-Nano-95B-A7B-Unbound-MXFP4-ninferall-v4.ninfer SHA256SUMS.txt --local-dir .
sha256sum -c SHA256SUMS.txt
```
検証が成功したら、ビルド済み実行ファイルのある環境で起動する。
```sh
export NINFER_NO_FUSED_NARROW=1
./build-sm86/apps/ninfer-serve ./Mistral-5-Nano-95B-A7B-Unbound-MXFP4-ninferall-v4.ninfer --model-id Mistral-5-Nano-95B-A7B-Unbound --max-concurrency 1 --host 127.0.0.1 --port 8080 --expert-residency host --expert-host-mib 26500 --host-cache-mib 512 --expert-fxs --expert-pal1 --dense-bits mixed --lm-head-q6 --expert-cache-adaptive --structured-output --max-context 262144
```
接続先は http://127.0.0.1:8080/v1 。32 GB環境では他のモデルサーバーを停止するよう配布元は案内している。

## 変更履歴

- 2026-12-23: 初回登録
