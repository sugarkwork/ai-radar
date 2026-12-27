---
name: "PlaneToPBR Unreal"
genre: "link-asset"
url: "https://github.com/ScarlettStudios/PlanetoPBR_Unreal"
repo: "ScarlettStudios/PlanetoPBR_Unreal"
license: "GPL-3.0"
stars: 12
language: "C++"
created: "2026-05-09"
updated: "2026-10-11"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 24874
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はUnreal Engine 5.7／5.8対応とするが、READMEの現行ブランチと両配布物は5.8向けで、5.7は既存リリースとして区別されている。 READMEの本文はHugging Face Spaceへの画像と任意プロンプトの送信を記載している。標準版はUnreal Engine 5.8／Win64向け、MCP版は追加でModelContextProtocolとToolsetRegistryが必要。投稿の「5.8／5.7対応」とREADMEの現行ブランチ説明（5.8向け、5.7版は既存リリース）に差がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2137101046992285778"]
fetched_at: "2026-12-27T17:53:32.622351+00:00"
---

# PlaneToPBR Unreal

## 出来ること

- 画像からDiffuse、Depth、Normal、Roughness、Prompt-based maskのPNGマップを生成し、Unreal Engineにテクスチャとして取り込みます。生成マテリアルを作成し、ディスプレイスされた平面メッシュを現在のレベルに配置します。MCP版は対応するMCPクライアントからマップ生成、インポート、マテリアル作成、メッシュ作成を呼び出せます。

## 目的・背景

- READMEでは、PlaneToPBRをBlender版ワークフローのUnreal Engine向け実装と説明しています。

## 依存関係

- MCP版はUnreal Engine 5.8と、Unreal側のModelContextProtocolおよびToolsetRegistryプラグイン、MCP対応クライアントが必要です。標準版にはMCP依存がありません。生成処理は管理されたHugging Face Spaceを利用します。

## 実行条件

- README記載の配布物はWin64向けで、現行ブランチはUnreal Engine 5.8を対象とします。UE 5.7パッケージは既存リリースとして案内されています。MCP機能の利用中はUnreal Editorを起動しておく必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: Unreal用PlaneToPBRプラグインのリポジトリ内コード。GNU General Public License v3.0（GPL-3.0）。素材・生成物への適用範囲は公開資料で確認できず。fetched_at: 2026-12-28（出典: https://github.com/ScarlettStudios/PlanetoPBR_Unreal/blob/main/LICENSE）
商用利用: 対象: リポジトリ内コード。GPL-3.0の条件に従う利用・改変・再配布が対象。商用作品への組み込みやコード再配布に関するこのリポジトリ固有の追加条件は確認できず。生成物や第三者素材への許諾は確認できず。fetched_at: 2026-12-28（出典: https://github.com/ScarlettStudios/PlanetoPBR_Unreal/blob/main/LICENSE）
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: 対象: Unrealプラグイン配布物と生成データ。README記載の配布形式は PlaneToPBR.zip / PlaneToPBRMCP.zip（Unreal Engine 5.8、Win64向け）。導入先のプラグイン記述子は PlaneToPBR.uplugin。生成中間データとしてPNG画像とOBJメッシュを記載。これらはファイル形式の記載であり、素材ライセンスの根拠ではない。fetched_at: 2026-12-28（出典: https://github.com/ScarlettStudios/PlanetoPBR_Unreal）

## 最短手順

- GitHub Releasesから標準版またはMCP版のZIPを取得して展開し、PlaneToPBRフォルダーをプロジェクトのPluginsに置いてEditorを再起動し、プラグインを有効化します。利用時はTools > PlaneToPBRを開き、画像を選択し、任意プロンプトを入力してGenerate PBR Planeを実行します。MCP版は追加のMCP設定と起動中のEditorが必要です。

## 変更履歴

- 2026-12-27: 初回登録
