---
name: "Unity AI Game Template"
genre: "coding-agent"
url: "https://github.com/larsdittinger/unity-ai-game-template"
repo: "larsdittinger/unity-ai-game-template"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-31"
updated: "2026-10-31"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 59
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOSでのテスト済みとされる。Windows/Linux向けの既定パスもあるが、テクスチャ変換はmacOSのsipsを使用するため、Windows/Linuxでの利用条件は一部未確認。生成機能や課金リクエストの再送抑止はREADMEの説明に基づくもので、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136884752674111918"]
fetched_at: "2026-12-26T21:00:26.099509+00:00"
---

# Unity AI Game Template

## 出来ること

- READMEによると、Unity MCP経由でシーン・Console・Editorの状態を確認し、Editor API経由で編集してテストを実行する構成。Blender MCPで小物や環境を作成し、付属のスクリプトでGLBからUnity向けFBXへ書き出す。任意のアセット生成としてTripoのキャラクター生成（メッシュ、リグ、idle/walk/run）とGeminiのテクスチャ・コンセプト画像生成を案内している。

## 目的・背景

- Unityプロジェクトの実際の状態を確認せずに編集・テスト結果を報告する問題などを抑えるための、AIコーディングエージェント向けテンプレート。READMEでは、エージェントにコンパイル完了待ち、Editor状態とConsoleの確認、テスト実行と件数報告を求めるルールを用意している。

## 依存関係

- README記載の要件はUnity HubとUnity 6000.6.0f1、Blender 5.2.1 LTS、uv、Python 3.10以上、Claude Code・Codex・Cursorのいずれか。アセット生成には任意でTRIPO3D_API_KEYおよびGEMINI_API_KEYが必要。Unity MCPとBlender MCPのバージョンはREADMEのバッジにそれぞれ10.2.0、1.9.1と記載。

## 実行条件

- READMEのクイックスタートは、テンプレート取得、New-Game.commandで新規ゲーム用フォルダ作成、必要なら.envにキー設定、Setup.commandでツール確認と設定、Start-Dev.commandでUnity MCP・Blender・Unityを起動し、エージェントからプロジェクトを開く流れ。READMEはmacOS（Apple Silicon）でテスト済みと記載。起動スクリプトはmacOS用.commandで、Tools/toolkit.pyにはWindows/Linuxの既定パスもあるが、テクスチャ変換はmacOSのsipsを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Assets/_Project/Editor/AssetGeneration/generate_texture.pyに--prompt、--tileable、--outを指定してテクスチャ生成し、generate_character.pyに--promptと--out-dirを指定してキャラクター生成する。再実行時は保存済みジョブを再開するとREADMEに記載。UnityのEditModeテストはTest RunnerまたはMCP経由で実行でき、Pythonテスト用のunittestコマンドも掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
