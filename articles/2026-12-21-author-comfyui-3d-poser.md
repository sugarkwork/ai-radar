---
name: "ComfyUIノード「3D Poser」の複数人物ポーズ制御と出力手順"
genre: "3d-motion"
url: "https://vfx-desk.com/articles/comfyui-poser3d"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "機能・検証結果は記事および作者のREADMEに記載された内容で、独立した実機検証は未実施。実用性と再現性は未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136327672448028986"]
fetched_at: "2026-12-25T11:18:41.863248+00:00"
---

# ComfyUIノード「3D Poser」の複数人物ポーズ制御と出力手順

## テーマ

- ComfyUI用カスタムノード「3D Poser」で複数の人物を3D配置・ポーズ付けし、同じカメラと寸法のOpenPose、深度、法線、マスク等を出力する方法。

## 著者の主張

- 記事は、標準マネキンを最大4体まで配置でき、プリセットからポーズを選んで関節を調整できると説明している。OpenPose・深度・法線・人物ごとのマスクなどを出力し、Flux向けワークフロー例ではOpenPose強度0.75、深度0.65を開始値としている。記事に記載された検証結果は作者側のもので、独立実測ではない。

## 裏取り・注意点

- 公式READMEには、ComfyUIのcustom_nodesへリポジトリを配置して再起動し、3D/Poseからノードを追加、解像度と人数を選び、プリセット適用後に関節・位置・向きを調整してSend + Runする手順がある。要件としてV3 node API対応のComfyUIとWebGL対応ブラウザーが記載され、Pythonパッケージの追加は通常不要とされる。ノードはベータ版で、ワークフロー例は外部モデルや第三者ノードに依存する。これらの機能と手順は一次資料で確認したが、実機動作・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/comfyui-poser3d
公式README: https://github.com/theCosmicCrafter/ComfyUI-Poser3D

## 変更履歴

- 2026-12-25: 初回登録
