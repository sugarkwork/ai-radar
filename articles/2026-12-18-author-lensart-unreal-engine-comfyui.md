---
name: "LensArt：Unreal EngineでComfyUIの生成画像をメッシュに投影する手順"
genre: "article"
url: "https://vfx-desk.com/articles/i-made-a-plugin-that-textures-meshes-with-your"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "実用性・再現性は未確認。プラグイン本体の利用許諾条文は確認できず、各モデルの商用利用条件も個別確認が必要。4K時のVRAMに関する16GBの記述は作者の経験談。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135266074505404799"]
fetched_at: "2026-12-23T22:46:11.392598+00:00"
---

# LensArt：Unreal EngineでComfyUIの生成画像をメッシュに投影する手順

## テーマ

- Unreal Editorでメッシュを選び、ローカルのComfyUIで生成した画像をカメラから投影してUVに焼き込むワークフロー。

## 著者の主張

- VFX DESKは、深度・法線を生成のガイドに使い、複数カメラの投影を混合し、継ぎ目をインペイントや直接ペイントで調整できると紹介している。作者の手順では、プラグインを有効化し、ComfyUIに接続、対象メッシュとUVを選択する。Camera → Add from Viewで視点を登録し、Generateでモデルとプロンプトを設定、Match CameraとProjections Maskingを選んでGenerate & Applyを実行する。

## 裏取り・注意点

- 公式ドキュメントはUE 5.7・5.8・5.9、Windows、ComfyUIバックエンドを案内。配布ページの表示価格は49.99米ドル以上。公式手順のバックエンド導入例はWindows・NVIDIA GPU向けで、モデルや追加ノードによって利用条件が異なる。作者はローカル生成を説明しているが、モデルの取得には外部サービスや認証が必要な場合がある。投影品質、性能、再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK記事：https://vfx-desk.com/articles/i-made-a-plugin-that-textures-meshes-with-your
作者の公式手順：https://www.motionsmithai.com/p/motionsmith-lensart-docs.html
作者の製品ページ：https://www.motionsmithai.com/p/motionsmith-lensart-ue.html
公式配布ページ：https://motionsmithai.itch.io/motionsmith-lensart-ai-texturing-3d-paint-studio-for-unreal-engine

## 変更履歴

- 2026-12-23: 初回登録
