---
name: "text-to-3d-asset"
genre: "coding-agent"
url: "https://github.com/LaurentiuGabriel/unreal-game-assets-creation-skill"
flags: ["unverified"]
risk_notes: "READMEには、SKILL.mdとスクリプト内の絶対パスを利用環境に合わせて修正する必要があると記載。リポジトリのライセンスはGitHub APIで不明。READMEの動作例と検証環境は作者の報告であり、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
repo: "LaurentiuGabriel/unreal-game-assets-creation-skill"
stars: 148
forks: 2
open_issues: 0
size_kb: 821
language: "Python"
created: "2026-07-24"
updated: "2026-07-24"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136446875523768645"]
fetched_at: "2026-12-25T16:58:21.498478+00:00"
---

# text-to-3d-asset

## 出来ること

- テキストからFooocus/SDXLでコンセプト画像を生成し、Hunyuan3D-2でテクスチャ付きGLBを作成、Blender 4.xでテクスチャを埋め込んだFBXへ変換する流れをまとめたClaude Codeスキル。写真がある場合は画像から3D生成を始められる。Unreal MCPを設定したUnrealプロジェクトへのインポートは任意。

## 目的・背景

- READMEでは、Unreal Engineの列車レースゲーム向けにエンジン素材を作るため構築し、Windowsワークステーションで一連の処理を検証したと作者が説明している。

## 依存関係

- 画像から3D生成にはローカル稼働中のHunyuan3D-2が必要。テクスチャ拡張のcustom_rasterizerとdifferentiable_rendererは、使用するPyTorchビルドに合うCUDAツールキットでコンパイルする必要がある。テキストから画像を作る段階にはFooocusとFooocus-API、GLBからFBXへの変換にはBlender、Unrealへの任意インポートにはUnreal MCPサーバーが必要。

## 実行条件

- README記載の要件はWindows、NVIDIA GPU、8 GB以上のVRAMを推奨（8 GBで動作したとの作者報告）、最近のドライバー。作者はRTX 4070 Laptop、VRAM 8 GB、RAM 32 GBの環境でエンドツーエンド検証したと記載している。FooocusとHunyuan3Dを同時に読み込むとメモリ不足とディスクスワップが起き、作者の報告では約1分の生成が約14分に延びたため、スキルは生成段階ごとに他方のサーバーを停止する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのフォルダーをプロジェクト内またはユーザー領域の`.claude/skills/`へコピーし、READMEに記載された絶対パスを利用環境に合わせて修正する。必要なローカルサービスを起動し、テキスト入力ならFooocus/SDXLで画像を作成、画像をHunyuan3D-2へ渡してテクスチャ付きGLBを生成、BlenderでFBXへ変換する。Unrealへの取り込みはUnreal MCPサーバーを設定した場合に行う。

## 変更履歴

- 2026-12-25: 初回登録
