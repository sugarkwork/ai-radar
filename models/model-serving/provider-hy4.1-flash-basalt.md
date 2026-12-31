---
name: "Hy4.1-flash-Basalt"
genre: "model-serving"
url: "https://huggingface.co/Provider/Hy4.1-flash-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "実行要件は構成により異なります。モデルカードは最小構成として約7 GiB VRAM、約80 GiBシステムRAM、NVMeを挙げ、BlackwellのNVFP4速度にはBlackwell FP4対応ハードウェアが必要としています。投稿の「RAM 96〜128GB推奨」「RTX 50シリーズ向け」は一律の要件としては確認できません。ページのライセンス表記は`tencent-hy-license`ですが、取得済みメタデータのlicense値は`other`で不一致があり、利用条件の確定にはライセンス本文の確認が必要です。"
model: "Provider/Hy4.1-flash-Basalt"
downloads: 24877
likes: 10
created: "2026-12-24"
updated: "2026-12-30"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138472680563376426"]
fetched_at: "2026-12-31T20:03:39Z"
---

# Hy4.1-flash-Basalt

## 出来ること

- Tencent Hy4.1-flashをNVFP4量子化したBasalt形式のモデルパックです。モデルカードによると、DFly2.1の投機的デコードを同梱し、Basalt v0.12.0以降で利用できます。配布者は220B総パラメータ、約12Bのトークンごとの有効パラメータと説明しています。

## 目的・背景

- モデルカードは、疎なMoE構成によりトークンごとの有効パラメータが総数より小さいこと、重みやEngramテーブルの配置、DFly2.1の投機的デコードを組み合わせて実行する構成を説明しています。性能値は配布者の記載です。

## 収録ファイル

- モデルカード記載のパックは`Hy4.1-flash-NVFP4.basalt`（147.86 GiB）。NVFP4のルーティング済みMoE専門家、Q8_0のdense projection等、NVMeからストリーム可能とされるEngramテーブル、任意ロードのvision projector、DFly2.1 drafterを含むとされています。

## 実行条件

- モデルカードは、最小構成としてdense層に約7 GiBのVRAM、ルーティング済み専門家に約80 GiBのシステムRAM、Engramテーブル用のNVMeストレージを記載しています。NVFP4のネイティブ速度にはBlackwell FP4対応ハードウェアが必要とされています。Basalt v0.12.0以降を推奨。モデルカードにはRTX 5070 Ti 16 GBとRTX PRO 6000 Blackwell 96 GBでの配布者ベンチマークもあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Basalt v0.12.0以降で、モデルカード記載の例は`basalt serve Hy4.1-flash-NVFP4.basalt --host 127.0.0.1 --port 8080`です。既定のコンテキスト設定は8K。長いコンテキストでは例として`--max-context 65536`を指定します。

## 変更履歴

- 2026-12-31: 初回登録
