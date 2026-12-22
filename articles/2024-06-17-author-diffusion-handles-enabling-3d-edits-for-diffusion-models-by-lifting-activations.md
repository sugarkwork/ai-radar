---
name: "Diffusion Handles: Enabling 3D Edits for Diffusion Models by Lifting Activations to 3D"
genre: "article"
url: "https://diffusionhandles.github.io/"
published: "2024-06-17"
flags: ["unverified"]
risk_notes: "unverified。記事の手法説明・掲載された評価結果について、ここでは実装を実行した再現確認はしていない。論文著者らは合成データの定量評価とユーザー調査を報告しているが、これは独立実測ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135027514963788197"]
fetched_at: "2026-12-21T19:41:49.184399+00:00"
---

# Diffusion Handles: Enabling 3D Edits for Diffusion Models by Lifting Activations to 3D

## テーマ

- Diffusion Handlesの論文・手法紹介。拡散モデル画像の物体を、深度から推定した近似3D面上で変換し、視点変化や遮蔽を含む画像編集を行う方法を説明している。

## 著者の主張

- 記事は、事前学習済み拡散モデルと2D画像の深度推定を使い、追加学習や3D物体検索なしで編集できると説明する。入力を深度から画像への拡散モデルで再構成して中間活性化を記録し、単眼深度推定で得た深度面へ活性化を持ち上げ、利用者指定の3D変換を適用した後、その深度と活性化で拡散モデルを導いて編集画像を生成する。記事は照明・陰影・視点・遮蔽の変化と物体同一性の保持を効果として述べる。これらの効果と比較評価は著者らの記事上の説明であり、独立検証済みとは扱わない。

## 裏取り・注意点

- Adobe Researchの公式リポジトリREADMEも同じ4段階の処理を記載し、ローカルWebアプリの起動手順を案内している。ただし、この登録対象はプロジェクト記事であり、実装の動作確認を示すものではない。記事には深度面を使う方法が示されるため、元画像に見えない領域の復元や大きな変換の実用性は個別に確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ（手法・著者・CVPR 2024 Highlight・評価に関する著者らの説明）: https://diffusionhandles.github.io/\nAdobe Research公式出版ページ（公開日 2024-06-17、著者らの説明）: https://research.adobe.com/publication/diffusion-handles-enabling-3d-edits-for-diffusion-models-by-lifting-activations-to-3d/\nAdobe Research公式実装README（手法とWebアプリ手順の照合）: https://github.com/adobe-research/DiffusionHandles

## 変更履歴

- 2026-12-22: 初回登録
