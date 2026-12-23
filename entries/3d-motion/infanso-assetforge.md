---
name: "AssetForge"
genre: "3d-motion"
url: "https://github.com/InFaNsO/AssetForge"
repo: "InFaNsO/AssetForge"
license: "MIT"
stars: 7
language: "Python"
created: "2026-05-31"
updated: "2026-10-10"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 5842
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135465145442980091"]
fetched_at: "2026-12-23T06:52:29.842311+00:00"
---

# AssetForge

## 出来ること

- READMEによると、画像・テキスト・既存メッシュを入力として、コンセプト、ブロックアウト、生成、リトポロジー、UV展開、ベイク、テクスチャ、リギング、アニメーション、LOD、コリジョン、エクスポート、検証の13段階を扱うBlenderアドオン。各段階は独立しており、必要な箇所から開始・終了できる。生成にはCopilot 3Dまたは有料API、形状処理にはアルゴリズムを使う構成と説明されている。MCP層はロードマップ上のPhase 7以降。

## 目的・背景

- READMEは、AI生成アセットと手作業のアセットで必要な工程が異なるため、工程を個別に選択できる設計としている。各段階の出力を手動で引き継いで調整できるとも説明している。

## 依存関係

- README記載の条件はBlender 4.1以上（同梱Python 3.11）、Python 3.11以上。Copilot 3D利用にはMicrosoftアカウントが必要と記載。Tripo、Meshy、Rodinは任意の有料APIキーが必要。READMEはGPU要件をNVIDIA GPU、将来のローカルテクスチャ・リギングML工程にはVRAM 8 GB以上としている。macOSは未テストと記載。

## 実行条件

- READMEの手順では、Blenderアドオンとして導入するか、Python CLIデモを実行する。CLIのスタブモードはプレースホルダーバックエンドで13段階を実行し、Copilot 3D利用時は生成したGLBを渡す。有料API利用時はキーを設定する。READMEにある説明・手順に基づく記載で、実環境での動作を独立検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのBlender利用手順: 1) リポジトリを取得し、`assetforge`をBlender 4.1のアドオンディレクトリにリンクする。2) BlenderのPreferences → Add-onsでAssetForgeを検索して有効化する。3) 3D ViewportでNキーを押し、AssetForgeタブを開いてAsset typeを設定する。4) Copilot 3Dで取得したGLBをファイル選択し、Run to Endをクリックする。READMEにはCLIデモの実行手順も掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
