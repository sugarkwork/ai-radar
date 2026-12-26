---
name: "FAB"
genre: "3d-motion"
url: "https://huggingface.co/noahcao/FAB"
model: "noahcao/FAB"
license: "other"
flags: ["unverified"]
risk_notes: "重みは研究・非商用利用限定で、SAM 3、DINOv3、検出器等の上流ライセンス条件も適用される。SMPLやSAM 3D Body設定・MHRモデルは重みに含まれず、別途取得が必要。39.2 FPSは作者README記載のRTX 4070 Ti SUPER上のベンチマーク値で、独立実測ではない。"
downloads: 0
likes: 20
created: "2026-11-19"
updated: "2026-11-26"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124163425605489091"]
fetched_at: "2026-12-26T15:21:16Z"
---

# FAB

## 出来ること

- 画像・動画中の人物について2D/3Dキーポイントと身体表面の密な点を推定し、SMPL身体メッシュをフィットする。接地推定や身体パーツ、Unitree G1向け関節角度の出力にも対応。動画から実世界スケールの動作と周辺シーンを推定するworld mode、G1向けリターゲット機能も公式READMEに記載されている。作者はFAB-LについてRTX 4070 Ti SUPERで人物検出からSMPLフィットまで39.2 FPSと報告している。

## 目的・背景

- FABは、画像空間の人物推定に加えて、動画の実世界座標での動作・シーン推定や人からUnitree G1への動作転送を行う研究用システム。記載した機能と性能は作者の公式README・モデルカードに基づくもので、独立した実機検証を示すものではない。

## 収録ファイル

- 公式モデルカードでは、fab-l/・fab-s/にモデル重みと設定、fab-h/にFAB-H重み、shared/に人物検出器、SMPL fitters、動画接触推定モデル、world-motionモデルが含まれると記載。SHA256SUMSも収録。

## 実行条件

- 公式README記載の基本条件はPython 3.10以上、PyTorch 2.4以上。高速実行にはCUDAが必要で、CPU実行は可能だが低速。SMPL、SAM 3D Body設定とMHRモデル等は重みに含まれず別途取得する。fab-worldはカメラから約8 m以内の静止したテクスチャのある周辺環境を必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、Hugging Face CLIで重みを取得し、チェックサムを検証してから、`fab`で画像、`fab-video`で動画、`fab-world`でworld motionとシーンを処理し、出力を`fab-retarget`へ渡してG1動作を書き出す。具体的な依存ファイル取得とコマンドは公式READMEを参照。

## 変更履歴

- 2026-12-26: 初回登録
