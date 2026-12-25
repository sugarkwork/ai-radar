---
name: "MiniMax H3 · Singularity V3 LoRAs for ComfyUI"
genre: "video-gen"
url: "https://huggingface.co/t8star/Minimax-h3_Singularity_V3_Loras"
model: "t8star/Minimax-h3_Singularity_V3_Loras"
license: "other"
flags: ["unverified"]
risk_notes: "配布者の記載では、両ファイルはMiniMax H3 Community License Agreementの対象で、EU・英国・韓国・米国では使用・配布できません。利用前にLICENSEとNOTICEを確認してください。記載されたCPUロード・重みパッチ確認は配布者自身の報告で、動画生成の画質評価は未実施です。"
downloads: 593
likes: 6
created: "2026-12-20"
updated: "2026-12-20"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hiwise_aigc/status/2136494519608885743"]
fetched_at: "2026-12-25T23:00:54Z"
---

# MiniMax H3 · Singularity V3 LoRAs for ComfyUI

## 出来ること

- 既存のMiniMax H3ワークフローにLoRAを挿入し、Singularity V3由来の変化を試せます。配布者は、元のH3ベースモデルを維持し、Singularity V3の約34 GBのモデル全体を追加で読み込まずに使えると説明しています。これらは配布者による機能説明です。

## 目的・背景

- 配布者はSingularity V3の融合重みから近似的な差分を抽出したと説明しています。両ファイルは元の学習LoRAではなく、完全なモデルを損失なく復元するものでもありません。

## 収録ファイル

- `H3_Singularity_V3_Enhance_R32_BF16.safetensors`（310 MB）と`H3_Singularity_V3_Ref2VA_R32-256_BF16.safetensors`（1.35 GB）。配布者は前者を初回に試す候補、後者を標準Ref2VA上で一部FL2VA層の変化も近似したい場合の候補として説明しています。一度に使うのは1ファイルで、重ね掛けやSingularity V3本体への適用はしないよう記載されています。

## 実行条件

- 配布者はComfyUIのネイティブLoRAローダーを使う手順を掲載しています。対応するINT8 ConvRot底模3種で208モジュールが一致したと報告していますが、他の底模や高速化構成は未検証で、動画生成の画質比較も行っていないと明記しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- `.safetensors`を`ComfyUI/models/loras/`に置いてモデル一覧を更新します。動作するH3ワークフローのMODEL出力と元のMODEL入力の間に「Load LoRA (Model Only)」を挿入し、CLIPには接続しません。配布者の推奨開始値は`strength_model = 0.5`です。同じ素材・プロンプト・解像度・フレーム数・サンプリング設定で、他のLoRAを切り、強度0、0.5、1.0を比較する手順も記載されています。数値は比較の出発点であり、最適値として評価済みではありません。

## 変更履歴

- 2026-12-25: 初回登録
