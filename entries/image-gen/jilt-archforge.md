---
name: "Arch Forge"
genre: "image-gen"
url: "https://github.com/jilt/ArchForge"
repo: "jilt/ArchForge"
license: "GPL-2.0"
stars: 10
language: "Python"
created: "2026-10-08"
updated: "2026-12-26"
forks: 3
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 70
size_kb: 97948
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス表示はGPL-2.0だが、READMEのWhy Local欄は「Free (MIT)」と記載している。どちらが適用されるか確定できない。 READMEの「MIT」とGitHub APIの「GPL-2.0」が食い違うため、ライセンスを確定できない。速度比較は開発者による各構成1回の測定で、処理条件が異なり、同一画質・同一設定での比較ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2132440674393850310"]
fetched_at: "2026-12-26T17:37:01.784335+00:00"
---

# Arch Forge

## 出来ること

- ComfyUI内で建築・SF系画像を補完して拡大するローカル用カスタムノード。入力はドローイング、クレイレンダー、ビューポート画像、コンセプト画像など。READMEはSDXLとMOSSの2エンジン、深度・エッジ等による構造ガイド、任意のSSAO・シャープ処理・遠近補正、最後の超解像を説明している。README記載の開発者測定では、RTX 3060 12GB・LOW_VRAMで1984×1984出力のMOSS構成が約197秒、Impact Pack構成が約736〜909秒。ただし各構成1回の測定で、サンプリング工程や処理条件が異なるため、同条件の速度・画質比較ではない。

## 目的・背景

- 既にComfyUIを使う人が、建築画像などのディテール補完をノード1つのまとまった操作画面で行う用途として作者が説明している。READMEは、BIM/CAD精度の可視化、モデラー内プラグイン、GPUなしのホスト利用、動画向けではないとしている。

## 依存関係

- READMEによるとComfyUIにカスタムノードを導入し、いくつかのノードパックと利用するモデルを用意する。SDXL構成ではSDXLチェックポイントと最大4つのLoRA、Canny・Depth ControlNetを使用。MOSS構成ではMOSS-Imageモデル、テキストエンコーダー、VAE、最大4つのLoRAを使用する。必要なノードパックの名称や完全な依存一覧は、提示されたREADME本文では確認できない。

## 実行条件

- READMEはローカルGPU上のComfyUI利用を想定し、SDXLの目安として8〜12GB GPUを挙げる。MOSSベンチマークはRTX 3060 12GB、LOW_VRAM、Windows、PyTorch 2.11.0+cu130で実施した開発者測定。全環境での必要VRAMや対応OS範囲は、この記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の処理フローは、入力画像をノードに渡し、SDXLまたはMOSSのワークフローを選択して構造ガイド付きの生成・精細化を行い、必要に応じてSSAO等を適用した後、PULSEまたはSpandrelモデルで拡大する流れ。具体的な導入コマンドやモデル取得手順は、提示されたREADME本文では確認できない。

## 変更履歴

- 2026-12-26: 初回登録
