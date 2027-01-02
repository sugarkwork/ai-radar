---
name: "Asset Generator for 2D & 3D"
genre: "3d-motion"
url: "https://github.com/tin2tin/Asset_Generator-2D-3D"
repo: "tin2tin/Asset_Generator-2D-3D"
license: "unknown"
stars: 18
language: "Python"
created: "2025-12-18"
updated: "2026-07-05"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12320
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンス情報は確認できず、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138930735511732262"]
fetched_at: "2027-01-02T08:36:53.731383+00:00"
---

# Asset Generator for 2D & 3D

## 出来ること

- テキストプロンプトまたはBlenderのテキストブロックから2D画像を生成し、背景除去と複数オブジェクトの切り分けを行って、透明マテリアル付きの画像平面としてシーンに追加する。生成した平面を選択して画像からテクスチャ付き`.glb`メッシュへ変換できる。2D生成はZ-Image-Turbo、背景除去・分割はBiRefNet_HR、3D変換はTRELLIS.2またはPixal3Dを使うとREADMEに記載されている。

## 目的・背景

- 2D素材をシーン内で配置してから必要なものを3D化する一連の作業を、Blender内で行うアドオンとして説明されている。各工程はバックグラウンドの別プロセスで実行され、進捗表示を行う。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 依存関係

- README記載の主要コンポーネントはZ-Image-Turbo、BiRefNet_HR、TRELLIS.2、Pixal3D（任意の代替バックエンド）、CUDA対応PyTorch、および複数のCUDA拡張。依存パッケージとモデルコードはアドオン内の`addon_packages/`等へ導入する手順が記載されている。

## 実行条件

- READMEではWindows、Blender 5.2（同梱Python 3.13）、最近のNVIDIAドライバーとNVIDIA GPUが必要とされている。CUDA Toolkitは通常の実行には不要と説明されているが、対応する事前ビルドwheelが見つからずソースビルドへフォールバックする場合はCUDA ToolkitとMSVC Build Toolsが必要。モデル重み等に約10〜15 GBの空き容量が必要で、Pixal3D利用時は追加チェックポイント約24 GBを初回取得すると記載。3D変換はTRELLIS.2の4Bモデルを動かせるVRAMを要する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubのmainブランチZIPを取得し、Blenderの`Edit > Preferences > Add-ons > Install...`からインストールして有効化する。2. アドオン設定で`Install Dependencies`を実行する。3. 3D Viewportのサイドバーにある`2D Asset`タブでPromptまたはText-Blockを選び、`Generate 2D Assets`を実行する。4. 3D化する画像平面を選択し、TRELLIS.2またはPixal3Dを選んで`Convert Selected to 3D`を実行する。Pixal3DではCamera FOVとMesh Scaleを設定する。

## 変更履歴

- 2027-01-02: 初回登録
