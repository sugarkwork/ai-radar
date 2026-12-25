---
name: "DeepSeek-V4.1-FlashがローカルVLMでThree.jsの描画を自己確認した事例"
genre: "article"
url: "https://x.com/analogalok/status/2133189652370829714"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "SmolVLMの導入・切り替え、91回の呼び出し、Three.js修正、エラーなしという結果は投稿者の報告で、実用性と再現性は未確認。投稿で示された実行環境や完全な手順、成果物の独立確認もできていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/analogalok/status/2133189652370829714"]
fetched_at: "2026-12-25T20:39:39.794151+00:00"
---

# DeepSeek-V4.1-FlashがローカルVLMでThree.jsの描画を自己確認した事例

## テーマ

- 画像入力を無効にしたコーディングエージェントが、ローカルの画像・動画対応モデルを使ってThree.jsのレンダリング画像を確認し、水面表現を修正したという作者の事例報告。

## 著者の主張

- 作者によると、OpenCode上のDeepSeek-V4.1-Flashがスクリーンショットを直接読めない状況で、PyTorchの推論スクリプトを書き、SmolVLM-256M-InstructからSmolVLM-500M-Instruct、さらにSmolVLM2-500M-Video-Instructへ切り替えた。滝の画像を確認させた後、Three.Raycasterで問題の水面メッシュを探し、GLSLシェーダーを修正して再確認したという。作者は37枚のスクリーンショットに対し91回呼び出し、JavaScriptエラーなしと報告している。

## 裏取り・注意点

- 具体的な手順と対象は作者の投稿に記載されている。モデルの返答、エージェントの自律性、修正内容、回数、エラーなしという結果はいずれも投稿者の報告で、独立した実行記録や成果物による検証は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AlokによるX投稿（2026-12-16）。

## 変更履歴

- 2026-12-25: 初回登録
